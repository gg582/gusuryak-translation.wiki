# Gakdeuk (各得) and Special Lattice Diagrams in Choi Seok-jeong’s *Gusuryak*

*Gusuryak* (九數略, *A Concise Treatise on the Nine Numbers*) is a mathematical work written around 1700 by Choi Seok-jeong (崔錫鼎), a late-Joseon scholar and statesman who served as Chief State Councillor.

In addition to conventional magic squares based on rectangular grids, the book contains numerous **Gakdeuk (各得)** diagrams in which numbers are arranged within non-rectangular geometric structures—such as crosses, polygons, stars, and honeycomb lattices—so that designated subsets satisfy constant partial sums, or invariants.

These diagrams share the **Gakdeuk principle**, meaning that “a specified number of elements (*ja*, 子) each obtain the same partial sum.” They achieve highly structured numerical balance through symmetry and the traditional Five Phases classification, which can be interpreted mathematically as classification modulo 5. The diagrams are introduced below according to the number of elements contained in each Gakdeuk group.

### Five Phases (五行) and Modulo-5 Classification

Whenever this document refers to a “mod-5 group” or “Five Phases class,” it means the residue class of a number modulo 5, matched to the Five Phases as follows.

| Residue mod 5 | Phase | Representative elements |
| ---: | :--- | :--- |
| 1 | Water (水, *su*) | 1, 6, 11, 16, 21, … |
| 2 | Fire (火, *hwa*) | 2, 7, 12, 17, 22, … |
| 3 | Wood (木, *mok*) | 3, 8, 13, 18, 23, … |
| 4 | Metal (金, *geum*) | 4, 9, 14, 19, 24, … |
| 0 | Earth (土, *to*) | 5, 10, 15, 20, 25, … |

For example, when the integers 1–20 are partitioned by this scheme, each group contains four numbers. The group sums are Water…34, Fire…38, Wood…42, Metal…46, and Earth…50—an arithmetic progression with common difference 4 and mean 42.

---

## 1. Four-Element Gakdeuk Family

### Nakseo Four-Nine Diagram / Four-Element Gakdeuk

### 洛書四九圖 / 四子各得

![Nakseo Four-Nine Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/01-saodo-family/nakseo-sagudo/01_original_graph.png)

* **Numbers used**: 1–20, comprising 20 distinct numbers (*20 numbers employed*).
* **Structure and arrangement**: Four hexagonal faces are placed on a 3×2 grid and share the central vertices 5, 10, 11, and 16, producing a total of nine palaces (*gung*, 宮). The diagram contains 36 occupied positions when repeated uses are counted.
* **Mathematical property**: Each of the nine palaces contains four numbers, and the sum of every palace is the constant **42**.
* **Five Phases / modulo-5 balance**: When the numbers 1–20 are classified modulo 5, the sums of the Water, Fire, Wood, Metal, and Earth classes are respectively 34, 38, 42, 46, and 50. These values form an arithmetic progression with common difference 4, whose mean is 42.

#### Detailed Arrangement of the Nine Palaces

| Palace position |  Four numbers | Sum |
| --------------- | ------------: | --: |
| NW              |  19, 2, 14, 7 |  42 |
| N               |  19, 17, 2, 4 |  42 |
| NE              |  17, 4, 12, 9 |  42 |
| W               |  14, 7, 18, 3 |  42 |
| C (center)      | 5, 16, 10, 11 |  42 |
| E               |  9, 12, 6, 15 |  42 |
| SW              |  18, 3, 13, 8 |  42 |
| S               |  13, 8, 20, 1 |  42 |
| SE              |  6, 1, 20, 15 |  42 |

---

## 2. Five-Element Gakdeuk Family

### Nakseo Five-Nine Diagram / Five-Element Gakdeuk

### 洛書五九圖 / 五子各得

![Nakseo Five-Nine Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/01-saodo-family/nakseo-ogudo/overview.png)

* **Numbers used**: 1–33, comprising 33 distinct numbers.
* **Structure and arrangement**: Nine cross-shaped palaces are arranged on a 3×3 grid. Each palace consists of a center point and four orthogonally adjacent vertices. Neighboring palaces share edges, producing 45 occupied positions when repeated uses are counted.
* **Mathematical property**: Each of the nine palaces contains five numbers, and the sum of every palace is the constant **85**. This is five times 17, the arithmetic mean of the integers from 1 to 33.

### Five-Element Gakdeuk / Diagram Using Five Heavenly Numbers

### 五子各得 / 天數用五圖

![Diagram Using Five Heavenly Numbers](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/ojagakdeuk-five-each-gets/mod5_residue_diagram.svg)

