## 數原苐一 The Origin of Numbers: Chapter 1

數生於道原者數之本也所以本始而生數者也
物必有本故數原為首

Numbers are born from the Way (道). "Origin" (原) is the root of numbers — that which serves as the beginning and gives birth to numbers.
All things must have a root; therefore the Origin of Numbers (數原) is placed first.

This is best read together with the interpretive chapter on the numbers of the River Map (河圖) and the Luo Writing (洛書) found in the Jeong (正) section of the Gusuryak.
In the commentary that follows, the River Map and the Luo Writing appear; the diagrams are based on the traditional River Map diagram and the Luo Writing magic square.

```
        7
        |
        2
        |
        5
        |
8 - 3 - 5 - 4 - 9
        |
        5 
        |
        1
        |
        6
```

Let us rewrite this as equations.

5 + 2 = 7 (top)
∴ 7 - 2 = 5

5 + 3 = 8 (left)
∴ 8 - 3 = 5

5 + 4 = 9 (right)
∴ 9 - 4 = 5
5 + 1 = 6 (bottom)
∴ 6 - 1 = 5

The number 5 appears three times, and apart from 5, each of the numbers from 1 to 9 is used exactly once.
This can be regarded as a foundational diagram explaining the decimal number system through the correspondence between the numbers 1 to 9 and the central number 5.

The Jeong section of the Gusuryak presents an explanation of this, and Choi Seok-jeong's interpretation is quite original.

First, one constructs a triangular lattice whose side has 10 cells.

Having done this, one decomposes every number from 1 to 10 into a sum of 1s.

```
1 = 1 (odd)
1 + 1 = 2 (even)
1 + 1 + 1 = 3 (odd)
1 + 1 + 1 + 1 = 4 (even)
1 + 1 + 1 + 1 + 1 = 5 (odd)
1 + 1 + 1 + 1 + 1 + 1 = 6 (even)
1 + 1 + 1 + 1 + 1 + 1 + 1 = 7 (odd)
1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = 8 (even)
1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = 9 (odd)
1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = 10 (even)
```

In the original text, odd numbers are called Heavenly numbers (天數, cheonsu) and even numbers are called Earthly numbers (地數, jisu).

The following annotations are attached:

天數一三五七九
The Heavenly numbers are {1, 3, 5, 7, 9}.
地數二四六八十
The Earthly numbers are {2, 4, 6, 8, 10}.

積五十五
The sum of all these numbers is 55.

法曰併上下數共一十一
If the upper and lower numbers are paired side by side, each pair makes 11.

以位數十乘之得一百一十半之得五十五是天地之數

By this, multiplying 11 — the sum of the two end numbers — by 10, the count of the numbers, and then halving the result, one obtains 55.
Transcribing this into Python code gives the following:

```python3
first = 1
last = 10
count = 10

total = (first + last) * count // 2

assert total == 55
print(total)
```

與即四象變數中遍承之法
This is the same as the "universal pairing" (遍承) method within the Changing Numbers of the Four Images (四象變數).

```
十一
九二
八三
七四
六五

化裁五格各得一十一數
```

Transforming and arranging (化裁, hwajae) them, the five cells each obtain the number 11.

10 1
9  2
8  3
7  4
6  5



```
10 + 1 = 11
 9 + 2 = 11
 8 + 3 = 11
 7 + 4 = 11
 6 + 5 = 11
```

*This part calls for interpretation. In the Gusuryak, the four arithmetic operations are written as ga, gam, seung, je (加減乘除: add, subtract, multiply/pair, divide), and there is a convention by which a grand total is written as jeok (積) and a partial sum as gakdeuk (各得). Here, however, the text says only "transform and arrange" (化裁) and merely lists the numbers. This admits of several interpretations. One interpretation: when writing 11 — the sum of 10, the first number in the decimal system that gains an extra digit, and 1, the smallest natural number in the decimal system — its foundation is that there is one unit in the tens place and one unit in the ones place, so the two places are set side by side. From this viewpoint, one cannot rule out an approach in which, even when 4 and 7 are added in this way, a 10 is completed to form the numbers of the River Map, while a 1 remains to make 11, so that the two digits come to occupy separate places. A second interpretation is a literary one, reading it as a philosophical symbol of Heaven and Earth meeting. A third interpretation is that it is simply a quotation with no particular meaning. The first interpretation reads naturally in the context of the Gusuryak before and after this passage, but the evidence for it is thin. The second interpretation is the most traditional, yet this is a mathematical treatise, not a philosophical one. The third interpretation is unlikely, given the publishing economics of an era when woodblock printing was expensive. The author's intent cannot be settled, and attempting to reconstruct the thinking of a scholar long gone from this world is liable to be inaccurate. Personally, I strongly advocate the first interpretation, but please judge for yourself after looking at the original text and the context that follows.*


Judging from the calculation that follows, the character 併 here most likely means pairing the numbers at the two ends together and summing them.

After this sentence, the 3x3 Luo Writing magic square appears.

4 9 2

3 5 7

8 1 6

(Rows)
4 + 9 + 2 = 15

3 + 5 + 7 = 15

8 + 1 + 6 = 15

(Columns)
4 + 3 + 8 = 15

9 + 5 + 1 = 15

2 + 7 + 6 = 15

(Diagonals)

4 + 6 + 5 = 15

2 + 5 + 8 = 15

(10 - 2) = 8

(10 - 8) = 2

(10 - 6) = 4

(10 - 4) = 6

8 and 2, and 4 and 6, are complementary pairs (with respect to 10), and they are located at antipodal points on the 3x3 plane.

Since there are two complementary pairs of 10, the sum of the four corners is naturally 20.

4 + 8 + 2 + 6 = 20 (the four corners)



易大傳曰天一地二天三地四天五地六天七地八天九地十
The Great Commentary (大傳) of the I Ching (易) says:
Heaven is 1, Earth is 2,
Heaven is 3, Earth is 4,
Heaven is 5, Earth is 6,
Heaven is 7, Earth is 8,
Heaven is 9, Earth is 10.

此即河圖之數也
These are none other than the numbers of the River Map (河圖).

```
S1 = {1,3,5,7,9}
S2 = {2,4,6,8,10}
```

尙書洪範傳曰初一次二次三次四次五次六次七次八次九
The Commentary on the "Great Plan" (洪範) of the Book of Documents (尙書, Shangshu) says: there is the first one, then the second, the third, the fourth, the fifth, the sixth, the seventh, the eighth, and the ninth.

```
S₀ = 1
Sₙ = Sₙ₋₁ + 1  (1 ≤ n ≤ 8)
∴ S = {S₀, S₁, ..., S₈} = {1, 2, ..., 9}
```

此即洛書之數也
These are the numbers of the Luo Writing (洛書).

河圖為體故始於一而終於十
The River Map is the substance (體), so it begins at 1 and ends at 10.
```
S₀ = 1
Sₙ = Sₙ₋₁ + 1  (1 ≤ n ≤ 9)
∴ S = {S₀, S₁, ..., S₉} = {1, 2, ..., 10}
```

洛書為用故去其十
The Luo Writing is the function (用), so it discards the 10

止於九數之大原出於次郃
and stops at nine. The great origin of numbers comes from combining them in sequence.

*This passage admits of several interpretations. It could be read as mere numerology or in a magical sense, but I append my own interpretation here.*

In the decimal system, the numbers 1 through 9 do not carry over into a new digit, but from 10 onward the digit is advanced. Thus, fundamentally, to express 1+9 one must add a digit and write it as 10. The ancient form of the character for 10 is sometimes written as a tied knot, or as an interlacing of warp and weft threads. Its exact origin is hard to determine, but when calculating with counting rods (算, san), 1 is written as a horizontal bar and 10 as a vertical bar. It is difficult to know whether this convention is related to the ancient character, yet one cannot simply dismiss as coincidence the fact that in the present day it is written in the shape of 十, with one 1 overlaid on another. The rule of the Luo Writing and the River Map is the principle of a pair: discard one from ten and you have nine; add one to nine and it becomes ten.

子曰大衍之數其算法之原乎

Confucius said: "The numbers of the Great Expansion (大衍) — are they not the very origin of the methods of calculation!"
*Confucius was a philosopher born in 551 BC, while the Dayan method (大衍術) first appears in the Sunzi Suanjing (孫子算經), which was compiled between the 3rd and 5th centuries AD. It is therefore far more likely that the Dayan method (the Chinese Remainder Theorem) was inspired by, or named in analogy to, Confucius's "Great Expansion," rather than that Confucius knew the Dayan method itself. In the 17th–18th centuries, when the author was active, more philosophical and mathematical texts survived than do today, and since not all ancient documents of the Spring and Autumn period are extant, it is hard to know which sources and which editions of the classics Choi Seok-jeong used for cross-verification. If new bamboo slips are excavated, the verdict on whether Confucius's mention of the Great Expansion refers to number theory could be overturned. This is a domain for philosophers working in classical Chinese studies, or for the Confucian philosophers of the surviving academies, to judge and research. As someone working in computing, I lack the insight to presume to judge the intent of the greatest scholar-official of the time — the Chief State Councillor — and to engage in textual controversy.*

The Dayan method, named after the "Great Expansion" in this passage, is a method whose name is known across East and West, past and present, and its substance is as follows.

x ≡ rᵢ (mod mᵢ)  (i = 1, 2, ..., n, where the mᵢ are pairwise coprime)

Under this condition, the method finds the smallest non-negative residue solution x with respect to M = m₁ × m₂ × ... × mₙ.

That is, one computes M = ∏ᵢ₌₁ⁿ mᵢ = m₁ × m₂ × ... × mₙ.

One then finds the value obtained by dividing this total product M by each modulus mᵢ.

Mᵢ = M / mᵢ

zᵢ ≡ Mᵢ⁻¹ (mod mᵢ)

