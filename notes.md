<!-- Keep section and widget markers. See README.md for editing instructions. -->

<!-- section: s1 -->


## 1. A tudományos gondolkodás és a statisztika szerepe

A fontos szakkifejezéseknél zárójelben megadjuk az angol megfelelőket is.
Így például a tengelymetszet (intercept) és a standard hiba (standard error)
könnyen összekapcsolható a JASP angol felirataival. A 14. fejezetben
kétnyelvű fogalomtár és a kimenetek olvasását segítő feliratjegyzék található.

A pszichológia empirikus tudomány: célja az emberi viselkedés,
a megismerés és az érzelmek megértése szisztematikus
megfigyelések és mérések segítségével.

A pszichológiai jelenségek összetettek, az emberi viselkedés
pedig jelentős változatosságot mutat az egyének és helyzetek
között. Egy valódi pszichológiai hatás sem feltétlenül figyelhető
meg minden egyénnél vagy minden mérés során.


::: note
**A statisztika célja:**


a megfigyelt adatok összefoglalása, a populációs jellemzők
becslése és a tudományos hipotézisek vizsgálata a
bizonytalanság figyelembevételével.
:::

Például egy kutató vizsgálhatja azt, hogy az alvásmegvonás
rontja-e az emlékezeti teljesítményt. Még ha az alvásmegvonás
után valóban alacsonyabb átlagot is talál, **meg kell vizsgálnia,
hogy mekkora a különbség, mennyire változékonyak az adatok,
és mennyire egyeztethető össze az eredmény a véletlen
mintavételi ingadozással.**


### 1.1. Populáció és minta (population and sample)

**Populáció, alapsokaság (population):** azon egyének vagy megfigyelések
teljes összessége, amelyről következtetéseket szeretnénk levonni.

**Minta (sample):** a populáció azon részhalmaza,
amelyből ténylegesen adatokat gyűjtünk.

| Populációs paraméter (population parameter) | Mintastatisztika (sample statistic) |
| --- | --- |
| Várható érték (sokasági átlag): \(\mu\) | Mintaátlag: \(\bar{x}\) |
| Szórás: \(\sigma\) | Szórás: \(s\) |
| Véges sokaság elemszáma: \(N\) | Mintaelemszám: \(n\) |

A populációs paraméterek (population parameters) általában ismeretlenek.
A mintából számított statisztikákkal (sample statistics) becsüljük őket.
A minta azonban csak bizonytalan információt szolgáltat
a teljes populációról.


### 1.2. Leíró és következtető statisztika (descriptive and inferential statistics)

**Leíró statisztika (descriptive statistics):** a ténylegesen megfigyelt
adatok jellemzése, például átlag, szórás és gyakoriság segítségével.

**Következtető statisztika (inferential statistics):** a mintából kiindulva
a populációra vonatkozó következtetések levonása, a mintavételi
bizonytalanság figyelembevételével.

A leíró statisztika kérdése:
*Milyenek a megfigyelt adatok?*

A következtető statisztika kérdése:
*Mit tudhatunk meg az adatokból a populációról?*



<!-- section: s2 -->


## 2. Leíró statisztika

A leíró statisztikában a **középértékek (measures of central tendency)** az adatok központi
elhelyezkedését, a **szóródási mutatók (measures of dispersion)** a változékonyságukat,
az **alakmutatók (measures of shape)** pedig az eloszlás alakját jellemzik.


### 2.1. Középértékek (measures of central tendency)


#### Átlag, számtani közép (mean, arithmetic mean)

Az átlag a megfigyelések összegének és számának hányadosa.


::: formula
\[
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
\]
:::


::: example
**Példa:**

 2, 4, 4, 6, 9.

\[
\bar{x}=\frac{2+4+4+6+9}{5}=5
\]
:::

Az átlag minden megfigyelést figyelembe vesz,
de érzékeny a szélsőséges értékekre.


#### Medián (median)

A nagyság szerint sorba rendezett adatok középső értéke.
A példában a medián 4. Páros elemszám esetén a két
középső érték átlagát vesszük. A medián kevésbé érzékeny
a szélsőséges értékekre.


#### Módusz (mode)

A leggyakrabban előforduló érték. A példában 4.
Egy eloszlásnak több módusza is lehet.


### 2.2. Szóródási mutatók (measures of dispersion)

A szóródási mutatók azt jellemzik, hogy a megfigyelések
mennyire különböznek egymástól. Két eloszlásnak lehet
azonos átlaga, miközben szóródásuk jelentősen eltér.


{{widget:dispersionChart}}


#### Terjedelem (range)

A legnagyobb és legkisebb érték különbsége.


::: formula
\[
R=x_{\max}-x_{\min}
\]
:::

A példában \(9-2=7\). Könnyen kiszámítható,
de érzékeny a szélsőséges megfigyelésekre.


#### Variancia, szórásnégyzet (variance)

A megfigyelések átlagtól vett négyzetes eltérései alapján
számított változékonysági mutató.


::: formula
\[
s^2=\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}
\]
:::

Az itt használt, \(n-1\) nevezőjű mutató neve
**korrigált tapasztalati szórásnégyzet (unbiased sample variance)**, másként korrigált mintavariancia.
Független, azonos eloszlású, véges varianciájú megfigyelések esetén
torzítatlanul becsüli a sokasági varianciát; szabadságfoka \(n-1\).
Az \(n\) nevezővel számított változat a korrigálatlan tapasztalati szórásnégyzet.
Mindkettő varianciamutató; a nevezőt és a becslés célját mindig különítsük el.


#### Szórás (standard deviation, SD)


::: formula
\[
s=\sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}
\]
:::

A szórás a variancia négyzetgyöke.
Az eredeti mérési egységben fejezzük ki.
Az itt szereplő \(s\) pontos neve **korrigált tapasztalati szórás (sample standard deviation)**;
a jegyzet további részében ezt röviden mintaszórásnak nevezzük.



#### Interkvartilis terjedelem (interquartile range, IQR)


::: formula
\[
IQR=Q_3-Q_1
\]
:::

A harmadik és első kvartilis különbsége.
Az adatok középső 50%-ának szóródását jellemzi,
és kevésbé érzékeny a kiugró értékekre.


### 2.3. Alakmutatók: ferdeség és csúcsosság

#### Ferdeség (aszimmetria; skewness)

A **ferdeség** az eloszlás aszimmetriáját jellemzi.
A szóródási mutatókat kiegészítő **alakmutató**;
számszerű jellemzésére ferdeségi együtthatót használunk.

- **Pozitív (jobbra) ferdeség:** az eloszlás jobb oldali farka hosszabb, a nagy értékek irányába nyúlik.
- **Negatív (balra) ferdeség:** a bal oldali farok hosszabb, a kis értékek irányába nyúlik.
- **Nulla ferdeség:** jellemző a szimmetrikus eloszlásokra, de önmagában nem bizonyítja a szimmetriát vagy a normalitást.

::: example
**Példa:** A reakcióidők eloszlása gyakran jobbra ferde:
sok válasz viszonylag gyors, néhány azonban nagyon lassú.
Egy könnyű teszten sok magas és néhány alacsony pontszám
balra ferde eloszlást eredményezhet.
:::

#### Csúcsosság (kurtosis)

A **csúcsosság** az eloszlás alakját jellemző mutató.
A JASP leíró statisztikai táblázatának **Kurtosis** értéke
a mintanagyságra korrigált **excess kurtosis** (többletcsúcsosság).
Jelöljük ezt \(K\)-val. A normális eloszláshoz tartozó elméleti referenciaértéke 0.


### 2.4. Melyik mutatót válasszuk?

| Adatok jellemzője | Ajánlott mutató |
| --- | --- |
| Közel szimmetrikus eloszlás | Átlag és szórás |
| Erősen ferde eloszlás | Medián és IQR |
| Kategorikus változó | Gyakoriság, százalék |
| Szélső értékek bemutatása | Minimum, maximum, terjedelem |



<!-- section: s3 -->


## 3. Valószínűség és véletlen ingadozás

A valószínűség azt fejezi ki, hogy egy adott
valószínűségi modellben mennyire valószínű
egy esemény bekövetkezése.

- \(P=0\): az esemény valószínűsége nulla.
- \(P=0{,}5\): 50%-os valószínűség.
- \(P=1\): az esemény 1 valószínűséggel következik be.

Véges, egyenlő esélyű kimenetelekkel leírt modellekben a 0 lehetetlen,
az 1 biztos eseménynek felel meg. Folytonos eloszlásnál egy konkrét
érték felvételének valószínűsége 0 lehet anélkül, hogy az érték lehetetlen volna.

Véges számú, egyenlő valószínűségű elemi kimenetel esetén
a klasszikus valószínűség így számítható:

::: formula
\[
P=\frac{\text{kedvező kimenetelek száma}}{\text{összes kimenetel száma}}
\]
:::



Egy szabályos pénzérme feldobásakor a fej
valószínűsége \(0{,}5\). Tíz dobásból azonban nem
feltétlenül kapunk pontosan öt fejet.

Ez a **véletlen ingadozás**:
a megfigyelt eredmények eltérhetnek a várható értéktől
akkor is, ha a mögöttes valószínűség változatlan.


### 3.1. Véletlen ingadozás a pszichológiában

A reakcióidők, memóriapontszámok és más pszichológiai
mérések változnak a résztvevők között és az ismételt
mérések során is.

