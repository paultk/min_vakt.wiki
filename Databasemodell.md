[Opp](https://github.com/paultk/min_vakt/wiki/System)  
***
26/01/2017:  
![Databasemodell 27/01](http://i.imgur.com/OOY1A1X.png)  


18/01/2017:  
Databasen er i stor grad bygd rundt "bruker" og "vakt"-tabellen. Alle tabellene er i tredje normalform (3NF), for å unngå overflødig datalagring og å garantere referanseintegritet.  
  
Det er en sterk kobling mellom tabellene i databasen og Java-objektene som håndteres i backend; hver tabell har et tilsvarende objekt som er bygd opp av samme attributter. Dette gjør det enkelt både å opprette objekter fra informasjon i databasen, og å endre / slette / oppdatere informasjon i databasen fra eksisterende objekter. Hvis man for eksempel vil endre fornavnet til en bruker, henter man informasjon fra bruker-tabellen for å opprette et brukerobjekt, anvender setNavn()-metoden for å endre navnet, og sender det oppdaterte objektet tilbake til databasen via en update-metode.  

![Databasemodell 18/01](http://i.imgur.com/AmP60ht.png)  

16/01/2017:
![Databasemodell](http://i.imgur.com/Ck8pBJk.png)