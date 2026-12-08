# Naprawy – Ptasi Dziennik

Schemat: **co nie działało → przyczyna → jak naprawiono**.

## Service Worker (`sw.js`)

1. **Aplikacja nie otwierała się bez sieci** → SW przekazywał każde żądanie do sieci (`fetch(request)`), w cache nic nie było → dodano listę `APP_SHELL` (strona, `offline.html`, CSS, JS, `gatunki.json`, `zastepczy.svg`, manifest, ikona) i zapis do cache w `install` (`event.waitUntil` + `cache.addAll`).

2. **Brak odpowiedzi z cache przy braku sieci** → `fetch` nie miał żadnej strategii → dodano router: strony z cache (`ignoreSearch: true`) → sieć → `offline.html`; CSS/JS/JSON metodą cache first; obrazki metodą cache first z `zastepczy.svg`, gdy nie ma sieci; API metodą network first.

3. **Stare wersje cache zostawały na dysku** → `activate` wywoływał tylko `clients.claim()`, a nazwy cache nie miały wersji → nazwy z wersją (`ptasi-statyczny-v1` itd.), a w `activate` usuwanie wszystkich cache spoza listy aktualnych (`caches.keys()` + `caches.delete()`).

4. **Cache obrazków rósł bez końca** → brak limitu → funkcja `przytnijCache()` usuwa najstarsze wpisy ponad 10.

5. **Przy wolnej sieci (lie-fi) lista ładowała się bardzo długo, a offline wcale** → API szło tylko do sieci → `networkFirstZLimitem()`: `Promise.race` sieci z limitem 3 s, a po przekroczeniu limitu lub błędzie kopia z cache z nagłówkiem `X-Z-Cache`. Gdy nie ma kopii, zwracana jest pusta lista `[]`.

## Dane lokalne (`js/app.js`)

7. **Obserwacja zapisana przy awarii przepadała** → błąd w `catch` był tylko wyświetlany → obserwacja trafia do kolejki w IndexedDB (`kolejkaDB.dodaj`).

8. **Awaria serwera (503) nie była traktowana jako błąd** → `fetch()` rzuca wyjątek tylko przy braku sieci → w `wyslij()` dodano sprawdzanie `res.ok` i rzucenie wyjątku.

9. **Oczekujące obserwacje nie były widoczne na liście** → `oczekujace` było pustą tablicą → odczyt z `kolejkaDB.wszystkie()`.

10. **Kolejka nie była wysyłana po powrocie sieci** → brak obsługi → `wyslijKolejke()` uruchamiana przez zdarzenie `online` i przy starcie. Każda obserwacja jest usuwana z kolejki dopiero po udanym wysłaniu, a flaga `wysylanieTrwa` blokuje równoległe wysyłanie.

11. **Duplikaty na serwerze przy ponownej wysyłce** → obserwacja nie miała stałego `id` → `id: crypto.randomUUID()` nadawane przy zapisie, więc serwer rozpoznaje powtórkę.

## Bonus

12. **Brak wysyłki w tle** → nie było Background Sync → `reg.sync.register('wyslij-kolejke')` w `app.js`, a w `sw.js` `importScripts('./js/db.js')` i handler zdarzenia `sync`.
13. **Brak licznika oczekujących i informacji o pamięci** → nic tego nie wyświetlało → licznik w `#licznik-kolejki` oraz `navigator.storage.estimate()` w `#pamiec`.
