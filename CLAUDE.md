# Impostor — gra imprezowa (web / PWA)

Cała gra to jeden plik `index.html` (inline CSS + vanilla JS w IIFE, zero zależności), hostowany na GitHub Pages:
https://lagom89.github.io/gra-impostor-/ (branch `main`, folder root). Push na `main` = aktualizacja produkcji.
Użytkownik dodaje stronę w Safari do ekranu początkowego (ikona = base64 `apple-touch-icon` w `<head>`).

## Zasady, których nie łamać
- **Rola nigdy nie jest kodowana kolorem tła.** Wszystkie karty mają to samo ciemne tło; rola tylko tekstem
  (fiolet/miętowy akcent). Żadnej czerwieni — świeci w okularach i w ciemnym pokoju.
- Odsłanianie = przytrzymanie karty (`ARM_MS`), przycisk „Przekaż dalej” oddzielony od karty.
- UI po polsku. Grupa docelowa: ~7 osób, ~23 lata — humor tak, wulgarność/obraźliwe treści nie.
- Szanuj `prefers-reduced-motion`.

## Struktura JS
- `CATEGORIES` (`fun:true` = pakiet 🍻 Imprezowe), `PAIRS` (tryb Undercover), teksty: `TAGLINES`, `IMP_QUIPS`,
  `CREW_QUIPS`, `UC_QUIPS`, `TIPS`, `DARES`.
- Ustawienia w localStorage `impostor.settings.v2` — zapisywane są **wyłączone** kategorie (`catsOff`), więc nowe
  kategorie są domyślnie włączone. Historia wylosowanych haseł: `impostor.recent.v1` (`pickFresh`, bez powtórek).
- Ekrany: `setup → reveal → discussion → vote → result`, przełączane `show(name)`.
- Punkty: złapany → drużyna +1; pudło/remis → impostorzy +2; trafione hasło po złapaniu → impostorzy +3, drużyna −1.

## Test
`node --check` na wyciętym skrypcie + przejście całej rozgrywki w Playwright (oba tryby), zero błędów konsoli.