In East Asian mathematics (Qin Jiushao's Dayan method), M is called the "expansion mother" (衍母, yeonmo), Mᵢ the "expansion number" (衍數, yeonsu), and zᵢ the "multiplying rate" (乘率, seungnyul).

One applies the Dayan search-for-one method (大衍求一術, Daeyeon gu'il-sul).

The solutions are then combined as x ≡ r₁M₁z₁ + r₂M₂z₂ + ... + rₙMₙzₙ  (mod M).

Completing all of this is the Dayan method; in modern terms, it is the Chinese Remainder Theorem.

```python
def crt(r_list, m_list):
    M = 1
    for m in m_list:
        M *= m

    M_list = [M // m for m in m_list]

    z_list = [pow(M_i, -1, m) for M_i, m in zip(M_list, m_list)]

    X = sum(r * M_i * z for r, M_i, z in zip(r_list, M_list, z_list))

    return X % M
```

It stands to reason that crt([2,3,2],[3,5,7]) yields 23.
子曰易有太極是生兩儀兩生象又曰參天兩地而倚數按太極者一也
一生二也二生三參兩而數立矣

Confucius said: "In the I Ching there is the Supreme Ultimate (太極, taegeuk); it gives birth to the Two Modes (兩儀, yang'i), and the Two Modes give birth to the Four Images."
He also said: "Three for Heaven, two for Earth — taking counsel of the two, one relies upon them to establish numbers." Upon examination, the Supreme Ultimate is 1. 1 gives birth to 2. 2 gives birth to 3. Three and two — thus are numbers established.

The interpretation of this is ambiguous, but a somewhat easier explanation is also possible.

I would like to add the following explanation.

Here, "Heavenly numbers" is synonymous with odd numbers, and "Earthly numbers" is synonymous with even numbers.
3 is the smallest prime among the odd numbers; 2 is the unique and smallest prime among the even numbers.

In fact, however, the original text speaks of "relying upon 2 and 3."
Let us now examine whether every integer can be expressed as an integer-coefficient linear combination of 2 and 3.

1 = 3 − 2

2 = 2

3 = 3

If n is even, then n = 2q for some integer q.
If n is odd, then n = 2q + 3 for some integer q.

Therefore, since gcd(2, 3) = 1, every integer is expressed as an integer-coefficient linear combination of 2 and 3.

2ℤ + 3ℤ = ℤ

This is not a definitive translation of 「參天兩地而倚數」 ("Three for Heaven, two for Earth, and thereby relying on numbers"), but a modern number-theoretic extension constructed from that phrase.

邵子曰太一者數之始也
Master Shao (邵子, Shao Yong) said: "The Supreme One (太一, tae'il) is the beginning of numbers."

*Here, the Supreme One can be regarded as a concept in image-number learning (象數學) referring to the One, or to the first principle of number. However, since the Supreme One is the first principle while the Supreme Ultimate gives birth to the Two Modes, one cannot carelessly claim that the Supreme One and the Supreme Ultimate are the same.*

太極者道之極也其此之謂乎
The Supreme Ultimate is the utmost of the Way — is this not what is meant?

This passage shows the viewpoint in traditional image-number learning that sets the One as the beginning of numbers. Yet this alone does not warrant the conclusion that the mathematics of that time lacked the concept of zero (零) or of an empty place. Placing 1 at the head in the generative sequence of numbers must be distinguished from the problem of handling zero values in calculation.


## 數名苐二 — The Names of Numbers: Chapter 2

名者數之紀也所以稽實而辨數者也
A name is the guiding thread of numbers; it is the means by which actual quantities are reckoned and numbers distinguished.

有物有期有名矣故數名次之十而止
Things have fixed limits, hence they have names, and the names of numbers divide their sequence by tens.

故數名次之數一十百千萬也
Therefore the names of the numbers forming the sequence are one (一), ten (十), hundred (百), thousand (千), and ten thousand (萬).

所以算事物順性命之理也
This is for reckoning the quantities of things and for following the principle of nature and destiny (性命).

傳曰先其算命本起於黃鍾之數
A commentary says, "First calculate their number and name." The root begins with the number of the Yellow Bell (黃鍾).

一而三之三三積之歷十二辰之數
十有七萬七千一百四十七
Starting from 1, triple it, and keep multiplying by 3 again and again until reaching the number corresponding to the twelve Earthly Branches (十二辰): it becomes 177,147.

紀於一協於十長於百大於千衍於萬而五數備矣
Taking its thread from one, harmonizing at ten, growing at a hundred, becoming great at a thousand, and unfolding at ten thousand — thus the five numbers are complete.

夫推歷生律制器 規圜矩方 權重衡平 準繩嘉量 探賾索隱 鉤深致遠 莫不用焉
Indeed, in projecting the calendar and generating the pitch pipes, and in making vessels; in using the compass to draw circles and the carpenter's square to form rectangles; in fixing weights with the counterpoise and balancing with the beam; in using the water-level and the ink-line and finely adjusted standard measures; in probing the abstruse and seeking out the hidden, in drawing up the deep and reaching the far — there is nothing in which arithmetic is not used.

度長短者不失毫釐 量多少者不失圭撮 權輕重者不失黍累
In measuring long and short, they err not by so much as a hao (毫) or li (釐); in measuring much and little, not by a gui (圭) or cuo (撮); in weighing light and heavy, not by a millet grain (黍) or lei (累).

度起於忽蠺吐之絲 忽為毫 十忽為絲 十絲為毫 十毫為釐 十釐為分 十分為寸 十寸為尺 十尺為丈 十丈為引 五尺為步 或六尺
The units of length begin with the hol (忽). A single filament of silk spat out by a silkworm is called a hol; ten hol are gathered to make one sa (絲), and ten sa are gathered to make one ho (毫). Ten ho make 1 ri (釐), 10 ri make 1 bun (分), 10 bun make 1 chon (寸), 10 chon make 1 chi (尺), 10 chi make 1 jang (丈), and 10 jang make 1 in (引). Five chi are taken as 1 bo (步), though in some cases six chi are taken as 1 bo.

八尺曰尋 倍尋曰常端法五丈或四丈 匹法三丈二或二丈四東俗匹法四丈或三丈五 中國畒法

Eight chi are called a sim (尋), and twice a sim is called a sang (常). The rule for the dan (端) is 5 jang or 4 jang, and the rule for the pil (匹) is 3 jang 2 chi or 2 jang 4 chi. Our country's customary pil rule (東俗匹法) is 4 jang or 3 jang 5 chi, and

中國𤱈法二百四十歩里法三百六十歩或三百歩
the Chinese mu (畝) rule takes 240 bo as 1 mu, while the li (里) rule takes 360 bo or 300 bo as 1 li.

東俗田一萬尺為結百尺為負十尺為束一尺為把田尺見大典
In our country's custom of land measurement, 10,000 square chi are taken as 1 gyeol (結), 100 square chi as 1 bu (負), 10 square chi as 1 sok (束), and 1 square chi as 1 pa (把); the field chi (田尺) appears in the "Gyeongguk Daejeon" (大典).

量起於圭六粒之粟十圭為撮十撮為抄十抄為勺十勺為合
Volume (量) begins with the gyu (圭), which is the amount of six grains of foxtail millet (粟). Ten gyu make 1 chwal (撮), 10 chwal make 1 cho (抄), 10 cho make 1 jak (勺), and 10 jak make 1 hap (合).

黄鍾之實千二百黍實其龠両龠為合十合為升十升為斗十斗為斛又謂之石
The actual capacity of the Yellow Bell pipe is such that 1,200 grains of millet (黍) fill its one yak (龠); two yak make 1 hap (合), 10 hap make 1 seung (升), 10 seung make 1 du (斗), and 10 du make 1 gok (斛), which is also called a seok (石).

古有豆區釜鍾庾秉今比日不用東俗以十五斗為石
In antiquity there were the du (豆), gu (區), bu (釜), jong (鍾), yu (庾), and byeong (秉), but these are no longer used nowadays; in our country's custom, 15 du are taken as 1 seok.

𢖍起於黍一粒之粟
The balance (權衡) begins with a millet grain (黍) the size of one grain of foxtail millet (粟).

千黍為絫
One thousand millet grains make 1 ryu (絫),

十絫為銖
and ten ryu make 1 su (銖),

八銖為錙
while eight su make 1 chi (錙).

六銖為分
Six su make 1 bun (分),

四分為両
and four bun make 1 ryang (兩).

黄鍾之實千二百黍
The substance of the Yellow Bell (黃鍾) pipe is 1,200 millet grains,

其重十二銖
and its weight is 12 su.

両之為両
Doubling this makes 1 ryang.

十六両為斤
Sixteen ryang make 1 geun (斤),

即三百八十四銖
that is, 384 su.

三十斤為鈞
Thirty geun make 1 gyun (鈞),

四鈞為石
and four gyun make 1 seok (石).

後世両下有錢分整里毫不用銖絫
In later ages, below the ryang (兩) there are the jeon (錢), bun (分), ri (釐), and ho (毫), so the su (銖) and ryu (絫) are not used.

十五斤為一穪
Fifteen geun are called 1 ching (稱),

二百斤為引
and 200 geun are called 1 in (引).

錢鈔千文為母貟
For paper money and copper coins, one thousand mun (文) make 1 gwan (貫),

五貫為錠
and five gwan (貫) are called 1 jeong (錠).

東俗一百斤為一稱
In the custom of the Eastern Country (Joseon), 100 geun are called 1 ching,

小錢四百為両
400 mun of small coin are called 1 ryang,

大鎬一百為両
and 100 mun of large ho coin are called 1 ryang;

千文為錢
1,000 mun are called 1 jeon (錢).

錢鈔附見于此
The units of paper money and copper coins are appended here.

度以尺為君有匹則匹為君
For length (度), the chi (尺) is taken as the sovereign (君), but when there is a pil (匹), the pil is taken as the sovereign;

量以石為君無石則斗為君
for volume (量), the seok (石) is taken as the sovereign, but when there is no seok, the du (斗) is taken as the sovereign;

權𢖍以両為君有斤則斤為君
and for weight (權衡), the ryang (兩) is taken as the sovereign, but when there is a geun (斤), the geun is taken as the sovereign.

君煮成數之主
The sovereign becomes the master of the complete number (成數).

一千百千萬是謂正數
One, ten, hundred, thousand, and ten thousand are called the regular numbers (正數),

億延京域科穰溝澗正載是謂大數
and eok (億), jo (兆/延), gyeong (京), hae (垓/域), ja (秭/科), yang (穰), gu (溝), gan (澗), jeong (正), and jae (載) are called the great numbers (大數),

分啓厘毫絲忽㣲纎沙塵竢側漠是謂小數
while bun (分), ri (厘), ho (毫), sa (絲), hol (忽), mi (微), seom (纖), sa (沙), jin (塵), ae (埃), myo (渺), and mak (漠) are called the small numbers (小數).

大數之上推之至於無極
Extending upward from the great numbers, one reaches the limitless (無極),

小數之下推之入於無倫
and extending downward from the small numbers, one enters the incomparable (無倫).

此聖人所謂語大莫能載語小莫䏻志者毁
This is what the sage meant when he said, "Speak of the great, and nothing in the world can contain it; speak of the small, and nothing in the world can split it" (Doctrine of the Mean).

## Commentary

### Powers of 3

3 to the 0th power is ja (子).
3 to the 1st power is chuk (丑).
3 to the 2nd power is in (寅).
3 to the 3rd power is myo (卯).
3 to the 4th power is jin (辰).
3 to the 5th power is sa (巳).
3 to the 6th power is o (午).
3 to the 7th power is mi (未).
3 to the 8th power is sin (申).
3 to the 9th power is yu (酉).
3 to the 10th power is sul (戌).
3 to the 11th power is hae (亥).

Here, each position of the twelve jin (辰) is matched to consecutive powers of 3 starting from 1, and the final value is 3¹¹ = 177,147.

### The Powers of Ten

This is discussed again in the Gusuryak's Suwi Je-sam (數位第三, Chapter 3: The Place-Value Expression of Numbers).

The units place is     一.
The tens place is      十.
The hundreds place is  百.
The thousands place is 千.
The ten-thousands place is 萬.
*From here on, the scale ascends in units of 10 to the fourth power, reusing 1 through 1,000.*
The 100,000,000 place is 億.
The 1,000,000,000,000 place is 兆.
The 10,000,000,000,000,000 place is 京.
The 100,000,000,000,000,000,000 place is 垓.
The 10^24 place is 秭.
Beyond these there are 穰, 溝, 澗, 正, 載, and 極.

Beyond those there are Ganges-sand (恒河沙), asaṃkhya (阿僧祇), nayuta (那由他), the inconceivable (不可思議), and the immeasurable great number (無量大數).

These are sometimes written together with decimal points, but fractions approximating the value are mostly used.

Very small quantities — the decimal places — are as follows.

0.1 is 分.
0.01 is 釐.
0.001 is 毫.
0.0001 is 絲.

After this, decreasing steadily by powers of 10⁻¹, there are 忽, 微, 纖, 沙, 塵, 埃, 渺, 漠, 模糊, 逡巡, 須臾, 瞬息, 彈指, 剎那, 六德, 虛空, and 淸淨.

For example, 3.141592 may, for convenience, be written using the approximation 355/113 = 3.141592920353982.
However, in things like the calendar for knowing the heavens, it is sometimes written in a complicated way, such as 三有一分四厘一毫五絲九忽二微.

By the same principle, names are given in units of 10 for length, grain, and so on, but 5, 6, 8, and others are sometimes mixed in depending on the system of weights and measures.
Typically, even the units hap, doe, mal, and seom used in markets differ by region.
In some regions, 10 hap make 1 doe, 10 doe make 1 mal, and 15 mal make 1 seom; they do not always follow the formula.

This shows that in measuring numbers, the units and their usage matter.

Below I introduce the representative units taught in this book.

First, the chi (尺) of classical metrology differed according to use. Here the cloth chi (pobaek-cheok, 布帛尺) used for measuring cloth is employed, and this corresponds to 1.348 times the Yellow Bell chi (黃鍾尺).

*Eight chi are called a sim (尋), and twice a sim is called a sang (常). The rule for the dan (端) is 5 jang or 4 jang, and the rule for the pil (匹) is 3 jang 2 chi or 2 jang 4 chi. Our country's customary pil rule (東俗匹法) is 4 jang or 3 jang 5 chi, while in China the mu (畝) rule is used.*

Regrettably, modern studies have the limitation of centering on the restoration of documents and the stirring of patriotism.
We are here to learn mathematics, not culture. Following the contemporary records of the Yellow Bell chi, one could also back-calculate taking it as 343.66 mm.

However, in arithmetic it is convenient to use expressions with fractions. Using the time-honored reduced-fraction approximations handed down since the Nine Chapters on the Mathematical Art, let us call it 343 and two-thirds and move on. This is not the exact value, but it is easier to read.

343 ⅔ × 1.348

= 343 ⅔ × 1348/1000

= 1031/3 × 337/250

= (1031 × 337)/(3 × 250)

= 347447/750

= 463 197/750

Because the untidy factor of 1.348 is taken as the basis of the unit, modern conversions will be used for reference only.

If you want a cleaner calculation for an approximate value, you may use the reduced fraction 31/23, which is close to 1.348 and simple in fractional form. Had this system of units survived as a scale compatible with the SI system, perhaps a similar operation would have been performed.

343 ⅔ × 31/23

= 1031/3 × 31/23

= 31961/69

= 463 + 14/69

= 463 14/69

Thus one sim is eight chi, and one sang comes out to sixteen ja (chi).


Now let us work out the ratios between the values.

| Unit          | Ratio |
| ----          | ----  |
| chi:sim       | 1:8   |
| chi:jang      | 1:10  |
| sim:pil (24 chi) | 1:3 |
| sim:pil (32 chi) | 1:4 |
| sim:pil (40 chi) | 1:5  |
| sim:pil (35 chi) | 8:35 |

One can see how complex the system is. First, because the standard of the Yellow Bell chi is fixed by weighing the millet of a particular year, if the standard chi made of bronze wears away and is lost, it cannot be recovered. Second, if chi:sim:pil were made 1:8:24, the ratios would be easy to compute as composites of 1:8 and 1:3, but most were arranged and adjusted with international concerns in mind, so the values are very messy. Third, if the weight of millet changes greatly due to climate change, past administrative records become badly distorted, causing difficulty in calculating national income, economic indices, and the like. When this happens, the disaster of having to excavate a standard chi from hundreds of years ago arises.

This is why the SI system was created and came to be used internationally. The SI system, descended from the French metric system, can easily be restored even if the standard prototypes disappear.

### Dimension

| Corresponding unknown | Hanja   |
| -----------           | ----    |
| x                     | 正, 本數 |
| $x^2$                 | 平方    |
| $x^3$                 | 立方    |
| $x^4$                 | 三乘方  |
| $x^5$                 | 四乘方  |

Beyond this, simply keep writing N乘方.

### Units of Square Dimension

Taking 10,000 square chi as 1 gyeol (結), 100 square chi as 1 bu (負), 10 square chi as 1 sok (束), and 1 square chi as 1 pa (把) means the units proceed by $10^0$, $10^1$, $10^2$, and $10^4$.

If the base number is 10, the ratios follow 10; if the base number is 2, they follow 2; if 2 and 3 together are the base, they follow the ratio of the composite number formed from them. In this way, a standard must first be established as the model of the unit system so that it is convenient for people to read and write.


## 數位苐三 Place Value and Notation of Numbers: Chapter 3
Suwi (數位) No. 3 (The Place Value and Notation of Numbers)

位者數之溥也所以循次而正數者延有名斯有位矣故數位次之
A place (位) is the spread-out expanse of numbers. Because numbers are set in proper order by following the sequence — where there is a name, a place comes into being — place value (數位) comes next.

小數借散數紀位尺度同七寸下為小數
Small numbers (小數) borrow the scattered numbers (散數, dispersed/small-unit numbers) to record the places, the same as in linear measure (尺度); the places below 7 chon (寸) become small numbers.

借凢數紀位量𢖍
Borrowing ordinary numbers (凡數) to record the places applies to volume (量) and weight (衡).

六㣲十纎為微九毫
6 is in the mi (微) place; ten seom (纖) make one mi. (Example column: 9 ho (毫))

三忽十㣲為忽八整
3 is in the hol (忽) place; ten mi make one hol. (Example column: 8 ri, reading 整 as 釐)

五絲十忽為絲七分
5 is in the sa (絲) place; ten hol make one sa. (Example column: 7 bun (分))

九毫十絲為毫六寸
9 is in the ho (毫) place; ten sa make one ho. (Example column: 6 chon (寸))

四釐十毫為釐五尺
4 is in the ri (釐) place; ten ho make one ri. (Example column: 5 chi (尺))

二分十一為文分
2 is in the bun (分) place; ten ri make one bun.

釐為分四十
(Example column: 40)

一右即單數下細分之
The above (右) is the finer subdivision below the single-unit numbers (單數).

數列於正數單位之二百
The numbers are arrayed below the units of the whole numbers (正數).

右如尺下之寸分千二千下之升合也
The above is like the chon (寸) and bun (分) below the chi (尺), or the seung (升) and hap (合) below the du (斗).

正數紀位
The places are recorded with whole numbers (正數).

借經世萬物之數一萬
Borrowing the "number of the myriad things" from the Huangji Jingshi (皇極經世), the places are recorded.

六即單位斛量斗下為小數
6 is in the unit place; for grain volume (斛量), the places below the du (斗) become small numbers.

七十一勺
7 is in the tens place. (Example column: 1 jak (勺))

五百六合
5 is in the hundreds place. (Example column: 6 hap (合))

六千二升
6 is in the thousands place. (Example column: 2 seung (升))

一萬七斗
1 is in the ten-thousands (萬) place. (Example column: 7 du (斗))

八十即十萬位五石
8 is at 'ten', that is, the hundred-thousands place. (Example column: 5 seok (石))

九百即百萬位三十
9 is at 'hundred', that is, the millions place. (Example column: 30 seok)

八千即千萬位八百
8 is at 'thousand', that is, the ten-millions place. (Example column: 800 seok)

二萬即萬萬位四千
是為億數
2 is at 'myriad', that is, the wanwan (萬萬, myriad-myriad) place. (Example column: 4,000 seok)
This is a number of the eok order (億數).

*Reading the place digits from the top gives 289,816,576, the "number of the myriad things" of the Huangji Jingshi (17,024²); the example column reads 4,835 seok 7 du 2 seung 6 hap 1 jak.*

大數
Large Numbers (大數)

借經世元㑹之數紀位九萬
Borrowing the Yuanhui (元會) numbers of the Huangji Jingshi, the places are recorded.

六億權𢖍錢下為小數
6 is in the eok (億) place; in weights (權衡), the places below the jeon (錢, mace) become small numbers.

五十即十億位一毫
5 is at 'ten', that is, the ten-eok place. (Example column: 1 ho (毫))

四百即百億位二釐
4 is at 'hundred', that is, the hundred-eok place. (Example column: 2 ri (釐))

七千即千億位三分
7 is at 'thousand', that is, the thousand-eok place. (Example column: 3 bun (分))

○萬即萬億位四錢
○ (zero) is at 'myriad', that is, the wan-eok place. (Example column: 4 jeon (錢))

九十即十萬億位五两
9 is at 'ten', that is, the ten-wan-eok place. (Example column: 5 ryang (兩, tael))

九百即百萬億位六十
9 is at 'hundred', that is, the hundred-wan-eok place. (Example column: 60 ryang)

○即千萬億位七百
○ (zero) is in the thousand-wan-eok place. (Example column: 700 ryang)

一兆即萬萬億位 是為兆數八千
1 is at jo (兆), that is, the wanwan-eok (萬萬億) place; this is a number of the jo order. (Example column: 8,000 ryang)
*In the middle series (中數) adopted here, 1 jo is wanwan-eok, i.e. $10^{16}$, unlike the modern Korean 1 jo ($10^{12}$).*

一十即十兆位九萬
1 is at 'ten', that is, the tens-of-jo place. (Example column: 90,000 ryang)

二百即百兆位斤下帶两者用斤
2 is at 'hundred', that is, the hundreds-of-jo place; amounts that carry ryang (兩) attached below the geun (斤, catty) use the geun as the unit.

八千即千兆位下留两法詳見
筭書
8 is at 'thousand', that is, the thousands-of-jo place. The method of keeping the ryang below is set out in detail in
books of computation (筭書).

二萬即萬兆位
2 is at 'myriad', that is, the ten-thousands-of-jo place.

*Reading the place digits from the top gives 2·8·2·1·1·0·9·9·0·7·4·5·6, i.e. 28,211 jo 990 wan 7,456 eok; the weight example column reads 98,765 ryang 4 jeon 3 bun 2 ri 1 ho.*

大數有三等如言十萬曰億十億曰兆十兆曰亰此下數也如言萬萬曰億萬萬億曰垂萬萬兆曰京此中數也如言萬萬曰億億億曰兆兆兆曰京此上數也
Large numbers have three grades. To call a hundred thousand eok (億), ten eok jo (兆), and ten jo gyeong (京) is the lower series (下數). To call wanwan (萬萬) eok, wanwan-eok jo, and wanwan-jo gyeong is the middle series (中數). To call wanwan eok, eok-eok jo, and jo-jo gyeong is the upper series (上數).

下數淺短計有未周上數宏廓用無所適故今以中數紀位
The lower series is shallow and short, so that it falls short of what reckoning requires; the upper series is vast and boundless, so that it suits no practical use. Therefore we now record the places using the middle series.

先㝎位名凢筭數之位左為上而右為下左為首而右為尾生數自右而陞成數自左而降皆以滿十為率三位而㓛百五位而成萬九位而成億十七位而成兆二十工位而成京
First, fix the names of the places. In the places of rod computation (筭數), the left is upper and the right is lower; the left is the head and the right is the tail. Numbers arise by ascending from the right, and numbers are completed by descending from the left, in all cases taking the filling of ten as the rule. At three places [a number] becomes a hundred (百); at five places it becomes ten thousand (萬); at nine places it becomes eok (億); at seventeen places it becomes jo (兆); and at twenty-five places it becomes gyeong (京).

筭法莫先扵正名莫要扵㝎位苟或不審乎定位則以千為百以寸為尺者多矣傳曰差若毫釐繆千里此之謂也
In the art of computation, nothing comes before rectifying names, and nothing is more essential than fixing the places. If one is not careful in fixing the places, then many will mistake a thousand for a hundred, or a chon (寸) for a chi (尺). As the transmitted saying goes, "a difference of a hair's breadth becomes an error of a thousand li" — this is exactly what is meant.

---

## Commentary

This commentary on the units of numbers is written in connection with Chapter 2.

The arithmetic value used in the Jeong-pyeon (正編) section of the Gusuryak, 15 mal (斗) = 1 seom (石), is applied.

| Chinese passage | Interpretation and conversion | Meaning of the place | Number placement and example |
| --- | --- | --- | --- |
| 六即單位 斛量斗下為小數 | the unit place is 6 (for grain volume, units below the du are small numbers) | unit place ($10^0$) | 6 |
| 七十一勺 | the tens place is 7; example 1 jak | tens ($10^1$) | 7 (example: 1 jak = 0.001 du) |
| 五百六合 | the hundreds place is 5; example 6 hap | hundreds ($10^2$) | 5 (example: 6 hap = 0.06 du) |
| 六千二升 | the thousands place is 6; example 2 seung | thousands ($10^3$) | 6 (example: 2 seung = 0.2 du) |
| 一萬七斗 | the ten-thousands place is 1; example 7 du | ten-thousands ($10^4$) | 1 (example: 7 du) |
| 八十即十萬位五石 | the hundred-thousands place is 8; example 5 seok | hundred-thousands place ($10^5$) | 8 (example: 5 seok = 75 du) |
| 九百即百萬位三十 | the millions place is 9; example 30 | millions place ($10^6$) | 9 (example: 30 seok) |
| 八千即千萬位八百 | the ten-millions place is 8; example 800 | ten-millions place ($10^7$) | 8 (example: 800 seok) |
| 二萬即萬萬位四千 | the wanwan (eok) place is 2; example 4,000 | eok/wanwan place ($10^8$) | 2 (example: 4,000 seok) |
| 是為億數 | confirmation of reaching the eok order | final place check | eok-order designation complete |

Since the places reach the eok order, this is consistent with the phrase 是為億數 ("this is a number of the eok order").

Just as the whole-number (正數) passage takes the du (斗) as the reference unit, with seung (升), hap (合), and jak (勺) as small numbers and seok (石) and du as examples of place weights, the large-number (大數) passage sets the jeon (錢), a weight unit (權衡), as the reference unit and combines ho (毫), ri (釐), bun (分), jeon, ryang (兩), and geun (斤) with the places to develop the large numbers.

| Chinese passage | Weight unit and place correspondence | Place weight (middle-series basis) | Placed number and meaning of the place |
| --- | --- | --- | --- |
| 六億權𢖍錢下為小數 | 600 million; units below the jeon (錢) are small numbers | eok ($10^8$) | 600 million (jeon as reference unit) |
| 五十即十億位一毫 | the ten-eok place is 5; example 1 ho | ten eok ($10^9$) | 5 (example: 1 ho) |
| 四百即百億位二釐 | the hundred-eok place is 4; example 2 ri | hundred eok ($10^{10}$) | 4 (example: 2 ri) |
| 七千即千億位三分 | the thousand-eok place is 7; example 3 bun | thousand eok ($10^{11}$) | 7 (example: 3 bun) |
| ○萬即萬億位四錢 | the wan-eok place is 0; example 4 jeon | wan-eok ($10^{12}$) | 0 (example: 4 jeon) |
| 九十即十萬億位五两 | the ten-wan-eok place is 9; example 5 ryang | ten-wan-eok ($10^{13}$) | 9 (example: 5 ryang) |
| 九百即百萬億位六十 | the hundred-wan-eok place is 9; example 60 | hundred-wan-eok ($10^{14}$) | 9 (example: 60) |
| ○即千萬億位七百 | the thousand-wan-eok place is 0; example 700 | thousand-wan-eok ($10^{15}$) | 0 (example: 700) |
| 一兆即萬萬億位 是為兆數八千 | the 1 jo (wanwan-eok) place is 1; example 8,000 | jo/wanwan-eok ($10^{16}$) | 1 jo designated, example 8,000 |
| 一十即十兆位九萬 | the tens-of-jo place is 1; example 90,000 | tens of jo ($10^{17}$) | 1 (example: 90,000) |
| 二百即百兆位斤下帶两者用斤 | the hundreds-of-jo place is 2 (ryang attached below the geun is converted to geun) | hundreds of jo ($10^{18}$) | 2 (geun-conversion rule applied) |
| 八千即千兆位 | the thousands-of-jo place is 8 | thousands of jo ($10^{19}$) | 8 |
| 二萬即萬兆位 | the ten-thousands-of-jo place is 2 | ten-thousands of jo ($10^{20}$) | 2 |


### Comparison Table of the Three Grades of Large Numbers (Lower, Middle, and Upper Series)

A comparison of the three-tier structure of the lower series (下數), middle series (中數), and upper series (上數) presented in the large-number (大數) naming system, and of the mathematical expression $f(x)$ of each progression ($x$ is the unit-step index, $x = 0$: man, $x = 1$: eok, $x = 2$: jo, $x = 3$: gyeong ...), is as follows.

Category | Increase rule | Formula f(x) | man (萬) | eok (億) | jo (兆) | gyeong (京) | Remarks
-- | -- | -- | -- | -- | -- | -- | --
Lower series (下數) | increases tenfold with each change of number name | $f(x)=10^(4+x)$ | 10⁴ | 10⁵ | 10⁶ | 10⁷ | 淺短計有未周: the range is narrow and falls short for computation
Middle series (中數) | 10⁴-fold from man to eok, then 10⁸-fold at each step | f(0)=10⁴, f(x)=10^(8x) (x≥1) | 10⁴ | 10⁸(萬萬) | 10¹⁶(萬萬億) | 10²⁴(萬萬兆) | the practical number-naming system adopted in the main text
Upper series (上數) | increases by squaring the value of the preceding unit | f(0)=10⁴, f(x)=f(x−1)² | 10⁴ | 10⁸(萬萬) | 10¹⁶(億億) | 10³²(兆兆) | 宏廓用無所適: the range is excessively large, unsuitable for practical use

The middle and upper series have the same values up through man, eok, and jo, but they diverge from gyeong onward. In the middle series, gyeong is wanwan-jo (萬萬兆), i.e. 10²⁴; in the upper series, gyeong is jo-jo (兆兆), i.e. 10³².

### Significance

This provides insight into the proper establishment of numerical notation and a system of units.

Even by the modern SI system, writing 10 kg of rice as 10,000 g makes the quantity harder to grasp.
If it is written in milligrams as 10,000,000 mg, language struggles even more to describe the amount.
But conversely, expressing the same thing as 0.01 t makes the quantity appear far smaller than it actually is.

Compared with the old lower, middle, and upper series, using the tonne as the unit for a sack of rice is akin to using the upper series, while using the milligram for rice is close to using the lower series. A sack of rice is therefore something that must be expressed in a suitable unit, neither too large nor too small.

This lesson is already known in many cultures, which use scientific notation instead of a lower, middle, and upper series.

In this book's middle-series naming system, 1 eok is $1\text{e}+8$ and 1 jo is $1\text{e}+16$. This makes it visually apparent that 1 jo is $10^8$ times 1 eok, but it is difficult to gauge the quantity intuitively. This is the same characteristic as the upper series.

0.0001 is $10^{-4}$, hence $1\text{e}-4$. And 0.00000001 is $10^{-8}$, hence $1\text{e}-8$.

This likewise makes it visually apparent that 0.00000001 is $10^{-4}$ times — that is, ten thousand times — smaller than 0.0001. Yet it is hard to tell how small a number that is; it is usable in sciences such as chemistry and physics, but not something to be used in natural history and the like, which deal with ordinary objects.

This is a practical example that fully explains why the uses of the upper, middle, and lower series are separated.


## 數象苐四 On the Figures of Numbers: Chapter 4

![Counting-rod notation](https://raw.githubusercontent.com/gg582/gusuryak-translation/refs/heads/basics/korean/04-%EC%9E%90%EC%97%B0%EC%88%98%EC%9D%98-%EC%83%81%EA%B3%BC-%EA%B7%B8-%EC%84%B1%EC%A7%88%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC/CountingRods.png)

Figures of Numbers (數象) Part 4 (On the Figures of Numbers)

象者數之形也所以布䇿而明數者也有位
A figure (象) is the shape of a number; it is the means by which counting rods (策) are laid out to make numbers clear. When there is a place value (位),

斯有象矣故數象次之
there is then a figure; therefore the Figures of Numbers (數象) are placed next.

*Note: counting-rod notation does not appear in Unicode. Below it has been replaced with Indo-Arabic numerals, but the original notation instructions are conveyed in a separate image.*

布筭口訣見啓蒙
The rhymed formula for laying out counting rods is found in the Introduction to Mathematics (算學啓蒙, Sanhak Gyemong).

一從十𢖍百立千僵
For the ones place, lay the rods vertically (從); for the tens place, lay them horizontally (橫); for the hundreds place, stand them upright (立); for the thousands place, lay them down (僵).

千十相並萬百相望
The thousands place and the tens place share the same form with each other, and the ten-thousands place and the hundreds place correspond to each other in form.

滿六以上五在上方
When the count reaches 6 or more, the rod representing 5 is placed on top.

六不積聚五不單張
For 6, six individual rods are not piled up; for 5, a single (upper) rod is not laid out alone.

言十過身不滿自當
When the count passes 10, the place value is carried up; when 10 is not filled, the number is taken as it stands in that place.

若明此訣可習九章
If you clearly understand this formula, you can study the Nine Chapters on the Mathematical Art (九章算術).

解曰一者單數也綂徴

It is explained: 1 (一) is a single number (a number of the ones place), represented as a whole;

一至九之數十者十數

it is a number from 1 to 9. 10 (十) is a number of the tens place,

九十之數

a number up to 90,

也統一十至

and is likewise represented as a whole from 10 onward.

遇一則下筭遇二則下二筭三泗五放此六則下 一六而加一於上以當五數七則上一下二八則上一下三九則上一下四即河圖一含五而得六二含五而得七三含五而得八四含五而得九也

When you meet 1, place one rod below; when you meet 2, place two rods below; 3, 4 (泗), and 5 follow the same pattern. For 6, place one rod below and add one rod above to stand for the number 5. For 7, one rod above and two below; for 8, one rod above and three below; for 9, one rod above and four below. This is precisely the same principle as in the River Map (河圖), where 1 embraces 5 to make 6, 2 embraces 5 to make 7, 3 embraces 5 to make 8, and 4 embraces 5 to make 9.

人之手指僂數亦象之也布筭一從一𢖍隂陽錯綜之義也

A person's bending the fingers to count likewise imitates this figure (象). When laying out counting rods, one place is vertical (從 = 縱) and one place is horizontal (𢖍 = 橫): this is the meaning of yin and yang interweaving with one another.

從者宙數也𢖍者宇數也傳曰宇宙在乎手非此之謂歟

The vertical is the number of zhou (宙, time), and the horizontal is the number of yu (宇, space). The old saying "the cosmos (宇宙) lies in one's hand" — is it not precisely of this that it speaks?

𢖍與横同從輿縦同

𢖍 is the same as 橫, and 從 is the same as 縱.



## Commentary

The counting-rod notation is a form in which a base-5 system is embedded within a base-10 system. For example, 6 is written as 5+1, and 7 is written as 2+5. When the place value changes, the rods are rotated. Through this, a reading rule arises: rods in the upright orientation occupy the $10^{2n}$ place, while rods in the inverted (rotated) orientation occupy the $10^{2n+1}$ place. This rotation rule is a great help not only for the mathematics of the past, but also for understanding modern techniques. Even setting aside the mathematico-philosophical declaration that the cosmos can be explained through mathematics, this is perfectly clear.

Suppose one were to notate f(x)/f'(x): the derivative is flipped in both orientation (horizontal and vertical) while dropping one dimension. Consider the case where the degree of the derivative was written down incorrectly by mistake. Suppose you intended to notate $f'(x)=3x^2+2$, the tangent line of $f(x)=x^3+2x+1$, but by mistake placed it in the position of $f(x)=3x^3+2x$. If you remembered even the rotation but erred only in the place value, you would immediately know that the position of the derivative notation is wrong, and you would only need to shift it one space to the right. Unfortunately, in the period when Choi Seok-jeong lived, calculus was only just beginning to develop even in the West, and it was of course out of the question that it had been imported into the East. Yet paradoxically, in this era when calculus has been imported and everyone knows the concept of the derivative, the place-value notation of counting rods happens to confer a great advantage at the verification stage. Accordingly, the supplementary commentary to this textbook likewise proceeds using counting rods whenever the state can be reused or whenever verification is important.

Although this passage speaks of the operating principle of the River Map graph, if you dig into the underlying principle, it is in fact speaking obliquely of the base-5 system. Therefore, from now on, when reading and working through Eastern mathematical books, including the Gusuryak, it is good to be proficient in both the base-5 and base-10 systems.

Although this is a cosmological explanation with nothing in particular to work through by way of commentary, the method of using counting rods must be mastered thoroughly at this stage. In the problems to come, such as equations, complicated calculations will be carried out with counting rods or the abacus. To follow along without difficulty, you must know how to use them well.
If possible, it would also be good to try modern numerical-analysis techniques such as Horner's method, the Newton–Raphson method, and Richardson extrapolation using counting rods. Though it is said that one should not kill a chicken with an ox-cleaver, a person who wields the ox-cleaver well also adapts well to the chicken knife.


## 數器苐五 On the Instruments of Numbers: Chapter 5

The Instruments of Numbers (數器), Chapter 5 (on the instruments of numbers)

器者數之物也所以備物而立數者也

An instrument (器) is the material embodiment of numbers; it is the means by which things are made complete and numbers are established.

有象斯有器矣故數器次之

Where there are forms (象), there are instruments (器); therefore the instruments of numbers (數器) come next.

古者以竹為筭圜徑一分長六寸二百七十一枚而成六觚為一握

In ancient times, counting rods (筭) were made of bamboo: round in cross-section, with a diameter of 1 pun (分) and a length of 6 chon (寸). Gather 271 of them and they form a hexagonal prism, making one handful (一握).

正筭赤負筭黒

The counting rods for positive numbers (正筭) were made red, and the counting rods for negative numbers (負筭) were made black.

後世以珠代筭左實右法而古制失夫

In later generations, abacus beads (珠) replaced the counting rods: the dividend (實, the number to be divided / the result) was placed on the left and the divisor (法, the dividing number / the standard) on the right — and because of this, the ancient system was lost.

近世竹筭不以圜而以三棱

The bamboo counting rods of recent times are not made round but in the shape of a triangular prism (三棱).

凢數生扵律審扵度嘉扵量鉤扵𢖍

All numbers (數) are born from the pitch pipes (律), refined through length measures (度), harmonized through capacity measures (量), and weighed and compared on the balance (𢖍 = 衡).

律度量𢖍數之器也

The pitch pipes, length measures, capacity measures, and the balance (律度量衡) are the instruments of numbers (器).

𢖍運生䂓䂓圜生矩矩方生䋲䋲直生凖

The balance beam (𢖍) in rotation gives rise to the compass (䂓); the roundness of the compass gives rise to the carpenter's square (矩); the squareness of the square gives rise to the inked line (䋲); and the straightness of the inked line gives rise to the level (凖).

䂓矩䋲凖器之則也

The compass (規), the carpenter's square (矩), the inked line (繩), and the level (準) are the rules of the instruments.

易曰形而上謂之道形而下謂之器

The I Ching says: "What is above form is called the Way (道); what is within form is called the instrument (器)."

邵子曰筭法之起不岀乎方圎平直此之謂也

Master Shao (Shao Kangjie, 邵康節) said: "The arising of computational methods (算法) never goes beyond the square (方), the circle (圓), the flat (平), and the straight (直)" — and this passage speaks precisely of that.

## 數法苐六 On the Methods of Numbers: Chapter 6

The Methods of Numbers (數法), Chapter 6 (on the methods of operating with numbers)

法者數之用也 所以通變而成數者也

A method (法) is the application (用) of numbers; it is the means by which one penetrates change and brings numbers to completion.

有器斯有法矣 故數法次之

Where there are instruments (器), there are methods (法); therefore the methods of numbers (數法) come next.

神而明之 存乎其人

To apply these methods with divine subtlety and to understand them clearly depends entirely on the person's ability.

## Commentary

*Following the commentary in Chapter 4, I will let 𢖍 carry the sense of 橫 (horizontal) as well.*

Counting rods of the past were sold in bundles of 271, and they were often sold arranged in the shape of the grid of the six-heights diagram of the Luo Writing (nakseo-yuk-go-do, 洛書六高圖) that will appear later, with the center cell filled in. Counting rods were mainly made triangular, so as to make them easy to put in and take out.

However, modern mathematics involves very complex calculations, and in the course of use one ends up piling more than 300 counting rods on the desk. Moreover, if one imagines performing numerical-analysis computations with rods as long as 6 chon, the time spent arranging them in space would exceed the time spent finding the root or computing the rate of convergence.

Therefore, even judging by the size of a modern desk, it is not recommended to buy second-hand late-Joseon counting-rod sets (san-gaji) to do calculations; and if one were to buy several containers of them, the price would be far too high. In modern times, one may do the calculations using toothpicks. If it is hard to distinguish the colors, one may attach a toothpick diagonally to the negative numbers, or paint them with a brush beforehand.

If we suppose that number is an abstract concept arising in the course of measuring length, then higher-degree terms up to the cube, and equations as well, can be organized into easily understandable concepts.

Let us actually solve a problem. Given $f(x)=3x^3+2x+1$, the operation of computing $f(30.28)-f(30)$ is solved as follows.

Let x be the unit length of one ja (尺). The problem then becomes:

There is water amounting to 3 cubic ja, and there is a ruler 2 ja long. A stationery-store owner (1 person) wants to sell the two. The market merchants' association has decided that from now on, 1 ja will be standardized from 30.28 cm to 30 cm.
In that case, how much less water must be sold, and how much must the ruler be cut?

In this way, the constant term is externalized as the stationery-store owner and drops out of the calculation. Naturally, the object of computation becomes $f(30.28)-f(30)$ for $f(x)=3x^3+2x$; removing the constant term 1 shifts the entire graph downward by 1.

At this point, since ${f(30)}\lt{f(30.28)}$, one may interpret the change we seek, $f(30.28)-f(30)$, as having its origin in an everyday need.

The unification of the length of one ja at this time is the refining of the pitch pipes (yullyeo, 律呂); the change in the ruler's length is the length changing accordingly; and the change in volume transmitting a different value to the balance likewise follows from length. This is why the pitch pipes are said to be the guiding thread of the system of units.

If you connect the trajectory traced by the end of a balance beam when it is rotated one full turn about its center, you get 2πr. And if you treat the entire interior, filled in completely, as a plane, you get πr². Only by regarding the interior as a single plane is the concept of the circle completed.

As Master Shao (Shao Kangjie) said, the claim that computation began from the square, the circle, the flat, and the straight is a persuasive interpretation, considering that Western mathematics likewise begins with Euclidean geometry and extends into non-Euclidean geometry. Therefore, that the foundation of numbers lies in knowing the horizontal and the vertical so as to know high and low coordinates, and in knowing the angular and the round so as to measure them, is in effect a principle that explains a considerable part of Western geometry — from Euclid's Elements, through the Cartesian coordinate system and calculus, all the way to non-Euclidean geometry.


### Unified Theory of the Four Operations (統論四法)

Unified theory of the four operations: an integrated theory of the four computational methods (the four arithmetic operations)

有四法加減乘除是已加減二法俗云行筭加者

(In computation) there are four methods: addition (加), subtraction (減), multiplication (乘), and division (除) — these are they. The two methods of addition and subtraction are commonly called "reckoning with rods (行筭)". Addition means

添而息之減者損而消之加為陽減為陰加法以減

adding to increase; subtraction means taking away to diminish. Addition belongs to yang (陽) and subtraction belongs to yin (陰), so the method of addition is restored to its original state (checked) by subtracting,

還原減法以加還原即一格筭也乘者二數相交而

and the method of subtraction is restored to its original state by adding — this is a single-stage reckoning (a first-order operation). Multiplication means that two numbers cross with each other and

生出所乘之數除者二數相準而約得所除之數乘

produce the multiplied number; division means that two numbers are weighed against each other and reduced, yielding the divided number. Multiplication

亦陽除亦陰乘法以除還原除法以乘還原即多格

likewise belongs to yang and division likewise belongs to yin, so the method of multiplication is restored to its original state by dividing, and the method of division is restored to its original state by multiplying — this is a multi-stage

筭也加減者無法之乘除筭術之權輿也乘除者有

reckoning (a higher-order operation). Addition and subtraction are multiplication and division without fixed rules, the very beginnings of the art of reckoning; multiplication and division are

法之加減筭術之型範也傳曰斷木為棋梡革為鞠

addition and subtraction with fixed rules, the standard model of the art of reckoning. Tradition says: "Cut wood to make Go stones; bind leather to make a ball" —

亦皆有法焉况於筭術之精微乎

even these all have their rules; how much more so for the refined and subtle art of reckoning!

---

### The Method of Addition and the Method of Subtraction (加法減法)

加法減法

The method of adding and the method of subtracting

一為主加一得二加二得三加三得四加四得五加五得六加六得七加七得八加八得九

Taking 1 as the base, adding 1 yields 2, adding 2 yields 3, adding 3 yields 4, adding 4 yields 5, adding 5 yields 6, adding 6 yields 7, adding 7 yields 8, and adding 8 yields 9.

二為主加一得三加二得四加三得五加四得六加五得七加六得八加七得九

Taking 2 as the base, adding 1 yields 3, adding 2 yields 4, adding 3 yields 5, adding 4 yields 6, adding 5 yields 7, adding 6 yields 8, and adding 7 yields 9.

三為主加一得四加二得五加三得六加四得七加五得八加六得九

Taking 3 as the base, adding 1 yields 4, adding 2 yields 5, adding 3 yields 6, adding 4 yields 7, adding 5 yields 8, and adding 6 yields 9.

四為主加一得五加二得六加三得七加四得八加五得九

Taking 4 as the base, adding 1 yields 5, adding 2 yields 6, adding 3 yields 7, adding 4 yields 8, and adding 5 yields 9.

五為主加一得六加二得七加三得八加四得九

Taking 5 as the base, adding 1 yields 6, adding 2 yields 7, adding 3 yields 8, and adding 4 yields 9.

六為主加一得七加二得八加三得九

Taking 6 as the base, adding 1 yields 7, adding 2 yields 8, and adding 3 yields 9.

七為主加一得八加二得九

Taking 7 as the base, adding 1 yields 8, and adding 2 yields 9.

八為主加一得九

Taking 8 as the base, adding 1 yields 9.

進加一加九成十二

Carrying addition (進加): adding 9 to 1 makes 10, and to 2

(※ The final 二 continues into the next line, 加八成十; this is the rule for carrying addition using the complement of 10.)

加八成十

adding 8 makes 10, and to

三加七成十

adding 7 makes 10, and to

四加六成十

4, adding 6 makes 10, and to

五加五成十

5, adding 5 makes 10, and to

六加四成十

6, adding 4 makes 10, and to

七加三成十

7, adding 3 makes 10, and to 8,

八加二成十

adding 2 makes 10, and to 9,

九加一成十加位數

adding 1 makes 10, so a digit is added (to the next place).

盈者本位見成數

When (10 is) filled, the surplus shows the completed number (the remaining units digit) in the original place,

進位得一數

and carrying to the higher place (進位) yields the number 1.

九為主減一為八減二為七減三為六減四為五減五為四減六為三減七為二減八為一

Taking 9 as the base, subtracting 1 leaves 8, subtracting 2 leaves 7, subtracting 3 leaves 6, subtracting 4 leaves 5, subtracting 5 leaves 4, subtracting 6 leaves 3, subtracting 7 leaves 2, and subtracting 8 leaves 1.

八為主減一為七減二為六減三為五減四為四減五為三減六為二減七為一

Taking 8 as the base, subtracting 1 leaves 7, subtracting 2 leaves 6, subtracting 3 leaves 5, subtracting 4 leaves 4, subtracting 5 leaves 3, subtracting 6 leaves 2, and subtracting 7 leaves 1.

七為主減一為六減二為五減三為四減四為三減五為二減六為一

Taking 7 as the base, subtracting 1 leaves 6, subtracting 2 leaves 5, subtracting 3 leaves 4, subtracting 4 leaves 3, subtracting 5 leaves 2, and subtracting 6 leaves 1.

六為主減一為五減二為四減三為三減四為二減五為一

Taking 6 as the base, subtracting 1 leaves 5, subtracting 2 leaves 4, subtracting 3 leaves 3, subtracting 4 leaves 2, and subtracting 5 leaves 1.

五為主減一為四減二為三減三為二減四為一

Taking 5 as the base, subtracting 1 leaves 4, subtracting 2 leaves 3, subtracting 3 leaves 2, and subtracting 4 leaves 1.

四為主減一為三減二為二減三為一

Taking 4 as the base, subtracting 1 leaves 3, subtracting 2 leaves 2, and subtracting 3 leaves 1.

三為主減一為二減二為一

Taking 3 as the base, subtracting 1 leaves 2, and subtracting 2 leaves 1.

二為主減一為一

Taking 2 as the base, subtracting 1 leaves 1.

退減十減一餘九

Borrowing subtraction (退減): subtracting 1 from 10 leaves 9.

十減二餘八

Subtracting 2 from 10 leaves 8,

十減三餘七

subtracting 3 from 10 leaves 7,

十減四餘六

subtracting 4 from 10 leaves 6,

十減五餘五

subtracting 5 from 10 leaves 5,

十減六餘四

subtracting 6 from 10 leaves 4,

十減七餘三

subtracting 7 from 10 leaves 3,

十減八餘二

subtracting 8 from 10 leaves 2, and

十減九餘一

subtracting 9 from 10 leaves 1.

減位數虛者前位借一數

When a place is diminished and left empty, one borrows a 1 from the place before it,

退位除各數

and stepping down a place, one removes (subtracts) from each number.

### 乘法 除法

The method of multiplication and the method of division

一為主乘一得一乘二得二乘三得三乘四得四乘五得五乘六得六乘七得七乘八得八乘九得九

Taking 1 as the base: multiplying by 1 gives 1, multiplying by 2 gives 2, multiplying by 3 gives 3, multiplying by 4 gives 4, multiplying by 5 gives 5, multiplying by 6 gives 6, multiplying by 7 gives 7, multiplying by 8 gives 8, and multiplying by 9 gives 9.

二為主乘一得二乘二得四乘三得六乘四得八乘五得十乘六得十二乘七得十四乘八得十六乘九得十八

Taking 2 as the base: multiplying by 1 gives 2, by 2 gives 4, by 3 gives 6, by 4 gives 8, by 5 gives 10, by 6 gives 12, by 7 gives 14, by 8 gives 16, and by 9 gives 18.

三為主乘一得三乘二得六乘三得九乘四得十二乘五得十五乘六得十八乘七得二十一乘八得二十四乘九得二十七

Taking 3 as the base: multiplying by 1 gives 3, by 2 gives 6, by 3 gives 9, by 4 gives 12, by 5 gives 15, by 6 gives 18, by 7 gives 21, by 8 gives 24, and by 9 gives 27.

四為主乘一得四乘二得八乘三得十二乘四得十六乘五得二十乘六得二十四乘七得二十八乘八得三十二乘九得三十六

Taking 4 as the base: multiplying by 1 gives 4, by 2 gives 8, by 3 gives 12, by 4 gives 16, by 5 gives 20, by 6 gives 24, by 7 gives 28, by 8 gives 32, and by 9 gives 36.

五為主乘一得五乘二得十乘三得十五乘四得二十乘五得二十五乘六得三十乘七得三十五乘八得四十乘九得四十五

Taking 5 as the base: multiplying by 1 gives 5, by 2 gives 10, by 3 gives 15, by 4 gives 20, by 5 gives 25, by 6 gives 30, by 7 gives 35, by 8 gives 40, and by 9 gives 45.

六為主乘一得六乘二得十二乘三得十八乘四得二十四乘五得三十乘六得三十六乘七得四十二乘八得四十八乘九得五十四

Taking 6 as the base: multiplying by 1 gives 6, by 2 gives 12, by 3 gives 18, by 4 gives 24, by 5 gives 30, by 6 gives 36, by 7 gives 42, by 8 gives 48, and by 9 gives 54.

七為主乘一得七乘二得十四乘三得二十一乘四得二十八乘五得三十五乘六得四十二乘七得四十九乘八得五十六乘九得六十三

Taking 7 as the base: multiplying by 1 gives 7, by 2 gives 14, by 3 gives 21, by 4 gives 28, by 5 gives 35, by 6 gives 42, by 7 gives 49, by 8 gives 56, and by 9 gives 63.

八為主乘一得八乘二得十六乘三得二十四乘四得三十二乘五得四十乘六得四十八乘七得五十六乘八得六十四乘九得七十二

Taking 8 as the base: multiplying by 1 gives 8, by 2 gives 16, by 3 gives 24, by 4 gives 32, by 5 gives 40, by 6 gives 48, by 7 gives 56, by 8 gives 64, and by 9 gives 72.

九為主乘一得九乘二得十八乘三得二十七乘四得三十六乘五得四十五乘六得五十四乘七得六十三乘八得七十二乘九得八十一

Taking 9 as the base: multiplying by 1 gives 9, by 2 gives 18, by 3 gives 27, by 4 gives 36, by 5 gives 45, by 6 gives 54, by 7 gives 63, by 8 gives 72, and by 9 gives 81.

---

一為主除九為九除八為八除七為七除六為六除五為五除四為四除三為三除二為二除一為一

Taking 1 as the base: dividing 9 gives 9, dividing 8 gives 8, dividing 7 gives 7, dividing 6 gives 6, dividing 5 gives 5, dividing 4 gives 4, dividing 3 gives 3, dividing 2 gives 2, and dividing 1 gives 1.

二為主除十八為九除十六為八除十四為七除十二為六除十為五除八為四除六為三除四為二除二為一

Taking 2 as the base: dividing 18 gives 9, dividing 16 gives 8, dividing 14 gives 7, dividing 12 gives 6, dividing 10 gives 5, dividing 8 gives 4, dividing 6 gives 3, dividing 4 gives 2, and dividing 2 gives 1.

三為主除二十七為九除二十四為八除二十一為七除十八為六除十五為五除十二為四除九為三除六為二除三為一

Taking 3 as the base: dividing 27 gives 9, dividing 24 gives 8, dividing 21 gives 7, dividing 18 gives 6, dividing 15 gives 5, dividing 12 gives 4, dividing 9 gives 3, dividing 6 gives 2, and dividing 3 gives 1.

四為主除三十六為九除三十二為八除二十八為七除二十四為六除二十為五除十六為四除十二為三除八為二除四為一

Taking 4 as the base: dividing 36 gives 9, dividing 32 gives 8, dividing 28 gives 7, dividing 24 gives 6, dividing 20 gives 5, dividing 16 gives 4, dividing 12 gives 3, dividing 8 gives 2, and dividing 4 gives 1.

五為主除四十五為九除四十為八除三十五為七除三十為六除二十五為五除二十為四除十五為三除十為二除五為一

Taking 5 as the base: dividing 45 gives 9, dividing 40 gives 8, dividing 35 gives 7, dividing 30 gives 6, dividing 25 gives 5, dividing 20 gives 4, dividing 15 gives 3, dividing 10 gives 2, and dividing 5 gives 1.

六為主除五十四為九除四十八為八除四十二為七除三十六為六除三十為五除二十四為四除十八為三除十二為二除六為一

Taking 6 as the base: dividing 54 gives 9, dividing 48 gives 8, dividing 42 gives 7, dividing 36 gives 6, dividing 30 gives 5, dividing 24 gives 4, dividing 18 gives 3, dividing 12 gives 2, and dividing 6 gives 1.

七為主除六十三為九除五十六為八除四十九為七除四十二為六除三十五為五除二十八為四除二十一為三除十四為二除七為一

Taking 7 as the base: dividing 63 gives 9, dividing 56 gives 8, dividing 49 gives 7, dividing 42 gives 6, dividing 35 gives 5, dividing 28 gives 4, dividing 21 gives 3, dividing 14 gives 2, and dividing 7 gives 1.

八為主除七十二為九除六十四為八除五十六為七除四十八為六除四十為五除三十二為四除二十四為三除十六為二除八為一

Taking 8 as the base: dividing 72 gives 9, dividing 64 gives 8, dividing 56 gives 7, dividing 48 gives 6, dividing 40 gives 5, dividing 32 gives 4, dividing 24 gives 3, dividing 16 gives 2, and dividing 8 gives 1.

九為主除八十一為九除七十二為八除六十三為七除五十四為六除四十五為五除三十六為四除二十七為三除十八為二除九為一

Taking 9 as the base: dividing 81 gives 9, dividing 72 gives 8, dividing 63 gives 7, dividing 54 gives 6, dividing 45 gives 5, dividing 36 gives 4, dividing 27 gives 3, dividing 18 gives 2, and dividing 9 gives 1.

---

九法乘而九數為主而乘九數得散數除以九數為主而除散數為九數

In the nine-times method (multiplication table), multiplication takes one of the nine numbers as the base and multiplies the nine numbers to obtain the scattered numbers (products); division takes one of the nine numbers as the base and divides the scattered numbers to recover the nine numbers.

若夫乘以九數為主而乘散數得九數除以九數為主而除九數為散數

Moreover, in multiplication one takes a multiplier as the base and multiplies the scattered numbers to obtain the nine numbers (its multiples); in division one takes a divisor as the base and divides the nine numbers to obtain the scattered numbers (the respective quotients).

則一為主得新數而二四五八皆無不盡之數三六七九皆有不盡之數

Thus, taking 1 as the base, one obtains the numbers exactly as they are. With 2, 4, 5, and 8 there are never non-terminating numbers (infinite decimals), while with 3, 6, 7, and 9 there are non-terminating numbers.

---

乘法為主者元數也被除者實數也所求者商數也

In multiplication, the number taken as the base is called the original number (元數, wonsu). In division, the number being divided is called the dividend number (實數, silsu), and the result sought is called the quotient number (商數, sangsu).

乘法以正數乘小數則積算反小于元數

In multiplication, when a whole number is multiplied by a number smaller than 1, the product is, on the contrary, smaller than the original number.

除法以小數除正數則商算反大于實數

In division, when a whole number is divided by a number smaller than 1, the quotient is, on the contrary, larger than the dividend number.

乘數夫元而妻法夫乘妻而求積也

In multiplication, the original number (元數) is likened to the husband and the rule number (法數) to the wife; the husband multiplies the wife to seek the product number (積數).

除數母法而子實母除子而求商也

In division, the rule number is likened to the mother and the dividend number to the child; the mother divides the child to seek the quotient.

合而言之元法為母而積實為子也

Speaking of them together, the original number and the rule number become the parents, and the product number and the dividend number become the children.

元數亦稱實數

The original number is also called the dividend number.


## Commentary

This section does not list the four arithmetic operations as four independent calculations; instead, it divides them into two pairs of operations that can each undo the other.

| Operation pair | Forward | Reverse | Restoration to the original state |
| --- | --- | --- | --- |
| Addition and subtraction (加減) | 加 (add) | 減 (subtract) | Subtracting the number that was added returns the original number. |
| Addition and subtraction (加減) | 減 (subtract) | 加 (add) | Adding back the number that was subtracted returns the original number. |
| Multiplication and division (乘除) | 乘 (multiply) | 除 (divide) | Dividing by the number that was multiplied returns the original number. |
| Multiplication and division (乘除) | 除 (divide) | 乘 (multiply) | Multiplying by the number that divided returns the original number. |

Expressed as equations, this is as follows.

```text
(a + b) - b = a
(a - b) + b = a

(a × b) ÷ b = a
(a ÷ b) × b = a
```

The last two equations hold within the range where division is defined and no remainder arises.

### 1. Addition and Subtraction

The main text defines addition as an operation that augments a number to increase it, and subtraction as an operation that removes from a number to decrease it.

| Original text | Modern expression |
| ------ | --------------------------------- |
| 加者添而息之 | Addition appends another number to the given number, increasing its value. |
| 減者損而消之 | Subtraction removes another number from the given number, decreasing its value. |
| 加法以減還原 | Subtracting the same number from the result of an addition restores the original number. |
| 減法以加還原 | Adding the same number to the result of a subtraction restores the original number. |

Here, `還原` (huánwŏn, "return to the origin") means recovering the initial value by applying the opposite operation.

For example, if adding 5 to 7 gives 12, one can verify that subtracting 5 from 12 yields 7.

```text
7 + 5 = 12
12 - 5 = 7
```

Conversely, if subtracting 5 from 12 gives 7, one can verify that adding 5 to 7 yields 12.

```text
12 - 5 = 7
7 + 5 = 12
```

Thus, addition and subtraction perform the same change between two numbers in opposite directions.

| Starting value | Amount of change | Addition | Subtraction |
| --: | --: | ----: | ----: |
|   a |   b | a + b | a - b |
|   7 |   5 |    12 |     2 |
|  12 |   5 |    17 |     7 |

The main text classifies addition as `陽` (yang) and subtraction as `陰` (yin). In calculation, these can be understood as a correspondence representing the increasing direction and the decreasing direction, respectively.

### 2. Multiplication and Division

Multiplication and division are likewise explained as a pair of mutually opposite operations.

| Original text | Modern expression |
| ------------- | ---------------------------------- |
| 乘者二數相交而生出所乘之數 | Multiplication combines two numbers to obtain a product. |
| 除者二數相準而約得所除之數 | Division compares two numbers to obtain a quotient. |
| 乘法以除還原 | Dividing the result of a multiplication by the same number restores the original number. |
| 除法以乘還原 | Multiplying the result of a division by the same number restores the original number. |

For example, if multiplying 7 by 5 gives 35, dividing 35 by 5 restores 7.

```text
7 × 5 = 35
35 ÷ 5 = 7
```

If dividing 35 by 5 gives 7, multiplying 7 by 5 restores 35.

```text
35 ÷ 5 = 7
7 × 5 = 35
```

Multiplication and division do not change a number by a fixed amount; they change it according to a fixed multiple.

| Starting value | Reference value | Multiplication | Division |
| --: | --: | ----: | ----: |
|   a |   b | a × b | a ÷ b |
|   7 |   5 |    35 |   7/5 |
|  35 |   5 |   175 |     7 |

Whereas addition and subtraction handle differences between numbers, multiplication and division handle ratios between numbers.

### 3. The Structure of the Two Operation Pairs

The main text groups addition and multiplication together as operations in one direction, and subtraction and division as operations in the opposite direction.

| Basic change | Repeated / multiplicative change | Opposite operation |
| ----- | -------- | ------------- |
| 加 (add) | 乘 (multiply) | Increases a number. |
| 減 (subtract) | 除 (divide) | Decreases or partitions a number. |

However, addition and multiplication are not the same operation.

```text
a + b
```

is an operation that increases a by b, whereas

```text
a × b
```

is an operation that makes a into b times itself.

For example, when the starting value is 4 and the reference value is 3, the results are as follows.

| Operation | Calculation | Result |
| --- | ----: | --: |
| Addition | 4 + 3 |   7 |
| Multiplication | 4 × 3 |  12 |
| Subtraction | 4 - 3 |   1 |
| Division | 4 ÷ 3 | 4/3 |

Addition and subtraction directly append or remove a fixed amount. Multiplication and division change one number according to its multiplicative relationship with another number.

### 4. Single-Row Calculation (一格算) and Multi-Row Calculation (多格算)

The main text distinguishes addition and subtraction as `一格算` (single-row calculation) and multiplication and division as `多格算` (multi-row calculation).

| Category | Corresponding operations | Calculation structure |
| --- | ----- | --------------------------- |
| 一格算 (single-row) | 加·減 | Directly adds or subtracts the digits in corresponding places. |
| 多格算 (multi-row) | 乘·除 | Computes using multiple places and multiple intermediate results. |

Single-digit addition immediately gives the sum of two digits.

```text
7 + 2 = 9
```

Multi-digit addition likewise processes each place in turn.

```text
  347
+ 286
-----
  633
```

By contrast, multiplication combines each digit of one number with each digit of the other in turn, and arranges the intermediate results according to place value.

```text
   347
×   26
------
  2082
 6940
------
 9022
```

Division likewise repeats the procedure of setting a quotient digit, multiplying, and subtracting, several times over.

Thus, `一格算` and `多格算` can be read not as indicating the mathematical degree of an operation, but as expressions distinguishing the number of places and steps handled in the course of a calculation.

### 5. Multiplication and Division without a Rule (無法之乘除) and Addition and Subtraction with a Rule (有法之加減)

The main text summarizes the relationship between addition/subtraction and multiplication/division as follows.

| Original text | Modern expression |
| -------- | --------------------------------------- |
| 加減者無法之乘除 | Addition and subtraction are the basic form of multiplication and division, not yet organized into a rule of repetition. |
| 乘除者有法之加減 | Multiplication and division are operations that perform addition and subtraction repeatedly according to a fixed rule. |
| 算術之權輿也 | Addition and subtraction are the starting point of arithmetic calculation. |
| 算術之型範也 | Multiplication and division are the basic pattern by which multi-step calculation procedures are constructed. |

Multiplication can be expanded as repeated addition of the same number.

```text
4 × 3
= 4 + 4 + 4
= 12
```

Division can be expanded as repeated subtraction of the same number.

```text
12 ÷ 3
= 4

12 - 3 = 9
 9 - 3 = 6
 6 - 3 = 3
 3 - 3 = 0
```

Since subtracting 3 four times yields 0, the quotient is 4.

Actual multiplication and division, however, are not carried out by simple repetition alone. Place value and intermediate results are used to reduce the number of repetitions. Thus `有法` ("having a rule") can be understood as organizing addition and subtraction according to a fixed procedure.

The relationships among the four operations can be summarized as follows.

```text
addition ── opposite operation ── subtraction
   │                              │
   │ repetition, place value      │ repetition, place value
   ↓                              ↓
multiplication ── opposite operation ── division
```

### 6. The Single-Digit Addition Table

The addition table in the main text enumerates all single-digit additions whose sum is 9 or less.

|  + |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |
| -: | -: | -: | -: | -: | -: | -: | -: | -: |
|  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |
|  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |    |
|  3 |  4 |  5 |  6 |  7 |  8 |  9 |    |    |
|  4 |  5 |  6 |  7 |  8 |  9 |    |    |    |
|  5 |  6 |  7 |  8 |  9 |    |    |    |    |
|  6 |  7 |  8 |  9 |    |    |    |    |    |
|  7 |  8 |  9 |    |    |    |    |    |    |
|  8 |  9 |    |    |    |    |    |    |    |

Because of the commutative law of addition, this table is symmetric about its diagonal.

```text
a + b = b + a
```

The main text records both `2 + 7 = 9` (二為主加七得九) and `7 + 2 = 9` (七為主加二得九); it lists every case for each base number without omitting equations that share a result.

| Recorded equation | Equation with the same result |
| --------- | ----------- |
| 1 + 8 = 9 | 8 + 1 = 9   |
| 2 + 7 = 9 | 7 + 2 = 9   |
| 3 + 6 = 9 | 6 + 3 = 9   |
| 4 + 5 = 9 | 5 + 4 = 9   |

The table is triangular not because duplicates were removed, but because only sums of 9 or less are listed.

### 7. Addition Pairs That Make 10

The `進加` (advancing addition) section organizes the pairs of numbers whose sum is 10.

| First number | Second number | Sum |
| ---: | ---: | -: |
|    1 |    9 | 10 |
|    2 |    8 | 10 |
|    3 |    7 | 10 |
|    4 |    6 | 10 |
|    5 |    5 | 10 |
|    6 |    4 | 10 |
|    7 |    3 | 10 |
|    8 |    2 | 10 |
|    9 |    1 | 10 |

For each number, the partner that makes 10 can be found as follows.

```text
10 - a
```

|  a | 10 - a |
| -: | -----: |
|  1 |      9 |
|  2 |      8 |
|  3 |      7 |
|  4 |      6 |
|  5 |      5 |
|  6 |      4 |
|  7 |      3 |
|  8 |      2 |
|  9 |      1 |

This correspondence is used when handling carries in single-digit addition.

For example, when adding 7 to 8, 8 needs 2 to become 10. Splitting 7 into 2 and 5 gives the following.

```text
8 + 7
= 8 + 2 + 5
= 10 + 5
= 15
```

In the same way, adding 8 to 6 gives the following.

```text
6 + 8
= 6 + 4 + 4
= 10 + 4
= 14
```

Thus the addition pairs that make 10 serve as the standard for decomposing additions that involve a carry.

### 8. Carrying

When a sum exceeds a single digit, the main text handles the current place and the next higher place separately.

| Original text | Handling |
| ------- | ---------------------------- |
| 盈者本位見成數 | In the current place, record the number that remains after removing 10. |
| 進位得一數   | Add 1 to the next higher place. |

Let S be the sum of the single-digit numbers a and b.

```text
S = a + b
```

If S is less than 10, record S as it is in the current place.

```text
7 + 2 = 9
```

If S is 10 or more, remove 10 from the current place and carry 1 to the next higher place.

```text
8 + 7 = 15
```

Broken down by place, this is as follows.

| Item | Value |
| ----------- | -: |
| Total sum | 15 |
| Number remaining in the current place |  5 |
| Number carried up to the next place |  1 |

In general, single-digit addition can be handled as follows.

```text
current place = the number remaining after removing 10 from (a + b)
carry         = 1 if (a + b) is 10 or more, otherwise 0
```

Within the range of numbers presented in the main text, both a and b run from 1 to 9, so the sum is at most 18. Therefore the carry arising from a single addition is either 0 or 1.

| Range of a + b | Current place | Carry |
| --------- | ---------: | -: |
| 0 to 9    |      a + b |  0 |
| 10 to 18  | a + b - 10 |  1 |

In multi-digit addition, the carry arising in a lower place is added into the next place.

```text
  78
+ 67
----
```

Ones place:

```text
8 + 7 = 15
```

Record 5 in the current place and carry 1 to the tens place.

Tens place:

```text
7 + 6 + 1 = 14
```

Record 4 in the current place and carry 1 to the hundreds place.

The result is as follows.

```text
  78
+ 67
----
 145
```

### 9. The Single-Digit Subtraction Table

The subtraction table in the main text enumerates the single-digit subtractions that leave a positive result.

|  − |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |
| -: | -: | -: | -: | -: | -: | -: | -: | -: |
|  9 |  8 |  7 |  6 |  5 |  4 |  3 |  2 |  1 |
|  8 |  7 |  6 |  5 |  4 |  3 |  2 |  1 |    |
|  7 |  6 |  5 |  4 |  3 |  2 |  1 |    |    |
|  6 |  5 |  4 |  3 |  2 |  1 |    |    |    |
|  5 |  4 |  3 |  2 |  1 |    |    |    |    |
|  4 |  3 |  2 |  1 |    |    |    |    |    |
|  3 |  2 |  1 |    |    |    |    |    |    |
|  2 |  1 |    |    |    |    |    |    |    |

This table covers only the following range.

```text
minuend > subtrahend
```

Therefore, cases where the result is 0 or becomes negative are not included in the table.

For example, the following equations are in the table.

```text
9 - 8 = 1
7 - 4 = 3
5 - 2 = 3
```

However, the following equations are not recorded.

```text
5 - 5 = 0
3 - 7 = -4
```

The table in this section is used as a basic subtraction table for finding positive differences within the range of natural numbers.

### 10. The Correspondence between the Addition and Subtraction Tables

The addition table and the subtraction table read the same numerical relationships in opposite directions.

| Addition    | Corresponding subtraction |
| --------- | --------- |
| 1 + 8 = 9 | 9 - 8 = 1 |
| 2 + 7 = 9 | 9 - 7 = 2 |
| 3 + 6 = 9 | 9 - 6 = 3 |
| 4 + 5 = 9 | 9 - 5 = 4 |
| 3 + 4 = 7 | 7 - 4 = 3 |
| 2 + 3 = 5 | 5 - 3 = 2 |

From a single equation

```text
a + b = c
```

the following two subtraction equations can be obtained.

```text
c - a = b
c - b = a
```

For example, suppose the following addition equation is given.

```text
4 + 5 = 9
```

Then the following two subtraction equations hold.

```text
9 - 4 = 5
9 - 5 = 4
```

Thus the addition table and the subtraction table are not separate tables of results, but tables that look up the relationship among the same three numbers in opposite directions.

### 11. The Overall Structure of the Calculation Procedures

The content presented in this section can be organized by order of calculation as follows.

#### Addition

1. Add the digits in the two places.
2. If the sum is less than 10, record it as it is in the current place.
3. If the sum is 10 or more, record the remainder after removing 10 in the current place.
4. Add 1 to the next higher place.
5. Repeat up to the highest place.

#### Subtraction

1. Subtract the subtrahend from the minuend in the current place.
2. If subtraction is possible, record the difference in the current place.
3. If subtraction is not possible in the current place, borrow 1 from the next higher place.
4. Convert the borrowed 1 into 10 in the current place and perform the subtraction.
5. Repeat up to the highest place.

#### Multiplication

1. Use single-digit addition as the basic operation.
2. Compute the repetition of the same number or the partial products of each digit.
3. Arrange the intermediate results according to place value.
4. Combine the intermediate results by addition.

#### Division

1. Use single-digit subtraction and multiplication as the basic operations.
2. Determine how many times the divisor goes into the current partial value.
3. Subtract the product of that quotient digit and the divisor from the current partial value.
4. Bring down the next digit and repeat the same process.

The handling of place values mentioned in the main text makes this more precise.

```text
  102
-   7
-----
   95
```

In this case, `2-7` goes negative, so the value is insufficient.
At this point, 10 is borrowed from the hundreds place to make it 90, and because the borrowed tens place is one place higher than 7, the borrowed amount is reduced to 9 according to the (9+1)=10 addition table, and it moves down one column. The 10 reaches the ones place where the 2 is, and 12-7=5. After the borrowing process, 90 remains in front, and 90+5=95.

Thus this section organizes the four operations into the following dependency relationships.

```text
single-digit addition table ─┬─ multi-digit addition
                             └─ partial calculations of multiplication

single-digit subtraction table ─┬─ multi-digit subtraction
                                └─ partial calculations of division

addition ↔ subtraction
multiplication ↔ division
```

Addition and subtraction are the basic operation pair used directly in calculation, while multiplication and division are the operation pair that combines addition/subtraction with place-value handling according to a fixed procedure.

### 0. The Problem of Infinite Decimals

When 1 is divided by each of the natural numbers from 2 to 9, some results are infinite decimals and some are not.

In the main text, division by 2, 4, 5, or 8 yields a finite decimal, while division by 3, 6, 7, or 9 yields an infinite decimal (in the original text, 不盡之數, "a number that is not exhausted" — a number whose decimal expansion grows without ever terminating).

Although this passage speaks only of division, infinite decimals can readily arise in other operations as well. For example, taking the square roots of the natural numbers from 2 to 9: 2, 3, 5, 6, 7, and 8 yield infinite decimals, while 4 and 9 yield the natural numbers 2 and 3.

Computers, counting rods (算, sangaji), and the abacus are all ill-suited to computing such infinite decimals. Therefore, deciding at what point to adopt an approximate value can also be regarded as part of one's arithmetical capability.

### 1. The Roles of the Three Numbers in Multiplication

Multiplication is an operation that combines two numbers to obtain a single product.

| Name | Role | Modern expression |
| -- | ---------- | ------ |
| 元數 (origin number) | The number given first | Multiplicand |
| 法數 (rule number) | The number that multiplies the 元數 | Multiplier |
| 積數 (product number) | The result obtained by multiplication | Product |

The basic form of multiplication is as follows.

```text
元數 × 法數 = 積數
```

For example, in

```text
3 × 9 = 27
```

the role of each number is as follows.

|  Number | Name | Role |
| -: | -- | --------- |
|  3 | 元數 | The number given first |
|  9 | 法數 | The multiplying number |
| 27 | 積數 | The result obtained by multiplying |

The main text's `乘數夫元而妻法夫乘妻而求積也` explains the structure of combining the 元數 and the 法數 to obtain the 積數 by analogy with the husband-wife relationship. For calculation, it suffices to take only the following relationship, rather than the metaphor.

```text
3 × 9 = 27
```

### 2. The Roles of the Three Numbers in Division

Division is an operation that uses the result of a multiplication together with one of the two factors to find the remaining factor.

| Name | Role | Modern expression |
| -- | ----------- | ------ |
| 實數 (dividend number) | The number being divided | Dividend |
| 法數 (rule number) | The dividing number | Divisor |
| 商數 (quotient number) | The result obtained by division | Quotient |

The basic form of division is as follows.

```text
實數 ÷ 法數 = 商數
```

For example, in

```text
27 ÷ 3 = 9
```

the role of each number is as follows.

|  Number | Name | Role |
| -: | -- | ------- |
| 27 | 實數 | The number being divided |
|  3 | 法數 | The dividing number |
|  9 | 商數 | The quotient obtained |

The main text's `除數母法而子實母除子而求商也` explains the structure of dividing the 實數 by the 法數 to obtain the 商數 by analogy with the mother-child relationship.

```text
27 ÷ 3 = 9
```

### 3. Finding the Unknown in a Multiplication Equation

In the multiplication equation

```text
3 × y = 27
```

`y` corresponds to the 法數.

| Term | Value |
| -- | -: |
| 元數 |  3 |
| 法數 |  y |
| 積數 | 27 |

To find the 法數, divide the 積數 by the 元數.

```text
法數 = 積數 ÷ 元數
```

Substituting the numerical values gives the following.

```text
y = 27 ÷ 3
y = 9
```

Therefore,

```text
3 × 9 = 27
```

### 4. The Two Division Equations Obtained from a Single Multiplication Equation

Each of the two factors used in a multiplication equation can serve as the divisor for finding the other factor.

```text
元數 × 法數 = 積數
```

From this, the following two division equations arise.

```text
積數 ÷ 元數 = 法數
積數 ÷ 法數 = 元數
```

Applied to `3 × 9 = 27`, this gives the following.

| Number sought | Calculation | Result |
| ------ | -----: | -: |
| 法數     | 27 ÷ 3 |  9 |
| 元數     | 27 ÷ 9 |  3 |

Thus a single multiplication equation is grouped together with the two corresponding division equations as follows.

| Operation | Equation |
| --- | ---------: |
| Multiplication | 3 × 9 = 27 |
| Division | 27 ÷ 3 = 9 |
| Division | 27 ÷ 9 = 3 |

In general, if three numbers `a`, `b`, `c` satisfy the relationship

```text
a × b = c
```

then the following relationships also hold together with it.

```text
c ÷ a = b
c ÷ b = a
```

### 5. The Change of Names According to the Operation

The same number bears different names depending on the role it plays in multiplication and in division.

Comparing `3 × 9 = 27` with `27 ÷ 3 = 9` gives the following.

|  Number | Name in multiplication | Name in division |
| -: | -------- | --------- |
|  3 | 元數       | 法數        |
|  9 | 法數       | 商數        |
| 27 | 積數       | 實數        |

The `積數`, which is the result of multiplication, becomes the `實數`, the number being divided, when division begins.

```text
積數 → 實數
```

Of the two factors in a multiplication, the known number becomes the `法數` of the division, and the remaining factor becomes the `商數` sought by the division.

```text
known factor   → 法數
factor sought  → 商數
```

Therefore, the names `元數` and `法數` are not names fixed to the numbers themselves, but indicate the role each number plays in the current calculation.

### 6. 元數亦稱實數 (The Origin Number Is Also Called the Dividend Number)

`元數亦稱實數` means that the 元數 is also called the 實數. This does not mean that the 元數 and the 實數 always occupy the same position; it is an explanation of nomenclature, to the effect that the original number serving as the basis of a calculation can also be called the 實數 depending on the context.

Still, when distinguishing the roles in multiplication and division, it is clearer to use the terms separately as follows.

| Operation | Initially given value | Basis of operation | Result |
| --- | -------- | ----- | -- |
| Multiplication | 元數       | 法數    | 積數 |
| Division | 實數       | 法數    | 商數 |

### 7. The Mutual Conversion between Multiplication and Division

The relationship between multiplication and division can be summarized in the following table.

| Known numbers | Number sought | Calculation |
| ------- | ------ | ------- |
| 元數, 法數  | 積數     | 元數 × 法數 |
| 積數, 元數  | 法數     | 積數 ÷ 元數 |
| 積數, 法數  | 元數     | 積數 ÷ 法數 |

For example, if the three numbers are `3`, `9`, and `27`, then the following holds.

| Known numbers | Number sought | Equation | Result |
| ------- | ------ | -----: | -: |
| 3, 9    | Product |  3 × 9 | 27 |
| 27, 3   | Other factor | 27 ÷ 3 |  9 |
| 27, 9   | Other factor | 27 ÷ 9 |  3 |

Thus the computational core of this paragraph is the following three equations.

```text
元數 × 法數 = 積數
積數 ÷ 元數 = 法數
積數 ÷ 法數 = 元數
```

This is also connected to the principle of reading the multiplication table in reverse as a division table.

| Multiplication table | Corresponding division table |
| ---------- | ---------- |
| 3 × 9 = 27 | 27 ÷ 3 = 9 |
| 3 × 8 = 24 | 24 ÷ 3 = 8 |
| 3 × 7 = 21 | 21 ÷ 3 = 7 |
| 3 × 6 = 18 | 18 ÷ 3 = 6 |
| 3 × 5 = 15 | 15 ÷ 3 = 5 |
| 3 × 4 = 12 | 12 ÷ 3 = 4 |
| 3 × 3 = 9  | 9 ÷ 3 = 3  |
| 3 × 2 = 6  | 6 ÷ 3 = 2  |
| 3 × 1 = 3  | 3 ÷ 3 = 1  |

In other words, the division table (division gu-gu) of the main text is not a newly enumerated set of separate results, but a table arranged so that the 積數 of the multiplication table (gu-gu) is taken as the 實數 and the 元數 as the 法數, so as to find the 商數 in reverse.



## The Nine-Nine Multiplication Table

![九九母數名圖](https://github.com/gg582/gusuryak-translation/blob/arithmetic/korean/%EC%B4%9D%EB%A1%A0%EC%82%AC%EB%B2%95/02-%EC%88%98%EB%A5%BC-%EB%B0%B0%EC%97%B4%EB%A1%9C-%EC%9D%BD%EB%8A%94-%EB%B2%95%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC/gugu_mosu_myeongdo.png)

上為綱數

The upper number is the gang (綱, guiding) number,

下為目數

and the lower number is the mok (目, subordinate) number.

*In biology and scholarly classification, the gang is the higher-ranking concept and the mok is the lower-ranking one.*

![九九母數象圖](https://github.com/gg582/gusuryak-translation/blob/arithmetic/korean/%EC%B4%9D%EB%A1%A0%EC%82%AC%EB%B2%95/02-%EC%88%98%EB%A5%BC-%EB%B0%B0%EC%97%B4%EB%A1%9C-%EC%9D%BD%EB%8A%94-%EB%B2%95%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC/gugu_mosu_sangdo.png)

右為目數

The right-hand number is the mok number,

左為綱數

and the left-hand number is the gang number.

夫綱而妻目也

The gang number is the husband number, and the mok number is the wife number.

圖即蔡氏範數方圖

The diagram is the "square diagram of model numbers" (範數方圖) spoken of by Master Cai (Cai Chen, a Southern Song philosopher and mathematician).

![九九子數名圖](https://github.com/gg582/gusuryak-translation/blob/arithmetic/korean/%EC%B4%9D%EB%A1%A0%EC%82%AC%EB%B2%95/02-%EC%88%98%EB%A5%BC-%EB%B0%B0%EC%97%B4%EB%A1%9C-%EC%9D%BD%EB%8A%94-%EB%B2%95%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC/gugu_jasu_myeongdo.png)

自上而下橫格有九自右而左直行有九綱第一直行為目直行自上看其相值處即相乘數
Nine horizontal rows are laid from top to bottom, and nine vertical columns are laid from right to left. The first vertical column is taken as the header of the rows and read from the top down; in each cell where a row and a column meet, write the product of the two numbers.

*It is the product of the two members of a pair from the transposed matrix.*

![九九子數象圖](https://github.com/gg582/gusuryak-translation/blob/arithmetic/korean/%EC%B4%9D%EB%A1%A0%EC%82%AC%EB%B2%95/02-%EC%88%98%EB%A5%BC-%EB%B0%B0%EC%97%B4%EB%A1%9C-%EC%9D%BD%EB%8A%94-%EB%B2%95%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC/gugu_jasu_sangdo.png)

右為單數
The right-hand digit is the units place.
左為十數
The left-hand digit is the tens place.
從一而衡十也
Follow the one and lay it across horizontally, and it becomes the tens place.

九九合數口訣
The Nine-Nine Combined-Number Chant (九九合數口訣) — the chant for reciting the multiplication table

一一如一

One one is one.

一二如二

One two is two.

二二為四

Two twos make four.

一三如三

One three is three.

二三為六

Two threes make six.

三三為九

Three threes make nine.

一四如四

One four is four.

二四為八

Two fours make eight.

三四一十二

Three fours are twelve.

四四一十六

Four fours are sixteen.

一五如五

One five is five.

二五得一十

Two fives give ten.

三五一十五

Three fives are fifteen.

四五得二十

Four fives give twenty.

五五二十五

Five fives are twenty-five.

一六如六

One six is six.

二六一十二

Two sixes are twelve.

三六一十八

Three sixes are eighteen.

四六二十四

Four sixes are twenty-four.

五六得三十

Five sixes give thirty.

六六三十六

Six sixes are thirty-six.

一七如七

One seven is seven.

二七一十四

Two sevens are fourteen.

三七二十一

Three sevens are twenty-one.

四七二十八

Four sevens are twenty-eight.

五七三十五

Five sevens are thirty-five.

六七四十二

Six sevens are forty-two.

七七四十九

Seven sevens are forty-nine.

一八如八

One eight is eight.

二八一十六

Two eights are sixteen.

三八二十四

Three eights are twenty-four.
四八三十二

Four eights are thirty-two.

五八得四十

Five eights give forty.

六八四十八

Six eights are forty-eight.

七八五十六

Seven eights are fifty-six.

八八六十四

Eight eights are sixty-four.

一九如九

One nine is nine.

二九一十八

Two nines are eighteen.

三九二十七

Three nines are twenty-seven.

四九三十六

Four nines are thirty-six.

五九四十五

Five nines are forty-five.

六九五十四

Six nines are fifty-four.

七九六十三

Seven nines are sixty-three.

八九七十二

Eight nines are seventy-two.

九九八十一

Nine nines are eighty-one.

*You have read more than a hundred lines of Classical Chinese, but all you have actually done is memorize the multiplication table.*

致加减者存乎乗除

Bringing addition and subtraction to their utmost lies in multiplication and division;

妙乗除者存乎九九

making multiplication and division marvelous lies in the nine-nines (九九).

如言九九八十一

When one says "nine nines are eighty-one (9×9=81)":

九九者九箇九也九九母數也八十一子數也

"nine-nine" means that there are nine nines. The "nine-nine" (9×9) is the mother number (母數, the original number), and the "eighty-one" (81) is the child number (子數, the number born as the result).

如言八九七十二八九者八箇九也九箇八亦為七十二也以八乗九生七十二

Likewise, in saying "eight nines are seventy-two (8×9=72)", "eight-nine" means that there are eight nines, and nine eights also make seventy-two. Multiplying nine by eight gives birth to seventy-two.

八為夫而九為妻也

(Here) the 8 in front becomes the husband (元數), and the 9 behind becomes the wife (法數).

諸數放此有四十五句或該而或省者圖以揭其全訣以提其要也

All the numbers follow this example, making forty-five verses in all; that some are set out in full while others are trimmed and omitted
is so that the diagrams may reveal the whole picture, and the chant may lift out its essentials.
