# personal-dns-blocklist
Supplementary DNS blocklists for AdGuard Home, maintained with version control.

## Lists

- [blocklist.txt](blocklist.txt): 21 initial conservative DNS rules for advertising, analytics, attribution and telemetry. Start here, after reviewing the rules. Not guaranteed free of false positives.
- [aggressive.txt](aggressive.txt): 58 optional higher-risk rules. Review or promote individual rules rather than enabling this entire list. May break video playback, sign-in, website consent, affiliate/email links, fraud checks, notifications or app features.
- [allowlist.txt](allowlist.txt): reserved for confirmed exceptions; currently contains no active rules. Do not subscribe until needed.

## AdGuard Home subscriptions

Under Filters > DNS blocklists, add a custom list with the URL:

- Primary: https://raw.githubusercontent.com/jaymekohler/personal-dns-blocklist/main/blocklist.txt
- Optional aggressive: https://raw.githubusercontent.com/jaymekohler/personal-dns-blocklist/main/aggressive.txt

When approved exceptions exist, add https://raw.githubusercontent.com/jaymekohler/personal-dns-blocklist/main/allowlist.txt under Filters > DNS allowlists, not DNS blocklists. Refresh the lists and inspect filtering status and query logs. A commit changes the published file; each resolver uses its configured refresh interval. Do not assume synchronized instances have updated until verified.

## Maintenance

- Use one domain rule per line (`||domain.example^`); it covers the domain and subdomains. An exception uses `@@||domain.example^`.
- Prefer narrow endpoints over broad parent domains. Preserve optional broad parent rules separately when a narrower endpoint is already in the primary list.
- Add confirmed candidates, group by purpose, deduplicate and review breakage before activation. Do not infer tracking solely from an adblock test result.
- DNS cannot filter URL paths. Path-only candidates are recorded as comments in aggressive.txt instead of silently blocking whole sites.
- Initial inventory: 85 submitted entries, 79 explicit rules, 4 redundant domains covered by parent rules, 2 path candidates recorded without a new rule. Classification is provisional; no live DNS or household compatibility test has been performed.
- If a service breaks, disable the supplemental list or revert the relevant commit, refresh and recheck; add only a narrow exception if needed. Do not include private hostnames, query logs, internal addresses or credentials in this public repository.

Reference: [AdGuard DNS filtering syntax](https://adguard-dns.io/kb/general/dns-filtering-syntax/).
