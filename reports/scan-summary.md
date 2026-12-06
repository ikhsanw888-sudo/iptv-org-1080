# iptv-org 1080 Scan Summary

- Streams tested: **19266**
- PASS: **13150**
- REVIEW: **3969**
- FAIL: **2144**
- Eligible HLS at least 1080 lines before deduplication: **4884**
- Unique channels selected: **3741**
- STB-safe channels without special HTTP headers: **3552**

## Outputs

- `generated/iptv-org-1080.m3u`: all selected 1080 HLS channels
- `generated/iptv-org-1080-stb.m3u`: safer subset for older STBs
- `generated/genres/*.m3u`: one playlist per genre
- `reports/selected-1080.csv`: selected-channel audit table
- `reports/all-results.csv.gz`: complete scan report (workflow artifact)

## Channels by genre

| Genre | Channels |
|---|---:|
| Animation | 16 |
| Auto | 11 |
| Business | 28 |
| Classic | 8 |
| Comedy | 19 |
| Cooking | 18 |
| Culture | 44 |
| Documentary | 78 |
| Education | 50 |
| Entertainment | 216 |
| Family | 16 |
| General | 743 |
| Kids | 95 |
| Legislative | 34 |
| Lifestyle | 47 |
| Movies | 132 |
| Music | 267 |
| News | 424 |
| Outdoor | 23 |
| Public | 1 |
| Relax | 2 |
| Religious | 255 |
| Science | 7 |
| Series | 73 |
| Shop | 20 |
| Sports | 149 |
| Travel | 21 |
| Unclassified | 938 |
| Weather | 6 |

> A GitHub-hosted runner may be blocked by geo-restricted streams that could still work from Indonesia. REVIEW items remain in the full report but are not included in generated playlists.
