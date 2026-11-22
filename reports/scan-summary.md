# iptv-org 1080 Scan Summary

- Streams tested: **19389**
- PASS: **13064**
- REVIEW: **3988**
- FAIL: **2334**
- Eligible HLS at least 1080 lines before deduplication: **4686**
- Unique channels selected: **3639**
- STB-safe channels without special HTTP headers: **3443**

## Outputs

- `generated/iptv-org-1080.m3u`: all selected 1080 HLS channels
- `generated/iptv-org-1080-stb.m3u`: safer subset for older STBs
- `generated/genres/*.m3u`: one playlist per genre
- `reports/selected-1080.csv`: selected-channel audit table
- `reports/all-results.csv.gz`: complete scan report (workflow artifact)

## Channels by genre

| Genre | Channels |
|---|---:|
| Animation | 10 |
| Auto | 9 |
| Business | 27 |
| Classic | 7 |
| Comedy | 16 |
| Cooking | 14 |
| Culture | 39 |
| Documentary | 76 |
| Education | 48 |
| Entertainment | 206 |
| Family | 15 |
| General | 695 |
| Kids | 85 |
| Legislative | 31 |
| Lifestyle | 38 |
| Movies | 142 |
| Music | 271 |
| News | 399 |
| Outdoor | 20 |
| Public | 1 |
| Relax | 1 |
| Religious | 251 |
| Science | 7 |
| Series | 71 |
| Shop | 19 |
| Sports | 167 |
| Travel | 19 |
| Unclassified | 950 |
| Weather | 5 |

> A GitHub-hosted runner may be blocked by geo-restricted streams that could still work from Indonesia. REVIEW items remain in the full report but are not included in generated playlists.
