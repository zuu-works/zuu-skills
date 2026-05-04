---
name: zuu-brief-surveys
description: Create, edit, and review zuu-brief survey specs (templates) via the admin API. Use when the user wants to author a new brief template, edit sections/questions, add branching logic, or seed a spec from a reference document.
homepage: https://github.com/zuu-works/zuu-skills
metadata:
  openclaw:
    emoji: "📝"
    requires:
      bins: ["curl", "jq"]
      env: ["ZUU_BRIEF_API", "ZUU_BRIEF_ADMIN_TOKEN"]
---

# zuu-brief — survey templates

Author and edit zuu-brief survey **specs** (templates) end-to-end via the admin API. A spec is a JSON document that defines hero copy, sections, and questions; users fill it in via `/survey?slug=…` and admins consume submitted briefs.

For the full data-model reference, read `doc/SPEC-IMPORT-EXPORT.md` in this repo before authoring.

## Configuration — token + base URL resolution

Before any API call, resolve the **admin token** and **API base URL** in this exact order. Stop at the first source that provides a value.

### 1. Environment variables (power users)

```bash
ZUU_BRIEF_API           # e.g. https://brief.zuu.tools (default if unset: https://brief.zuu.tools)
ZUU_BRIEF_ADMIN_TOKEN   # X-Admin-Token, min 16 chars
```

### 2. Config file (recommended for non-CLI users)

```
~/.claude/skills/zuu-brief-surveys/config.json
```

(or `.claude/skills/zuu-brief-surveys/config.json` for project-scoped installs)

Shape:

```json
{
  "api": "https://brief.zuu.tools",
  "admin_token": "<token>"
}
```

Read it with `cat` + `jq -r .admin_token` (and `.api`). Treat the file as plaintext; do **not** echo the token to the user when reading it.

### 3. Interactive prompt (first run)

If neither env var nor config file is set **and** you need to make an API call, do this:

1. Ask the user: *"Nie znalazłem tokenu administracyjnego dla zuu-brief. Wklej go (token z linijki ADMIN_TOKEN, ≥16 znaków) — zapiszę go w `~/.claude/skills/zuu-brief-surveys/config.json` na Twoim komputerze."*
2. Wait for the response.
3. Validate: must be a non-empty string of at least 16 characters with no whitespace.
4. Write `~/.claude/skills/zuu-brief-surveys/config.json` with:
   ```json
   {
     "api": "https://brief.zuu.tools",
     "admin_token": "<the value the user pasted>"
   }
   ```
   Use `mkdir -p` for the parent directory and `chmod 600` on the file after writing.
5. Confirm to the user: *"Zapisałem token. Kontynuuję."*
6. Resume the original request.

Never log the full token back to the user, never paste it into a code block in a response, and never include it in commit messages or file paths. After writing it once, refer to its presence via `(saved)` rather than echoing the value.

If the user wants to **update** an existing token, overwrite `config.json` (keeping any other keys) and confirm.

If the user wants a **non-prod** target, ask whether to switch `api` (e.g. to `http://127.0.0.1:3000`) when writing the config.

### Local dev note

`npm start` in the zuu-brief repo root runs `dev:api` (SAM local) on `:3000` and `dev:web` on `:8080`. The admin UI is at `http://127.0.0.1:8080/admin`.

## Tool surface (curl)

All admin endpoints require `X-Admin-Token`.

### List specs
```bash
curl -sS "$ZUU_BRIEF_API/api/admin/specs" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" | jq
```

### Fetch one
```bash
curl -sS "$ZUU_BRIEF_API/api/admin/specs/$ID" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" | jq
```

### Create
```bash
curl -sS -X POST "$ZUU_BRIEF_API/api/admin/specs" \
  -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d @- <<'JSON'
{
  "id": "hotel-brief",
  "spec": {
    "id": "hotel-brief",
    "name": "Brief hotelowy",
    "hero_title": "Brief dla strony *hotelu*",
    "hero_desc": "Krótka rozmowa zamiast długiego dokumentu.",
    "sections": [
      {
        "id": "intro",
        "title": "Podstawy",
        "questions": [
          { "id": "name",  "type": "text",     "label": "Nazwa obiektu",     "required": true },
          { "id": "url",   "type": "url",      "label": "Obecna strona",     "placeholder": "https://" },
          { "id": "tone",  "type": "radio",    "label": "Ton komunikacji",
            "options": ["Elegancki", "Przyjazny", "Minimalistyczny"], "cols": 3 },
          { "id": "tone_other", "type": "textarea", "label": "Coś więcej o tonie?",
            "showIf": { "id": "tone", "value": "Minimalistyczny" } }
        ]
      }
    ]
  }
}
JSON
```

