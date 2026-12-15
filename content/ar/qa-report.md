# Source QA — khatimat-al-mustadrik (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 2505 |
| blocks | 55608 |
| source → extracted chars | 4,743,308 → 4,743,733 (0.0% lost) |
| print page markers | 4021 |
| footnote refs / bodies | 21806 / 21792 |

## Blocking (0)

- none

## Warnings (9)

- duplicate chapter title x2: المقدمة
- duplicate chapter title x9: تعريف مرکز
- duplicate chapter title x2: الثاني:
- duplicate chapter title x2: باب الميم
- 246 paragraph(s) shorter than 12 chars — check for fragments
- 1157 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 39 footnote reference(s) with no body (first: ch-049: ['1'])
- 26 orphan footnote body(ies) (first: ch-075: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
