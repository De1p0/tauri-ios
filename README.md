## Build IPA files on tauri without development key

This guide shows how to produce an **unsigned `.ipa`** from a Tauri v2 iOS project without a paid Apple Developer account or a development certificate. The resulting IPA can be re-signed and installed with a sideloading tool (AltStore, Sideloadly, TrollStore, etc.).

> **Note:** An unsigned IPA will not install on a device by itself. iOS requires a signature, and the sideloading tool adds one using your free Apple ID.
>
> This method requires github actions, mac devices have not been tested.

### Automating with GitHub Actions

```yaml
name: publish-ios

on:
  push:
    tags:
      - "v*"
  workflow_dispatch:
    inputs:
      tag_name:
        description: "Tag name for the release (e.g. v0.2.0)"
        required: true
        type: string

concurrency:
  group: release-ios-${{ github.event.inputs.tag_name || github.ref_name }}
  cancel-in-progress: false

permissions:
  contents: write

env:
  CARGO_TERM_COLOR: always
  # fake team name so tauri and xcode dont yap or complain.
  APPLE_DEVELOPMENT_TEAM: ${{ vars.APPLE_DEVELOPMENT_TEAM || 'XXXXXXXXXX' }}

jobs:
  publish-ios:
    permissions:
      contents: write
    runs-on: macos-latest
    timeout-minutes: 60

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: detect package manager
        id: pm
        run: |
          if [ -f pnpm-lock.yaml ]; then
            echo "manager=pnpm" >> "$GITHUB_OUTPUT"
            echo "cache=pnpm" >> "$GITHUB_OUTPUT"
            corepack enable
          elif [ -f yarn.lock ]; then
            echo "manager=yarn" >> "$GITHUB_OUTPUT"
            echo "cache=yarn" >> "$GITHUB_OUTPUT"
            corepack enable
          elif [ -f bun.lockb ] || [ -f bun.lock ]; then
            echo "manager=bun" >> "$GITHUB_OUTPUT"
            echo "cache=" >> "$GITHUB_OUTPUT"
          else
            echo "manager=npm" >> "$GITHUB_OUTPUT"
            echo "cache=npm" >> "$GITHUB_OUTPUT"
          fi

      - name: setup node
        uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: ${{ steps.pm.outputs.cache }}

      - name: setup bun
        if: steps.pm.outputs.manager == 'bun'
        uses: oven-sh/setup-bun@v2

      - name: cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: npm-${{ runner.os }}-${{ hashFiles('**/package-lock.json', '**/pnpm-lock.yaml', '**/yarn.lock') }}
          restore-keys: |
            npm-${{ runner.os }}-

      - name: install Rust stable
        uses: dtolnay/rust-toolchain@stable

      - uses: Swatinem/rust-cache@v2
        with:
          cache-all-crates: true
          cache-targets: true
          workspaces: src-tauri

      - name: install iOS targets
        run: rustup target add aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim

      - name: cache ios build
        uses: actions/cache@v4
        with:
          path: |
            ~/Library/Developer/Xcode/DerivedData
            ~/Library/Caches/CocoaPods
            ~/Library/Developer/Xcode/Archives
          key: ios-${{ runner.os }}-${{ hashFiles('**/Cargo.lock', '**/package-lock.json', '**/pnpm-lock.yaml', '**/yarn.lock') }}
          restore-keys: |
            ios-${{ runner.os }}-

      - name: install frontend dependencies
        run: |
          case "${{ steps.pm.outputs.manager }}" in
            pnpm) pnpm install --frozen-lockfile ;;
            yarn) yarn install --frozen-lockfile || yarn install ;;
            bun)  bun install ;;
            *)
              if [ -f package-lock.json ]; then
                npm ci --legacy-peer-deps --prefer-offline --no-audit --no-fund
              else
                npm install --legacy-peer-deps --prefer-offline --no-audit --no-fund
              fi
              ;;
          esac

      - name: resolve app name
        run: |
          NAME=$(node -e "
            const fs = require('fs');
            let n;
            for (const f of ['src-tauri/tauri.conf.json', 'src-tauri/tauri.conf.json5']) {
              try { n = JSON.parse(fs.readFileSync(f, 'utf8')).productName; if (n) break; } catch (e) {}
            }
            if (!n) { try { n = JSON.parse(fs.readFileSync('package.json', 'utf8')).name; } catch (e) {} }
            console.log((n || 'app').replace(/^@[^/]+\//, '').replace(/[^A-Za-z0-9._-]+/g, '-'));
          ")
          echo "Resolved app name: $NAME"
          echo "IPA_NAME=$NAME" >> "$GITHUB_ENV"

      - name: create xcodebuild wrapper
        run: |
          REAL_XCODEBUILD="$(xcrun --find xcodebuild)"
          mkdir -p "$HOME/.bin"
          cat > "$HOME/.bin/xcodebuild" << EOF
          #!/bin/bash
          REAL="$REAL_XCODEBUILD"

          # pass version/info queries straight through untouched
          for arg in "\$@"; do
            if [[ "\$arg" == "-version" || "\$arg" == "-showsdks" || "\$arg" == "-list" ]]; then
              exec "\$REAL" "\$@"
            fi
          done

          # export requires signing, so skip it (we package the .app ourselves)
          for arg in "\$@"; do
            if [[ "\$arg" == "-exportArchive" ]]; then
              echo "Skipping exportArchive"
              exit 0
            fi
          done

          ARGS=()
          for arg in "\$@"; do
            if [[ "\$arg" != "-allowProvisioningUpdates" ]]; then
              ARGS+=("\$arg")
            fi
          done

          ARGS+=(
            "CODE_SIGNING_ALLOWED=NO"
            "CODE_SIGNING_REQUIRED=NO"
            "CODE_SIGN_IDENTITY="
            "DEVELOPMENT_TEAM=$APPLE_DEVELOPMENT_TEAM"
          )

          exec "\$REAL" "\${ARGS[@]}"
          EOF

          chmod +x "$HOME/.bin/xcodebuild"
          echo "$HOME/.bin" >> "$GITHUB_PATH"

      - name: init iOS project
        run: npm run tauri ios init
        env:
          APPLE_DEVELOPMENT_TEAM: ${{ env.APPLE_DEVELOPMENT_TEAM }}

      - name: build iOS app
        run: npm run tauri ios build -- --export-method debugging
        env:
          APPLE_DEVELOPMENT_TEAM: ${{ env.APPLE_DEVELOPMENT_TEAM }}

      - name: package IPA manually
        run: |
          APP_PATH=$(find src-tauri/gen/apple ~/Library/Developer/Xcode/Archives -type d -name "*.app" -path "*.xcarchive/Products/Applications/*" 2>/dev/null | head -1)
          if [ -z "$APP_PATH" ]; then
            APP_PATH=$(find ~/Library/Developer/Xcode/DerivedData -type d -name "*.app" -path "*/Build/Products/release-iphoneos/*" 2>/dev/null | head -1)
          fi
          if [ -z "$APP_PATH" ]; then
            echo "Could not find built .app. Searching for candidates:"
            find src-tauri/gen/apple ~/Library/Developer/Xcode -name "*.app" -o -name "*.xcarchive" 2>/dev/null | head -50
            exit 1
          fi
          echo "Packaging $APP_PATH"
          rm -rf Payload
          mkdir -p Payload
          cp -r "$APP_PATH" Payload/
          zip -qry "${IPA_NAME}.ipa" Payload
          ls -lh "${IPA_NAME}.ipa"

      - name: upload iOS IPA to release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ github.event.inputs.tag_name || github.ref_name }}
          files: ${{ env.IPA_NAME }}.ipa
          fail_on_unmatched_files: true
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Troubleshooting

- **`.app` not found**: look inside `build/<app-name>.xcarchive/Products/Applications/` to confirm the exact name.