Tegyük fel, hogy két populáció átlagos reakcióideje
azonos. Két véletlenül kiválasztott mintában mégis
kaphatunk 510 és 520 ms-os mintaátlagot.


::: note
**Fontos:**


A mintaátlagok közötti különbség nem bizonyítja
automatikusan a populációs átlagok különbségét.
A következtető statisztika ezt a bizonytalanságot
kezeli.
:::



<!-- section: s4 -->


## 4. A normális eloszlás és a z-pontszám


### 4.1. Normális eloszlás (normal distribution)

A normális eloszlás szimmetrikus, haranggörbe alakú
folytonos valószínűségi eloszlás.

Két paramétere az átlag (\(\mu\)), amely a középpontot,
és a szórás (\(\sigma\)), amely a szélességet határozza meg.


{{widget:normalChart}}

Normális eloszlás esetén megközelítőleg:

- Az értékek 68%-a az átlagtól számított 1 szóráson belül található.
- Az értékek 95%-a az átlagtól számított 2 szóráson belül található.
- Az értékek 99,7%-a az átlagtól számított 3 szóráson belül található.

Nem minden pszichológiai változó normális eloszlású.
Például a reakcióidők gyakran jobbra ferdék.


### 4.2. z-pontszám (z-score)

A z-pontszám azt fejezi ki, hogy egy megfigyelés
hány populációs szórásnyira található az átlagtól.


::: formula
\[
z=\frac{x-\mu}{\sigma}
\]
:::

A pozitív z-érték átlag feletti, a negatív
átlag alatti megfigyelést jelent.


::: example
**Példa:**

 Egy intelligenciateszt átlaga 100,
szórása 15. Egy személy 130 pontot ér el.

\[
z=\frac{130-100}{15}=2
\]

A pontszám két szórással van az átlag fölött.
Normális eloszlás esetén az értékek körülbelül
97,7%-a ez alatt található.
:::



<!-- section: s5 -->


## 5. Mintavételi eloszlások és standard hiba


### 5.1. Mi a mintavételi eloszlás?

Tegyük fel, hogy a populáció átlagos
intelligenciapontszáma 100.

Véletlenszerűen kiválasztunk 30 embert, és
kiszámítjuk az átlagukat. Ez lehet például 103.
Egy második mintában 98, egy harmadikban 101.

Ha ezt több ezerszer, mindig azonos mintanagysággal megismételjük,
és a mintaátlagokat ábrázoljuk, szemléltethetjük
**a mintaátlag mintavételi eloszlását**.
Az elméleti mintavételi eloszlás a mintaátlag lehetséges értékeit
és a hozzájuk tartozó valószínűségeket írja le.


::: note
A megfigyelések eloszlása az egyének
közötti változékonyságot írja le.
A mintaátlag mintavételi eloszlása azt mutatja meg,
hogyan változnának a mintaátlagok ismételt mintavételek során.
:::

A mintavételi eloszlás szemléltetése: [ismételt mintavételi szimuláció](https://www.esci-dances.thenewstatistics.com/).

### 5.2. Standard hiba (standard error, SE)

Egy statisztikai mutató mintavételi eloszlásának (sampling distribution)
szórását standard hibának nevezzük.

Az átlag standard hibája független, azonos
eloszlású megfigyelések esetén:


::: formula
\[
SE_{\bar{x}}=\frac{\sigma}{\sqrt{n}}
\]
:::

Mivel a populációs szórás általában ismeretlen,
a standard hibát a mintaszórással becsüljük:


::: formula
\[
\widehat{SE}_{\bar{x}}=\frac{s}{\sqrt{n}}
\]
:::

Azonos mintaelemszám mellett a nagyobb szórás nagyobb standard hibát
eredményez; azonos szórás mellett a nagyobb mintaelemszám kisebb standard hibával jár.


::: example
**Példa:**

 100 hallgató szorongáspontszámának
szórása 20.

\[
\widehat{SE}_{\bar{x}}=\frac{20}{\sqrt{100}}=2
\]

400 hallgató esetén, azonos szórással:

\[
\widehat{SE}_{\bar{x}}=\frac{20}{\sqrt{400}}=1
\]
:::


{{widget:standard-error}}


### 5.3. Centrális határeloszlás-tétel (central limit theorem)

Független, azonos eloszlású, véges és pozitív varianciájú megfigyelések
esetén a mintaátlag mintavételi eloszlása nagy mintában normális
eloszlással közelíthető, akkor is, ha a populáció eloszlása nem normális.
Pontosabban a standardizált mintaátlag eloszlása tart a standard normális eloszláshoz.

Ez nem azt jelenti, hogy maguk az adatok válnak
normális eloszlásúvá. A tétel a mintaátlagok
eloszlására vonatkozik.

Nincs olyan univerzális mintaelemszám, például \(n=30\), amely minden
populáció esetén garantálná a megfelelő normális közelítést.
A szükséges mintanagyság az eloszlás alakjától is függ; erős ferdeség
és szélsőséges értékek mellett nagyobb mintára lehet szükség.



<!-- section: s6 -->


## 6. Tudományos hipotézisek és NHST

Az **NHST** a nullhipotézis szignifikanciavizsgálatának angol rövidítése
(*null hypothesis significance testing*).


### 6.1. Tudományos és statisztikai hipotézisek

A tudományos hipotézis egy jelenségre vonatkozó
magyarázat vagy előrejelzés.

Például: *Az alvásmegvonás rontja az
emlékezeti teljesítményt.*

Ennek statisztikai vizsgálatához populációs
paraméterekre vonatkozó hipotéziseket fogalmazunk meg.


#### Nullhipotézis (null hypothesis, \(H_0\))

Általában azt állítja, hogy a vizsgált
populációs különbség vagy hatás nulla.


::: formula
\[
H_0:\mu_1=\mu_2
\]
:::


#### Alternatív hipotézis, ellenhipotézis (alternative hypothesis, \(H_1\))

A nullhipotézissel versengő állítás,
amely szerint a populációs paraméter eltér
a nullhipotézis szerinti értéktől.


::: formula
\[
H_1:\mu_1\neq\mu_2
\]
:::


### 6.2. Egyoldali és kétoldali hipotézisek

**Kétoldali hipotézis (two-sided hypothesis):** a különbség
bármelyik irányban megjelenhet.


::: formula
\[
H_1:\mu_1\neq\mu_2
\]
:::

**Egyoldali hipotézis (one-sided hypothesis):** a kutató
előre meghatározott irányú különbséget vizsgál.


::: formula
\[
H_1:\mu_1<\mu_2
\]
:::

Az irányt az eredmények megtekintése előtt
kell kiválasztani és indokolni.
Általában a kétoldali próba az alapértelmezett.


### 6.3. Az NHST lépései

1. Megfogalmazzuk a \(H_0\) és \(H_1\) hipotézist.
2. Előre kiválasztjuk a szignifikanciaszintet (\(\alpha\)).
3. Kiszámítjuk a próbastatisztikát és a p-értéket.
4. Összehasonlítjuk a p-értéket az \(\alpha\)-val.
5. Elvetjük vagy nem vetjük el a nullhipotézist.


::: note
Ha \(p\leq\alpha\), elvetjük \(H_0\)-t.<br>


Ha \(p>\alpha\), nem vetjük el \(H_0\)-t.<br>


Az NHST nem számítja ki közvetlenül annak
valószínűségét, hogy \(H_0\) vagy \(H_1\) igaz.
:::



<!-- section: s7 -->


## 7. Próbastatisztikák, z-értékek és t-értékek


### 7.1. Próbastatisztika

A **próbastatisztika (test statistic)** a mintából számított mennyiség,
amellyel a statisztikai hipotézist vizsgáljuk. A z- és t-próbákban
a becslés és a nullhipotézis szerinti érték különbségét
a becslés standard hibájához viszonyítjuk. Az alábbi alak ezekre
a standardizált különbségekre vonatkozik, nem minden próbastatisztikára.
A Pearson-féle r például önmagában nem ilyen standardhiba-hányados.


::: formula
\[
\text{Próbastatisztika}
=
\frac{\text{Megfigyelt becslés}-\text{Hipotetikus érték}}
{\text{Standard hiba}}
\]
:::

Egy 10 pontos különbség 2 pontos standard hiba
mellett szélsőségesebb, mint 20 pontos standard
hiba mellett.


### 7.2. z-próbastatisztika (u-próba)

Ismert populációs szórás és normális populációs eloszlás esetén
a várható érték vizsgálatára z-próbát használhatunk.
Magyar tananyagokban ez gyakran **u-próba** néven szerepel.
Nagy mintában megfelelő feltételek mellett közelítő eljárásként is alkalmazható.


::: formula
\[
z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
\]
:::

A 2-es z-próbastatisztika azt jelenti, hogy a
mintaátlag két standard hibával van a
nullhipotézis szerinti átlag fölött.

Ez nem azonos az egyéni z-pontszámmal:
ott a nevező a populációs szórás,
itt a mintaátlag standard hibája.


### 7.3. t-próbastatisztika

A pszichológiai kutatásokban a populáció szórása
rendszerint ismeretlen, ezért a mintából becsüljük.


::: formula
\[
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
\]
:::

A t-érték azt mutatja meg, hogy a megfigyelt
átlag hány becsült standard hibával tér el
a nullhipotézisben feltételezett átlagtól.


### 7.4. A t-eloszlás

A t-eloszlás hasonlít a standard normális eloszláshoz,
de szélső tartományaiban nagyobb a valószínűségtömeg (vastagabb a farka):
az abszolút értékben nagy értékek gyakrabban fordulnak elő.
Ez a populációs szórás becsléséből eredő
többletbizonytalanságot tükrözi.

A t-eloszlás alakja a szabadságfoktól (\(df\)) függ.
Egymintás t-próbánál:


::: formula
\[
df=n-1
\]
:::

A szabadságfok növekedésével a t-eloszlás
a standard normális eloszláshoz közelít.


::: note
A p-érték meghatározásához
a t-értéken kívül a szabadságfokot és a
próba egy- vagy kétoldali jellegét is ismernünk kell.
:::



<!-- section: s8 -->


## 8. A p-érték és a statisztikai szignifikancia


### 8.1. A p-érték meghatározása

A **p-érték (p-value)** annak a valószínűsége,
hogy a nullhipotézis és a statisztikai modell
helyességét feltételezve a megfigyelttel azonos vagy
annál szélsőségesebb próbastatisztika-értéket kapjunk,
a próba által meghatározott irányban vagy irányokban.

Röviden: mekkora a valószínűsége egy legalább ilyen szélsőséges
eredménynek, ha a nullhipotézis és a modell feltételei teljesülnek?

A kis p-érték azt jelenti, hogy a megfigyelt
eredmény viszonylag szokatlan lenne a nullhipotézist és a próba
feltevéseit együttesen tartalmazó nullmodell mellett.


### 8.2. Mit nem jelent a p-érték?

- A \(p=0{,}03\) nem jelenti azt, hogy 3% a nullhipotézis igazságának valószínűsége.
- Nem jelenti azt, hogy 97% az alternatív hipotézis igazságának valószínűsége.
- Nem jelenti azt, hogy 3% a valószínűsége annak, hogy az eredmény pusztán véletlenül keletkezett.
- Nem mutatja meg a hatás nagyságát vagy gyakorlati jelentőségét.


### 8.3. Szignifikanciaszint (significance level)

A szignifikanciaszint (\(\alpha\)) előre meghatározott
döntési küszöb. Gyakori választás az \(\alpha=0{,}05\).

| p-érték | Döntés \(\alpha=0{,}05\) mellett |
| --- | --- |
| 0,003 | \(H_0\) elvetése |
| 0,041 | \(H_0\) elvetése |
| 0,049 | \(H_0\) elvetése |
| 0,051 | Nem vetjük el \(H_0\)-t |
| 0,300 | Nem vetjük el \(H_0\)-t |

A 0,05-ös küszöb konvenció. A \(p=0{,}049\) és
\(p=0{,}051\) között nincs éles tartalmi határ,
még ha a hagyományos besorolásuk különbözik is.


### 8.4. Döntés az alternatív hipotézisről

Ha a p-érték kellően kicsi, elvetjük a
nullhipotézist a meghatározott alternatív
hipotézis javára.

Ha \(p>\alpha\), nem vetjük el a nullhipotézist.
Ez **nem jelenti \(H_0\) elfogadását vagy
bizonyítását**.

A nem szignifikáns eredmény mögött állhat
valóban nulla hatás, de elégtelen mintaelemszám
vagy nagy mérési változékonyság is.


### 8.5. Első- és másodfajú hibák (Type I and Type II errors)

| Döntés | \(H_0\) igaz | \(H_0\) hamis |
| --- | --- | --- |
| \(H_0\) elvetése | Elsőfajú hiba | Helyes elvetés |
| Nem vetjük el \(H_0\)-t | Helyes döntés | Másodfajú hiba |

**Elsőfajú hiba (Type I error):** igaz nullhipotézis
elvetése. Megfelelően kalibrált próba esetén
ennek valószínűségét \(\alpha\) szabályozza.

**Másodfajú hiba (Type II error):** hamis nullhipotézis
elvetésének elmulasztása. Valószínűségét \(\beta\) jelöli.

A **próba ereje**, másként **statisztikai erő** (power):


::: formula
\[
\text{Power}=1-\beta
\]
:::

A próba ereje annak valószínűsége,
hogy egy meghatározott valódi hatás fennállásakor
elvetjük a nullhipotézist.

A nagyobb minta, a kisebb változékonyság
és a nagyobb valódi hatás általában növeli
a statisztikai erőt.



<!-- section: s9 -->


## 9. A három alapvető t-próba

A független mintás t-próbát **független kétmintás t-próbának**,
a páros mintás t-próbát **páros t-próbának** vagy
**összetartozó mintás t-próbának** is nevezik.

Mindhárom t-próba egy átlagos különbséget
viszonyít annak becsült standard hibájához.

| Próba | Kutatási kérdés | Adatszerkezet |
| --- | --- | --- |
| Egymintás | Eltér-e egy átlag egy referenciaértéktől? | Egy minta |
| Független mintás | Különbözik-e két populáció átlaga? | Két független csoport |
| Páros mintás | Eltér-e nullától az átlagos páron belüli különbség? | Összetartozó mérések |


### 9.1. Egymintás t-próba (one-sample t-test)

Egy populációs átlagot hasonlítunk
össze egy meghatározott referenciaértékkel.


::: example
**Példa:**

 Egy memóriateszt referenciaátlaga
100 pont. Egy 25 fős minta átlaga 106, szórása 12.

\[
H_0:\mu=100
\]

\[
H_1:\mu\neq100
\]


::: formula
\[
t=\frac{106-100}{12/\sqrt{25}}=2{,}50
\]
:::



\[
df=25-1=24
\]

**Eredmény:**


\(t(24)=2{,}50,\quad p\approx0{,}020\).
:::

Mivel \(p<0{,}05\), elvetjük \(H_0\)-t.
Statisztikailag szignifikáns bizonyítékot
találtunk arra, hogy a populációs átlag eltér 100-tól.


### 9.2. Független mintás t-próba (independent samples t-test)

Két független csoport populációs átlagát
hasonlítjuk össze.


::: example
**Példa:**

 Egy mindfulness-tréninget
végző és egy kontrollcsoport figyelmi teljesítménye.

|  | Tréning | Kontroll |
| --- | --- | --- |
| \(n\) | 25 | 25 |
| Átlag | 80 | 70 |
| SD | 15 | 15 |



\[
H_0:\mu_1-\mu_2=0
\]

\[
H_1:\mu_1-\mu_2\neq0
\]
:::

A Student-féle független mintás t-próba
összevont szórást (pooled standard deviation) használ:


::: formula
\[
s_p=
\sqrt{
\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}
{n_1+n_2-2}
}
\]
:::


