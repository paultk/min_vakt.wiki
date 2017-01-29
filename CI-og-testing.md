[Opp](https://github.com/paultk/min_vakt/wiki/System)  
***
Vi har brukt JUnit-testing i dette prosjektet. På grunn av måten koden er satt opp, der metodene i REST-kontrollerne alle peker til en metode i Sql-query-klassen, mener vi det holder å kjøre tester på selve REST-kontrollerne. Disse testene vil da avdekke feil i SQL-metodene. Hver av REST-kontroller-klassene har sin egen testklasse, som tester alle metodene i klassen. Alle testklassene oppretter et "savepoint" i databasen, og ruller tilbake til dette etter testingen er ferdig.

For å kjøre alle testen markerer man mappen med alle testene for så å trykke ctrl + shitf + f10. Man vil da få opp testene som failed og passed.