* **Numbers used**: Twenty-one numbers selected from the range 1–24, with 3, 10, and 22 omitted. Their total is 265.
* **Structure and arrangement**: A vertically convergent structure extending from the upper vertex 19 to the lower vertex 2. Its central vertical axis, 19–6–20–5–24–17–2, crosses the central horizontal band 21–23–1–5–15–14–18 at the center 5.
* **Mathematical properties**:

  * The diagram contains no connecting edges. Nevertheless, the sums of the numbers in the left and right regions are both exactly **86**, producing perfect bilateral numerical balance.
  * The four palaces (five numbers each) above, left of, right of and below the center 5 all sum to **65** (4 × 65 + 5 = 265): the same petal (cross-palace) structure as the revised layout below.
  * Restoring the omitted numbers 3, 10, and 22 and adding 25 produces a complete 5×5 arithmetic arrangement. The sums of the five modulo-5 classes then become 55, 60, 65, 70, and 75.

#### Spatial Sums by Horizontal Layer

| Layer or y-coordinate band | Elements                 | Sum |
| -------------------------- | ------------------------ | --: |
| Upper vertex               | 19                       |  19 |
| Upper connecting band      | 12, 8, 6                 |  26 |
| Central horizontal band    | 4, 20, 7, 21, 23, 1, 5, 15, 14, 18 | 128 |
| Lower connecting band      | 16, 24, 11, 9, 17, 13    |  90 |

#### Revised Layout (1–21) and Petal Point Symmetry

A second solution using every number from 1 to 21 appears in the *Gusuryak*, with the note: "Yang Hui's way of taking numbers skips numbers and cannot serve as a rule; therefore it is now revised like this. Removing the 15 of the center palace, the outer palaces together give 216, answering to the tally of Qian (乾之策); each palace gets 54, the number of six-nines (六九). Making 21 numbers serve as 25 is as before." (The transcription reads `無宮` and `二十二子`; since all four palaces really sum to 54 and the diagram uses 21 numbers, these are read as `每宮` and `二十一子`.)

| Palace | Elements | Sum |
| --- | --- | ---: |
| Upper | 12, 17, 18, 5, 2 | 54 |
| Lower | 16, 21, 10, 1, 6 | 54 |
| Left | 7, 13, 11, 3, 20 | 54 |
| Right | 8, 14, 19, 4, 9 | 54 |
| Center | 15 (excluded) | — |

![Petal point symmetry](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/ojagakdeuk-five-each-gets/09_flower_point_symmetry_2.png)

Since every palace sums to 54, opposite palaces (upper↔lower, left↔right) are point-symmetric about 15, and the pattern of partial sums is unchanged by a 90° rotation: a four-petal flower. The upper and lower palaces add a finer point symmetry: tip + middle 12 + 5 = 16 + 1 = 17, and wings + inner 17 + 18 + 2 = 21 + 10 + 6 = 37.

#### Symmetry Comparison: Original (Layout 1) vs Revised (Layout 2)

![Symmetry comparison](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/ojagakdeuk-five-each-gets/10_symmetry_comparison.png)

| Property | Layout 1 (21 of 1–24) | Layout 2 (1–21) |
| --- | --- | --- |
| Center | 5 | 15 |
| Palace (petal) sums | 65, 65, 65, 65 | 54, 54, 54, 54 |
| Petal point symmetry | 4 × 65 + 5 = 265 | 4 × 54 + 15 = 231 |
| Left-right mirror | L 86 = R 86 | L 81 ≠ R 93 |
| Numbers used | skips 3, 10, 22 | 1–21 consecutive |

Both layouts share the petal point symmetry under the same slot partition. The original also has mirror balance, but it skips numbers and its palace sum 65 carries no special meaning; the revision gives up mirror balance in exchange for using 1–21 without gaps and hitting the source text's 54 (six-nines) and 216 (Qian tally) exactly.
| Lower vertex               | 2                        |   2 |

### Diagram Using Five Standard Numbers

### 範數用五圖

![Diagram Using Five Standard Numbers](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/05-extra-five/beomsu-yong-odo/01_original_graph.png)

* **Numbers used**: 1–9, comprising nine distinct numbers and ten occupied positions when the shared center is counted twice.
* **Structure and arrangement**: A cross consisting of horizontal and vertical axes sharing the central value 5. Graph-theoretically, it is a radial tree of the form (S(2,2,2,2)).
* **Mathematical properties**:

  * The sum along each axis is **25**. Under multiplicity counting,

        2 × 25 = 45 + 5.

  * The four pairs of arms opposite one another across the center 5 all sum to 10:

        (1, 9), (2, 8), (3, 7), (4, 6).

  * When read from left to right, the horizontal axis follows the sequence 3 (Wood) → 7 (Fire) → 5 (Earth) → 4 (Metal) → 6 (Water). Thus, all five phases are arranged in the traditional productive cycle (*xiangsheng*, 相生).

#### Cross-Shaped Arrangement

