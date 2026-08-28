# Brigade Desktop — test builds

Download the latest build from **[Releases](../../releases)**.

Requires an **Apple Silicon Mac** (M1 or later).

## Install

1. Open the `.dmg` and drag **Brigade** to **Applications**.
2. **Run this once in Terminal** — the app will not open without it:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Brigade.app
   ```

3. Launch Brigade from Applications.

### Why step 2 is needed

The build is ad-hoc signed but not notarized, so macOS quarantines it on
download and refuses to open it ("Apple could not verify Brigade is free of
malware"). That is expected. Step 2 clears the quarantine flag.

No Terminal? Try to open the app, then **System Settings → Privacy & Security →
Open Anyway**.

## Trouble

- **"Brigade is damaged"** — re-run step 2. If it persists, the download was
  truncated; download again and check the size.
- **Opens but nothing connects** — Brigade runs a local gateway on
  `127.0.0.1:7777`. Quit any other Brigade CLI or app copy first.
