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