::: formula
\[
t=
\frac{\bar{x}_1-\bar{x}_2}
{s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}}
\]
:::

A példában az összevont szórás 15,
a különbség standard hibája körülbelül 4,24.


::: formula
\[
t=
\frac{80-70}
{15\sqrt{\frac{1}{25}+\frac{1}{25}}}
\approx2{,}36
\]
:::

A szabadságfok:


::: formula
\[
df=n_1+n_2-2=48
\]
:::

**Eredmény:**
\(t(48)=2{,}36,\quad p\approx0{,}022\).

Elvetjük \(H_0\)-t. A csoportok átlagos figyelmi
teljesítménye között szignifikáns különbség van.

A szignifikáns különbség önmagában nem
bizonyít oksági kapcsolatot. Ehhez a
kutatási elrendezést is figyelembe kell venni.


#### Student- és Welch-féle t-próba

A Student-féle változat azonos populációs varianciákat
(**szóráshomogenitást**, homogeneity of variances) feltételez. A Welch-féle változat
nem igényli ezt a feltételt, ezért gyakran
előnyösebb alapértelmezett választás.


::: formula
\[
t_{\mathrm{Welch}}=
\frac{\bar{x}_1-\bar{x}_2}
{\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}}
\]
:::

A Welch-próba módosított szabadságfokot használ.


### 9.3. Páros mintás t-próba (paired samples t-test)

Összetartozó megfigyeléseket hasonlítunk össze,
például ugyanazon személyek beavatkozás előtti
és utáni pontszámait.


::: example
**Példa:**

 16 résztvevő szorongását
mérjük egy beavatkozás előtt és után.

A különbségpontszámokat (difference scores) így határozzuk meg:



\[
d_i=x_{i,\text{előtte}}-x_{i,\text{utána}}
\]

Átlagos különbség: 4 pont.<br>
A különbségpontszámok szórása: 6 pont.



\[
H_0:\mu_d=0
\]

\[
H_1:\mu_d\neq0
\]


::: formula
\[
t=\frac{\bar{d}}{s_d/\sqrt{n}}
=\frac{4}{6/\sqrt{16}}
\approx2{,}67
\]
:::



\[
df=16-1=15
\]

**Eredmény:**


\(t(15)=2{,}67,\quad p\approx0{,}018\).
:::

Elvetjük \(H_0\)-t. A beavatkozás előtti és
utáni mérések átlagos különbsége
statisztikailag szignifikáns.


::: note
**Fontos összefüggés:**


a páros mintás t-próba matematikailag
egy egymintás t-próba, amelyet a
párok különbségpontszámain végzünk el.
:::



<!-- section: s10 -->


## 10. A t-próbák előfeltételei

A t-próbák érvényessége a statisztikai
modell feltételeinek teljesülésétől függ.