```text
        2
        8
3 — 7 — 5 — 4 — 6
        1
        9
```

---

## 3. Six-Element Gakdeuk Family

### Diagram Using Six Earthly Numbers / Six-Element Gakdeuk

### 地數用六圖 / 六子各得

![Diagram Using Six Earthly Numbers](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/yukjagakdeuk-six-each-gets/jisu-yong-yukdo/01_original_graph.png)

* **Numbers used**: 1–20, comprising 20 distinct numbers and 30 occupied positions when shared vertices are counted repeatedly.
* **Structure and arrangement**: A planar honeycomb configuration in which a central regular hexagon shares vertices with four surrounding regular hexagons positioned above, below, left, and right. The structure contains five hexagons in total.
* **Mathematical property**: Six numbers are assigned to the vertices of each hexagon, and the vertex sum of every hexagon is the constant **63**.

### Earthly-Number Tortoiseshell Diagram

### 地數龜文圖 — 9 Hexagons

![Earthly-Number Tortoiseshell Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/jisuguimundo-9hex-interpretation/jisu_9hex_solution.png)

* **Numbers used**: 1–30, comprising 30 distinct numbers and 54 occupied positions under multiplicity counting.

* **Structure and arrangement**: Nine interlocking regular hexagons form a lattice resembling a tortoise shell. The three vertically aligned central palaces form the central axis, described in the text as the “three central palaces” (中眷三宮).

* **Mathematical property**: The sum of the six vertices of every hexagon is the constant **93**:

      9 × 93 = 837.

* **Distinctive feature**: The reconstruction agrees exactly with the annotations:

  * 「三十子作, 五十四子用」 — “constructed from thirty distinct numbers and using fifty-four occupied positions,”
  * 「六子各得九十三數」 — “each six-element group obtains the number ninety-three.”

  The structure also contains a geometric symmetry through which its nine palaces may be reinterpreted as twelve palaces, corresponding to the statement 「凡九宮化爲十二宮」.

### Diagram Using Six Double Principles

### 重儀用六圖

![Diagram Using Six Double Principles](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/05-extra-five/jungui-yong-yukdo/01_original_graph.png)

* **Numbers used**: 1–16, comprising 16 distinct numbers and 24 occupied positions under multiplicity counting.
* **Structure and arrangement**: Four six-element groups are positioned above, below, left, and right. Each pair of adjacent groups shares two values.
* **Mathematical properties**:

  * The sum of each group is the constant **51**:

        4 × 51 = 136 + 68.

  * Only the upper and lower groups decompose completely into three complementary pairs summing to 17:

    * Upper group: ((1, 16), (6, 11), (7, 10))
    * Lower group: ((2, 15), (5, 12), (8, 9))

    This produces an asymmetrically coordinated relationship with the left and right groups.

  * The sequence of row sums, ordered by y-coordinate,

        17, 13, 17, 21, 21, 17, 13, 17,

    is a perfect palindrome.

---

## 4. Seven-Element Gakdeuk Family

### Nakseo Seven-Nine Diagram / Seven-Element Gakdeuk

### 洛書七九圖 / 七子各得

![Nakseo Seven-Nine Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/01-saodo-family/nakseo-chilgudo/rotation_corrected_overview.png)

* **Numbers used**: 1–63, partitioned into 63 distinct numbers without repetition.
* **Structure and arrangement**: Seven numbers are assigned to each of nine palaces. The central number of each palace follows the arrangement of the Lo Shu magic square.
* **Mathematical property**: The sum of each palace is the constant **224**. The total over all nine palaces is 2016.
* **Error correction**: Several numbers in the manuscript were faint and consequently produced OCR errors. After verifying the total-sum and partial-sum constraints, the original arrangement was fully reconstructed using modern mixed-integer linear programming (MILP).

#### Corrected Arrangement of the Nine Palaces

| Palace, identified by its Lo Shu center | Seven numbers             | Sum |
| --------------------------------------: | ------------------------- | --: |
|                                       4 | 4, 22, 27, 31, 37, 43, 60 | 224 |
|                                       9 | 9, 10, 15, 36, 45, 54, 55 | 224 |
|                                       2 | 2, 17, 28, 29, 39, 47, 62 | 224 |
|                                       3 | 3, 16, 26, 30, 40, 48, 61 | 224 |
|                                       5 | 5, 14, 23, 32, 41, 50, 59 | 224 |
|                                       7 | 7, 20, 24, 34, 38, 44, 57 | 224 |
|                                       8 | 8, 11, 12, 35, 49, 53, 56 | 224 |
|                                       1 | 1, 18, 19, 25, 46, 52, 63 | 224 |
|                                       6 | 6, 13, 21, 33, 42, 51, 58 | 224 |

### Seven-Element Gakdeuk: “Seven Obtained Separately”

### 七子各得

