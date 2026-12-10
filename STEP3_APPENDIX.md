
# Technical appendix of the step 3, present score

## Purpose and data

### A. What the score measures

In the present score we summarise how strong a player's patent position is today in surface drones area, using only what has happened to its patents already. We will use it in the vertical axis of the Magic Quadrant at step 5. We combine the four indicators for the score.

1. Volume: the contribution of the player to the sector
2. Influence: how much the player's inventions influenced other inventions
3. Success: how much of the player's applications got granted.
4. Globalization: how many places the player applied for protection

### B. Data

- We get the data from PATSTAT Global database, querying with the EPO Technology Intelligence Platform.
- For the unit of anaylsis, we use the DOCDB patent family, which represents one invention filed at one or more offices.
- We used the sample of the 8,417 surface-drone families from the landscape, with a priority year between 2000 and
  2025 and at least one named applicant. We did not uniclude the families with utility models.
As date of invention, we use the priority year of its family.
- For success and globalization, we used patent applications at national offices and at the EPO. We did not consider the international (PCT) applications, which cannot themselves be granted, and translations of European patents, because theu would count the same patent twice.

### B. Scoring window

We score the 4,569 families with a priority year from 2012 to 2022.

We have decided to use 2022 as end year because at 2022, the share of granted applications are stable at around 60% but later, from 2023, it drops significantly. Recent applications looks more successful than they are,  because PATSTAT records the application whether it has been granted or not. 

## 2. Players scored

### A. Two separate lists

Chinese universities are 11 of the 15 largest players so only ranking the players by number of families alone would contain almost only the Chinese universities. As chinese univerities are not ogranisations that STX France would acquire or partner with, we  score two lists:

1. Firms: Firms from any country are included, minimum family found is 8 and total players scored that qualifies is 20. In magic quadrant, we can see them as competitors, acquisition targets or partners
2. Research organisations: Only universities, government and non-profit institutes are included. The minimum family is 10 and players scored is 15. They will be used in seperate table for R&D partners and licensors.

So we distinct between practicig and non-practicing entities. For example, a shipbuilder can buy a firm, but it can only collaborate with a university or license its patents. Because the score is based on ranks within a list, the two lists cannot be compared and should be kept different. We do not score individuals and applicants of unknown type.

### B. Minimum portfolio size

With very few families, one patent can change an indicator considerably. With 8 single-application families, one
additional grant raises the share granted by 12.5 percentage points. A minimum size limits this noise. Clarivate (2017)
applies the same principle to whole portfolios, with a threshold of 100 inventions; ours is much lower because we look
at a single, small sector.

The threshold is lower for firms so that smaller non-Chinese firms, such as Boeing (13 families) and SLB (8), can be
scored. Their results are still less certain than those of large portfolios, so we always report the number of families
next to the score. Players outside China with 3 to 7 families, such as Kongsberg, HD Hyundai and Exail (formerly
iXblue, France), are shown in a watchlist with their indicators but without a score or rank.

### 2.3 Company groups and shared families

- **Company groups.** Subsidiaries and spelling variants are combined under their current owner, because STX would deal
  with the group. For example, CSSC includes the former CSIC, Hanwha includes the former DSME, and Boeing includes Liquid
  Robotics. The full list is in the section on company names (A7).
- **Main assumption: Zhuhai Yunzhou (OceanAlpha).** We include applicants named "Yunzhou" in Shenzhen, Jiangsu and
  Yancheng, and "Pearl Hai Yunberg", a literal translation of Zhuhai Yunzhou. They share its name, and the sampled titles
  match its products, but we did not verify ownership in a company registry. The merge raises the group from 87 to
  115 families and from 12th to 7th place among firms.
- **Shared families.** A family owned by several players counts fully for each of them. Within a company group it counts
  once. Volume shares therefore can add up to more than 100%.

## 3. The four indicators

In the formulas, $N_f$ is the set of families of player $f$ in 2012–2022, and $|N_f|$ is their number. Influence, success
and globalization are calculated for each family and then averaged over the player's families, so every invention has
the same weight.

### 3.1 Volume

$$\text{Volume}_f=\frac{|N_f|}{|N|}$$

$|N|$ is the number of **all** sector families in the window (4,569), including those of individuals and small players.

**Why:** the share of patents in a technology field indicates a player's technological position in it (Ernst 1998). We
count families rather than applications, so that one invention filed in five countries is not counted five times.

**Limit:** volume says nothing about quality, and it favours players in countries with high filing activity, above all
China.

### 3.2 Influence

$$\text{Influence}_f=\frac{1}{|N_f^{*}|}\sum_{i\in N_f^{*}}\frac{C_i}{\bar C_{t(i),\,c(i)}}$$

