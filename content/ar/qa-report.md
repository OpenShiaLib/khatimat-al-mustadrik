# Source QA — khatimat-al-mustadrik (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 992 |
| blocks | 56295 |
| source → extracted chars | 4,744,531 → 4,744,750 (-0.005% lost) |
| print page markers | 4021 |
| footnote refs / bodies | 21783 / 21771 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x28: اشارة
- duplicate chapter title x2: المقدمة
- duplicate chapter title x9: تعريف مرکز
- 281 paragraph(s) shorter than 12 chars — check for fragments
- 9 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 11 footnote reference(s) with no body (first: ch-051: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