![Seven-Element Gakdeuk](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/chiljagakdeuk-seven-each-gets/figures/base_layout.png)

* **Numbers used**: Thirty-one distinct numbers from the range 1–35. The values 1, 6, 24, and 34 are each used twice.
* **Structure and arrangement**: A five-directional cross consisting of upper, lower, left, right, and central clusters. Each cluster contains one central vertex and six surrounding positions arranged as the vertices of a regular hexagon.
* **Mathematical property**: The sum of each of the five clusters is the constant **120**. Their center values,

      {1, 2, 3, 4, 5},

  form a complete residue system modulo 5.

### Diagram Using Seven Counting Stalks

### 章策用七圖

![Diagram Using Seven Counting Stalks](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/05-extra-five/jangchaek-yong-chil-do/01_original_graph.png)

* **Numbers used**: 1–19, comprising 19 distinct numbers and 21 occupied positions under multiplicity counting.
* **Structure and arrangement**: A star-shaped structure consisting of three seven-position axes intersecting at the shared center 7. The axes extend at angles of 90°, 150°, and 30°.
* **Mathematical properties**:

  * The sum of each axis is the constant **68**:

        3 × 68 = 190 + 2 × 7.

  * The sums of the three concentric hexagonal rings around the center are all exactly **61**, producing complete radial balance.

#### Detailed Arrangement of the Three Axes

| Axis direction      | Arrangement from one endpoint to the other | Sum |
| ------------------- | ------------------------------------------ | --: |
| Vertical axis, 90°  | 5, 18, 9, 7, 12, 2, 15                     |  68 |
| Diagonal axis, 150° | 4, 10, 19, 7, 1, 14, 13                    |  68 |
| Diagonal axis, 30°  | 8, 6, 17, 7, 3, 11, 16                     |  68 |

---

## 5. Eight-Element Gakdeuk Family

### Nakseo Eight-Nine Diagram / Five-Eight Well-Field Diagram

### 洛書八九圖 / 五八井田圖

![Five-Eight Well-Field Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/01-saodo-family/nakseo-palgudo/ojungto_pattern.png)

* **Numbers used**: The integers 1–40.
* **Structure and arrangement**: A forty-cell lattice based on a traditional 7×7 well-field structure shaped like the character 井, with nine spaces left empty.
* **Error correction**: The manuscript value 28 was corrected to 38, and the missing values 11, 15, and 29 were inserted into their symmetric positions.

### Eight-Element Gakdeuk

### 八子各得

![Eight-Element Gakdeuk](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/paljagakdeuk-eight-each-gets/01_original_graph.png)

* **Numbers used**: 1–40, comprising 40 distinct numbers, with no repeated occupation beyond the forty positions.
* **Structure and arrangement**: A cross-shaped system of upper, lower, left, right, and central palaces. Each palace is based on a 3×3 grid with the center removed, leaving eight positions arranged as an 8-cycle.
* **Mathematical properties**:

  * Eight numbers are assigned to each of five palaces, and the sum of every palace is the constant **164**:

        5 × 164 = 820.

  * The four corner values of the central palace—30, 21, 31, and 36—function as topological gateways connecting it to the four outer palaces.

  * The left palace exhibits an extreme form of symmetry: it consists entirely of the eight values belonging to the Wood residue class, yet its sum is still 164. The remaining palaces balance different Five Phases classes through mixed distributions.

#### Detailed Arrangement of the Five Palaces

| Palace position | Eight component numbers       | Sum |
| --------------- | ----------------------------- | --: |
| Upper palace    | 39, 2, 34, 24, 12, 27, 19, 7  | 164 |
| Left palace     | 3, 8, 13, 18, 23, 28, 33, 38  | 164 |
| Central palace  | 5, 15, 10, 16, 30, 21, 31, 36 | 164 |
| Right palace    | 4, 29, 14, 9, 22, 37, 17, 32  | 164 |
| Lower palace    | 1, 25, 26, 20, 11, 35, 6, 40  | 164 |

### Diagram Using Eight Odd Counting Stalks

### 奇策用八圖

![Diagram Using Eight Odd Counting Stalks](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/05-extra-five/gichaek-yong-paldo/01_original_graph.png)

* **Numbers used**: 1–24, comprising 24 distinct numbers and 32 occupied positions under multiplicity counting.
* **Structure and arrangement**: Four regular octagons surround a central square, forming a fragment of the 4.8.8 tessellation. Adjacent octagons share one edge, or two vertices.
* **Mathematical properties**:

  * The sum of each octagon is the constant **100**:

        4 × 100 = 300 + 100.

  * Within each octagon, the four shared vertices sum to exactly **50**, while the four unique vertices also sum to exactly **50**. Each octagonal total is therefore divided into two equal halves.

#### Detailed Arrangement of the Four Octagons