- $C_i$ is the number of distinct families that cite family $i$ within **5 years** of its first publication.
- $\bar C_{t,c}$ is the average of $C$ over the sector families with the same priority year $t$ and the same main CPC
  subclass $c$ (for example B63B, ships, or G05D, control systems). The main subclass is the most frequent one in the
  family, ignoring the Y tagging codes.
- $N_f^{*}$ contains only the player's families whose five years are complete.

**Reading:** 1 means cited as often as comparable sector families; 2 means twice as often.

**Why:** citations received are a common measure of technological impact and are related to the market value of firms
(Hall, Jaffe & Trajtenberg 2005). Citation habits differ between years and fields, so raw counts have to be compared
with similar patents (Hall, Jaffe & Trajtenberg 2001).

**Choices:**
- **Incomplete periods.** Citations are covered up to 2025, so only families first published by 2020 have five complete
  years. Younger families are left out of the average instead of being counted as rarely cited.
- **Minimum number of families.** If fewer than 5 of a player's families have complete citation data, its influence is
  treated as missing. This affects three scored firms: LIG Nex1, CETC and Zhejiang Yiming.
- **Self-citations.** Citations between different families of the same player are kept. Clarivate (2017) excludes them,
  so our measure may favour players that often cite their own work.

**Limit:** influence describes a player's older inventions. Some comparison groups are also small, which makes their
average less reliable.

### 3.3 Success

$$\text{Success}_f=\frac{1}{|N_f|}\sum_{i\in N_f}\frac{g_i}{e_i}$$

- $g_i$ is the share of the family's applications that were granted.
- $e_i$ is the **expected** share: the average, over the same applications, of the usual grant share at the same office
  for the same priority year, calculated on all sector applications in the window.
- Families without any national or EPO application have no success value and are left out of the average.

**Reading:** 1 means granted as often as usual for those offices and years; above 1 means more often.

**Why:** a granted patent has passed an examination, so grants are a signal of quality (Guellec & van Pottelsberghe
2000). The simple grant share is not comparable between players, because offices differ: in our window about 54% of
applications are granted in China and 75% in Korea. A player would look better only because it files at an office that
grants more often. For example, a family filed and granted only in China, where the usual share is 52%, scores
1 / 0.52 = 1.9. The same result in Korea, with a usual share of 77%, scores 1.3.

**Effect of the adjustment:** the Korea Institute of Ocean Science & Technology has a simple grant share of 87%, well above
Wuhan University of Technology (60%). After the adjustment they are almost equal (1.16 and 1.13).

**Small groups:** if an office has fewer than 20 sector applications in a year, we use its average over the whole
window. If it has fewer than 20 in the whole window, we use the sector average. The office-and-year value covers 87% of
applications, the office average 10% and the sector average 3%.

**Limit:** refused, withdrawn and pending applications cannot be separated. Comparing applications from the same year
reduces this problem but does not remove it.

### 3.4 Globalization

$$\text{Globalization}_f=\frac{1}{|N_f|}\sum_{i\in N_f} O_i$$

$O_i$ is the number of distinct offices where family $i$ was filed. The EPO counts as one office, and a family with only
an international (PCT) application counts as 1.

**Reading:** 1 means that every invention is protected at one office only; 2 means two offices on average.

**Why:** each additional office costs money, so applicants protect widely only the inventions they expect to be valuable.
Family size is related to patent value (Harhoff, Scherer & Vopel 2003). For a European shipbuilder, protection outside
China also shows which players may matter in its own markets.

**Limit:** most Chinese players file only in China, so the indicator varies little. Only 5 of the 20 firms are above 1,
and research organisations range from 1.00 to 1.09 except for the Korean institute (1.33). This is one reason why
globalization has a lower weight in the research list. Counting the EPO as one office also understates protection across
several European countries.

---

## References (sections 1–3)

- Clarivate Analytics (2017). *Top 100 Global Innovators Report*.
- Ernst, H. (1998). Patent portfolios for strategic R&D planning. *Journal of Engineering and Technology Management*,
  15(4), 279–308.
- Guellec, D. & van Pottelsberghe de la Potterie, B. (2000). Applications, grants and the value of patent. *Economics
  Letters*, 69(1), 109–114.
- Hall, B. H., Jaffe, A. B. & Trajtenberg, M. (2001). *The NBER Patent Citation Data File: Lessons, insights and
  methodological tools*. NBER Working Paper 8498.
- Hall, B. H., Jaffe, A. B. & Trajtenberg, M. (2005). Market value and patent citations. *RAND Journal of Economics*,
  36(1), 16–38.
- Harhoff, D., Scherer, F. M. & Vopel, K. (2003). Citations, family size, opposition and the value of patent rights.
  *Research Policy*, 32(8), 1343–1363.
- Course lectures, Innovation Management, Politecnico di Torino, A.Y. 2026/27: Theory 2 (practicing and non-practicing
  entities) and Theory 5 (patent valuation).
