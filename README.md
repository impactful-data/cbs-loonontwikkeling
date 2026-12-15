# Loonontwikkeling in Nederland

Een verkennende analyse van nominale en reële
loonontwikkelingen in Nederland vanaf 1995,
op basis van openbare CBS-data.

## Doel

Dit project illustreert hoe openbare economische data
op een reproduceerbare en interactieve manier kunnen
worden geanalyseerd en gepresenteerd.

De analyse richt zich op:

- De ontwikkeling van de beloning van werknemers.
- Het gemiddelde bruto maandloon per FTE.
- Verschillen tussen bedrijfstakken.
- Nominale en reële loonontwikkeling.
- Correctie voor inflatie (prijspeil 2025).

## Databronnen

De gegevens worden rechtstreeks opgehaald via de
CBS StatLine API.

- [CBS 85919NED – Beloning en arbeidsvolume](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/85919NED)
- [CBS 71905NED – Consumentenprijzen](https://opendata.cbs.nl/statline/#/CBS/nl/dataset/71905NED)

## Interactieve analyse

[Bekijk de interactieve analyse](https://impactful-data.github.io/cbs-loonontwikkeling/)

## Reproduceerbaarheid

De analyse is uitgevoerd in Python met behulp van
Jupyter, pandas, cbsodata en Plotly.

Installeer de benodigde Python-pakketten:

```bash
pip install -r requirements.txt
```

Open vervolgens het Jupyter-notebook en voer alle
cellen uit.

## Methodologische kanttekeningen

Het betreft een verkennende, beschrijvende analyse.
Gemiddelde lonen per FTE zijn niet gelijk aan mediane
lonen of het besteedbare inkomen van huishoudens.

Veranderingen in de samenstelling van de beroepsbevolking
kunnen mede van invloed zijn op de waargenomen trends.

## Auteur

Marcelo Tyszler
