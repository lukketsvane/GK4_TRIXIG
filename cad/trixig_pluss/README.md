# Trixig+ i R1-form: printklar modell

Nytt skal til IKEA TRIXIG 3,6 V. Heile innmaten frå originalen vert flytta over i eitt stykke: motor, kretskort, batteri, lysleiar, lys og fjør. Forma er R1.

![Alle delane](eksplodert.jpg)

> Modellen er ikkje prøvd i røynda enno. Styrke og passform er rekna ut, ikkje testa. Lat ein fagkunnig person sjå over skrutrekkaren før han vert brukt.

## Les dette først

- **Behald originalbatteriet på kortet.** Konseptet har ei laus 18650-celle i haldar, og skalet har plass til det. Men ikkje bygg den varianten enno. Motoren kan etter ei grov utrekning trekkje 25 A, og haldaren eg fann har så tynne leidningar at dei kan overopphetast og ta fyr. Ei laus celle kan òg setjast inn feil veg. Skal ho vere laus, trengst haldar og leidning som toler om lag 30 A.
- **Avtrekkaren har ikkje lås.** På originalen skal retningsbrytaren stå i midten når du byter bits eller legg skrutrekkaren bort. Her hindrar ikkje midtstillinga at du kan klemme inn avtrekkaren. Sjå «Bruk» nedst.

## Filer

| Fil | Kva |
|---|---|
| `1_momentring_og_nasering.3mf` | Svart ABS, om lag 1 time, 20 g |
| `2_avtrekkar_og_brytar.3mf` | Lyseblå ABS, om lag 40 minutt, 11 g |
| `3_skal_merkeside.3mf` | Svart ABS, om lag 4 timar, 69 g |
| `4_skal_skrueside.3mf` | Svart ABS, om lag 4 timar, 66 g |
| `trixig_pluss.step` | Heile modellen til Fusion. Han viser varianten med laus celle i haldar |
| `rendring/` | CAD-rendringar frå fleire vinklar, laga i Blender med KI-assistent |

Tid og gram er overslag med støtte medrekna.

## 1. Mål først

Måla på originaldelane er tekne frå foto og skann. Mål desse med skyvelære før du skriv ut skala:

| Mål | Modellen reknar med | Avvik? |
|---|---|---|
| Brytaren til avtrekkaren (S2), høgd over kortet | 9,3 mm | Endre tunga på avtrekkaren |
| Retningsbrytaren (S3), heile vandringa | 2,5–4 mm | Endre retningsbrytaren |
| Kortet, lengd × breidd | 95,4 × 25,3 mm | Endre spora i skala |
| Kort og batteri, frå komponentsida til baksida av cella | 22,2 mm, høgst 24 | Endre plassen i skala |
| Knastane på girkassa, breidd | 10,3 mm | Endre momentringen |

Skriv ut fil 1 og 2 først, og prøv dei på motoren og kortet. Dei er små og raske å endre.

## 2. Skriv ut

Delane ligg rett veg i filene. Bruk ABS i lukka printar, 100 °C plate og lim på plata, og lat skala kjølne sakte. Luft godt ut, for ABS gjev frå seg skadeleg damp.

Printprogrammet kan sleppe innstillingar når det opnar fila, særleg støtte og brem. Sjekk mot denne tabellen:

| Del | Veggar | Fyll | Støtte | Brem | Laghøgd |
|---|---|---|---|---|---|
| Momentring | 5 | 40 % | nei | nei | 0,2 mm |
| Nasering | 4 | 15 % | nei | nei | 0,2 mm |
| Avtrekkar | 5 | 40 % | ja | 3 mm | 0,2 mm |
| Retningsbrytar | 4 | 60 % | ja | 5 mm | 0,2 mm |
| Skala | 4 | 100 % | ja | 6 mm | 0,2 mm, og 0,1 mm frå 15,6 mm og opp |

## 3. Kjøp

| Tal | Del | Merk |
|---|---|---|
| 5 | Gjengeinnsats M3 × 5,7 mm, til å smelte inn | Ytre diameter 4,6 mm |
| 5 | Skrue M3 × 16 mm, panhovud, T10 | Hovud på høgst 5,6 mm |

I tillegg: kaptonteip, skumgummi på 2 mm og ein bit 1,75 mm filament. Snora frå originalen kan brukast om att.

## 4. Ta ut innmaten

1. Skru ut dei seks skruane, og løft ut motor, kort, batteri og lys i eitt stykke. **Ikkje klipp i stroppane, og ikkje lodd på batteriet.** Det sit fast i kortet og skal bli verande der.
2. Dekk metallstroppane og loddepunkta til batteriet med kaptonteip med ein gong, så ikkje verktøyet kortsluttar det.
3. Byt den svarte teipen rundt kortkanten med kaptonteip. Han er for tjukk for ribbene i skalet. Dra varsamt, så plasten på cella ikkje rivnar.

Leidningane til lyset må rekkje om lag 15 mm lenger enn i originalen. Er dei for korte, skøyt dei med tynn leidning, éin om gongen. Motorleidningane skal rekke som dei er.

## 5. Set saman

Skalhalvdelen med IKEA-logoen ligg på bordet med innsida opp.

1. Smelt dei fem innsatsane ned til dei er i plan med kanten.
2. Træ momentringen på girkassa frå akselsida, til knastane går i spora.
3. Hekt vindauget i retningsbrytaren over knotten på S3.
4. Legg skumgummi i ribbene der batteriet skal liggje, så det ikkje skranglar.
5. Legg leidningane til lyset i sporet, med lyset ut gjennom halsen.
6. Senk motor, brytar, kort og batteri ned **samla**. Éin og éin går ikkje.
7. Legg i lysleiaren, og avtrekkaren med fjøra. Legg snora rundt skruesøyla i botnen.
8. Set filamentbitar på 8 mm i dei tre små hola.
9. Prøv at motoren går begge vegar før du lukkar.
10. Legg på den andre halvdelen. Sjå etter at ingen leidning ligg i klem, og skru fast.
11. Skuv lyset inn i naseringen bakfrå og fest med ein liten drope lim. Sett framanfrå: set ringen på med lyset mot halv fem, og drei med klokka til lyset står nedst og ringen klikkar.

## 6. Bruk

- **Prøv midtstillinga med ein gong, utan bits:** set retningsbrytaren i midten og klem på avtrekkaren. Går motoren då, eller finn du inga midtstilling, må avtrekkaren få ein lås før du tek skrutrekkaren i bruk.
- Set alltid brytaren i midten når du byter bits, legg skrutrekkaren bort eller tek han med.
- Lad som før: USB-C, høgst åtte timar, på eit underlag som ikkje kan brenne.

## Kva tala seier

| | Trixig+ | Krav eller original |
|---|---|---|
| Storleik, liggjande | 208 × 77 × 45 mm | Original 197 × 89 × 46 mm |
| [Eske](../../emballasje/) | 771 cm³ | Høgst 993 cm³ |
| Vekt | om lag 400 g | Under 400 g |
| Dreiemoment | skalet er rekna for 5 Nm | Minst 5 Nm |
| Byte av batteri | berre saman med kortet | Brukaren skal kunne byte det |

- **Vekta er på grensa.** Motoren med girkasse og bitshaldar er ikkje vegen, berre anslått til 212 g.
- **Styrken er grovt rekna.** Skalet toler om lag 1,5 gonger 5 Nm, men heilt inne ved skruane er det lite å gå på. Prøv med fjørvekt før du brukar full kraft.
- **Skalet er ikkje rekna for fall.** Eit fall frå 1 m kan sprekke det langs laga.