### Replace (full update)
```bash
curl -sS -X PUT "$ZUU_BRIEF_API/api/admin/specs/$ID" \
  -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @spec.json
```

`PUT` creates a timestamped backup server-side (`specs/{id}.{epoch}.json`) before overwriting. Safe to retry.

### Delete
```bash
curl -sS -X DELETE "$ZUU_BRIEF_API/api/admin/specs/$ID" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN"
```

## Spec format (cheat sheet)

```jsonc
{
  "id": "kebab-case",                 // ^[a-z0-9][a-z0-9_-]{0,62}$
  "name": "Display name",
  "hero_title": "Optional, *italics ok*",
  "hero_desc": "Optional",
  "sections": [
    {
      "id": "section-id",
      "title": "Section title",
      "desc": "Optional",
      "questions": [
        { "id": "q1", "type": "text",        "label": "...", "required": true },
        { "id": "q2", "type": "textarea",    "label": "..." },
        { "id": "q3", "type": "email",       "label": "..." },
        { "id": "q4", "type": "tel",         "label": "..." },
        { "id": "q5", "type": "url",         "label": "..." },
        { "id": "q6", "type": "number",      "label": "...", "min": 0, "max": 100 },
        { "id": "q7", "type": "date",        "label": "..." },
        { "id": "q8", "type": "radio",       "label": "...", "options": ["A","B"], "cols": 2 },
        { "id": "q8b", "type": "checkboxes", "label": "...", "options": ["A","B"], "allowOther": true },
        { "id": "q9", "type": "checkboxes",  "label": "...", "options": ["A","B","C"] },
        { "id": "qA", "type": "range",       "label": "...", "min": 1, "max": 10 },
        { "id": "qB", "type": "repeater",    "label": "...", "min": 1, "max": 5 },
        { "id": "qB2", "type": "repeater",   "label": "Tools",
          "fields": [
            { "id": "tool", "label": "Narzędzie", "placeholder": "np. Google Tag Manager" },
            { "id": "code", "label": "ID / kod",  "placeholder": "np. GTM-XXXXXX" }
          ] },
        { "id": "qD", "type": "group",       "label": "Dane do faktur",
          "fields": [
            { "id": "nip",   "type": "text",  "label": "NIP" },
            { "id": "email", "type": "email", "label": "E-mail" }
          ] },
        { "id": "qC", "type": "textarea",    "label": "...", "showIf": { "id": "q8", "value": "A" } }
      ]
    }
  ]
}
```

`showIf`: include a question only when another question's value equals `value`. Use it to ask follow-ups without bloating the form.

`repeater` rows: by default each row is a single text input and the answer is a `string[]`. Add `fields: [{ id, label, placeholder? }, …]` to make a row a small group of labeled inputs — the answer becomes `Array<{ [field.id]: string }>`. Use this for paired data like *tool + code* or *role + name*. `min` / `max` cap row count regardless of mode.

`group` vs `repeater` vs separate questions: pick `group` when several inputs are conceptually one logical question (invoice data → NIP + email + phone), submit as `{ [field.id]: value }`. Pick `repeater` (with `fields`) when the same shape repeats N times (a list of tools, a list of contacts). Pick separate top-level questions when the inputs are unrelated and may want independent `showIf` / `required` rules. Group sub-fields use atomic types (`text` / `textarea` / `email` / `tel` / `url` / `number` / `date`); nesting groups is rejected.

`allowOther` on `radio` / `checkboxes`: replaces the manual two-question + `showIf` idiom. Set `q.allowOther: true` (and optional `q.otherLabel`, default `"Inne"`) and the runtime auto-appends a virtual marker option that reveals an inline text input. The custom text is stored at sibling answer key `<q.id>__other` — same shape the manual idiom produced, so existing consumers see no schema change. Don't add `"Inne"` to `options` manually when using `allowOther`.

## Authoring workflow

When the user asks to **create** a new template:

