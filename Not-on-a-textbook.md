In Choi Seok-jeong's [[Gusuryak]], every diagram of the "nakseo" (洛書) family except Nakseo Yukgodo (洛書六觚圖) is named Nakseo X-gudo (낙서xy도, 洛書xy圖), and the two digits of the name literally enter the arithmetic. See [[Magic-Configuration-Gusuryak]] for the individual diagrams.

## The naming observation

- **x**, the first name digit, is the number of cells each group obtains (子, ja). It appears in the fair-share rule for the common group sum: **T = x(N + 1) / 2**, where N is the number of distinct numbers used (作).
- **y**, the second name digit, is the number of groups. It appears in the slot count (用): **slots = x · y**.

Both identities hold exactly for every observed member:

| Diagram | x | y | N (作) | 用 = x·y | group sum T |
|---|---:|---:|---:|---:|---:|
| Nakseo Sagudo (洛書四九圖) | 4 | 9 | 20 | 36 | 42 |
| Nakseo Ogudo (洛書五九圖) | 5 | 9 | 33 | 45 | 85 |
| Nakseo Chilgudo (洛書七九圖) | 7 | 9 | 63 | 63 | 224 |
| Nakseo Palgudo (洛書八九圖) | 8 | 9 | 40 | 72 | 164 |
| Nakseo Gugudo (洛書九九圖) | 9 | 9 | 81 | 81 | 369 |

Nakseo Yukgodo is excluded: the digit 6 in its name is the number of sides of the hexagon (六觚), not a participant in the x/y naming scheme.

## Domain, image, codomain

Viewing the family as a map x → y:

- **Domain**: {4, 5, 7, 8, 9} — the x values actually attested.
- **Image**: {9} — every observed y equals 9, so the constant-function hypothesis y ≡ 9 survives the data.
- **Codomain hypotheses**:
  - {9} under the nine-palace-only (九宫) hypothesis — the geometric assumption that nakseo diagrams always live on nine palaces;
  - a much larger set under the arithmetic gate alone. In the exact-partition subclass (N = x·y, as in Chilgudo and Gugudo), the group sum is T = x(xy + 1)/2, and 78 of the 120 pairs (x, y) with x ∈ 1..12, y ∈ 3..12 pass this integrality gate, including many with y ≠ 9. The name-based codomain {9} is therefore **not** forced by arithmetic.

## The x = 6 gap

A hypothetical Nakseo Yuk-gudo (洛書六九圖) with x = 6 passes the arithmetic gate for every y ∈ 3..12 (T = 3(6y + 1) is always an integer), yet no such diagram exists in the Gusuryak — the domain has a gap at 6. The historically attested domain {4, 5, 7, 8, 9} is thus a design choice (or a historical accident), not an algebraic necessity.

## See also
* [[Magic-Configuration-Gusuryak]]
* [[Gusuryak]]
* [[Choi Seok-jeong]]
