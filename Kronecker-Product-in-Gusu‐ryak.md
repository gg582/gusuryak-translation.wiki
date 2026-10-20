# Nine-by-Nine Multiplicand Diagrams (九九子數變宮圖)

## Nine-by-Nine Multiplicand Altered Palace Yang Diagram (九九子數變宮陽圖)

```text
16 36  8 36 81 18  8 18  4
12 20 28 27 45 63  6 10 14
32  4 24 72  9 54 16  2 12
12 27  6 20 45 10 28 63 14
 9 15 21 15 25 35 21 35 49
24  3 18 40  5 30 56  7 42
32 72 16  4  9  2 24 54 12
24 40 56  3  5  7 18 30 42
64  8 48  8  1  6 48  6 36

```

## Nine-by-Nine Multiplicand Altered Palace Yin Diagram (九九子數變宮陰圖)

```text
 9  8  7  6  5 54 63 72 1
18 21 14  8 10 12  6 64 72
27 24 24 12 35 18 16  6 63
36 32 28 16 20  9 18 12 54
45 30 15 40 25 20 35 10  5
 4 48 42 49 40 16 12  8  6
 3 56 36 42 15 28 24 14  7
 2  4 56 48 30 32 24 21  8
81  2  3  4 45 36 27 18  9

```

---

# Commentary

While the Base Diagrams (母數圖) of 07 and 08 lay out ordered pairs $(a, b)$, the Multiplicand Diagrams (子數圖) of 09 place the products $a \times b$—namely, the multiplication table values. A cell does not, however, hold the product of the pair in the same cell of the Base Diagram. Just as the rows and columns of the Base Diagrams sum to 90, those of the Multiplicand Diagrams sum to 225. The 81 cells contain each of the 81 unique products from the multiplication table exactly once—adhering perfectly to the principle of **nine times nine equals eighty-one (九九八十一)**.

The following details the cross-examination and structural analysis of both diagrams.

## Common Properties

* The 81 cells contain the product of each ordered pair $(a, b)$ from the multiplication table exactly once. This holds true even for single-instance products like 1 ($1 \times 1$), 25, 49, 64, and 81.
* Every row and column sums to 225, with a total grid sum of $2025 = 45^2$.
* The product sum of 225 corresponds directly to the sum of the $(a+b)$ components in the Base Diagram, which is 90. When nine pairs in a single row utilize the numbers 1 to 9 exactly once for each component, the sum of their products can range between 165 and 285 depending on the arrangement. Both diagrams successfully normalize every single line to the precise median value of 225. In the Yin diagram, the sums of the two main diagonals hit these exact extremes of 165 and 285.

## Yang Diagram: As a Kronecker Product of Luoshu (洛書)

The Yang Diagram is **Luoshu $\otimes$ Luoshu**. For the Luoshu matrix $L = \text{(4 9 2 / 3 5 7 / 8 1 6)}$, the value of each cell is **L(Palace Position) $\times$ L(Position Within Palace)**. In other words, the nine individual $3 \times 3$ palaces represent $k \times L$ (where $k = 1, 2, \dots, 9$), and the layout of the multiplier $k$ mirrors the Luoshu structure itself. For instance, the center palace is $5 \times L$, while the bottom-center palace is $L$ itself ($k = 1$).

* Each palace functions as a mini-magic square on its own. The sums of the mini-rows and mini-columns within a palace are uniform at $15k$.
* The layout of the palace constants ($15k$)—$\text{60 135 30 / 45 75 105 / 120 15 90}$—corresponds to $15 \times L$, making its row, column, and diagonal sums equal to 225.
* Consequently, not only the rows and columns but also **both main diagonals sum to 225**, rendering the 09 Yang Diagram a fully realized $9 \times 9$ magic square.
* Because the ordered pairs of (Palace Luoshu Value, Intra-Palace Luoshu Value) traverse all 81 unique combinations exactly once, the appearance of every single product exactly once is a direct mathematical consequence of this structure.
* This structural pairing rule belongs to a different family than that of the 07 Yang Diagram, where each component forms a Latin square with independent 1–9 permutations across rows and columns.

## Yin Diagram: Anti-Diagonal Symmetry

Instead of following the palace-level rules found in the Yang Diagram, the Yin Diagram is organized via **anti-diagonal (top-right to bottom-left) symmetry**. For any cell, $\text{cell}(r, c) = \text{cell}(8-c, 8-r)$ holds true.

* Nine perfect squares sit directly on the anti-diagonal: $1^2, 8^2, 4^2, 3^2, 5^2, 7^2, 6^2, 2^2, 9^2$. This means all diagonal pairs where $(k, k)$ matches are positioned along this axis.
* The rows and columns sum to 225, but the diagonals do not. The anti-diagonal sum equals the total of these perfect squares, which is 285, while the main diagonal sums to 165 ($\text{9, 21, 24, 16, 25, 16, 24, 21, 9}$—forming a palindrome). The average of these two diagonal sums is exactly 225.
* The individual palace sums—$\text{152 160 363 / 280 235 160 / 243 280 152}$—are identical between corresponding anti-diagonal pairs ($152=152, 160=160, 280=280$).
* This configuration embodies the exact nature of **Mang-Myo (尨妙)** described in the postscript of 08 Yin—an arrangement that appears chaotic at first glance but contains a hidden, profound equilibrium.

## Overlap of Yang and Yin Diagrams

* There are exactly six coordinates where both diagrams share identical values: Row 2 Col 7 (6), Row 3 Col 3 (24), Row 3 Col 7 (16), Center (25), Row 7 Col 7 (24), and Row 8 Col 3 (56). Just as the 07 and 08 overlap shares only a single fixed center point at $(5, 5)$, the central value $25 = 5 \times 5$ is preserved between both the Yang and Yin variations here.
* The Yang diagram represents a structured layout generated by the self-product of the Luoshu, while the Yin diagram provides a blended rearrangement of the same 81 products using anti-diagonal symmetry. This mirrors the complementary relationship seen between 07 (Row-Column Latin) and 08 (Palace Latin).