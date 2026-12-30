# Deployment evaluation

These targets guide architecture research. They are not measured results or limits on family data.

## Cloud costs (Q411–416)

Q411–412, Q415. Target at most USD 10 per ordinary month for a typical independent cloud installation, including compute, primary storage and independent backups. Price an optional custom domain separately.

| Monthly cost input | Baseline | Scenarios |
| --- | --- | --- |
| Primary data | 10 GB | 5, 10, 25 and 50 GB |
| Outbound user traffic | 20 GB/month | 5, 20 and 100 GB/month |

Calculate backup storage separately using [retention and deduplication](recovery.md). Itemize traffic for ongoing backups, initial transfers and disaster recovery separately from user traffic.

Q413. Prefer predictable fixed rates and provider-enforced spending caps. Include application resource limits and administrator warnings. Document remaining overage risks for each supported configuration.

Q414. Compare total ownership costs over one, three and five years using prices current at evaluation time. Show standard rates, ongoing free allowances and temporary discounts or credits separately. Assess the monthly target after promotions expire. Future rates may change.

Q416. Report an ordinary month and a month without visitors separately. Keep required background work running and data accessible in both. Lower idle cost is a preference with no separate spending target.

## Responsiveness (Q417–420)

Measure each scenario separately in reproducible tests with synthetic trees. Use the 95th percentile for each target without collecting telemetry from family installations.

| Scenario | P95 target | Conditions |
| --- | --- | --- |
| Q417. Cold start | ≤ 10 s | First access after idle shutdown |
| Q418. First usable screen | ≤ 2 s | Running server, midrange smartphone, stable 4G, 500 people with photos and relationships. Exclude manual credential entry. |
| Q419. In-app navigation | ≤ 300 ms | Move between list, graph and person cards, including back navigation. |

The initial screen is usable when the user can browse, search and open cards. Photos and secondary elements may load progressively. Give immediate visual feedback for longer server operations.

## Release review and performance tests (Q421–427)

Q421–423. Keep measurement history and automatically compare each P95 with stable releases. Flag a significant regression when the increase exceeds both the relevant absolute floor and either 20% since the previous stable release or 30% cumulatively over five stable releases. The floors are 1 second for cold starts, 200 ms for initial opening and 50 ms for navigation. Independently flag any missed P95 target. Either finding requires a warning, cause analysis, documentation of the deviation and explicit project owner approval before release.

Q424–427. Run lightweight performance checks on each pull request. Run full measurements under controlled conditions weekly on main and before each stable release. Use emulation for automated measurements. Reuse one reproducible synthetic tree of 500 people with varied record completeness, multiple generations, remarriages, complex links, photos, biographies, burials and privacy restrictions. Also test on a real midrange smartphone before each stable release.

## Browser support and end-to-end testing (Q428–430)

Support the two latest major versions of Chrome, Edge, Firefox and Safari, including Android Chrome and iOS Safari. Aim to preserve basic browsing and person cards in older browsers. Detect actual capabilities, disable incompatible features and offer alternatives such as the list when the graph is unavailable. If mandatory security protections cannot be enforced, deny access to family data and explain why.

Q430 limits automated browser compatibility testing to Chromium. Run the E2E suite only in nightly and release runs. Pull requests and weekly performance checks do not trigger E2E. Check the other supported browsers manually before stable releases.
