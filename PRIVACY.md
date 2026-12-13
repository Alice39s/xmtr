# xmtr and xmsl.dev IPMap Privacy Policy

_Last updated: 2026-12-14_

This policy covers the `xmtr` CLI, the `xmsl.dev` IPMap web pages, and the trace upload service. Sign-in sessions for **XMSL, Dev. SSO** are governed separately by the [XMSL, Dev. SSO Privacy Policy](https://xmsl.dev/kb?page=privacy-policy).

The web copy lives at [https://xmsl.dev/kb?page=xmtr-ipmap-privacy-policy](https://xmsl.dev/kb?page=xmtr-ipmap-privacy-policy).

## 1. Collection and Transmission

| Source | Data collected and sent |
| --- | --- |
| `xmtr` route upload | Client version, OS, architecture, trace targets, destination, optional source network prefix, optional 4-digit PIN, probe timing, and per-hop router IP, reverse DNS hostname, ASN, RTT statistics, and MPLS labels |
| Egress address lookup | Direct HTTPS request when uploading from a non-public local address, used to determine the route's public source prefix |
| Web trace upload | Pasted `traceroute`, `mtr`, or `tracert` output, parsed routes, and optional PIN; the server resolves target hostnames and hop PTR records |
| CLI telemetry (release builds) | Periodic usage metrics (for trace uploads, deletions, and maintenance commands: version, OS, architecture, subcommand, duration, error state); error and crash reports only after explicit `yes` confirmation in an interactive terminal (default `no`), with IPs, hostnames, home paths, usernames, credentials, and admin keys redacted |
| Web analytics and diagnostics | Browser error reports, basic page and UI events without user identities or admin keys, and minimal operational logs for abuse prevention |

Source builds compiled without telemetry enabled send no CLI reports.

## 2. IP and Address Handling

Before uploading a trace, `xmtr` truncates the source address, destination address, and IP-literal targets to their IPv4 `/24` or IPv6 `/48` network prefix. Target hostnames and intermediate router hop IPs, hostnames, and ASNs are kept in full so IPMap can place each hop on the map.

Passing `--hide-origin` omits the source address and skips the egress address lookup. Uploading through a DN42 gateway also omits the client's public source address. Request source IPs are processed transiently for rate limiting and abuse protection.

## 3. Persistence and Public-Link Visibility

Uploaded traces are stored with a unique share link (`https://xmsl.dev/xmtr/<ref>` and `https://xmsl.dev/ipmap/<ref>`). Anyone holding the full link (and the 4-digit PIN, if set) can view the route map and download the analyzed trace data. Share pages instruct search engines not to index them.

On your device, `xmtr` writes upload metadata and the admin key to a local history file (`traces.jsonl`) in your user data directory. In the browser, IPMap saves recent trace summaries (including saved admin keys) and theme preference in local browser storage.

## 4. Infrastructure and Processors

Data is processed and carried by:

- Infrastructure providers (hosting, CDN, DNS, and edge security) serving `xmsl.dev` and the upload service.
- First-party backend services for trace storage, diagnostics, analytics, and IP geolocation (looking up trace IP addresses without user identifiers).
- Third-party map tile provider (CARTO), which receives standard browser requests (IP address and `User-Agent`) directly when displaying the map.

## 5. Security

All traffic uses HTTPS/TLS. Connections to `xmsl.dev` and the upload service support TLS 1.3 with `X25519MLKEM768` hybrid post-quantum key exchange for supporting clients. Connections to DN42 gateways use dedicated DN42 certificate verification (uploaded traces still open on public `xmsl.dev`).

Access credentials (view keys, PINs, and admin keys) are stored server-side only as one-way hashes, and administrative parameters are excluded from browser history and analytics.

## 6. Retention and Deletion

Uploaded traces remain stored until deleted using the trace's admin key; there is no fixed expiration schedule. Each upload issues one admin key that authorizes deletion.

Delete a server-side trace with `xmtr traces delete <TRACE>`, the delete command printed on upload, or the Delete control on the IPMap page; deletion removes the stored record immediately. Remove local records by deleting `traces.jsonl` or clearing IPMap site data in your browser. If you lose an admin key, email the privacy contact below with the trace link or ID for manual removal.

## 7. User Controls

- `--no-upload`: trace locally without uploading.
- `--mode dn42`: use local DN42 annotations without public IP lookup or upload.
- `--hide-origin`: upload routes without a source address.
- `--pin <PIN>`: protect the shared link with a 4-digit PIN.
- `xmtr traces` / `xmtr traces delete <TRACE>`: inspect local history or delete uploaded traces.
- `DO_NOT_TRACK=1`: disable all CLI telemetry and error prompts (`-q` and `--json` also suppress prompts, and `-q` hides admin links from stdout).

## 8. Contact

For privacy inquiries or manual deletion requests, contact [feedback-privacy@xmsl.dev](mailto:feedback-privacy@xmsl.dev), [xmtr.opensource@xmsl.dev](mailto:xmtr.opensource@xmsl.dev), or open an issue at [github.com/Alice39s/xmtr/issues](https://github.com/Alice39s/xmtr/issues).
