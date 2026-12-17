# NetguY Radio – fizetős változat

Ugyanaz a rádiós webalkalmazás (PWA), mint az ingyenes NetguY Radio, de **aktiváló kóddal** működik.
A rádiók listája (a stream-címekkel) **nincs benne ebben a tárolóban**: a Supabase adatbázisban van,
és a szerver csak érvényes kódra adja ki.

## Hogyan működik

- Első indításkor az app aktiváló kódot kér (formátum: `AB3D-7KQX`).
- Egy kód alapból **2 eszközön** működhet. A harmadik eszközön a kód nem aktiválódik.
- Az app minden indításkor, és előtérbe kerüléskor legfeljebb óránként, ellenőrzi a kódot.
  Ha letiltod a kódot, vagy lejárt az érvényessége, az app visszaugrik az aktiválás képernyőre.
- Ha nincs internet, vagy a szerver nem válaszol, az app a legutóbb letöltött listával megy tovább.

## Vásárlók kezelése (Supabase → Table Editor → séma: `radio`)

| Teendő | Hol | Mit csinálj |
|---|---|---|
| Új vevő | `licenses` | *Insert row*. Elég a `name` mezőt kitölteni, a `code` magától elkészül. Mentés után add oda a vevőnek a kódot. |
| Lejárat (pl. havidíj) | `licenses.expires_at` | Írj be dátumot. Ha üresen hagyod, a kód soha nem jár le. |
| Letiltás | `licenses.active` | Állítsd `false`-ra. |
| Több vagy kevesebb eszköz | `licenses.max_devices` | Pl. `1` vagy `3`. |
| Új telefon / eszközhely felszabadítása | `devices` | Töröld a vevő régi eszközéhez tartozó sort. |
| Ki mikor használta | `devices.last_seen` | Itt látod, mikor nyitotta meg utoljára. |

## Rádiók kezelése (`radio.stations` tábla)

- Új rádió: új sor. A mezők ugyanazok, mint az ingyenes változat `stations.json` fájljában.
- `sort`: a sorrend (kisebb szám = előrébb).
- `active = false`: a rádió eltűnik az appból.
- A logó képfájlja ebbe a tárolóba kerüljön, a `logos/` mappába.

## Közzététel

GitHub Pages: a `main` ágra feltöltött változások pár percen belül megjelennek az élő oldalon.
Ha az app fájljait módosítod, emeld meg a `sw.js` elején a `VERSION` értéket.
