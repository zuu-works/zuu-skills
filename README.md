# zuu-skills

Wspólne repo skilli Claude Code dla narzędzi z ekosystemu **zuu**. Każdy folder pod `skills/` to osobny skill — dropujesz go do `~/.claude/skills/` i Claude Code go widzi.

## Zawartość

| Skill | Co robi |
|-------|---------|
| `zuu-brief-surveys` | Tworzy / edytuje / przegląda szablony briefów w aplikacji **zuu-brief** przez admin API. |

W przyszłości tu wylądują kolejne skille (CMS, console, deploy itp.).

## Szybki start (po polsku)

Pełna instrukcja: **[INSTALL-PL.md](./INSTALL-PL.md)**

Wkleić do Claude Code, raz, żeby zainstalować lub zaktualizować wszystkie skille:

```
Zainstaluj/zaktualizuj moje skille z https://github.com/zuu-works/zuu-skills.

Co zrób:
1. Pobierz najnowszy stan repo:
   curl -sSL https://github.com/zuu-works/zuu-skills/archive/refs/heads/main.tar.gz | tar -xz -C /tmp
2. Utwórz ~/.claude/skills, jeśli nie istnieje.
3. Dla każdego podfolderu w /tmp/zuu-skills-main/skills/:
   - Jeśli istnieje ~/.claude/skills/<nazwa>/config.json — zachowaj go bez zmian.
   - Skopiuj wszystkie inne pliki ze świeżej wersji do ~/.claude/skills/<nazwa>/, nadpisując starsze.
4. Sprzątnij /tmp/zuu-skills-*.
5. Wypisz listę skilli, które zaktualizowałeś.
6. Powiedz mi, że trzeba zrestartować Claude Code, żeby skille się przeładowały.
```

Tokeny do API (jeśli skill ich potrzebuje) Claude poprosi przy pierwszym użyciu i zapisze w `~/.claude/skills/<nazwa>/config.json`. Plik nie jest wysyłany nigdzie poza Twoim komputerem.

## Aktualizacje

Wklejasz **tę samą** wiadomość co przy instalacji. Skrypt jest idempotentny — `config.json` zostaje, reszta plików się odświeża.

## Współtworzenie

Otwórz PR. Każdy skill = jeden folder pod `skills/<nazwa>/` z conajmniej:

- `SKILL.md` — frontmatter z `name` i `description`, plus instrukcje dla Claude'a co i jak.
- `config.json.example` — szablon konfiguracji (tokeny, base URL).
- (opcjonalnie) `INSTALL-PL.md` — szczegóły dla użytkownika.