| Próba | Fontos feltételek |
| --- | --- |
| Egymintás | Független megfigyelések; kis mintás pontos következtetéshez normális populációs eloszlás. |
| Független mintás | Független megfigyelések; kis mintás következtetéshez csoportonkénti normalitás; a Student-változatnál szóráshomogenitás is szükséges. A Welch-próba szabadságfokának meghatározása közelítő eljárás. |
| Páros mintás | Független párok; értelmezhető párosítás; kis mintás pontos következtetéshez a különbségpontszámok normalitása. |

A próbák érzékenyek lehetnek a szélsőséges
kiugró értékekre, különösen kis mintában.

A páros mintás t-próba normalitási feltétele
a különbségpontszámokra vonatkozik, nem
feltétlenül a nyers mérésekre.

A t-próbák mérsékelt normalitássértés mellett
gyakran robusztusak, de az erős ferdeség,
a kiugró értékek és a függő megfigyelések
veszélyeztethetik az érvényességet.

### 10.1. Ha a normalitási feltétel sérül: Mann–Whitney-próba

Két **független csoport** összehasonlításakor, ha a normalitás
jelentősen sérül, különösen kis mintában, a független mintás t-próba
helyett szóba jöhet a **Mann–Whitney-féle U-próba (Mann–Whitney U test)**.
Ez nemparaméteres, rangokon alapuló eljárás, amely nem feltételez
normális eloszlást. Feltétele azonban a megfigyelések függetlensége
és legalább ordinális mérési szintje.

A próba a két csoport értékeinek együttes rangsorolására épül.
Nem közvetlenül az átlagok különbségét vizsgálja; azonos alakú,
egymáshoz képest csak eltolódó eloszlások esetén a mediánok
különbségére vonatkozó következtetésként is értelmezhető.
Eltérő eloszlásalak mellett a szignifikáns eredmény nem feltétlenül
jelent mediánkülönbséget.

::: note
A Mann–Whitney-próba **független mintákra** alkalmazható,
ezért nem helyettesíti a páros mintás t-próbát.
Összetartozó méréseknél más eljárás, például megfelelő feltételek
mellett a Wilcoxon-féle előjeles rangpróba jöhet szóba.
A normalitás kisebb sérülése nem teszi automatikusan szükségessé
a t-próba lecserélését; a mintanagyságot, a kiugró értékeket
és a kutatási kérdést is figyelembe kell venni.
:::



<!-- section: s11 -->


## 11. Hatásméretek és konfidenciaintervallumok

A **hatásméret (effect size)** és a **hatásnagyság** egyaránt használatos magyar elnevezés.
A **konfidenciaintervallum** másik bevett neve **megbízhatósági intervallum (confidence interval)**.

A statisztikai szignifikancia nem azonos
a hatás nagyságával vagy gyakorlati jelentőségével.

Nagy mintában nagyon kicsi hatás is lehet statisztikailag szignifikáns.
Kis mintában gyakorlati szempontból nagy hatás is maradhat
statisztikailag nem szignifikáns.


### 11.1. Cohen-féle d (Cohen’s d)

A Cohen-féle d a különbséget
szórásegységekben fejezi ki.

Egymintás próba:


::: formula
\[
d=\frac{\bar{x}-\mu_0}{s}
\]
:::

Független minták, összevont szórással:


::: formula
\[
d=\frac{\bar{x}_1-\bar{x}_2}{s_p}
\]
:::

Páros minták egyik gyakori mutatója:


::: formula
\[
d_z=\frac{\bar{d}}{s_d}
\]
:::

| Cohen-féle d abszolút értéke | Hagyományos értelmezés |
| --- | --- |
| 0,20 | Kis hatás |
| 0,50 | Közepes hatás |
| 0,80 | Nagy hatás |

Ezek csak hozzávetőleges támpontok,
nem univerzális határértékek.
A mutató előjele az összehasonlítás irányát jelzi.


### 11.2. Konfidenciaintervallum (confidence interval)

A konfidenciaintervallum a populációs
paraméter intervallumbecslése.

Egy átlag 95%-os t-alapú konfidenciaintervalluma:


::: formula
\[
CI_{95\%}=
\bar{x}\pm t_{0.975,df}\,
\widehat{SE}_{\bar{x}}
\]
:::


::: example
**Példa:**

 Átlag = 106, SE = 2,4,
\(df=24\), kritikus \(t\approx2{,}064\).

\[
106\pm2{,}064\times2{,}4
\]

\[
CI_{95\%}=[101{,}05;\ 110{,}95]
\]
:::

Az intervallum nem tartalmazza a 100-as
nullhipotézis szerinti értéket, ami összhangban
van a kétoldali t-próba 0,05-ös szinten
szignifikáns eredményével.


::: note
A 95%-os konfidenciaintervallumot olyan eljárással
számítjuk, amely megfelelő feltételek mellett
az ismételt mintavételek 95%-ában tartalmazza
a valódi populációs paramétert.
Nem azt jelenti, hogy a konkrét, rögzített
paraméter 95%-os valószínűséggel esik
az adott intervallumba.
:::



<!-- section: s12 -->


## 12. Melyik t-próbát válasszuk?


{{widget:test-selector}}



<!-- section: s13 -->


## 13. Statisztikai eredmények közlése

A pszichológiában a statisztikai eredményeket
az APA-stílus szerint közöljük.

A t-próba közlése rendszerint tartalmazza
az átlagokat, szórásokat, t-értéket,
szabadságfokot, p-értéket, valamint lehetőség
szerint a hatásméretet és konfidenciaintervallumot.


::: example
**Szignifikáns eredmény:**

<br>


A független mintás t-próba alapján a
tréningcsoport (\(M=80,\ SD=15\)) szignifikánsan
magasabb pontszámot ért el, mint a kontrollcsoport
(\(M=70,\ SD=15\)),
\(t(48)=2{,}36,\ p=0{,}022,\ d=0{,}67\).
:::


::: example
**Nem szignifikáns eredmény:**

<br>


A két csoport memóriateljesítménye közötti
különbség nem volt szignifikáns,
\(t(48)=1{,}12,\ p=0{,}268\).
:::

A nem szignifikáns eredmény nem bizonyítja
a különbség hiányát. Az értelmezés során
a becslés bizonytalanságát és a hatás
pszichológiai jelentőségét is figyelembe kell venni.



<!-- section: s14 -->


## 14. A legfontosabb fogalmak összefoglalása

