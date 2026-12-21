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
- Karta impostora i karty drużyny mają TEN SAM układ i kolor (label / duże słowo / tag) — bez ✅, 🕵️, fioletu/mięty,
  bez cytatów dodatkowych. Dekoracyjne emoji są szarościowe (`filter: grayscale`); nic czerwonego.
- Licznik odsłonięć (`state.views`): liczy się przytrzymanie ≥ ARM_MS+SEE_MS; widoczny pod kartą, w pasku postępu
  i na ekranie „Odłóżcie telefon”. Blokada HANDOFF_MS po zmianie gracza. Runda jest zapisywana (`impostor.round.v1`).
- Losowanie ról jest uczciwe (`drawRoles`): kto dawno nie był impostorem / nie zaczynał, ma większą szansę
  (historia w `impostor.fair.v1`).
- Impostorów zawsze mniej niż połowa (`maxImpostors`), impostor nigdy nie zaczyna mówić, „Przekaż dalej” odblokowuje
  się dopiero po odsłonięciu karty.

## Struktura JS
- Celowo BARDZO prosta: `setup → reveal → done`. Bez głosowania, punktów, timera i trybu imprezowego (użytkownik
  tego nie chce — grają na żywo, telefon tylko rozdaje role).
- `CATEGORIES` (`fun:true` = pakiet 😂 Śmieszne), `PAIRS` (tryb Undercover). Hasła: krótkie, rozpoznawalne dla
  23-latków w PL, bez polityki/religii/wulgaryzmów.
- localStorage `impostor.settings.v2` zapisuje WYŁĄCZONE kategorie (`catsOff`), więc nowe są domyślnie włączone.
  Historia haseł `impostor.recent.v1` (`pickFresh`) — bez powtórek, dopóki pula się nie wyczerpie.

## Test
`node --check` na wyciętym skrypcie + przejście całej rozgrywki w Playwright (oba tryby), zero błędów konsoli.