1. Ask for: domain (hotel, restaurant, e-commerce, …), audience, expected length (short/medium/long), and any reference doc / existing spec to mirror.
2. Sketch sections in plain text first — get user buy-in before generating JSON.
3. Generate the spec JSON. Conventions:
   - 4-7 sections is a sweet spot. >10 = survey fatigue.
   - 3-7 questions per section. Pin essentials (name, contact) in section 1.
   - `id` for sections + questions: kebab-case, descriptive, stable. Don't rename casually — referenced by `showIf` and saved responses.
   - Mark required only what blocks downstream work (name, contact). Everything else optional reduces drop-off.
   - Use `radio` for ≤6 options and `checkboxes` when multiple selections matter. Past 6, consider `text` instead.
   - Branching: prefer one or two `showIf` follow-ups per section. Deep trees confuse respondents.
4. Validate locally: pipe through `jq -e '.id and .name and .sections'` (basic) or call `validateImportedSpec` logic implicit in the import endpoint by `POST`-ing — the API rejects malformed payloads with HTTP 400.
5. `POST /api/admin/specs` to create. Confirm with `GET /api/admin/specs/{id}`.

When the user asks to **edit** an existing template:

1. `GET /api/admin/specs/{id}` to fetch current state.
2. Apply the requested changes in JSON.
3. `PUT /api/admin/specs/{id}` to replace. Server backs up the previous version automatically.
4. Verify with another `GET`.

When the user asks to **review** a template:

1. `GET /api/admin/specs/{id}`.
2. Report: sections count, questions count per section, required count, branching map (which questions gate which), spotted issues (long labels, ambiguous `radio` options without an "other" escape hatch, non-stable ids that look temporary).

## Style guidance for question copy

- Use the second person, casual but not slangy. Match the existing site's tone if known.
- One thing per question. Split compound questions ("name and email") into two.
- Labels read as questions, not commands ("What's the brand voice?" not "Brand voice").
- Hints (`hint`) explain the *why*, not the *what*. ("Helps us match the visual style." vs "Type your tone here.")
- Avoid placeholder copy that pretends to be the answer. Use it for format hints only ("e.g. https://…").

## Safety

- Mutating endpoints (POST/PUT/DELETE) are real writes against the configured API. **Always confirm** with the user before mutating prod (`brief.zuu.tools`). Default to local dev (`http://127.0.0.1:3000`) when unsure.
- Never include the admin token in committed files. Pass via env var only.
- DELETE is irreversible from the UI; the underlying S3 object can be restored from a versioned bucket if enabled.

## Common recipes

### Clone an existing template under a new id
```bash
curl -sS "$ZUU_BRIEF_API/api/admin/specs/$SRC" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
  | jq --arg id "$DST" '.id = $id' \
  | curl -sS -X POST "$ZUU_BRIEF_API/api/admin/specs" \
      -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
      -H "Content-Type: application/json" \
      --data-binary @- \
      --data-binary @<(jq --arg id "$DST" '. as $s | { id: $id, spec: $s }')
```

### Append a new section
```bash
curl -sS "$ZUU_BRIEF_API/api/admin/specs/$ID" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
  | jq '.sections += [{ id: "extras", title: "Dodatkowe pytania", questions: [] }]' \
  | curl -sS -X PUT "$ZUU_BRIEF_API/api/admin/specs/$ID" \
      -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
      -H "Content-Type: application/json" \
      --data-binary @-
```

### Add a question to a section
```bash
curl -sS "$ZUU_BRIEF_API/api/admin/specs/$ID" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
  | jq --arg sec "intro" --argjson q '{"id":"budget","type":"range","label":"Budżet (PLN)","min":0,"max":100000}' \
       '(.sections[] | select(.id == $sec) | .questions) += [$q]' \
  | curl -sS -X PUT "$ZUU_BRIEF_API/api/admin/specs/$ID" \
      -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
      -H "Content-Type: application/json" \
      --data-binary @-
```

### Export all specs to local files
```bash
mkdir -p specs-backup
curl -sS "$ZUU_BRIEF_API/api/admin/specs" -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
  | jq -r '.items[].id' \
  | while read id; do
      curl -sS "$ZUU_BRIEF_API/api/admin/specs/$id" \
        -H "X-Admin-Token: $ZUU_BRIEF_ADMIN_TOKEN" \
        > "specs-backup/$id.json"
    done
```

## Related

- App repo (private): `zuu-works/zuu-brief` — backend (`src/api/index.mjs`), admin UI (`web/admin.html`), spec format reference (`doc/SPEC-IMPORT-EXPORT.md`).
- Skill home (public): `zuu-works/zuu-skills` — this skill plus future ones.
