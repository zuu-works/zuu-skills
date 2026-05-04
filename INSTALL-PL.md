# Instalacja i aktualizacja skilli `zuu-skills` w Claude Code (macOS)

Skille z tego repo działają w Claude Code (CLI / IDE / Desktop). Jednym wklejeniem do czatu Claude pobiera najnowszą wersję wszystkich skilli z GitHuba i instaluje je u Ciebie.

## Czego potrzebujesz

- **Claude Code** zainstalowany — https://claude.com/claude-code
- Pięć minut.
- (Tylko dla skilli, które rozmawiają z naszym API) tokeny administracyjne — Claude poprosi o nie przy pierwszym użyciu konkretnego skilla, więc nie musisz ich teraz mieć.

## Instalacja / aktualizacja — jedna wiadomość

Otwórz Claude Code. Skopiuj poniższą wiadomość i wklej do czatu, jak jest. Wyślij.

```
Zainstaluj/zaktualizuj moje skille z https://github.com/zuu-works/zuu-skills.

Co zrób:
1. Pobierz najnowszy stan repo:
   curl -sSL https://github.com/zuu-works/zuu-skills/archive/refs/heads/main.tar.gz | tar -xz -C /tmp
2. Utwórz ~/.claude/skills, jeśli nie istnieje.
3. Dla każdego podfolderu w /tmp/zuu-skills-main/skills/:
   - Jeśli istnieje ~/.claude/skills/<nazwa>/config.json — zachowaj go bez zmian.
   - Skopiuj wszystkie inne pliki ze świeżej wersji do ~/.claude/skills/<nazwa>/,
     nadpisując starsze.
4. Sprzątnij /tmp/zuu-skills.tar.gz oraz /tmp/zuu-skills-main.
5. Wypisz listę skilli, które zaktualizowałeś, oraz potwierdź, że SKILL.md
   istnieje w każdym z nich.
6. Powiedz mi, że trzeba zrestartować Claude Code, żeby skille się przeładowały.
```

Claude poprosi o zgodę na uruchomienie poleceń (`curl`, `tar`, `cp`). Zatwierdź.

Po zakończeniu zamknij Claude Code i otwórz ponownie.

## Pierwsze użycie (skille proszą o token)

Skille, które rozmawiają z API zuu, potrzebują tokenu administracyjnego. Token traktuj jak hasło — wpisuj tylko do Claude Code, nigdzie indziej go nie udostępniaj.

Pierwszego dnia, zaraz po instalacji, napisz w Claude Code coś, co używa skilla — np.:

```
Użyj skilla zuu-brief-surveys i wypisz wszystkie szablony briefów z prod.
```

Claude zobaczy, że nie ma jeszcze tokenu, i poprosi Cię o niego (jednorazowo). Po podaniu zapisze go w `~/.claude/skills/zuu-brief-surveys/config.json` na Twoim komputerze. Każde kolejne wywołanie tego skilla użyje już zapisanego tokenu.

Jeśli kiedyś token się zmieni, możesz po prostu poprosić Claude'a:

```
Zaktualizuj token w skillu zuu-brief-surveys na: <nowy-token>
```

Claude przepisze `config.json`.

## Aktualizacja w przyszłości

Wkelejaj **tę samą wiadomość** co przy instalacji. Skrypt jest idempotentny:

- Pliki skilli (`SKILL.md`, `INSTALL-PL.md`, `config.json.example`) zostają nadpisane świeżymi.
- Twój `config.json` z tokenami **zostaje nietknięty**.

## Metoda zapasowa (gdyby wklejenie do Claude Code nie zadziałało)

1. Otwórz https://github.com/zuu-works/zuu-skills w przeglądarce.
2. Zielony przycisk **`<> Code` → Download ZIP**.
3. Rozpakuj, otwórz folder `zuu-skills-main/skills`.
4. W Finderze: `Cmd + Shift + G`, wklej `~/.claude/skills`. Jeśli nie istnieje, utwórz (`~/.claude` → prawym → Nowy folder → `skills`).
5. Przeciągnij wszystkie podfoldery ze `skills/` do `~/.claude/skills/`. Jeśli Finder zapyta o nadpisanie — pozwól, **ale nie nadpisuj plików `config.json`** (Finder zapyta osobno o każdy).

Token też możesz wpisać ręcznie: skopiuj `config.json.example` na `config.json` w odpowiednim folderze, otwórz w TextEdit, podmień `WKLEJ_TOKEN_TUTAJ` na rzeczywisty token, zapisz.

## Bezpieczeństwo

- Tokenów nie commituj nigdzie. `config.json` jest w `.gitignore` tego repo i nie jest wysyłany.
- Wszystkie modyfikacje, które Claude robi przez skille, są **odwracalne** lub wymagają potwierdzenia. Operacje typu "skasuj szablon" Claude zawsze pokaże zanim wykona.

## Pytania

Pisz do Michała.
