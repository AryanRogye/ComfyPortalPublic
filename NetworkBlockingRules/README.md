# Network Blocking Rules

This folder is licensed under the **GNU General Public License v3.0** (see
[`LICENSE`](LICENSE)). It is not covered by the MIT license at the root of
this repository.

`NetworkBlockingRules.json` is the WebKit content-blocker rule list bundled with
ComfyPortal. ComfyPortal loads it at runtime as a separate data file. This
folder holds the rules as shipped plus everything used to generate them.

## Sources

The rules are converted from these filter lists:

| List | Project | License |
| --- | --- | --- |
| uBlock filters, uBlock filters – Badware risks | [uBlockOrigin/uAssets](https://github.com/uBlockOrigin/uAssets) | GPL-3.0 |
| EasyList, EasyPrivacy | [easylist.to](https://easylist.to) | GPL-3.0 or CC BY-SA 3.0 |
| Peter Lowe's Ad and tracking server list | [pgl.yoyo.org](https://pgl.yoyo.org/adservers/) | See project site |
| Malicious URL Blocklist | [malware-filter/urlhaus-filter](https://gitlab.com/malware-filter/urlhaus-filter) | See project repository |

The network rules come from the precompiled rulesets in
[uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home) (GPL-3.0).
The cosmetic (`css-display-none`) rules come from the uBlock filters and
EasyList snapshots in `scripts/`.

## Contents

- `NetworkBlockingRules.json`: the generated rule list, as shipped in the app.
- `scripts/update-network-blocking-rules.cjs`: converts uBOL's rulesets and the
  cosmetic filters into WebKit content-blocker JSON.
- `scripts/uBlock-cosmetic-rules.cjs`: extracts cosmetic rules from the filter
  snapshots.
- `scripts/uBlockAdsFilters.txt`, `scripts/EasyListFilters.txt`: the filter list
  snapshots used. Their headers record where and when they were taken.
- `scripts/validate-network-blocking-rules.swift`,
  `scripts/count-network-blocking-rules.swift`: check the output compiles as a
  WebKit content-rule list.

## Regenerating

```sh
git clone https://github.com/uBlockOrigin/uBOL-home
node scripts/update-network-blocking-rules.cjs path/to/uBOL-home
```

The script writes to the path ComfyPortal's source tree uses
(`Shared/Features/WebKit/NetworkFiltering/NetworkBlockingRules.json`, relative
to two folders above `scripts/`). Change `destination` in the script to write
somewhere else. Validation needs Xcode (`xcrun swift`).
