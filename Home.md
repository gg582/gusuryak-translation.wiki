## Welcome to the gusuryak-translation wiki!

### 한국어

이 저장소는 최석정의 구수략 중 정 편, 그 중에도 하낙변수(河洛變數)를 번역하고 공부합니다.

구수략이라는 책은 얼핏 보기에는 신비주의나 수비학을 연상시키는 단어들을 사용합니다. 많은 연구자들은 이 서적을 보에티우스의 서적과 비교하거나, '좋은 수와 나쁜 수'를 이야기하고자 하는 역술 서적과 비교합니다. 하지만, 막상 서술된 것을 보면 실리적이기 짝이 없습니다. 이 책은 어떤 수가 불길하거나 길한 것을 말하고자 하지 않습니다. 대표적으로 오행에 대한 서술은 아래와 같습니다.

| 오행 | 실체 |
| --  | --  |
| 물   | N (mod 5) === 1, 물={1, 6, 11, ...} |
| 불   | N (mod 5) === 2 불={2, 7, 12, ...}  |
| 나무  | N (mod 5) === 3 나무={3, 8, 13, ...} |
| 쇠   | N (mod 5) === 4 쇠={4, 9, 14, ...} |
| 흙   | N (mod 5) === 0 흙={5, 10, 15, ...} |

물론, 굳이 흙을 나누어 떨어지는 대상으로 삼은 것이나, 불과 나무가 만나면 흙이 되고, 쇠와 물이 만나도 흙이 되는 등 수비학의 '냄새'는 납니다.
그러나 저자는 무엇이 길하고 불길한지를 하낙변수 편에서 딱히 서술하지 않았고, 심지어 수많은 그래프들은 수비학적으로는 **불길합니다.**

또한, 모든 서술은 아래와 같은 순서의 반복입니다.

첫째로, 그래프 내지는 격자를 줍니다.

둘째로, 반드시 지켜야 하는 제약 조건과 검산값을 줍니다.

셋째로, 특이한 성질을 띠면 이름을 붙이고 주석을 답니다.

이런 순서만 하낙변수 페이지에서 지루하게 반복합니다.

솔직히 갑, 을, 병에 해당하는 페이지는 중고등학교 수학 범위, 그리고 가우스 소거법과 연립방정식의 선형대수 냄새가 나는 풀이들을 서술하기 때문에, Linear Algebra Textbook 5th Edition을 읽은 저의 경우 국립중앙도서관에서 기존 번역서를 훑었습니다. 앞부분의 원서가 선언문이나 철학서 성격이 있었는지는 잘 모르겠지만, 정 편에서의 서술 방식은 제약 조건 그래프를 진지하게 연구하려고 하는 사람의 말투에 가까웠습니다.

**그리고, 모든 문장은 그대로 파이썬 코드로 재해석하였을 때 문제없이 실행되었으며, 그래프의 오기를 파이썬으로 재해석한 주석이 잡아내고 정정하는 기막힌 모습을 여러 번 보았습니다.**

당신이 주역을 읽는다고 해서, 그것을 코드로 변환할 수 없습니다. 하지만 이 책은 철저하게 연산과 제약에 대한 이야기를 하였습니다.

최석정이 하고자 하는 이야기는 "이것을 걸면 복이 들어온다"던가 "이것이 마귀를 쫓는다"가 아니었다고 저는 꽤 확신합니다.

오히려, 최석정은 읽는 사람이 어느 나라 사람이든간에 자기 연구를 읽고 수학의 기초를 탄탄하게 익히기를 바랐을 것입니다.

개인적으로는 이 서적을 읽기 가장 좋은 시점을 **이산수학, 선형대수학, 네트워크 이론서를 읽은 직후**라고 생각합니다.

### English

This repository translates and studies the *Jeong* section of Choi Seok-jeong’s *Gusuryak*, with a particular focus on the *Hanak Byeonsu* (河洛變數) section.

At first glance, the *Gusuryak* uses terminology that may evoke mysticism or numerology. Many researchers have compared it to the works of Boethius or to divination texts concerned with “good numbers and bad numbers.” In practice, however, its actual contents are strikingly pragmatic. The book does not attempt to explain which numbers are auspicious or inauspicious. A representative example is its treatment of the Five Phases:

| Five Phase | Actual Meaning |
| -- | -- |
| Water | `N (mod 5) === 1`, Water = {1, 6, 11, ...} |
| Fire | `N (mod 5) === 2`, Fire = {2, 7, 12, ...} |
| Wood | `N (mod 5) === 3`, Wood = {3, 8, 13, ...} |
| Metal | `N (mod 5) === 4`, Metal = {4, 9, 14, ...} |
| Earth | `N (mod 5) === 0`, Earth = {5, 10, 15, ...} |

Admittedly, there is still a certain numerological “smell” to the system. Earth is assigned to numbers divisible by five, and combinations such as Fire with Wood or Metal with Water are said to produce Earth.

Nevertheless, the author does not explicitly discuss what is auspicious or inauspicious in the *Hanak Byeonsu* section. In fact, many of its graphs would be considered **inauspicious** from a numerological perspective.

Moreover, every discussion follows the same recurring sequence.

First, a graph or grid is presented.

Second, the required constraints and verification values are given.

Third, if the structure has an unusual property, it is named and annotated.

This sequence is repeated monotonously throughout the *Hanak Byeonsu* pages.

To be frank, the sections corresponding to *Gap*, *Eul*, and *Byeong* mostly cover material within the range of secondary-school mathematics, together with solutions that resemble Gaussian elimination and systems of linear equations. Since I had already read the fifth edition of a linear algebra textbook, I only skimmed the existing translation at the National Library of Korea. I do not know whether the earlier sections of the original work had the character of a manifesto or philosophical treatise, but the writing style of the *Jeong* section is much closer to that of someone seriously investigating constraint graphs.

**More importantly, every sentence could be reinterpreted directly as Python code and executed without difficulty. On several occasions, annotations reconstructed in Python detected and corrected apparent errors in the original diagrams with remarkable precision.**

Reading the *I Ching* does not mean that you can convert it into code. This book, however, is thoroughly concerned with computation and constraints.

I am fairly certain that Choi Seok-jeong was not trying to say, “Hang this object and good fortune will come,” or “This will drive away evil spirits.”

Rather, he likely hoped that readers, regardless of their country of origin, would study his work and build a solid foundation in mathematics.

Personally, I believe the best time to read this book is **immediately after studying discrete mathematics, linear algebra, and network theory**.