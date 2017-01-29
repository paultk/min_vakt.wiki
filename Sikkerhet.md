[Opp](https://github.com/paultk/min_vakt/wiki/System)  
***
Sikkerheten i systemet består av to hovedkomponenter, passordsystemet og token-validering. I tillegg bruker alle SQL-forespørsler prepared statements for å unngå SQL injection. Angular 2 beskytter automatisk mot XSS (Cross-Site Scripting).

PASSORD  
-- Forklaring av uttrykk --  
HMACSHA1 (Keyed-Hash Message Authentication Code (with) Secure Hash Algorithm 1): en hash-algoritme som bruker SHA-1 i kombinasjon med HMAC. Algoritmen blander en hemmelig nøkkel med inputpassordet og salt-en, hasher resultatet med SHA-1, blander den resulterende hash-en med den hemmelige nøkkelen igjen, og hasher dette enda en gang. Denne siste resulterende hash-en er returverdien.  
PBKDF2 (Password-Based Key Derivation Function 2): brukes for å generere en veldig sikker hemmelig nøkkel. Hver iterasjon tar passordet, salt-en og den forrige genererte nøkkelen for å generere en ny nøkkel (vi bruker 1000 iterasjoner).

Passordsystemet håndteres i stor grad via klassen PasswordEncoderGenerator.java, i mappen "security".  
  
Passord må være på følgende form, slik beskrevet av klienten: "minst 8 tegn som består av store og små bokstaver og inneholde to spesialtegn." Dette sjekkes med hjelp av et regex-mønster som ligger i PasswordEncoderGenerator. Før et passord blir satt eller endres, sammenlignes det med dette mønsteret for å garantere at kravene er oppfylt.  

Når et passord lagres, generes en tilfeldig 128-bit salt, som i tur brukes sammen med passordet for å generere en 256-bit hash via algoritmen "PBKDF2WithHmacSHA1" (PBKDF2 with HMAC SHA-1). Hash-en og salt-en returneres som byte-arrays, som så oversettes til strings på heksadesimal form (for å forkorte lengden). Hash-en og salt-en lagres så i databasen i passord-tabellen, sammen med en passord-id for å opprette en kobling med bruker-tabellen. Når en bruker forsøker å logge inn, hentes brukerens salt fra databasen og hashes sammen med det oppgitte passordet. Den resulterende hash-en sammenlignes med den i databasen, og kun hvis de matcher perfekt vil innlogging tillates.

Tokensystemet benytter en Java-implementasjon av [JSON web token](https://github.com/auth0/java-jwt). Tokenet genereres fra brukernavnet, brukerens administratorstatus, en timeout og et hemmelig ord vi har valgt. Dette kombineres til en tekststreng, som sendes til klienten. Denne strengen må sendes inn med alle requests til serveren, og strengen sjekkes da for å verifisere at tokenet er gyldig.