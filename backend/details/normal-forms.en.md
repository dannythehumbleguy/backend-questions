[Русский](normal-forms.md) | English

# Normal forms

1. **First normal form is summarized by three rules:**
   1. Each table cell contains a single value.
   2. Values in a column have the same type.
   3. Each row is uniquely distinguishable from the others.

<img src="../images/normal-forms-1.en.svg" alt="Normal forms 1" width="1000">

**Second normal form (2NF)** requires 1NF. Every non-key attribute must depend on each candidate key in full. Part of a composite key must never be enough.

A candidate key is a minimal set of columns that uniquely identifies a row. A non-key attribute belongs to no candidate key.

<img src="../images/normal-forms-2.en.svg" alt="Normal forms 2" width="1000">

**Third normal form (3NF)** requires 2NF. Non-key attributes must not depend on a key through other non-key attributes.

More precisely, for every nontrivial dependency `X → A`, either `X` uniquely identifies a row or `A` belongs to at least one candidate key.

<img src="../images/normal-forms-3.en.svg" alt="Normal forms 3" width="1000">
