# iptv-org 1080 Scan Summary

- Streams tested: **19426**
- PASS: **12986**
- REVIEW: **4181**
- FAIL: **2256**
- Eligible HLS at least 1080 lines before deduplication: **4697**
- Unique channels selected: **3655**
- STB-safe channels without special HTTP headers: **3455**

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
| Business | 28 |
| Classic | 8 |
| Comedy | 15 |
| Cooking | 16 |
| Culture | 40 |
| Documentary | 77 |
| Education | 47 |
| Entertainment | 214 |
| Family | 16 |
| General | 717 |
| Kids | 88 |
| Legislative | 35 |
| Lifestyle | 41 |
| Movies | 127 |
| Music | 267 |
| News | 417 |
| Outdoor | 20 |
| Public | 1 |
| Relax | 1 |
| Religious | 254 |
| Science | 7 |
| Series | 72 |
| Shop | 19 |
| Sports | 162 |
| Travel | 21 |
| Unclassified | 920 |
| Weather | 6 |

> A GitHub-hosted runner may be blocked by geo-restricted streams that could still work from Indonesia. REVIEW items remain in the full report but are not included in generated playlists.
