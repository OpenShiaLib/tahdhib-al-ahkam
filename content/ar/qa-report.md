# Source QA — tahdhib-al-ahkam (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 438 |
| blocks | 31839 |
| source → extracted chars | 8,449,290 → 8,530,881 (0.0% lost) |
| print page markers | 4111 |
| footnote refs / bodies | 0 / 0 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x10: تعريف مرکز
- duplicate chapter title x4: فهرست الكتاب
- 5 paragraph(s) shorter than 12 chars — check for fragments
- 36 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; فهرست الكتاب; تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