| Fogalom                                                       | Meghatározás                                                                                                                                                           |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Átlag (mean)                                                  | A megfigyelések számtani közepe.                                                                                                                                       |
| Medián (median)                                               | A rendezett adatok középső értéke; páros elemszámnál a két középső érték átlaga.                                                                                       |
| Módusz (mode)                                                 | A leggyakrabban előforduló érték.                                                                                                                                      |
| Variancia, szórásnégyzet (variance)                           | Az átlagtól vett négyzetes eltéréseken alapuló szóródási mutató. A korrigálatlan mintabeli változat n-nel, a korrigált n−1-gyel osztja az eltérések négyzetösszegét.   |
| Szórás (standard deviation, SD)                               | A variancia négyzetgyöke; a szóródást az eredeti mértékegységben fejezi ki. Nem az abszolút eltérések egyszerű átlaga.                                                 |
| Interkvartilis terjedelem (interquartile range, IQR)          | A felső és az alsó kvartilis különbsége: \(Q_3-Q_1\).                                                                                                                  |
| Ferdeség (skewness)                                           | Az eloszlás aszimmetriájának mutatója.                                                                                                                                 |
| Csúcsosság (kurtosis)                                         | Alakmutató; a JASP a normális eloszlásnál 0 referenciaértékű, korrigált excess kurtosist közli.                                                                        |
| Valószínűség (probability)                                    | Egy eseményhez rendelt, 0 és 1 közötti szám a modellben. A kedvező és összes kimenetel számának hányadosa véges, egyenlő esélyű elemi kimenetelek esetén alkalmazható. |
| Normális eloszlás (normal distribution)                       | Szimmetrikus, haranggörbe alakú folytonos valószínűségi eloszlás.                                                                                                      |
| z-pontszám (z-score)                                          | Az átlagtól való eltérés szórásegységekben.                                                                                                                            |
| Mintavételi eloszlás (sampling distribution)                  | Egy statisztika eloszlása azonos méretű ismételt mintákban.                                                                                                            |
| Standard hiba (standard error, SE)                            | Egy statisztika mintavételi eloszlásának szórása; a becslés bizonytalanságát jellemzi.                                                                                 |
| Nullhipotézis (null hypothesis, \(H_0\))                      | A statisztikai próba kiinduló állítása, például a populációs átlagkülönbség nulla.                                                                                     |
| Ellenhipotézis (alternative hypothesis, \(H_1\))              | A nullhipotézissel szemben megfogalmazott statisztikai állítás.                                                                                                        |
| t-érték (t-statistic)                                         | A becslés és a nullhipotézis szerinti érték eltérése a becsült standard hibához viszonyítva.                                                                           |
| t-eloszlás (t-distribution)                                   | A t-próbák referenciaeloszlása a megfelelő feltételek mellett.                                                                                                         |
| Szabadságfok (degrees of freedom, df)                         | A becslésekhez és korlátozásokhoz igazodó információmennyiség; az egymintás t-próbában például n−1.                                                                    |
| p-érték (p-value)                                             | A megfigyelttel azonos vagy annál szélsőségesebb próbastatisztika-érték valószínűsége a nullhipotézis és a modell feltételei mellett.                                  |
| Szignifikanciaszint (significance level, \(\alpha\))          | Az elsőfajú hiba valószínűségének előre rögzített felső korlátja; a p-értékkel összevetett döntési küszöb.                                                             |
| Elsőfajú hiba (Type I error)                                  | Igaz \(H_0\) elvetése.                                                                                                                                                 |
| Másodfajú hiba (Type II error)                                | Hamis \(H_0\) elvetésének elmulasztása.                                                                                                                                |
| A próba ereje (statistical power)                             | \(H_0\) elvetésének valószínűsége adott alternatíva, mintanagyság és szignifikanciaszint mellett; \(1-\beta\).                                                         |
| Hatásméret, hatásnagyság (effect size)                        | A különbség vagy kapcsolat nagyságának számszerű jellemzése; lehet eredeti mértékegységű vagy standardizált.                                                           |
| Konfidenciaintervallum (confidence interval, CI)              | Intervallumbecslés, amelyet adott hosszú távú lefedettségű eljárással számítunk. A 95% az eljárás megbízhatósági szintje, nem a rögzített paraméter valószínűsége.     |
| Kovariancia (covariance)                                      | Két változó átlagtól való eltéréseinek együttes változását jellemzi; függ a mértékegységektől.                                                                         |
| Korrelációs együttható (correlation coefficient)              | A Pearson-féle r a kovariancia szórásokkal standardizált, −1 és +1 közötti alakja.                                                                                     |
| Kimeneti változó, függő változó (outcome, dependent variable) | Az a változó, amelynek értékét vagy eloszlását a modell leírja.                                                                                                        |
| Magyarázó változó, prediktor (predictor)                      | A modellben a kimeneti változó leírására vagy előrejelzésére használt változó.                                                                                         |
| Tengelymetszet (intercept)                                    | A modell szerinti várható Y-érték, amikor a számszerű prediktorok nullák, a faktorok pedig a kódolásuk szerinti referenciaértéken vannak.                              |
| Meredekség (slope)                                            | A becsült átlagos Y-változás X egyegységnyi különbségéhez; interakciónál a többi prediktor értékétől is függhet.                                                       |
| Regressziós együttható (regression coefficient)               | A regressziós modell becsült vagy populációs paramétere.                                                                                                               |
| Reziduum, maradék (residual)                                  | A megfigyelt érték és a modell becsült értékének különbsége: \(e_i=y_i-\hat{y}_i\).                                                                                    |
| Hibatag (error term)                                          | A populációs modellben a feltételes várható értéktől való, közvetlenül nem megfigyelhető eltérés.                                                                      |
| Determinációs együttható (R-squared)                          | A minta Y-változékonyságának a modell által leírt hányada a szokásos, tengelymetszetes legkisebb négyzetes modellben.                                                  |
| Szóráshomogenitás (homogeneity of variances)                  | A vizsgált csoportok vagy cellák populációs varianciáinak egyenlősége.                                                                                                 |
| Homoszkedaszticitás (homoscedasticity)                        | A regressziós hibatag feltételes varianciája állandó.                                                                                                                  |
| Heteroszkedaszticitás (heteroscedasticity)                    | A hibatag feltételes varianciája nem állandó.                                                                                                                          |
| Multikollinearitás (multicollinearity)                        | A magyarázó változók közötti erős lineáris összefüggés, amely megnehezíti az egyedi együtthatók becslését.                                                             |
| Faktor és faktorszint (factor, level)                         | Kategorikus magyarázó változó és annak egy kategóriája.                                                                                                                |
| Főhatás (main effect)                                         | Egy faktor különbsége a többi faktor szintjein átlagolva, a megadott súlyozással.                                                                                      |
| Interakció, kölcsönhatás (interaction)                        | Az egyik prediktorhoz tartozó különbség vagy meredekség a másik prediktor értékétől függ.                                                                              |
| Szfericitás (sphericity)                                      | Ismételt méréseknél a feltételpárokhoz tartozó különbségpontszámok varianciái egyenlők.                                                                                |
| Fix hatás (fixed effect)                                      | A vegyes modell populációs átlagos kapcsolatát leíró paraméter.                                                                                                        |
| Véletlen hatás (random effect)                                | A személyek vagy csoportok közötti eltéréseket leíró modellkomponens.                                                                                                  |
| Véletlen tengelymetszet (random intercept)                    | A személy vagy csoport modellbeli referenciaszintjének eltérése a populációs referenciaszinttől.                                                                       |
| Véletlen meredekség (random slope)                            | Egy személy vagy csoport meredekségének eltérése a populációs átlagos meredekségtől.                                                                                   |

### 14.1. Gyakori angol megnevezések a JASP-ban

A feliratot mindig az adott táblázat vagy ábra összefüggésében olvassuk.
A **Standardized** regressziós együttható nem ugyanaz, mint egy nyers
pontszámból képzett z-pontszám. A **Covariates** mezőbe magyarázó változók
kerülnek; elnevezése nem a kovariancia kiszámítását jelenti.

| Angol megnevezés                       | Magyar megfelelő                              |
| ----------------------------------- | --------------------------------------------- |
| Descriptives                        | Leíró statisztikák                            |
| Valid / Missing                     | Érvényes / hiányzó megfigyelések              |
| Mean / Median / Mode                | Átlag / medián / módusz                       |
| Std. Deviation                      | Szórás                                        |
| Std. Error / Standard Error         | Standard hiba                                 |
| Skewness / Kurtosis                 | Ferdeség / csúcsosság                         |
| Confidence Interval / Lower / Upper | Konfidenciaintervallum / alsó / felső határ   |
| Pearson's r / Spearman's rho        | Pearson-korreláció / Spearman-rangkorreláció  |
| Dependent Variable                  | Függő változó, kimeneti változó               |
| Covariates / Factors                | Számszerű magyarázó változók / faktorok       |
| Coefficients                        | Regressziós együtthatók                       |
| Intercept                           | Tengelymetszet                                |
| Unstandardized / Standardized       | Nem standardizált / standardizált együttható  |
| Estimate                            | Becslés, becsült érték                        |
| Model Summary                       | A modell összefoglalója                       |
| R² / Adjusted R²                    | R-négyzet / korrigált R-négyzet               |
| Residuals / Predicted               | Reziduumok / becsült értékek                  |
| Sum of Squares / Mean Square        | Négyzetösszeg / átlagos négyzetösszeg         |
| df                                  | Szabadságfok                                  |
| Assumption Checks                   | A feltételek ellenőrzése                      |
| Q–Q Plot                            | Kvantilis–kvantilis ábra                      |
| Homogeneity Test                    | Szóráshomogenitási próba                      |
| Post Hoc Tests / Contrasts          | Utótesztek / kontrasztok                      |
| Marginal Means                      | Marginális, a modell szerint átlagolt átlagok |
| Within-Subject / Between-Subject    | Személyen belüli / személyek közötti          |
| Sphericity Corrections              | Szfericitási korrekciók                       |