| Octagon | Eight component numbers     | Sum |
| ------- | --------------------------- | --: |
| Upper   | 4, 9, 14, 23, 5, 8, 19, 18  | 100 |
| Left    | 8, 5, 15, 22, 3, 10, 20, 17 | 100 |
| Right   | 1, 12, 18, 19, 6, 7, 13, 24 | 100 |
| Lower   | 7, 6, 17, 20, 2, 11, 16, 21 | 100 |

### Diagram Using Eight Central Trigrams / Eight Formations Diagram / Marquis Wu’s Formation Diagram

### 中卦用八圖 / 八陣圖 / 武侯陣圖

![Diagram Using Eight Central Trigrams](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/07-extra-two/junggwae-yong-paldo/eight_formation_diagram_corrected.png)

* **Numbers used**: 1–64, partitioned into 64 distinct numbers without repetition.

* **Structure and arrangement**: Eight formations are placed in a 3×3 layout with the center left empty. Six formations are vertical and two are horizontal. The arrangement is symmetrically related to Zhuge Liang’s Eight Formations.

* **Mathematical property**: The sum of each of the eight formations is the constant **260**:

      8 × 260 = 2080.

* **Correction**: The manuscript transcription duplicated 14 and 22 while omitting 20 and 29, breaking the sums of four formations. The diagram was fully restored through a minimal correction that preserves the transformation relation between the formations at row 1, column 2 and row 2, column 1.

#### Detailed Corrected Arrangement

| Position, row and column | Formation type       | Eight numbers                 | Sum |
| ------------------------ | -------------------- | ----------------------------- | --: |
| Row 1, column 1          | Vertical formation   | 40, 20, 57, 9, 8, 56, 29, 41  | 260 |
| Row 1, column 2          | Horizontal formation | 14, 51, 19, 46, 35, 30, 62, 3 | 260 |
| Row 1, column 3          | Vertical formation   | 45, 24, 52, 4, 13, 61, 25, 36 | 260 |
| Row 2, column 1          | Vertical formation   | 48, 32, 49, 16, 17, 33, 1, 64 | 260 |
| Row 2, column 3          | Vertical formation   | 37, 21, 60, 12, 5, 53, 28, 44 | 260 |
| Row 3, column 1          | Vertical formation   | 38, 22, 59, 11, 6, 54, 27, 43 | 260 |
| Row 3, column 2          | Horizontal formation | 7, 58, 26, 39, 42, 23, 55, 10 | 260 |
| Row 3, column 3          | Vertical formation   | 47, 31, 50, 2, 15, 63, 18, 34 | 260 |

### Diagram Using Nine Marquis Stalks

### 侯策用九圖

![Huchaek-yonggudo](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/07-extra-two/huchaek-yong-gudo/Huchaek-yong-gudo(%E4%BE%AF%E7%AD%96%E7%94%A8%E4%B9%9D%E5%9C%96).png)

* **Numbers used**: Seventy-two numbers selected from the range 1–73, filling 72 positions.
* **Structure and arrangement**: Nine formations arranged in a 3×3 layout. Each formation consists of four opposing pairs positioned above, below, left, and right, with two numbers in each pair.
* **Mathematical property**: Opposing pairs are designed to sum to approximately 73. In the surviving source, the actual pair sums are distributed between 72 and 74. The entire diagram therefore forms a large complementary-coupling structure.

---

#### Librewiki's Corrected Version

