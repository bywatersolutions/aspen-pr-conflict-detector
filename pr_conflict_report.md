# Aspen PR Conflict Report

Found **62** potential conflict(s) across **1** repository.

## Aspen-Discovery/aspen-discovery

### Cluster 1 — 26 PRs, 49 conflict(s)

**Authors:** @Chloe070196, @Jacobomara901, @JonahCWilson, @LiYanjun19, @kidclamp, @lucasmontoya13, @mdnoble73, @samyoung-maker, @tomascohen

**Files:** `code/web/index.php`, `code/web/interface/themes/responsive/MyAccount/account-sidebar.tpl`, `code/web/interface/themes/responsive/css/main.css`, `code/web/release_notes/26.12.00.MD`, `code/web/sys/DBMaintenance/version_updates/26.12.00.php`, `install/upgrade_26.12.00.sh`, `install/upgrade_debian_26.12.00.sh`, `tests/phpunit/phpunit.xml`

**PRs:**
- [#4242](https://github.com/Aspen-Discovery/aspen-discovery/pull/4242) DIS-2374
- [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings
- [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration
- [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex
- [#4866](https://github.com/Aspen-Discovery/aspen-discovery/pull/4866) DIS-2854: Composer Autoloading
- [#4901](https://github.com/Aspen-Discovery/aspen-discovery/pull/4901) DIS-3141: Fix the theme import workflow from the community server.
- [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration
- [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex 
- [#4917](https://github.com/Aspen-Discovery/aspen-discovery/pull/4917) DIS-2784: Add Hoopla "Records to Reindex"
- [#4962](https://github.com/Aspen-Discovery/aspen-discovery/pull/4962) DIS-2732: Make hero sliders responsive on mobile
- [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes
- [#4975](https://github.com/Aspen-Discovery/aspen-discovery/pull/4975) DIS-2906 - Utilize APIs for Volume based holds
- [#4981](https://github.com/Aspen-Discovery/aspen-discovery/pull/4981) DIS-2528 Remove Nashville Custom Report Code in favor of Plugin
- [#4987](https://github.com/Aspen-Discovery/aspen-discovery/pull/4987) DIS-3012 Fix generating placards from web resources
- [#4988](https://github.com/Aspen-Discovery/aspen-discovery/pull/4988) DIS-2868 2FA Updates
- [#4989](https://github.com/Aspen-Discovery/aspen-discovery/pull/4989) DIS-3002 Prevent deltas from updating Last Change Processed
- [#4992](https://github.com/Aspen-Discovery/aspen-discovery/pull/4992) DIS-2984: add new setting to aspen_lida_general_settings
- [#4993](https://github.com/Aspen-Discovery/aspen-discovery/pull/4993) DIS-3127: add new setting to aspen_lida_general_settings
- [#4994](https://github.com/Aspen-Discovery/aspen-discovery/pull/4994) DIS-3094: Web Resource Filters
- [#4997](https://github.com/Aspen-Discovery/aspen-discovery/pull/4997) DIS-2438 Update Custom Form Behavior based on home library
- [#5006](https://github.com/Aspen-Discovery/aspen-discovery/pull/5006) DIS-3181: Scan & Go Overdue Threshold
- [#5015](https://github.com/Aspen-Discovery/aspen-discovery/pull/5015) DIS-3007: Restore configurable directory permissions on local writes
- [#5016](https://github.com/Aspen-Discovery/aspen-discovery/pull/5016) DIS-3278: Docker: OAuth2 support, upload limits, smaller build context and Apache/php-fpm sizing
- [#5017](https://github.com/Aspen-Discovery/aspen-discovery/pull/5017) DIS-2953: updateCommunityTranslations leaks a curl handle per batch and silently stops importing partway through the run
- [#5018](https://github.com/Aspen-Discovery/aspen-discovery/pull/5018) DIS-3286: Batch Update Holidays: exact code matching, years and location dates
- [#5060](https://github.com/Aspen-Discovery/aspen-discovery/pull/5060) DIS-3343: Fix MFHD import failing on 856 fields

<details>
<summary>Pairwise details</summary>

| PR A | PR B | Conflicting Files | Overlapping Lines | Authors |
|------|------|-------------------|-------------------|---------|
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | `code/web/release_notes/26.12.00.MD`, `code/web/interface/themes/responsive/MyAccount/account-sidebar.tpl`, `tests/phpunit/phpunit.xml` | L12-L13, L143-L148, L21-L24 | @Chloe070196, @Jacobomara901 |
| [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | [#4994](https://github.com/Aspen-Discovery/aspen-discovery/pull/4994) DIS-3094: Web Resource Filters | `code/web/release_notes/26.12.00.MD`, `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L132-L137, L34-L34 | @lucasmontoya13, @mdnoble73 |
| [#4962](https://github.com/Aspen-Discovery/aspen-discovery/pull/4962) DIS-2732: Make hero sliders responsive on mobile | [#4994](https://github.com/Aspen-Discovery/aspen-discovery/pull/4994) DIS-3094: Web Resource Filters | `code/web/release_notes/26.12.00.MD`, `code/web/interface/themes/responsive/css/main.css` | L123-L129, L12375-L12387 | @mdnoble73, @samyoung-maker |
| [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | `code/web/release_notes/26.12.00.MD`, `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L282-L288, L40-L48 | @Jacobomara901, @tomascohen |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | `code/web/release_notes/26.12.00.MD`, `tests/phpunit/phpunit.xml` | L79-L113, L21-L24 | @Chloe070196, @Jacobomara901 |
| [#4866](https://github.com/Aspen-Discovery/aspen-discovery/pull/4866) DIS-2854: Composer Autoloading | [#5015](https://github.com/Aspen-Discovery/aspen-discovery/pull/5015) DIS-3007: Restore configurable directory permissions on local writes | `install/upgrade_26.12.00.sh`, `install/upgrade_debian_26.12.00.sh` | L1-L9, L1-L9 | @JonahCWilson, @lucasmontoya13 |
| [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | `code/web/sys/DBMaintenance/version_updates/26.12.00.php`, `code/web/index.php` | L40-L81, L58-L64 | @Jacobomara901, @lucasmontoya13 |
| [#4242](https://github.com/Aspen-Discovery/aspen-discovery/pull/4242) DIS-2374 | [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | `code/web/sys/DBMaintenance/version_updates/26.12.00.php`, `tests/phpunit/phpunit.xml` | L41-L54, L21-L27 | @Jacobomara901, @kidclamp |
| [#4242](https://github.com/Aspen-Discovery/aspen-discovery/pull/4242) DIS-2374 | [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | `code/web/sys/DBMaintenance/version_updates/26.12.00.php`, `tests/phpunit/phpunit.xml` | L41-L54, L21-L27 | @Jacobomara901, @kidclamp |
| [#5017](https://github.com/Aspen-Discovery/aspen-discovery/pull/5017) DIS-2953: updateCommunityTranslations leaks a curl handle per batch and silently stops importing partway through the run | [#5060](https://github.com/Aspen-Discovery/aspen-discovery/pull/5060) DIS-3343: Fix MFHD import failing on 856 fields | `code/web/release_notes/26.12.00.MD` | L205-L206 | @lucasmontoya13, @samyoung-maker |
| [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex  | [#5060](https://github.com/Aspen-Discovery/aspen-discovery/pull/5060) DIS-3343: Fix MFHD import failing on 856 fields | `code/web/release_notes/26.12.00.MD` | L206-L211 | @LiYanjun19, @samyoung-maker |
| [#4993](https://github.com/Aspen-Discovery/aspen-discovery/pull/4993) DIS-3127: add new setting to aspen_lida_general_settings | [#5018](https://github.com/Aspen-Discovery/aspen-discovery/pull/5018) DIS-3286: Batch Update Holidays: exact code matching, years and location dates | `code/web/release_notes/26.12.00.MD` | L9-L13 | @mdnoble73, @samyoung-maker |
| [#4992](https://github.com/Aspen-Discovery/aspen-discovery/pull/4992) DIS-2984: add new setting to aspen_lida_general_settings | [#5018](https://github.com/Aspen-Discovery/aspen-discovery/pull/5018) DIS-3286: Batch Update Holidays: exact code matching, years and location dates | `code/web/release_notes/26.12.00.MD` | L5-L13 | @mdnoble73, @samyoung-maker |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#5018](https://github.com/Aspen-Discovery/aspen-discovery/pull/5018) DIS-3286: Batch Update Holidays: exact code matching, years and location dates | `code/web/release_notes/26.12.00.MD` | L12-L13 | @Jacobomara901, @samyoung-maker |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#5018](https://github.com/Aspen-Discovery/aspen-discovery/pull/5018) DIS-3286: Batch Update Holidays: exact code matching, years and location dates | `code/web/release_notes/26.12.00.MD` | L5-L13 | @Chloe070196, @samyoung-maker |
| [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex  | [#5017](https://github.com/Aspen-Discovery/aspen-discovery/pull/5017) DIS-2953: updateCommunityTranslations leaks a curl handle per batch and silently stops importing partway through the run | `code/web/release_notes/26.12.00.MD` | L206-L206 | @LiYanjun19, @lucasmontoya13 |
| [#5006](https://github.com/Aspen-Discovery/aspen-discovery/pull/5006) DIS-3181: Scan & Go Overdue Threshold | [#5016](https://github.com/Aspen-Discovery/aspen-discovery/pull/5016) DIS-3278: Docker: OAuth2 support, upload limits, smaller build context and Apache/php-fpm sizing | `code/web/release_notes/26.12.00.MD` | L236-L241 | @lucasmontoya13, @mdnoble73 |
| [#4989](https://github.com/Aspen-Discovery/aspen-discovery/pull/4989) DIS-3002 Prevent deltas from updating Last Change Processed | [#5016](https://github.com/Aspen-Discovery/aspen-discovery/pull/5016) DIS-3278: Docker: OAuth2 support, upload limits, smaller build context and Apache/php-fpm sizing | `code/web/release_notes/26.12.00.MD` | L240-L241 | @lucasmontoya13, @mdnoble73 |
| [#5006](https://github.com/Aspen-Discovery/aspen-discovery/pull/5006) DIS-3181: Scan & Go Overdue Threshold | [#5015](https://github.com/Aspen-Discovery/aspen-discovery/pull/5015) DIS-3007: Restore configurable directory permissions on local writes | `code/web/release_notes/26.12.00.MD` | L236-L237 | @lucasmontoya13, @mdnoble73 |
| [#4901](https://github.com/Aspen-Discovery/aspen-discovery/pull/4901) DIS-3141: Fix the theme import workflow from the community server. | [#4994](https://github.com/Aspen-Discovery/aspen-discovery/pull/4994) DIS-3094: Web Resource Filters | `code/web/release_notes/26.12.00.MD` | L298-L301 | @LiYanjun19, @mdnoble73 |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#4993](https://github.com/Aspen-Discovery/aspen-discovery/pull/4993) DIS-3127: add new setting to aspen_lida_general_settings | `code/web/release_notes/26.12.00.MD` | L12-L22 | @Jacobomara901, @mdnoble73 |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4993](https://github.com/Aspen-Discovery/aspen-discovery/pull/4993) DIS-3127: add new setting to aspen_lida_general_settings | `code/web/release_notes/26.12.00.MD` | L9-L13 | @Chloe070196, @mdnoble73 |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#4992](https://github.com/Aspen-Discovery/aspen-discovery/pull/4992) DIS-2984: add new setting to aspen_lida_general_settings | `code/web/release_notes/26.12.00.MD` | L12-L19 | @Jacobomara901, @mdnoble73 |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4992](https://github.com/Aspen-Discovery/aspen-discovery/pull/4992) DIS-2984: add new setting to aspen_lida_general_settings | `code/web/release_notes/26.12.00.MD` | L5-L13 | @Chloe070196, @mdnoble73 |
| [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | [#4989](https://github.com/Aspen-Discovery/aspen-discovery/pull/4989) DIS-3002 Prevent deltas from updating Last Change Processed | `code/web/release_notes/26.12.00.MD` | L245-L246 | @lucasmontoya13, @mdnoble73 |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#4989](https://github.com/Aspen-Discovery/aspen-discovery/pull/4989) DIS-3002 Prevent deltas from updating Last Change Processed | `code/web/release_notes/26.12.00.MD` | L282-L288 | @Jacobomara901, @mdnoble73 |
| [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | [#4989](https://github.com/Aspen-Discovery/aspen-discovery/pull/4989) DIS-3002 Prevent deltas from updating Last Change Processed | `code/web/release_notes/26.12.00.MD` | L282-L288 | @mdnoble73, @tomascohen |
| [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | [#4988](https://github.com/Aspen-Discovery/aspen-discovery/pull/4988) DIS-2868 2FA Updates | `code/web/release_notes/26.12.00.MD` | L132-L138 | @lucasmontoya13, @mdnoble73 |
| [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex  | [#4987](https://github.com/Aspen-Discovery/aspen-discovery/pull/4987) DIS-3012 Fix generating placards from web resources | `code/web/release_notes/26.12.00.MD` | L212-L218 | @LiYanjun19, @mdnoble73 |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#4981](https://github.com/Aspen-Discovery/aspen-discovery/pull/4981) DIS-2528 Remove Nashville Custom Report Code in favor of Plugin | `code/web/release_notes/26.12.00.MD` | L282-L282 | @Jacobomara901, @mdnoble73 |
| [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | [#4981](https://github.com/Aspen-Discovery/aspen-discovery/pull/4981) DIS-2528 Remove Nashville Custom Report Code in favor of Plugin | `code/web/release_notes/26.12.00.MD` | L282-L282 | @mdnoble73, @tomascohen |
| [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | [#4981](https://github.com/Aspen-Discovery/aspen-discovery/pull/4981) DIS-2528 Remove Nashville Custom Report Code in favor of Plugin | `code/web/release_notes/26.12.00.MD` | L95-L101 | @Jacobomara901, @mdnoble73 |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4981](https://github.com/Aspen-Discovery/aspen-discovery/pull/4981) DIS-2528 Remove Nashville Custom Report Code in favor of Plugin | `code/web/release_notes/26.12.00.MD` | L95-L101 | @Chloe070196, @mdnoble73 |
| [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | [#4975](https://github.com/Aspen-Discovery/aspen-discovery/pull/4975) DIS-2906 - Utilize APIs for Volume based holds | `code/web/release_notes/26.12.00.MD` | L107-L113 | @Jacobomara901, @mdnoble73 |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4975](https://github.com/Aspen-Discovery/aspen-discovery/pull/4975) DIS-2906 - Utilize APIs for Volume based holds | `code/web/release_notes/26.12.00.MD` | L107-L113 | @Chloe070196, @mdnoble73 |
| [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | [#4917](https://github.com/Aspen-Discovery/aspen-discovery/pull/4917) DIS-2784: Add Hoopla "Records to Reindex" | `code/web/release_notes/26.12.00.MD` | L61-L63 | @LiYanjun19, @tomascohen |
| [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | [#4917](https://github.com/Aspen-Discovery/aspen-discovery/pull/4917) DIS-2784: Add Hoopla "Records to Reindex" | `code/web/release_notes/26.12.00.MD` | L78-L80 | @Jacobomara901, @LiYanjun19 |
| [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | [#4917](https://github.com/Aspen-Discovery/aspen-discovery/pull/4917) DIS-2784: Add Hoopla "Records to Reindex" | `code/web/release_notes/26.12.00.MD` | L79-L80 | @Chloe070196, @LiYanjun19 |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#4997](https://github.com/Aspen-Discovery/aspen-discovery/pull/4997) DIS-2438 Update Custom Form Behavior based on home library | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L128-L149 | @Jacobomara901, @mdnoble73 |
| [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | [#4997](https://github.com/Aspen-Discovery/aspen-discovery/pull/4997) DIS-2438 Update Custom Form Behavior based on home library | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L128-L149 | @Jacobomara901, @mdnoble73 |
| [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex  | [#4994](https://github.com/Aspen-Discovery/aspen-discovery/pull/4994) DIS-3094: Web Resource Filters | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L22-L34 | @LiYanjun19, @mdnoble73 |
| [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex  | [#4993](https://github.com/Aspen-Discovery/aspen-discovery/pull/4993) DIS-3127: add new setting to aspen_lida_general_settings | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L22-L31 | @LiYanjun19, @mdnoble73 |
| [#4916](https://github.com/Aspen-Discovery/aspen-discovery/pull/4916) DIS-1202: Fix overdrive Records to Reindex  | [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L34-L35 | @LiYanjun19, @lucasmontoya13 |
| [#4902](https://github.com/Aspen-Discovery/aspen-discovery/pull/4902) DIS-2276: BorrowBox integration | [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L40-L81 | @Jacobomara901, @lucasmontoya13 |
| [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L36-L48 | @lucasmontoya13, @tomascohen |
| [#4242](https://github.com/Aspen-Discovery/aspen-discovery/pull/4242) DIS-2374 | [#4970](https://github.com/Aspen-Discovery/aspen-discovery/pull/4970) DIS-2929: Header and footer customization options for themes | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L41-L54 | @kidclamp, @lucasmontoya13 |
| [#4841](https://github.com/Aspen-Discovery/aspen-discovery/pull/4841) DIS-894: Omeka integration | [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L40-L48 | @Jacobomara901, @tomascohen |
| [#4242](https://github.com/Aspen-Discovery/aspen-discovery/pull/4242) DIS-2374 | [#4855](https://github.com/Aspen-Discovery/aspen-discovery/pull/4855) DIS-2964 Hide 856 URLs from logged-out patrons via a configurable regex | `code/web/sys/DBMaintenance/version_updates/26.12.00.php` | L41-L48 | @kidclamp, @tomascohen |
| [#4242](https://github.com/Aspen-Discovery/aspen-discovery/pull/4242) DIS-2374 | [#4638](https://github.com/Aspen-Discovery/aspen-discovery/pull/4638) DIS-164: feat: support koha bookings | `tests/phpunit/phpunit.xml` | L21-L24 | @Chloe070196, @kidclamp |

</details>

### Cluster 2 — 7 PRs, 6 conflict(s)

**Authors:** @Jacobomara901, @lucasmontoya13

**Files:** `code/web/release_notes/26.11.00.MD`, `code/web/sys/DBMaintenance/version_updates/26.11.00.php`

**PRs:**
- [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files
- [#4905](https://github.com/Aspen-Discovery/aspen-discovery/pull/4905) DIS-2669: Split API usage data per third party
- [#4907](https://github.com/Aspen-Discovery/aspen-discovery/pull/4907) DIS-1903: Hide fines link (scoped by library)
- [#4912](https://github.com/Aspen-Discovery/aspen-discovery/pull/4912) DIS-2278: Web resources a to z links regression
- [#4913](https://github.com/Aspen-Discovery/aspen-discovery/pull/4913) DIS-656: Series facets are not customisable, but should be
- [#4914](https://github.com/Aspen-Discovery/aspen-discovery/pull/4914) DIS-233: Results per page dropdown on search results
- [#4915](https://github.com/Aspen-Discovery/aspen-discovery/pull/4915) DIS-539: Pick fields displayed in library catalogue results in Combined results

<details>
<summary>Pairwise details</summary>

| PR A | PR B | Conflicting Files | Overlapping Lines | Authors |
|------|------|-------------------|-------------------|---------|
| [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files | [#4913](https://github.com/Aspen-Discovery/aspen-discovery/pull/4913) DIS-656: Series facets are not customisable, but should be | `code/web/release_notes/26.11.00.MD`, `code/web/sys/DBMaintenance/version_updates/26.11.00.php` | L108-L116, L41-L63 | @Jacobomara901, @lucasmontoya13 |
| [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files | [#4915](https://github.com/Aspen-Discovery/aspen-discovery/pull/4915) DIS-539: Pick fields displayed in library catalogue results in Combined results | `code/web/release_notes/26.11.00.MD` | L108-L108 | @Jacobomara901, @lucasmontoya13 |
| [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files | [#4914](https://github.com/Aspen-Discovery/aspen-discovery/pull/4914) DIS-233: Results per page dropdown on search results | `code/web/release_notes/26.11.00.MD` | L108-L108 | @Jacobomara901, @lucasmontoya13 |
| [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files | [#4912](https://github.com/Aspen-Discovery/aspen-discovery/pull/4912) DIS-2278: Web resources a to z links regression | `code/web/sys/DBMaintenance/version_updates/26.11.00.php` | L41-L54 | @Jacobomara901, @lucasmontoya13 |
| [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files | [#4907](https://github.com/Aspen-Discovery/aspen-discovery/pull/4907) DIS-1903: Hide fines link (scoped by library) | `code/web/sys/DBMaintenance/version_updates/26.11.00.php` | L41-L54 | @Jacobomara901, @lucasmontoya13 |
| [#4882](https://github.com/Aspen-Discovery/aspen-discovery/pull/4882) DIS-2897: Add an S3-compatible/CDN storage backend for uploaded files | [#4905](https://github.com/Aspen-Discovery/aspen-discovery/pull/4905) DIS-2669: Split API usage data per third party | `code/web/sys/DBMaintenance/version_updates/26.11.00.php` | L41-L56 | @Jacobomara901, @lucasmontoya13 |

</details>

### Cluster 3 — 5 PRs, 5 conflict(s)

**Authors:** @Chloe070196, @lathomas64, @lucasmontoya13, @samyoung-maker

**Files:** `code/web/release_notes/27.05.00.MD`, `code/web/sys/DBMaintenance/version_updates/27.05.00.php`

**PRs:**
- [#5048](https://github.com/Aspen-Discovery/aspen-discovery/pull/5048) DIS-3315: Match NoveList series volumes by ISBN
- [#5051](https://github.com/Aspen-Discovery/aspen-discovery/pull/5051) DIS-3324: use internal greenhouse API if we have no branded Lida settings or greenhosue system variable
- [#5054](https://github.com/Aspen-Discovery/aspen-discovery/pull/5054) DIS-3257: Added apple touch icon link to header when PWA is enabled.
- [#5057](https://github.com/Aspen-Discovery/aspen-discovery/pull/5057) DIS-3335
- [#5058](https://github.com/Aspen-Discovery/aspen-discovery/pull/5058) DIS-3321: Rate limit OAuth2 API requests per client

<details>
<summary>Pairwise details</summary>

| PR A | PR B | Conflicting Files | Overlapping Lines | Authors |
|------|------|-------------------|-------------------|---------|
| [#5054](https://github.com/Aspen-Discovery/aspen-discovery/pull/5054) DIS-3257: Added apple touch icon link to header when PWA is enabled. | [#5058](https://github.com/Aspen-Discovery/aspen-discovery/pull/5058) DIS-3321: Rate limit OAuth2 API requests per client | `code/web/release_notes/27.05.00.MD` | L10-L11 | @lathomas64, @lucasmontoya13 |
| [#5051](https://github.com/Aspen-Discovery/aspen-discovery/pull/5051) DIS-3324: use internal greenhouse API if we have no branded Lida settings or greenhosue system variable | [#5058](https://github.com/Aspen-Discovery/aspen-discovery/pull/5058) DIS-3321: Rate limit OAuth2 API requests per client | `code/web/release_notes/27.05.00.MD` | L5-L11 | @lathomas64, @lucasmontoya13 |
| [#5057](https://github.com/Aspen-Discovery/aspen-discovery/pull/5057) DIS-3335 | [#5058](https://github.com/Aspen-Discovery/aspen-discovery/pull/5058) DIS-3321: Rate limit OAuth2 API requests per client | `code/web/sys/DBMaintenance/version_updates/27.05.00.php` | L34-L41 | @Chloe070196, @lucasmontoya13 |
| [#5048](https://github.com/Aspen-Discovery/aspen-discovery/pull/5048) DIS-3315: Match NoveList series volumes by ISBN | [#5058](https://github.com/Aspen-Discovery/aspen-discovery/pull/5058) DIS-3321: Rate limit OAuth2 API requests per client | `code/web/sys/DBMaintenance/version_updates/27.05.00.php` | L41-L57 | @lucasmontoya13, @samyoung-maker |
| [#5048](https://github.com/Aspen-Discovery/aspen-discovery/pull/5048) DIS-3315: Match NoveList series volumes by ISBN | [#5057](https://github.com/Aspen-Discovery/aspen-discovery/pull/5057) DIS-3335 | `code/web/sys/DBMaintenance/version_updates/27.05.00.php` | L41-L41 | @Chloe070196, @samyoung-maker |

</details>

**[#5049](https://github.com/Aspen-Discovery/aspen-discovery/pull/5049)** ↔ **[#5056](https://github.com/Aspen-Discovery/aspen-discovery/pull/5056)** — `code/web/release_notes/27.05.00.MD` (L234-L237) — @kidclamp, @lucasmontoya13

**[#4820](https://github.com/Aspen-Discovery/aspen-discovery/pull/4820)** ↔ **[#4895](https://github.com/Aspen-Discovery/aspen-discovery/pull/4895)** — `code/web/release_notes/26.11.00.MD` (L267-L269) — @Jacobomara901, @kylemhall