A feliratok összevetéséhez: [Statistical Analysis in JASP – A Guide for Students](https://jasp-stats.org/wp-content/uploads/2025/07/Statistical-Analysis-in-JASP-A-guide-for-students-2025.pdf).

### 14.2. Magyar szaknyelvi források

A szóhasználatot több tananyaggal vetettük össze; a bevett szinonimákat
(például varianciaelemzés és varianciaanalízis) egyenértékű elnevezésként kezeljük.

- [ELTE – Matematikai statisztika gyakorlat](https://zempleni.elte.hu/InfoMatStat_elm.pdf): mintastatisztikák, korrigált szórás, becslés.
- [Debreceni Egyetem – Regresszióelemzés](https://psycho.unideb.hu/archivum/hipotezisvizsgalatok/regresszioelemzes.html): tengelymetszet, meredekség, regressziós együtthatók.
- [Debreceni Egyetem – Varianciaelemzés](https://psycho.unideb.hu/archivum/hipotezisvizsgalatok/varianciaelemzes.html): faktorok, főhatások, ismételt mérések.
- [Statisztikai elemzések pszichológus hallgatóknak – Korreláció](https://pszistat.hu/osszefuggesek_01_korrel.html): a kapcsolatok iránya és szorossága.
- [Statisztikai elemzések pszichológus hallgatóknak – ANOVA-alapfogalmak](https://pszistat.hu/mintaelteresek_04_ANOVAalapok.html): varianciafelbontás és hatásméretek.
- [BME – Statisztika 1., regressziós gyakorlat](https://math.bme.hu/~marcessz/rnotebooks/lab12.html): modell és reziduális diagnosztika.
- [Kevert modellek – magyar nyelvű oktatási anyag](https://clara.nytud.hu/~mady/courses/statistics/phd/mixed_models.pdf): fix és véletlen hatások.



<!-- section: s15 -->


## 15. Gyakorlófeladatok

Válaszolj a kérdésekre, majd kattints
a „Válaszok ellenőrzése” gombra!


{{widget:quiz}}


{{widget:gradeBtn}}


{{widget:resetBtn}}


{{widget:quizScore}}



<!-- section: s16 -->

## 16. Pearson-féle korreláció (Pearson correlation)

### 16.1. A korreláció alapja: kovariancia (covariance)

A **kovariancia (covariance)** azt mutatja meg, hogyan jár együtt két változó
átlagtól való eltérése. Minden személy X-értékéből kivonjuk az X-ek
átlagát, Y-értékéből az Y-ok átlagát, majd a két eltérést összeszorozzuk.

- Ha mindkét érték a saját átlaga fölött vagy mindkettő alatta van, az eltérések szorzata pozitív.
- Ha az egyik érték a saját átlaga fölött, a másik alatta van, a szorzat negatív.
- Az összes értékpár szorzatát összegezve látjuk, melyik mintázat dominál.

A korrigált mintakovariancia (sample covariance) képlete, legalább két értékpár esetén:

::: formula
\[
s_{XY}=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})
\]
:::

Pozitív kovariancia azonos irányú, negatív kovariancia ellentétes irányú
lineáris együttjárásra utal. Nulla kovariancia azt jelezheti, hogy nincs összefüggés a két változó között, de nem zárható ki a görbe vonalú
kapcsolat. 

::: example
**Egyszerű számolási példa:** Három személy tanulási ideje 1, 2 és 3 óra,
pontszáma 50, 60 és 70. A két átlag 2 óra és 60 pont.
Az eltérések szorzatai: \((-1)(-10)=10\), \(0\cdot0=0\), \(1\cdot10=10\).
Így \(s_{XY}=(10+0+10)/(3-1)=10\) óra·pont.
:::

A kovariancia nagysága függ a mértékegységektől: ha az órákat percekre
váltjuk, az értéke 60-szoros lesz, pedig a kapcsolat nem lett erősebb.
Ezért különböző változópárok kapcsolatának szorosságát nem célszerű
pusztán a kovarianciák nagysága alapján összehasonlítani.

### 16.2. A kovarianciától a Pearson-korrelációig

A **Pearson-féle korrelációs együttható (Pearson’s r)**, \(r\), két számszerű változó
**lineáris együttjárásának irányát és szorosságát** írja le.
Egy adatsorban egy személyhez egy összetartozó értékpár tartozik.
Például: együtt jár-e a hallgatók heti munkaideje és stresszpontszáma?

A kovarianciát a két változó korrigált mintaszórásának szorzatával
osztjuk: ezzel megszüntetjük a mértékegységektől való függést.

::: formula
\[
r=\frac{s_{XY}}{s_Xs_Y}
\]
:::

A számolási példában \(s_X=1\) óra és \(s_Y=10\) pont, így
\(r=10/(1\cdot10)=1\): a három szemléltető értékpár egy egyenesre esik.
A képlet mindkét változónál nullánál nagyobb szórást igényel.
A kovariancia és a szórások képletét behelyettesítve:

::: formula
\[
r=\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}
{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2\sum_{i=1}^{n}(y_i-\bar{y})^2}}
\]
:::

| Érték | Értelmezés |
| --- | --- |
| \(r>0\) | A nagyobb X-értékekhez általában nagyobb Y-értékek társulnak. |
| \(r<0\) | A nagyobb X-értékekhez általában kisebb Y-értékek társulnak. |
| \(r=0\) | Nincs lineáris együttjárás; ettől még lehet görbe vonalú kapcsolat. |
| \(r=-1\) vagy \(r=1\) | Tökéletes negatív vagy pozitív lineáris együttjárás. |

Az együttható −1 és +1 közötti, mértékegység nélküli szám.
A kapcsolat szorosságát az abszolút értéke jelzi; a gyakorlati jelentőséget
a kutatási területen megszokott értékekhez és a mérés megbízhatóságához viszonyítsuk.

::: example
**Szemléltető példa:** Az alvásidő és a stressz korrelációja \(r=-0{,}40\).
A többet alvók általában alacsonyabb stresszpontszámot érnek el.
Ez nem azt jelenti, hogy egy óra alvás 0,40 ponttal csökkenti a stresszt;
a korreláció nem változási meredekség, és önmagában nem bizonyít okságot.
:::


Az r kiszámításához nem kell normalitás. A szokásos, kis mintás
paraméteres következtetés klasszikus modellje viszont a két változó
**együttes, kétváltozós normális eloszlását** feltételezi.


### 16.4. Gyakorlati menet és közlés

1. Készítsünk pontdiagramot, és ellenőrizzük az adatokat, a kapcsolat alakját és a függetlenséget.
2. Számítsuk ki r-t, a konfidenciaintervallumát és a \(H_0:\rho=0\) hipotézis p-értékét; \(\rho\) a populációs korreláció.
3. Közöljük az értékpárok számát, r-t, az intervallumot, a p-értéket és az érdemi értelmezést. Sok korreláció tesztelésekor kezeljük a többszörös tesztelést.

Módszertani háttér: [Pearson-korreláció](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html), [Spearman-korreláció](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.spearmanr.html).

<!-- section: s17 -->

## 17. Egyszerű lineáris regresszió (simple linear regression)

### 17.1. Kutatási kérdés és modell

Egy számszerű **kimeneti változó, függő változó (outcome, dependent variable)**, Y, várható értékét írjuk le egy
**magyarázó változó (predictor, independent variable)**, X, segítségével. Például: hogyan függ össze
a heti munkaidő a stresszpontszámmal?
A „magyarázó” szó nem jelent automatikusan oksági magyarázatot (causal explanation).
A „független változó” elnevezés sem azt jelenti, hogy a prediktorok
statisztikailag függetlenek egymástól.

::: formula
\[
Y_i=\beta_0+\beta_1X_i+\varepsilon_i,
\qquad \hat{y}_i=b_0+b_1x_i,
\qquad e_i=y_i-\hat{y}_i
\]
:::

\(\beta_0\) a populációs tengelymetszet (intercept), \(\beta_1\) a meredekség (slope),
\(\varepsilon_i\) a hibatag (error term). A b-k a mintából becsült együtthatók;
\(e_i\) a **reziduum, maradék (residual)**, vagyis a megfigyelt és a becsült érték különbsége.
A legkisebb négyzetek módszere (ordinary least squares, OLS) a reziduumok négyzetösszegét minimalizálja.

::: example
**Szemléltető modell:** \(\hat{y}=12+1{,}8x\), ahol x a heti munkaórák száma.
Öt munkaóránál a becsült stresszpontszám 21.
Egy további munkaórához átlagosan 1,8 ponttal magasabb becsült érték társul.
A 12 az X = 0-hoz tartozó becslés; csak akkor érdemes érdemben értelmezni,
ha a nulla érték a vizsgált helyzetben értelmes.
:::

### 17.2. Előfeltételek, ellenőrzés és megoldások

| Feltétel vagy diagnosztikai szempont                                      | Ellenőrzés és lehetséges lépés                                                                                                                                                                                                     |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Állandó hibavariancia: homoszkedaszticitás (homoscedasticity).            | Tölcsér alakú reziduumábránál heteroszkedaszticitás (heteroscedasticity) merül fel. Robusztus standard hiba (robust standard error) vagy indokolt varianciamodell jöhet szóba.                                                     |
| A szokásos kis mintás próbákhoz és intervallumokhoz közel normális hibák. | Reziduumok Q–Q-ábrája. Erős eltérésnél ellenőrizzük a modell alakját, a kiugró értékeket, és mérlegeljünk megfelelő robusztus következtetést.                                                                                      |
| Nincsenek az eredményt egyedül meghatározó megfigyelések.                 | Vizsgáljuk a prediktorértékeik alapján szokatlan, nagy leverage-értékű (high-leverage) és a becslést erősen befolyásoló (influential) megfigyeléseket, például Cook-távolsággal (Cook’s distance); dokumentáljuk az érzékenységet. |

Nem X vagy a teljes Y-adatsor normalitása a feltétel, hanem a hibatagoké
a modellben. A robusztus standard hiba nem javítja ki a rossz modellalakot
vagy a torzított mintavételt.

### 17.3. Mit olvassunk ki az eredményből?

A \(b_1\) előjele és nagysága, konfidenciaintervalluma és a
\(H_0:\beta_1=0\) próba fontosabb, mint a p-érték önmagában.
Az **R-négyzet (R-squared)**, \(R^2\), a mintában Y változékonyságának modell által
magyarázott hányada (százaléka), tengelymetszetet tartalmazó legkisebb négyzetes illesztésnél.
Nem oksági magyarázóerő. Egy prediktornál, tengelymetszettel \(R^2=r^2\).

Háttér: [legkisebb négyzetes regresszió](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm), [illeszkedés és reziduumok](https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm).

<!-- section: s18 -->

## 18. Többszörös lineáris regresszió (multiple linear regression)

### 18.1. Több magyarázó változó egy modellben

Egy számszerű Y-hoz több prediktort rendelünk. Például a stresszpontszámot
a munkaidővel, az alvásidővel és a társas támogatással írjuk le.
Ez továbbra is egyetlen  kimeneti változó modellje; nem azonos a több
kimeneti változót együttesen elemző többváltozós eljárásokkal.

::: formula
\[
Y_i=\beta_0+\beta_1X_{1i}+\beta_2X_{2i}+\cdots+\beta_pX_{pi}+\varepsilon_i
\]
:::

Egy b együttható a hozzá tartozó X egyegységnyi különbségével járó
becsült Y-különbséget jelzi, **a többi modellbeli prediktor azonos értéke mellett**.
Ez statisztikai igazítás, önmagában nem bizonyít oksági hatást.

::: example
**Szemléltető becslés:** A munkaidő együtthatója 1,2.
Azonos alvásidő és társas támogatás mellett egy további heti munkaórához
1,2 ponttal magasabb becsült stressz társul. Ez eltérhet attól a kapcsolattól,
amelyet a munkaidő önmagában mutat a stresszel.
:::

Kategorikus prediktor is használható: egy háromkategóriás változóhoz
tengelymetszet mellett például két **indikátorváltozót (dummy variable)** képezünk,
és kijelölünk egy referenciakategóriát (reference category). A kategóriakódok nem válnak
automatikusan értelmes számszerű skálává.

### 18.2. Előfeltételek és sérülésük

Az egyszerű regresszió modellalakra, hibatagokra és befolyásos esetekre
vonatkozó ellenőrzései itt is szükségesek, de a kapcsolatokat a többi
prediktorra igazítva kell vizsgálni.

| Külön szempont                                                  | Mit jelent és mit tehetünk?                                                                                                                                                                                                                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Erős multikollinearitás (multicollinearity).                    | Erősen összefüggő prediktorok mellett bizonytalan b-k és széles intervallumok keletkezhetnek. Vizsgáljuk a varianciainflációs tényezőt (variance inflation factor, VIF) és a változók tartalmát; ne töröljünk változót mechanikusan egyetlen küszöb alapján. |
| Túl sok becsülendő paraméter, túlillesztés (overfitting).       | A modell a minta zaját is megtanulhatja. Válasszunk elméletileg indokolt prediktorokat, és előrejelzésnél használjunk külön tesztadatot (test set) vagy megfelelő keresztvalidációt (cross-validation).                                                      |
| Kihagyott változók, indokolatlan kontrollok.                    | A „mindenre kontrollálás” nem biztosít torzítatlan eredményt. A modell felépítését a kutatási kérdés és az oksági feltevések vezessék.                                                                                                                       |

Az \(X_1X_2\) szorzattag **interakciót (interaction)** modellezhet: X egyikének kapcsolata
Y-nal függhet a másik X értékétől. A modell ilyenkor tartalmazza a megfelelő
alacsonyabb rendű tagokat is; egy b nem minden helyzetre érvényes átlagos meredekség.


<!-- section: s19 -->

## 19. Egyszempontos varianciaanalízis (one-way ANOVA)

### 19.1. Átlagok összehasonlítása

Egy számszerű kimeneti változó átlagát hasonlítjuk össze egy kategorikus
**faktor (factor)** különböző **szintjein (levels)**, rendszerint legalább három független csoportban.
Például: eltér-e a vizsgapontszám három tanulási módszer mellett?
Két csoporttal is alkalmazható; az azonos varianciát feltételező esetben
az F-próba a kétoldali független t-próbával egyenértékű.

::: formula
\[
H_0:\mu_1=\mu_2=\cdots=\mu_k,
\qquad F=\frac{MS_{\mathrm{between}}}{MS_{\mathrm{within}}}
\]
:::

Az átlagos négyzetösszeg (mean square, MS) a négyzetösszeg és a hozzá tartozó szabadságfok hányadosa.
A klasszikus próbában \(df_1=k-1\), \(df_2=N-k\).
Az F a csoportok közötti eltérést a csoportokon belüli változékonysághoz viszonyítja.
A szignifikáns eredmény azt jelzi, hogy **nem minden populációs átlag azonos**;
nem mondja meg, mely csoportok különböznek.

::: example
**Szemléltető átlagok:** önálló tanulás 62, kiscsoportos tanulás 70,
egyéni konzultáció 74 pont. Önmagukban ezek a számok nem döntik el,
hogy szignifikáns-e az eltérés: az elemszám és a csoporton belüli szóródás is számít.
:::

### 19.2. Előfeltételek és sérülésük

| Szempont | Gyakorlati ellenőrzés és lehetséges megoldás |
| --- | --- |
| Független megfigyelések. | Egy személy egy független csoporthoz tartozik. Ismételt vagy osztályokba rendeződő adatokhoz más modell kell. |
| Közel normális hibatagok a csoportokon belül. | Csoportonkénti ábrák és reziduumok Q–Q-ábrája. Nem a csoportokat összevonó teljes eloszlásnak kell normálisnak lennie. |
| Szóráshomogenitás a klasszikus ANOVA-ban. | Nézzük a csoportszórásokat, reziduumokat és a Levene-próbát. Eltérő varianciáknál Welch-féle ANOVA mérlegelhető. |
| Nincsenek domináns kiugró értékek. | Ellenőrizzük az adatokat; erős ferdeségnél vagy kiugróknál robusztus eljárás vagy indokolt transzformáció jöhet szóba. |

A normalitás kisebb sérülését a kiegyensúlyozott csoportméretű eljárás
gyakran jól viseli. Ez nem általános felmentés az ellenőrzés alól.
Ordinális adatoknál vagy erős eloszlási eltérésnél a **Kruskal–Wallis-próba**
lehet alternatíva, de rangokat vizsgál, nem általánosan az átlagok egyenlőségét;
mediánkülönbségként csak további eloszlásalak-feltételekkel értelmezhető.

### 19.3. További összehasonlítások és közlés

A kutatási kérdéshez előre tervezett 
utóteszteket (post hoc tests) használhatunk. Sok páronkénti, korrigálatlan t-próba növeli
az elsőfajú hibák kockázatát. Használjunk Bonferroni korrekciót.

Közöljük az F-et, mindkét szabadságfokot,
p-t, valamint hatásméretet, például \(\eta^2\)-et (éta-négyzet, eta squared) .
Az utóteszteknél az átlagkülönbség, az intervallum és a korrigált p is fontos.
A nagy F vagy kis p nem önmagában a hatás nagysága.

::: formula
\[
\eta^2=\frac{SS_{\mathrm{between}}}{SS_{\mathrm{total}}}
\]
:::

Az SS négyzetösszeget (sum of squares) jelent. Az \(\eta^2\) itt a teljes mintabeli
változékonyság csoportkülönbségekhez rendelhető hányada; nem oksági arány.

Háttér: [NIST – modell és feltételek](https://www.itl.nist.gov/div898/handbook/prc/section4/prc432.htm), [Welch-próba és ANOVA-tábla](https://support.minitab.com/en-us/minitab/help-and-how-to/statistical-modeling/anova/how-to/one-way-anova/interpret-the-results/all-statistics-and-graphs/analysis-of-variance-table/).

<!-- section: s20 -->

## 20. Többszempontos varianciaanalízis (factorial ANOVA)

### 20.1. Főhatás és interakció (main effect and interaction)

Két vagy több kategorikus faktor kapcsolatát vizsgáljuk egy számszerű
kimeneti változóval. Itt először a **független csoportos (between-subjects)** elrendezéssel foglalkozunk:
minden személy egyetlen faktorszint-kombinációhoz, azaz **cellához (cell)** tartozik.
Egy 2 × 2-es vizsgálatnak két faktora van, mindkettő két szinttel, tehát négy cellával.

Példa: a tréning típusa (kontroll vagy aktív tréning) és a vizsgaterhelés
(alacsony vagy magas) kapcsolata a teljesítménnyel.
A **főhatás (main effect)** az egyik faktor szintjei közötti különbséget jellemzi,
a másik faktor szintjein átlagolva, a választott súlyozás szerint.
**Interakcióról, kölcsönhatásról (interaction)** beszélünk, ha az egyik faktorhoz tartozó különbség
a másik faktor szintjétől függ.

::: example
**Szemléltető cellaátlagok:**

| Feltétel | Alacsony terhelés | Magas terhelés |
| --- | --- | --- |
| Kontroll | 50 | 60 |
| Aktív tréning | 65 | 67 |

A tréninghez tartozó különbség alacsony terhelésnél 15, magasnál 7 pont.
Ez a különbségek különbsége: 7 − 15 = −8.
Interakciós mintázatra utal, de a statisztikai bizonytalanságot külön meg kell vizsgálni.
:::

Két bináris, 0/1-re kódolt faktornál a regressziós alak:

::: formula
\[
Y_i=\beta_0+\beta_A A_i+\beta_B B_i+\beta_{AB}A_iB_i+\varepsilon_i
\]
:::

Az \(A_iB_i\) tag az interakció. A \(\beta_A\) itt a B = 0 referenciafeltételhez
tartozó különbség, nem automatikusan a B szintjein átlagolt főhatás.
Az együtthatók jelentése függ a kódolástól.

### 20.2. Előfeltételek és sérülésük

- **Függetlenség:** ismételt méréseket ne elemezzünk független cellák megfigyeléseiként. Ilyenkor ismételt méréses vagy vegyes modell szükséges.
- **Normalitás:** a modell hibatagjait, illetve cellán belüli eloszlásokat vizsgáljuk, nem az összevont Y-adatsort.
- **Szóráshomogenitás:** a klasszikus modell közös hibavarianciát feltételez a cellákban. Sérülésnél megfelelő heteroszkedasztikus lineáris modell vagy robusztus következtetés mérlegelendő.
- **Cellaméretek és becsülhetőség:** üres vagy nagyon kis cellák mellett egyes összehasonlítások nem vagy csak bizonytalanul becsülhetők. Egyenlőtlen cellaméretnél különösen fontos a kontrasztok, súlyozások és a használt négyzetösszeg-típus tisztázása.

A külön faktoronként végzett Kruskal–Wallis-próbák nem helyettesítik
az interakció vizsgálatát. A megfelelő alternatívának a teljes kutatási
elrendezést és a vizsgált hipotézist is kezelnie kell.

### 20.3. Értelmezés és közlés

Rajzoljunk cellaátlagokat bizonytalansági intervallumokkal.
Interakciónál mutassuk be az **egyszerű hatásokat (simple effects)**, vagyis az egyik faktor
különbségeit a másik faktor meghatározott szintjein, megfelelő többszörösségi korrekcióval.
Az, hogy egy különbség az egyik csoportban szignifikáns, a másikban nem,
önmagában nem bizonyít interakciót.

Közöljük a főhatások és interakció
F-próbáit, szabadságfokait, p-értékeit és hatásméreteit, például parciális
\(\eta_p^2\)-et. A főhatásokat interakció mellett csak a feltételes különbségekkel
együtt értelmezzük; az átlagolt különbség elfedheti a fontos mintázatot.

A parciális \(\eta_p^2=SS_{\mathrm{effect}}/(SS_{\mathrm{effect}}+SS_{\mathrm{error}})\)
az adott hatás és a hozzá tartozó hiba négyzetösszegéhez viszonyít.
Nem azonos a teljes variancia megmagyarázott hányadával,
és különböző elrendezések között nem mindig hasonlítható össze közvetlenül.

Háttér: [CMU – kétszempontos ANOVA](https://www.stat.cmu.edu/~hseltman/309/Book/chapter11.pdf), [Oslo – faktorok és cellák](https://www.nhm.uio.no/english/research/resources/past/help/twowayanova.html).

<!-- section: s21 -->

## 21. Ismételt méréses varianciaanalízis (repeated measures ANOVA)

### 21.1. Ugyanazok a személyek több feltételben

Az **ismételt méréses ANOVA (repeated measures ANOVA)** ugyanazon személyek több időpontban vagy
feltételben mért számszerű eredményét hasonlítja össze.
Például: változik-e a szorongás egy tréning előtt, közvetlenül utána
és egy hónappal később? Az idő háromszintű, személyen belüli faktor (within-subject factor).

Az egy személyhez tartozó pontszámok összefügghetnek. A módszer ezt
figyelembe veszi; az összes pontszámot függetlenként kezelő ANOVA nem megfelelő.
A nullhipotézis ebben a példában a három populációs időpontátlag egyenlősége.

::: example
**Szemléltető átlagok:** tréning előtt 24, utána 19, követéskor 20 pont.
A csökkenésre utaló mintázatból még nem tudjuk, mely időpontok különböznek
megbízhatóan. Kontrollcsoport nélkül az időbeli változás önmagában nem
bizonyítja, hogy a tréning okozta a változást.
:::

### 21.2. Előfeltételek és sérülésük

| Szempont | Jelentés és gyakorlati teendő |
| --- | --- |
| Független személyek, helyes összerendelés. | A személyek közötti függetlenség szükséges, a személyen belüli függőség megengedett. Az azonosítókat és az időpontokat ellenőrizzük. |
| Megfelelő hibamodell és közel normális releváns reziduumok, különbségek. | Személyenkénti ábrák, reziduumok és kiugró változások vizsgálata. A nyers pontszámok összevont normalitástesztje nem elegendő. |
| Szfericitás (sphericity) legalább három személyen belüli szint esetén. | Minden időpontpár különbségpontszámának varianciája azonos. A Mauchly-próba és a becsült epsilon segíti az ellenőrzést. |
| Hiányzó mérések kezelése. | A hagyományos eljárás gyakran csak a teljes adatsorú személyeket használja. Vizsgáljuk a kiesés mintázatát; vegyes modell alkalmasabb lehet, de annak is vannak hiányzásra vonatkozó feltevései. |

Szfericitássértésnél például **Greenhouse–Geisser-korrekciót** alkalmazunk:
a szabadságfokokat módosítjuk, és a korrigált p-értéket értelmezzük.
<!-- section: s22 -->

## 22. Lineáris vegyes hatású modellek (linear mixed-effects models)

### 22.1. Mikor van rájuk szükség?

A **lineáris vegyes hatású modell** (linear mixed model, LMM) számszerű
kimeneti változót vizsgál, amikor a megfigyelések nem mind függetlenek.
Például ismételt szorongásmérések tartoznak személyekhez,
vagy tanulók osztályokhoz. A sok mérés nem ugyanannyi független személyt jelent.

A **fix, rögzített hatások (fixed effects)** a vizsgált populáció átlagos kapcsolatait írják le.
A **véletlen hatások (random effects)** a személyek vagy csoportok közötti eltéréseket modellezik.
A véletlen hatás elnevezés nem véletlen csoportba sorolást jelent.

### 22.2. Véletlen tengelymetszet és meredekség (random intercept and slope)

::: formula
\[
Y_{ij}=\beta_0+\beta_1t_{ij}+u_{0j}+u_{1j}t_{ij}+\varepsilon_{ij}
\]
:::

Itt j a személy, i a mérés, t az idő. A \(\beta_1\) az átlagos időbeli
meredekség. Az \(u_{0j}\) **véletlen tengelymetszet (random intercept)** a személy modell szerinti szintjének
eltérése a populációs átlagtól a t = 0 referencia-időpontban; az \(u_{1j}\) **véletlen meredekség (random slope)** az egyéni
változás eltérése az átlagos változástól. Egyszerűbb, csak véletlen
tengelymetszetet tartalmazó modellben az \(u_{1j}\) tag hiányzik.

::: example
**Szemléltető értelmezés:** Az idő becsült fix együtthatója −0,6 pont/hét.
A pontszám átlagosan heti 0,6 ponttal alacsonyabb a modell szerint,
miközben a kiindulási szintek és megfelelő modellben a meredekségek is
személyenként eltérhetnek. Kontrollcsoport nélkül ez továbbra sem tiszta tréninghatás.
:::


<!-- section: takeaways -->


## A legfontosabb tanulságok

1. A mintastatisztikák nem azonosak a populációs paraméterekkel.
2. A szórás a megfigyelések, a standard hiba a becslőstatisztika változékonyságát jellemzi.
3. A t-érték a megfigyelt különbséget a becsült standard hibához viszonyítja.
4. A p-érték nem a nullhipotézis igazságának valószínűsége.
5. A nem szignifikáns eredmény nem bizonyítja a nullhipotézist.
6. A t-próba kiválasztását a kutatási elrendezés határozza meg.
7. A teljes értelmezéshez a hatásméretet, a bizonytalanságot és a kutatási elrendezést is figyelembe kell venni.



<!-- Editable quiz data: correct is a zero-based answer index. -->

```quiz
[
  {
    "q": "Egy vizsgálatban a mintaátlag 75, a szórás 10. Mit ír le a szórás?",
    "opts": [
      "A populációs átlag becslésének pontosságát.",
      "Az egyéni megfigyelések változékonyságát a mintaátlag körül.",
      "Annak valószínűségét, hogy a nullhipotézis igaz."
    ],
    "correct": 1,
    "explanation": "A szórás az egyéni megfigyelések változékonyságát jellemzi. A standard hiba a becslőstatisztika mintavételi változékonyságát írja le."
  },
  {
    "q": "Egy mintában SD = 12 és n = 36. Mennyi a mintaátlag becsült standard hibája?",
    "opts": [
      "12",
      "6",
      "2",
      "0,33"
    ],
    "correct": 2,
    "explanation": "SE = 12 / √36 = 12 / 6 = 2."
  },
  {
    "q": "Egy statisztikai próba p = 0,03 eredményt ad. Melyik értelmezés helyes?",
    "opts": [
      "A nullhipotézis igazságának valószínűsége 3%.",
      "A nullhipotézis és a modell mellett egy legalább ilyen szélsőséges eredmény valószínűsége 3%.",
      "Az alternatív hipotézis igazságának valószínűsége 97%."
    ],
    "correct": 1,
    "explanation": "A p-érték a megfigyelttel azonos vagy annál szélsőségesebb próbastatisztika-érték valószínűsége a nullhipotézis és a modell feltételezése mellett, nem pedig a hipotézis igazságának valószínűsége."
  },
  {
    "q": "Ugyanazokat a résztvevőket mérjük meg alvásmegvonás előtt és után. Melyik próbát használjuk?",
    "opts": [
      "Független mintás t-próba",
      "Egymintás z-próba",
      "Páros mintás t-próba"
    ],
    "correct": 2,
    "explanation": "A mérések személyeken belül összetartoznak, ezért páros mintás t-próbát alkalmazunk."
  },
  {
    "q": "Egy kétoldali t-próba p = 0,18 eredményt ad α = 0,05 mellett. Mi a helyes döntés?",
    "opts": [
      "Elfogadjuk a nullhipotézist igaznak.",
      "Elvetjük a nullhipotézist.",
      "Nem vetjük el a nullhipotézist."
    ],
    "correct": 2,
    "explanation": "A nem szignifikáns eredmény nem bizonyítja a nullhipotézist. Csak azt jelenti, hogy a választott szinten nem vetjük el."
  },
  {
    "q": "Ha a szórás változatlan, hogyan hat a mintaelemszám növelése a standard hibára?",
    "opts": [
      "Növeli a standard hibát.",
      "Csökkenti a standard hibát.",
      "Nem befolyásolja."
    ],
    "correct": 1,
    "explanation": "SE = s / √n. Nagyobb n mellett kisebb a standard hiba."
  }
]
```

```explanations
{
  "one": "<strong>Egymintás t-próba.</strong>\n  A mintaátlagot egy meghatározott referenciaértékhez\n  hasonlítjuk. Minden résztvevő egy megfigyelést ad.",
  "ind": "<strong>Független mintás t-próba.</strong>\n  A két csoport különböző résztvevőkből áll,\n  és a populációs átlagokat hasonlítjuk össze.",
  "pair": "<strong>Páros mintás t-próba.</strong>\n  Minden résztvevőt kétszer mérünk.\n  A próba a személyeken belüli különbségek\n  átlagát vizsgálja."
}
```
