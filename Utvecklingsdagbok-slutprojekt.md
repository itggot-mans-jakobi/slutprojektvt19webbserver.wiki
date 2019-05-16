Welcome to the slutprojektvt19webbserver loggbok!

Inlägg skall inehålla: 
datum, 
vad jag gjort, 
vilket problem hade, 
vad jag ska jag göra nästa gång

28/03/19
har skapat ett "basic framework" för funktionen. har inte gjort några djupare specialiseringar. hade problem med db avläsningen. Behöver fortsätta nästa vecka. 

04/04/2019
Har byggt upp grunden till ett inloggningssystem där användarnamnet och lösenordet antingen sparas i databasen eller kollar om lösenordet för användaren är korrekt (via två separata knappar). 
Hade problem med inloggningssystemet med hashningen, som berodde på några småfel i sql koden.
Nästa vecka ska jag sätta in de sista byggstenarna i inloggningssystemet och börja på sidans huvudfunktioner(anonnserna).

11/04/2019
Byggde klart inloggningssystemet. Ett av de stora problemen låg vid becrypt delen. Hade tydligen skrivit liten bokstav istället för en stor. Systemet kan behöva några småfix som dubbla lösenordsboxar vid skapandet av nya användare och hantering av fel som skumma lösenord och lika användarnamn. Sedan arbetade jag på systemet som displayar davertisments/posts. Display på första sidan fungerar någolunda, gick sedan vidare och började på profilsidan där man ska kunna skriva sina annonser. Nästa tillfälle ska jag fortsätta med profilsidan och annonsskrivnings sakerna.

25/04/2019
Arbetade på systemet som skapar och visar annonser. Hade problem med visningsdelen av det hela, men löste det genom att advända en ".each do" funktion med artiklar. Hade också lite problem ibörjan då jag i slutet av förra lektionen råkade skriva fel namn på en paramsvariabel och gjorde sönder inloggningssystemet. Nästa gång ska jag kolla på hur man laddar-upp/sparar/visar bilder. Behöver också implementera några typer av sektionsuppdelningar.

02/05/2019
Arbetade på visningen av annonser på första sidan och profilsidan. Implementerade en sektionsuppdelning som i nuläget består av kategorierna alla, sälj och köp. De olika nyckelorden(köp/sälj) sparas med annonsen i databasen och all visar alla annonser. Det mesta gick på räls med enbart några små problem. Det största problemet var att under sorteringen av annonser på profilsidan gick sidan automatiskt in på en ny profil kallad "favicon.icon". Något som efter lite om och men löstes genom att ändra sättet som jag dirigerar om till profilsidan. Nästa gång ska jag jobba på min auctionsfunktion där användare ska kunna bjuda på en annons.

09/05/2019
Har dokumenterat och strukturerat dokumentet med YARDoc. Hade inga problem. Nästa lektion ska jag fortsätta att kommentera och strukturera men också komplettera på några punkter.

16/05/2019
Idag har jag spenderat halva lektionen med att felsöka min sessions kod som ej fungerar. Visade sig att den fungerar i internet explorer men inte i google chrome. Vilket är konstigt. testar nu hemsidan i internet explorer. Fortasatte sedan att finputsa koden. La till en error sida som visar error koder. Nästa gång fortsätter jag nog med kompliteringslistan.