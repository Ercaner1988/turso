# Ercaner1988/turso — `yerel-0.8` dalı

Bu dal [tursodatabase/turso](https://github.com/tursodatabase/turso) `v0.8.4` etiketinin üstünde, upstream'den **yalnızca aşağıdaki farkları** taşır.

| Fark | Kaynak |
| --- | --- |
| `BTreeCursor::count`: iç sayfalarda sol-çocuk sayfa okuması iyileştirmesi + clippy düzeltmesi (2 commit) | upstream PR [tursodatabase/turso#8982](https://github.com/tursodatabase/turso/pull/8982) |

Paket sürümü `0.8.4`; `turso = "0.8"` isteği `[patch.crates-io]` ile bu dala yönlendirilebilir.

## Neden `main` değil

Upstream `main`, bilinmeyen sanal tablo modülü olan veritabanını açmayı reddeder (`961870073`, 28 Eylül 2026); `fts5` tablosu içeren eski SQLite dosyaları bu yüzden açılmaz. 0.8 hattı bunu yalnızca uyarı olarak yazar.

## Kullanım

```toml
# .cargo/config.toml
[patch.crates-io]
turso = { git = "https://github.com/Ercaner1988/turso", branch = "yerel-0.8" }
```

## Upstream'i izleme

`yerel-0.8` dalı upstream’in kararlı `0.8.x` sürümlerini izler. `main` ayrı tutulur.
