# Mål
Lära sig grunderna i ember-data

# Resultat
Konverterat messages applikationen från jquery getJSON till ember-data

# Steg

## 1
Checka ut branchen exercise3.  
Anledningen att du måste göra det är att apit har ändrat struktur för att passa bättre ihop med ember-data.

## 2 Skapa modellen
Det första vi behöver göra är att skapa ember-data modellen som ska representera ett meddelande.

    ember g model message

Nu finns filen /app/models/message.js  
Vi vet att ett meddelande har en title och en body, så vi tar och lägger till dem till modellen.

    title: DS.attr('string'),
    body: DS.attr('string')

## 3. Använda ember-data för att hämta meddelanden