![HuchaekYongGudo](https://image.librewiki.net/c/cd/Magic_Square_Complex_Diagram.png)

Librewiki corrected the Huchekyonggudo (Layout for Back-cover Magic Square) differently.

This follows Choi's instruction better.

It is explained as follows:

As shown in the diagram above, this refers to a magic square where 13 octagons and 12 squares are arranged, the sum of the eight numbers forming each octagon is equal, and the sum of the four numbers forming each square is also equal. There are a total of 72 elements from 1 to 72, where the sum of the eight numbers forming an octagon is 292, and the sum of the four numbers forming a square is 146.

First, in this magic square, if you make the two elements forming the diagonal sides (↗, ↘) of the octagons add up to 73, the sum of the eight numbers forming an octagon naturally induces to 73 × 4 = 292. Then, as in the magic square above, numbers from 1 to 36 are arranged in the turquoise-colored sections. Numbers are filled in an increasing order by 1 from the top, based on the turquoise-colored section, so that the sum of the two elements on the left side of the leftmost square becomes 74. Next, using the same strategy for the right side of the octagons, filling in the numbers from top to bottom in an increasing order by 1 based on the turquoise-colored section naturally makes the sum of the two elements on the right side of the left square 72, thereby satisfying the condition for the square's four-number sum of 146. Furthermore, if the three left octagons are filled with numbers from 1 to 12 and 61 to 72, the three middle octagons can be filled in the same manner with numbers from 13 to 24 and 49 to 60, and the three right octagons can also be filled with numbers from 25 to 48. This method can be generalized and extended to cases where the regular octagon/regular square arrangement forms a (8,8,4) truncated square tiling, and the regular octagons are arranged in a rectangular grid.

---

Following this explanation, the characteristics of the Huchekyonggudo change to some extent.

## 6. Nine-Element Gakdeuk Family

### Nine-Element Gakdeuk

### 九子各得

![Nine-Element Gakdeuk](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/02-gakdeuk-series/gujagakdeuk-nine-each-gets/01_original_graph.png)

* **Numbers used**: 1–45, comprising 45 distinct numbers and 45 occupied positions.
* **Structure and arrangement**: A cross-shaped system of upper, lower, left, right, and central palaces. Each palace is a completely filled 3×3 grid containing nine numbers. The entire central palace connects to all four outer palaces and forms the topological center of the complete graph.
* **Mathematical properties**:

  * The sum of each of the five palaces is the constant **207**:

        5 × 207 = 1035.

  * The sum of the four corner values is exactly **92 in every palace**, giving the diagram a strong positional invariant.

  * The sums of the four edge-midpoint values form the progression 90, 91, 92, 93, 94 across the left, right, central, lower, and upper palaces, while in the same order the center values decrease 25, 24, 23, 22, 21 (edge-midpoint sum + center = 115).

#### Detailed Arrangement of the Five Palaces

| Palace position | Nine numbers in 3×3 order         | Total | Corner sum | Edge-midpoint sum | Center |
| --------------- | --------------------------------- | ----: | ---------: | ----------------: | -----: |
| Upper palace    | 12, 44, 9, 19, 21, 29, 37, 2, 34  |   207 |         92 |                94 |     21 |
| Left palace     | 13, 43, 8, 18, 25, 26, 38, 3, 33  |   207 |         92 |                90 |     25 |
| Central palace  | 15, 41, 6, 16, 23, 30, 40, 5, 31  |   207 |         92 |                92 |     23 |
| Right palace    | 14, 42, 7, 17, 24, 28, 39, 4, 32  |   207 |         92 |                91 |     24 |
| Lower palace    | 11, 45, 10, 20, 22, 27, 36, 1, 35 |   207 |         92 |                93 |     22 |

### Diagram Using Nine Upper Images

### 重象用九圖

![Diagram Using Nine Upper Images](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/05-extra-five/jungsang-yong-gudo/01_original_graph.png)

* **Numbers used**: 1–33, comprising 33 distinct numbers and 72 occupied positions under multiplicity counting.
* **Structure and arrangement**: An eight-directional, star-shaped spider structure whose rays share the central value 9.
* **Mathematical properties**:

  * The sums of the four nine-position axes are all **147**:

        4 × 147 = 561 + 3 × 9.

  * The four concentric octagonal rings around the center each sum to **138**. Including the central value 9 raises each total to 147.

  * Excluding the central 9, the values on the eight rays combine into balanced structures whose associated totals are each 69.

#### Detailed Arrangement of the Four Axes

| Axis direction  | Nine-position arrangement from one endpoint to the other | Sum |
| --------------- | -------------------------------------------------------- | --: |
| Vertical axis   | 20, 16, 23, 10, 9, 2, 29, 32, 6                          | 147 |
| Horizontal axis | 28, 5, 11, 25, 9, 7, 19, 31, 12                          | 147 |
| Diagonal axis 1 | 27, 15, 3, 24, 9, 30, 14, 21, 4                          | 147 |
| Diagonal axis 2 | 33, 1, 13, 22, 9, 18, 26, 17, 8                          | 147 |

---

### Nakseo Nine-Nine Diagram / Nine-Element Gakdeuk

![Nakseo Nine-Nine Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/01-saodo-family/nakseo-gugudo/magic_square_complex_recreated.png)

Nakseo Nine-Nine Diagram is an expanded magic-square construction using the Lo Shu 3x3 center square and eight surrounding numbers for each center. The construction uses all numbers from 1 to 81. Each of the nine clusters consists of one center number and eight surrounding numbers, and every cluster has the same total: 369.

```text
8 1 6
3 5 7
4 9 2
```

## Total Sum and Magic Constant

The sum of the numbers from 1 to 81 is:

```text
1 + 2 + ... + 81 = 81 x 82 / 2 = 3321
```

Dividing this total into nine equal clusters gives:

```text
3321 / 9 = 369
```

Therefore, if the center number is `n`, the eight surrounding numbers must sum to:

```text
surrounding sum = 369 - n
```

The larger the center number is, the smaller the surrounding sum must be. The smaller the center number is, the larger the surrounding sum must be.

## 91 Complement Pairs

The surrounding numbers are 10 through 81. These 72 numbers can be divided into 36 complement pairs whose sums are 91.

```text
10 + 81 = 91
11 + 80 = 91
12 + 79 = 91
...
45 + 46 = 91
```

If every center used four ordinary 91-pairs, the eight surrounding numbers would always sum to:

```text
91 x 4 = 364
```

Then the cluster total would be `364 + n`, so only the cluster with center 5 would total 369. Nakseo Nine-Nine Diagram solves this imbalance by keeping three of the four pairs as 91-pairs and adjusting the remaining pair according to the center number.

## Center-Correction Pair

Three 91-pairs contribute:

```text
91 x 3 = 273
```

To make the cluster total 369, the remaining pair must have this sum:

```text
correction-pair sum = 369 - n - 273 = 96 - n
```

Thus the correction-pair sums run once each from 87 to 95.

| center | correction-pair sum |
|---:|---:|
| 9 | 87 |
| 8 | 88 |
| 7 | 89 |
| 6 | 90 |
| 5 | 91 |
| 4 | 92 |
| 3 | 93 |
| 2 | 94 |
| 1 | 95 |

This table is the core of the construction. The different center values are exactly cancelled by the different correction-pair sums, so all nine clusters total 369.

## Verification of the Current Diagram

The arrangement encoded in `visualize.py` verifies as follows.

| center | correction pair | correction sum | surrounding sum | total |
|---:|---:|---:|---:|---:|
| 8 | 46 + 42 | 88 | 361 | 369 |
| 1 | 54 + 41 | 95 | 368 | 369 |
| 6 | 47 + 43 | 90 | 363 | 369 |
| 3 | 53 + 40 | 93 | 366 | 369 |
| 5 | 52 + 39 | 91 | 364 | 369 |
| 7 | 51 + 38 | 89 | 362 | 369 |
| 4 | 48 + 44 | 92 | 365 | 369 |
| 9 | 50 + 37 | 87 | 360 | 369 |
| 2 | 49 + 45 | 94 | 367 | 369 |

Each cluster contains one correction pair and three ordinary 91 complement pairs. For example, the center-8 cluster is:

```text
17 + 74 = 91
35 + 56 = 91
26 + 65 = 91
46 + 42 = 88

8 + 91 + 91 + 91 + 88 = 369
```

The center-1 cluster is:

```text
10 + 81 = 91
28 + 63 = 91
19 + 72 = 91
54 + 41 = 95

1 + 91 + 91 + 91 + 95 = 369
```

## Generation Formula

In the current arrangement, the three ordinary 91 complement pairs for a center value `n` follow this form:

```text
(n + 9)  + (82 - n) = 91
(n + 27) + (64 - n) = 91
(n + 18) + (73 - n) = 91
```

The remaining pair is placed so that its sum is `96 - n`. These correction pairs assign the sums 87, 88, ..., 95 exactly once across centers 9 through 1.

## Interpretation

Nakseo Nine-Nine Diagram is not merely a diagram whose octagonal surrounding sums happen to match. Because the Lo Shu center numbers are different, one pair in each surrounding octagon is designed to compensate for the center value.

In short:

```text
each center cluster = three 91 complement pairs + one center-correction pair
correction-pair sum = 96 - center
center + eight surrounding numbers = 369
```

Nakseo Nine-Nine Diagram is therefore an expanded Lo Shu magic square that partitions all numbers from 1 to 81 into nine clusters of 369. Its construction is explained by combining 91 complement pairs with the correction-pair sequence 87 through 95.

## Reproducible Script

`analyze_nakseo_gugudo.py` verifies the structure from data.

```bash
python3 analyze_nakseo_gugudo.py
```

The script checks:

- whether 1 through 81 are used exactly once
- whether every center cluster totals 369
- whether every cluster has three 91 complement pairs and one `96 - center` correction pair
- whether the Lo Shu center square has row, column, and diagonal sums of 15


## 7. Large Hexagonal-Grid Family

### Nakseo Hexagonal Diagram

### 洛書六觚圖

![Nakseo Hexagonal Diagram](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/graphs/english/06-nakseo-yukgodo/output/constructive_nakseo_yukgodo.png)

* **Numbers used**: 1–270, comprising 270 distinct numbers.

* **Structure and arrangement**: A regular hexagonal grid with ten cells along each side. The complete grid contains 271 cells, but the center is left empty according to the principle of **leaving one void** (*heoyil*, 虛一), producing 270 occupied cells. The outermost ring contains 54 cells, and the central horizontal line (*junggo*, 中觚) contains 19 cells.

* **Mathematical properties and invariants**:

  * **Sum of diametrically opposite complementary pairs**: Two values in centrally opposite positions always sum to **271**. All 135 pairs satisfy this condition exactly.

  * **Sum of ring k**: The sum of the k-th concentric ring, for k = 1, …, 9, is

        813k.

    The ring sums are therefore 813, 1626, and so forth, up to 7317.

  * **Sums of the six outer sides**: Each of the six outer boundary sides of the regular hexagon sums to **1355**.

  * **Sums of the six sectors**: When the hexagon is divided into six sectors of 45 cells each, their sums are either **6097 or 6098**:

        6097, 6098, 6098, 6098, 6097, 6097.

  * **Sums of the six rays**: The six rays extending outward from the center, each containing nine cells, sum to either **1219 or 1220**.

  * **Three-axis or central-line sums**: The sums of the three axes passing through the hexagon are all exactly **2439**.

  * **Sum of the six corner values**: The six values at the outer vertices structurally sum to

        813 = 3 × 271.

* **Significance and analysis**: This is a distinctive large-scale hexagonal-grid diagram recorded by Choi Seok-jeong in *Gusuryak*. Modern combinatorial-search methods, including simulated annealing, have demonstrated that multiple exact reconstructions satisfying all conditions exist. The diagram also obeys a theorem concerning the symmetry of diametrically opposed residue classes modulo 5, which generalizes to arbitrary modulus (N).

The reconstruction results of [Choi Seok-jeong](Choi-Seok-jeong)'s solution search procedure via $v = 6t \pmod{271}$ noted in the original annotations and calculation traces are as follows:

### Generation Procedure

#### Parameter Definitions

* **Total Space Size**: N = 270
* **Modulo Prime**: p = 271 (Criterion for modular arithmetic)
* **Generator**: g = 6
* **Cyclic Index**: t ∈ {1, 2, 3, …, 270}

#### Value Calculation Formula

The mapped value v(t) corresponding to each cyclic step t is determined in O(1) time complexity by the following number-theoretic linear congruence:

```
v(t) = (6 × t) mod 271
```

* When t = 1: v(1) = 6 mod 271 = 6
* When t = 2: v(2) = 12 mod 271 = 12
* When t = 45: v(45) = 270 mod 271 = 270
* When t = 46: v(46) = 276 mod 271 = 5

#### Grid Coordinate Mapping Mechanism

The calculated value v(t) is sequentially matched to grid coordinates (x, y) along the spatial cycle trajectory.

* Grid Range: Uses 270 cells within the integer coordinates (x, y) ∈ [-9, 9] × [-9, 9], excluding the origin (0,0) and unused empty cells
* Spatial Continuity: During the index transition t → t+1, the coordinate (x, y) moves continuously along a topologically symmetric path

#### Verification and Data Validation Conditions

The generated total sequence satisfies the **verification condition 504**, which is the complement symmetry condition presented in the original text.

* **Origin-Symmetric Complement Relation**:

  ```
  v(x, y) + v(-x, -y) = 271
  ```

* **Establishment of Verification Constant**: Preserves the regional sum verification value of **504** by combining the symmetric pair sum of 271 with the multiplier 6 and an offset.

| Index (t) | Generation Formula | Mapped Value (v) | Remarks |
| ---: | :--- | ---: | :--- |
| 1 | (6 × 1) mod 271 | 6 | Initial generated value |
| 2 | (6 × 2) mod 271 | 12 | Calculation of multiples of 6 |
| … | … | … | 1:1 bijective mapping via cyclic group ℤ₂₇₁ˣ generation |
| 270 | (6 × 270) mod 271 | 265 | Final mapped value |

---

## 8. Summary and Similarities Between the Families

The diagrams in *Gusuryak* begin with structures related to conventional square-grid magic squares but gradually develop into increasingly complex topological systems through shared elements between adjacent regions and Five Phases, or modulo-5, classification.

1. **Star-shaped family**: The Diagram Using Five Standard Numbers, with two five-element axes; the Diagram Using Seven Counting Stalks, with three seven-element axes; and the Diagram Using Nine Upper Images, with four nine-element axes, share a common mathematical pattern. Each is constructed on a tree-like graph with a shared center and balances both the sums of its axes and the sums of its concentric rings.

2. **Shared-vertex family**: The Diagram Using Six Double Principles, consisting of four groups, and the Diagram Using Eight Odd Counting Stalks, consisting of four octagons, use shared vertices between neighboring groups as hinges through which globally equal group sums are achieved.

3. **Complementary-coupling family**: Zhuge Liang’s Eight Formations Diagram, also called the Diagram Using Eight Central Trigrams, and the Diagram Using Nine Marquis Stalks arrange complementary pairs of numbers from the range 1, …, N in symmetric directions. These structures maintain stable partial sums through large-scale complementary coupling.

4. **Error reconstruction**: Diagrams damaged by engraving or transcription errors in historical editions, including the Nakseo Seven-Nine Diagram and the Eight Formations Diagram, have been completely reconstructed through modern combinatorics and mixed-integer linear programming. The resulting minimal corrections preserve the symmetry and numerical invariants of the original diagrams.