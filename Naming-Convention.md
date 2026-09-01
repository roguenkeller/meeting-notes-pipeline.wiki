# Naming Convention

The memo title is the entire user interface. There is no configuration file
mapping accounts to folders — the folder *is* a field of the title.

```
2026-06-29 - Contoso - Discovery Call
└── date ──┘   └ account ┘  └ description ┘
```

* **Field 2 becomes the folder.** `Contoso` → `contoso/`. Slugified: lowercased,
  non-word characters stripped, spaces and underscores to hyphens. So
  `Northwind Traders` → `northwind-traders/`.
* **The whole title becomes the filename**, verbatim, plus `.txt`. Only
  `\`, `/` and `:` are replaced, because macOS dislikes them.
* **Fields are separated by ` - `** — space, hyphen, space. That exact separator
  is what gets split on. Hyphens *inside* a description are fine as long as they
  are not surrounded by spaces.

A new account needs no setup. Name the memo after it and the folder appears.

---

## Fallbacks

A sloppy title never loses a recording.

| You type | Folder | Filename |
|---|---|---|
| `2026-06-29 - Contoso - Discovery Call` | `contoso/` | as typed |
| `Contoso - Discovery Call` (no date) | `contoso/` | file's modified date is prepended |
| `random memo` (no ` - `) | `misc/` | date prepended |

The date is recognised as the first field only if it matches `YYYY-MM-DD`
(with `-`, `/` or `.` as the separator). Anything else in position one is read
as an account name.

---

## Consequences worth knowing

* **Transcripts landing in `misc/`** means the title did not parse. Almost always
  the separator: `2026-06-29 - Contoso- Discovery Call` has no space before
  `Discovery`, so the split produces two fields, not three.
* **Two spellings make two folders.** `T-Mobile` and `TMobile` slugify to
  `t-mobile` and `tmobile`. Nothing merges them for you.
* **Renaming an account later** means moving the folder by hand and deciding what
  to do about the historical filenames, which contain the old name.
