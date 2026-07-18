# Git — praktyka

Repozytorium ćwiczeniowe z pracy nad Gitem w ramach ścieżki DevOps/Cloud.
Zapis realnych ćwiczeń, nie kopii tutoriali — każdy temat przerobiony na
własnym repo i zweryfikowany w terminalu.

## Opanowane zagadnienia

- **Model danych:** trzy obszary (working / staging / repo), migawkowa natura commitów
- **Gałęzie:** branch jako wskaźnik + HEAD, `switch` / `restore`
- **Scalanie:** fast-forward, three-way, rozwiązywanie konfliktów ręcznie
- **Praca zdalna:** SSH (ed25519), `remote`, różnica `fetch` vs `pull`
- **Pull Requesty:** pełen cykl branch → PR → review → merge → sprzątanie
- **Historia:** `rebase`, interactive rebase (squash/fixup), `reset` (soft/mixed/hard), `revert`, `reflog`
- **Higiena repo:** `.gitignore` (Terraform state, klucze, sekrety), ochrona `main` przez ruleset (PR wymagany, force-push zablokowany)

## Konfiguracja repo

`main` chroniony rulesetem — każda zmiana wchodzi przez Pull Request.