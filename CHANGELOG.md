# Changelog

## Changes since upstream 0.2.3

Everything AmazOff changed after [azoffshowy/AmazOff](https://github.com/azoffshowy/AmazOff) 0.2.3, up to the latest release.

**Supported**
- Amazon's current player bundles (mid-November 2026). `onebox1` (webOS 4.x), `wave1` and `wave3` each serve their own bundle, and `wave2` serves the same one as `wave1`. The no-ads patch is built per route and checked by hash.
- Prime Video app 6.3.42, including blocking its pre-rolls.
- [Glasshouse](https://github.com/rorygallagher2024/glasshouse) 0.100 or later with its ad blocker on. Glasshouse keeps AmazOff's hosts entry in its table.

**Fixed**
- AmazOff now uses its own CA, which is only valid for the player bundle host. The goproxy CA used up to 0.2.3 has a public private key; Start removes it from the Amazon app.
- AmazOff no longer sets `disable-ssl-cert` in the Amazon app's `default_config.json`. That flag turned off TLS certificate checks for every connection the app made, not only the player bundle. The CA pin is enough, because the app trusts the certificates in `bin/certs`. Start removes the flag, and Stop doesn't restore a backup that contains it.
- The webOS 3.x (lovefilm) patch no longer adds the goproxy CA; Start and Stop remove the copy older versions added.
- Stop also removes AmazOff's CA from the Amazon app and restores its `default_config.json`. Before, the app kept trusting the CA after Stop, and the CA's server key ships in every IPK. On webOS 11 with Prime Video closed, Stop removes the CA from the app's overlay instead.
- Start, the monitor and **Details** need both the `127.0.0.1` and the `::1` hosts lines, and a CA file whose contents match AmazOff's. Before, the `127.0.0.1` line alone counted, and any file with the CA's name did too. From PR #3 by simon-lee-1.
- If another tool rewrites `/etc/hosts`, the monitor puts AmazOff's entry back, and the service shows *stopped* while the entry is missing.
- Stop removes the hosts entry, including from the rootfs `/etc/hosts` underneath a bind-mounted table. Before, Glasshouse could copy a stale entry back at boot and break Prime Video after AmazOff was switched off.
- Start works on TVs with a read-only `/etc/hosts`, such as a C4 on webOS 10.3.1 without Homebrew Channel's "Block system updates". AmazOff mounts a writable copy over it, as that option does. Before, Start failed with "Read-only file system".
- A failed Start now removes the hosts entries and restores Prime Video's config. Before, it could stop partway and leave Prime Video sending the player bundle to a local server that was no longer running, so playback failed.
- A toast and a warning in **Details** appear when another hosts entry overrides AmazOff's, for example a hosts list uploaded to Glasshouse that blocks `cloudfront.xp-assets.aiv-cdn.net`.
- Player analytics calls are no-ops, so telemetry is suppressed without breaking resume position or playback session reporting.
- On firmware without `cksum` (seen on webOS 5), the monitor uses `md5sum` to spot hosts file changes. Before, it logged an error every 10 seconds and rescanned the hosts files each time.
- With autostart on, Prime Video opened before AmazOff finished starting kept the unpatched player until it was restarted. Autostart now closes Prime Video if it's in the background, or shows a toast asking you to restart it if it's on screen. It leaves Prime Video open if nginx has already served it the patched player, and does nothing after a failed Start.
- Autostart at boot no longer fails when Prime Video's `bin/certs` folder is missing, as reported in [upstream issue #17](https://github.com/azoffshowy/AmazOff/issues/17). webOS 11 mounts Prime Video's folder as an overlay only while the app runs. Start writes the CA into the overlay's upper layer if it exists. If it doesn't, Start succeeds without the CA and the monitor adds it when Prime Video opens. If the first launch after that still shows ads, restart Prime Video once. The overlay layout comes from [upstream PR #18](https://github.com/azoffshowy/AmazOff/pull/18) by prijkes.
- If Start can't back up Prime Video's `default_config.json`, for example on a full disk, it leaves the file alone and deletes any partial backup. Before, it could patch the config anyway, and Stop would restore a truncated copy.
- Start, Stop and **Details** work on firmware that enforces Luna service API group permissions, such as webOS 11.2. AmazOff now declares Homebrew Channel's service group in `appinfo.json`. Before, these buttons failed with `Denied method call "exec" for category "/"`. From [upstream PR #19](https://github.com/azoffshowy/AmazOff/pull/19) by hs3387.
- The log and the monitor report a failed hosts write as a failure. Before, they logged success either way. Reported in PR #3 by simon-lee-1.
- Autostart saves its output in `/tmp/patcher/autostart.log`, and **Details** shows it. Before, the next status check erased the log of the boot run, so a failed autostart left no trace.
- On webOS 3 TVs that have the older Prime Video (the Ignition app) installed as `amazon`, such as a B7 with Prime Video 3.50.34, Start now edits the app's own `chunk-0.js` to drop the ad list and skip the error report the player then sends Amazon, and turns off script signature validation, as the lovefilm patch does. Stop undoes both. Before, AmazOff used the network patch, which this app never loads, and showed *running* while ads still played (#20). Stop also removes the goproxy CA that 0.2.3 copied into that app's `ca-certs`.

**Updated**
- nginx 1.30.6 with OpenSSL 3.5.9, replacing nginx 1.26.0 with OpenSSL 1.1.1w. OpenSSL 1.1.1 has had no free security fixes since September 2023.
