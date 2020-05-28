# Postmortem pong 

## Syfte/mål
Arbetets mål var att skapa ett spel, specifikt min version av Pong. Jag ville göra spelet spelbart utan buggar. 
Det arbetssätt jag använt är att använda grundkoden som Magnus skrivit och adderat funktioner eller ändrat i det han skrivit. Jag googlade relativt mycket eftersom de projekt jag tidigare arbetat med inte var speciellt lika detta projekt. 
Det jag utvecklade var ett väldigt klassiskt Pong. En boll flyger mot din sida och du behöver skydda så att den inte åker in bakom din paddel. Min inspiration var till mestadels Magnus, eftersom han tipsade om att vi kunde göra ett Pong. Mina idéer var att göra ett ganska klassiskt Pong utan för mycket ändringar, så att det syns att det är ett Pong. 

## Teknik
Jag har använt Java swing för att skapa allting som syns på skärmen när spelet spelas. Jag har använt event listeners för 
att knapparna ska fungera och styra de olika paddles när de trycks på. JOptionPane har använt för att visa upp poäng på skärmen efter ett mål görs. 

## Planeringsarbete
Mitt planeringsarbete skedde under första lektionen då jag först skrev lite grundkod och fick all grafik på skärmen. När jag hade all grafik på skärmen, så kollade jag på alla skillnader mellan mitt program och ett vanligt Pong. Då såg jag vad jag behövde fixa för att programmet skulle kunna spelas. Det var egentligen den enda planeringen jag gjorde, men den har hjälpt mig hela vägen igenom projektet för jag har alltid kunnat gå tillbaka till den för att se vad nästa steg på projektet var. 

## Planering
Storlek måste ändras på paddle så den ser smal och lång ut. Man ska ej kunna flytta paddle i vänster och höger led. En till paddle ska läggas till så det går att spela en mot en. Poängsystem måste läggas till när bollen vidrör vänster och höger sida. En paddel kan åka ut ur skärmen vilket resulteras i en out of bounds exception, det måste fixas.
Ordningen för saker som ska fixas är grafiken allra först, rörlighet sen, buggfixar sist. 
Det viktigaste är att spelet fungerar på en basnivå så att allt går att köra.

Jag tycker att det gick bra att följa planeringen från början till slut. Det gick även bra att lägga till event listeners så att knapparna fungerar för att styra objekten på skärmen. Efter detta projekt har jag lärt mig ganska mycket om grafik och skulle nog kunna göra någonting liknande utan en riktig grundkod fast det skulle nog bli lite simplare än koden som jag redigerat. Jag är nu mycket bättre på att tolka kod eftersom jag behövde läsa igenom hela koden för att förstå vad koden gjorde. Det har gjort att jag istället för att googla och se hur jag kan göra det, förstå hur koden fungerar.

## Negativa erfarenheter
Det gick ganska dåligt för mig att komma på hur jag löste alla buggfixar. Jag tror att jag inte borde försökt lösa problemet på direkten, utan istället skrivit ner vad jag tror kan orsaka buggarna. Det skulle ge mig struktur på hur jag kan lösa problemen. När jag försökte lösa buggarna i projektet så attackerade jag dem på direkten utan att riktigt tänka igenom hur jag skulle lösa dem. Jag hade tänkt göra så att det kom upp text på skärmen när någon sida fick ett poäng. Jag kunde inte lösa det och fick istället använda en JOptionPane för att visa text vilket jag tycker är extremt dåligt för ett spel. Allt borde vara i samma ruta och inte kräva popups för att visa saker. Jag hade tänkt att göra så spelet blev svårare och svårare desto fler mål som gjordes, men jag lyckades aldrig lösa det. Jag tror att det hade gått om jag lade ner mer tid på det men det gjorde jag ej. Jag måste bli bättre på att lägga till kommentarer i mitt projekt eftersom jag knappt har några kommentarer. Det hade varit lättare att kolla igenom min kod vilket gör det lättare att redigera och leta efter det jag behöver ändra på. Eftersom det är ganska mycket kod kan det vara lite svårt att hitta vad som gör vad vilket skulle vara bra för både den som tittar igenom koden och betygsätter men även för mig. 

## Sammanfattning
Min slutsats är att jag har lärt mig mycket av detta projekt. Jag har lärt mig hur man använder grafik samt redigerar den, jag har lärt mig använda event listeners så att grafiken styrs. Jag har blivit mycket bättre på att läsa igenom kod och försöka förstå den. Det var någonting jag inte gjort speciellt mycket tidigare. Om jag skulle läsa igenom kod var det då jag googlade ett specifikt problem och försökte tolka några rader kod, nu har jag behövt tolka väldigt mycket kod vilket jag inte gjort tidigare. 

Jag tycker att min produkt är ganska tråkig då det är ett väldigt klassiskt Pong. Jag skulle gärna ha gjort ett mer utvecklat Pong med mycket fler funktioner så att det syns att jag ändrat på det och att det faktiskt är mitt Pong. En utvecklingmöjlighet som jag har är att jag kunde visa score på programmet istället för att visa en popup window i form av en JOptionPane. Jag skulle gärna göra spelet lite svårare eftersom i princip så är Pong ett väldigt enkelt spel. Det hade varit roligt att lägga till power-ups eller någonting liknande så att spelet hade blivit mer avancerat. 