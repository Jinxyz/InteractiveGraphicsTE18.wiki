#Rapport, post-mortem
Rapporten för det här arbetet ska vara i en post-mortem form. Fokus ligger på att identifiera dina erfarenheter av arbetet, de kan vara positiva eller negativa men du ska analysera hur du arbetar med dessa så att de kan undvikas eller upprepas. Du behöver alltså skriva mer än att X gick bra och Y gick dåligt. Rapporten ska innehålla följande delar.

Postmortem pong 

Här beskriver du kortfattat arbetets syfte/mål, arbetssätt, genomförande.
Vad är det för något du ska utveckla, berätta om din inspiration och ideer.


Arbetets mål var att skapa ett spel, specifikt min version av Pong. Jag ville göra spelet spelbart utan buggar. 
Det arbetssätt jag använt är att använda grundkoden som Magnus skrivit och adderat funktioner eller ändrat i det han skrivit. Jag googlade relativt mycket eftersom de projekt jag tidigare arbetat med inte var speciellt lika detta projekt. 
Det jag utvecklade var ett väldigt klassiskt Pong. En boll flyger mot din sida och du behöver skydda så att den inte åker in bakom din paddel. Min inspiration var till mestadels Magnus, eftersom han tipsade om att vi kunde göra ett Pong. Mina idéer var att göra ett ganska klassiskt Pong utan för mycket ändringar, så att det syns att det är ett Pong. 


Jag har använt Java swing för att skapa allting som syns på skärmen när spelet spelas. Jag har använt event listeners för 
att knapparna ska fungera och styra de olika paddles när de trycks på. JOptionPane har använt för att visa upp poäng på skärmen efter ett mål görs. 


Mitt planeringsarbete skedde under första lektionen då jag först skrev lite grundkod och fick all grafik på skärmen. När jag hade all grafik på skärmen, så kollade jag på alla skillnader mellan mitt program och ett vanligt Pong. Då såg jag vad jag behövde fixa för att programmet skulle kunna spelas. Det var egentligen den enda planeringen jag gjorde, men den har hjälpt mig hela vägen igenom projektet för jag har alltid kunnat gå tillbaka till den för att se vad nästa steg på projektet var. 

Min planering var: 
Storlek måste ändras på paddle så den ser smal och lång ut. Man ska ej kunna flytta paddle i vänster och höger led. En till paddle ska läggas till så det går att spela en mot en. Poängsystem måste läggas till när bollen vidrör vänster och höger sida. En paddel kan åka ut ur skärmen vilket resulteras i en out of bounds exception, det måste fixas.
Ordningen för saker som ska fixas är grafiken allra först, rörlighet sen, buggfixar sist. 
Det viktigaste är att spelet fungerar på en basnivå så att allt går att köra.

Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.
Jag tycker att det gick bra att följa planeringen från början till slut. Det gick även bra att lägga till event listeners så att knapparna fungerar för att styra objekten på skärmen. 
##Negativa erfarenheter
Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.
##Sammanfattning
* Här redovisar du dina slutsatser, erfarenheter och lärdomar. 
* Reflektera över din produkt och dess/dina utvecklingsmöjligheter.
* Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet.