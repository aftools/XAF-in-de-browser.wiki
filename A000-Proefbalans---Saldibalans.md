Dit is een aanvulling op de analyses in [Analyticslibrary.nl](http://analyticslibrary.nl* ).
Zie de [functionele beschrijvingen](https://github.com/AnalyticsLibrary/Analytics/wiki/Analyses) van analyticslibrary.nl.

sectie | toelichting
-------|------------
Omschrijving | Saldibalans / Proefbalans
Doelstelling | Deze analyse toont de som van mutaties per grootboekrekening:<br/>- Beginbalans<br/>- Proefbalans Aantal mutaties, som Debet en Credit<br/>- Saldibalans Debet en Credit<br/>- Eindsaldo.<br/>Hiermee kan de aansluiting worden vastgesteld met het bronsysteem. De berekende totalen (aantal mutaties, proefbalans Debet en Credit) kunnen getoetst worden aan de in de auditfile aangeleverde totalen in tag `transactions`. De meest basale toets is Debet-Credit=0 (evenwicht).
Functionele beschrijving | De transactieregels in tabel `trLine` worden geteld en debet/credit getotaliseerd in een matrix met op de verticale as `accID` (aangevuld met `accDesc` en `accTp` uit tabel `ledgerAccount`). Op de horizontale as *Aantal mutaties*, *Proefbalans Debet* en *Proefbalans Credit*, aangevuld met de beginbalans uit tabel 'openingBalance/obLines', berekende velden voor *Saldibalans Debet*, *Saldibalans Credit* en *Eindsaldo*.<br>Onder aan het overzicht de som van de getallen per kolom.
Gebruikte data | XAF: `trLine`, `generalLedger`, `openingBalance/obLine`. Voor de interne aansluiting de totalen in `transactions`.
Randvoorwaarden | geen
Verwijzing | (nog geen), t.z.t. verwijzen naar de implementaties. Om te beginnen de implementatie in 'XAF in de browser'.
