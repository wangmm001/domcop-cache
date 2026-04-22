# domcop-cache

Monthly snapshots of [DomCop's Top 10 Million Domains](https://www.domcop.com/top-10-million-domains) (Open PageRank), mirrored by [`wangmm001/feedcache`](https://github.com/wangmm001/feedcache).

## Layout

```
data/
  YYYY-MM-DD.csv.xz             # snapshot written only when upstream changes
  current.csv.xz                # pointer to the most recent snapshot
  current.last-modified.txt     # upstream Last-Modified; sent as If-Modified-Since
```

Snapshots are **xz-compressed** (not gzip like sibling cache repos) — the raw CSV is ~390 MB and gzip lands above GitHub's 100 MB single-file hard limit. xz -6 brings it to ~84 MB with room to spare. Decompress with `unxz` / Python's `lzma` / `xz -d`.

Contents are the upstream `top10milliondomains.csv` verbatim — **3 columns**:

```
Rank, Domain, Open Page Rank
```

`Domain` is host-level (e.g. `www.facebook.com`, `fonts.googleapis.com`), not eTLD+1. Open PageRank is a two-decimal score in `[0, 10]`; in the 10M list it ranges ~2.62 – 10.00.

## Consume

```bash
# latest only
curl -L https://raw.githubusercontent.com/wangmm001/domcop-cache/main/data/current.csv.xz | xz -d | head

# full history
git clone --depth=1 https://github.com/wangmm001/domcop-cache.git
```

## How it works

Monthly cron (`15 4 5 * *` — 04:15 UTC on the 5th of each month) calls `wangmm001/feedcache`'s reusable workflow. The handler sends `If-Modified-Since` with the upstream `Last-Modified` recorded last time; on `304 Not Modified` it exits without downloading the ~113 MB ZIP. When upstream has changed, it unzips the CSV, xz-compresses it, and writes a new dated snapshot plus `current.csv.xz`. DomCop itself refreshes "once every three months or so", so most monthly runs will be no-ops.

## Provenance

Open PageRank is computed from Common Crawl + Common Search open web-graph data. If you already consume [`common-crawl-ranks-cache`](https://github.com/wangmm001/common-crawl-ranks-cache), be aware these two sources share upstream data and their signals are correlated.

## License

See `LICENSE`. Scaffolding is MIT; the CSV payload under `data/` follows DomCop's terms — attribute "Open PageRank by DomCop (domcop.com)".
