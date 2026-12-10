# Rule Index

Read every rule file whose globs match the paths you are changing. Also run `grep -rin '<keyword>' .ai/rules` for anything a path match might miss.

| Rule file | Applies to (globs) |
|---|---|
| [sync.md](sync.md) | `app/Sync/**`, `app/Models/**`, `app/Actions/**`, `database/migrations/**`, `routes/**`, `app/Http/Controllers/**`, `app/Jobs/**`, `tests/**/Sync*`, `docs/SYNC-DESIGN.md` |
| [data-handling.md](data-handling.md) | `**` (everything, especially `tests/**`, `database/factories/**`, `database/seeders/**`, `docs/**`) |
| [money-and-numbering.md](money-and-numbering.md) | `app/Actions/**`, `app/Models/**`, `app/Support/Money*`, `database/migrations/**`, `resources/js/**/pos/**` |
