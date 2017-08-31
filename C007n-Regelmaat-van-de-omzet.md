Dit is een aanvulling op de analyses in [Analyticslibrary.nl](http://analyticslibrary.nl).
Zie de [functionele beschrijvingen](https://github.com/AnalyticsLibrary/Analytics/wiki/Analyses) op analyticslibrary.nl.

sectie | toelichting
:------|:-----------
Omschrijving | Regelmaat van de omzet
Doelstelling | Analyse op regelmaat van de omzet per dag van de week. Er wordt zichtbaar op welke dagen van het jaar wel/geen omzet is gerealiseerd. Beoordeeld kan worden of het verloop van de omzet over dagen van de week / weken van het jaar overeenstemt met de verwachting.
Functionele beschrijving | Selectie van omzet uit transactieregels in tabel `trLine` op RGS code `WOmz` of op grootboekrekening.   
Groeperen op datum. Weergave in een matrix met op de verticale as het weeknummer, op de horizontale de dag van de week. Gegevens in de matrix zijn de (som van) de omzetboekingen per dag en opgeteld per week. Met kleuren worden uitschieters (geen omzet of ongebruikelijk hoge bedragen) herkenbaar gemaakt.
Gebruikte data | XAF: `trLine`, `generalLedger`
Randvoorwaarden | Auditfile met RGS codes. Indien de codes niet aanwezig zijn is het alternatief selectie van omzet via grootboekrekening.
Verwijzing | (nog geen), t.z.t. verwijzen naar de implementaties. Om te beginnen de implementatie in 'XAF in de browser'.
