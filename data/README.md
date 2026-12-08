# Telefonų duomenų bazė

Puslapis „Worth it?“ numerį lygina su šiais failais (viskas vyksta naršyklėje, jokių kitų paslaugų nereikia):

| Failas | Kas tai |
| --- | --- |
| `data/phones/_index.json` | bazės aprašas: atnaujinimo data, numerių skaičius, šalys, failų sąrašas |
| `data/phones/<6 skaitmenys>.json` | numeriai su pavadinimais, sugrupuoti pagal pirmus 6 numerio skaitmenis (pvz., `370523.json`) |
| `data/manual.csv` | **mūsų pačių sąrašas** – čia galite patys pridėti numerių |
| `tools/build-phones.mjs` | skriptas, kuris sudaro `data/phones/*` |
| `.github/workflows/update-phones.yml` | leidžia skriptą GitHub'e (nieko diegti nereikia) |

`data/phones/*` failų rankiniu būdu netaisykite – jie sugeneruojami iš `manual.csv` ir atvirų šaltinių.

## Kaip pridėti savo numerį

1. GitHub'e atidarykite `data/manual.csv` → pieštuko ženklas (Edit).
2. Pridėkite eilutę: `numeris;pavadinimas;rūšis;adresas` (rūšis ir adresas neprivalomi), pvz.:
   `+370 5 233 3060;Lietuvos paštas;paštas;`
   Numerį galima rašyti bet kaip: `+370 5 233 3060`, `8 5 233 3060`, `0037052333060`. Vienoje eilutėje gali būti keli numeriai, atskirti kabliataškiu ar pasviruoju brūkšniu.
3. Commit changes. Po minutės kitos GitHub pats atnaujins `data/phones/*` (skiltis **Actions** → „Atnaujinti telefonų duomenų bazę“).

## Kaip užpildyti bazę viešais duomenimis (OpenStreetMap, Wikidata)

**Actions** → „Atnaujinti telefonų duomenų bazę“ → **Run workflow**. Pirmas paleidimas gali užtrukti kelias minutes. Vėliau tai vyksta automatiškai kartą per mėnesį (1 d.). Jei OpenStreetMap serveriai tuo metu nepasiekiami, paleidimas baigiasi klaida, o esama bazė lieka nepakeista – tiesiog paleiskite dar kartą vėliau.

Pagal nutylėjimą renkami tik Lietuvos numeriai. Kitų šalių (LV, EE, PL) numeriams faile `.github/workflows/update-phones.yml` eilutę `COUNTRIES: LT` pakeiskite, pvz., į `COUNTRIES: LT,LV,EE`.

Lokaliai (reikia Node 18+): `node tools/build-phones.mjs` arba `node tools/build-phones.mjs --offline` (tik perskaito `manual.csv`).

## Ko bazėje nebus

- Lietuvos juridinių asmenų registras (Registrų centras) telefono numerių viešai neskelbia, todėl „visų įmonių“ numerių bazėje nebus: yra tik tai, ką įmonės pačios nurodė OpenStreetMap ar Wikidata, ir tai, ką pridėsite patys.
- Į bazę neįtraukiami OpenStreetMap objektai be pavadinimo ar be verslo žymos (kad nepatektų privačių asmenų numeriai).

## Licencijos

- OpenStreetMap duomenys: © OpenStreetMap contributors, [ODbL](https://www.openstreetmap.org/copyright). Šiuose failuose esantis OSM išrašas yra išvestinė duomenų bazė, todėl ji taip pat platinama pagal ODbL (reikia nurodyti šaltinį; puslapis jį rodo). Jei saugyklą darote viešą – kiti gali šiuos failus naudoti pagal tas pačias sąlygas.
- Wikidata: CC0.
- `manual.csv`: jūsų pačių įrašai.
