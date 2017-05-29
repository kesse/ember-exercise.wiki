# Mål
Lära sig grunderna i ember-data

# Resultat
Konverterat messages applikationen från jquery getJSON till ember-data

# Steg

## 1 Uppdatera apit
Checka ut branchen exercise-3.  
Anledningen att du måste göra det är att apit har ändrat struktur för att passa bättre ihop med ember-data.

## 2 Skapa modellen
Det första vi behöver göra är att skapa ember-data modellen som ska representera ett meddelande.

    ember g model message

Nu finns filen /app/models/message.js  
Vi vet att ett meddelande har en title och en body, så vi tar och lägger till dem till modellen.

    title: DS.attr('string'),
    body: DS.attr('string')

## 3. Använda ember-data för att hämta meddelanden
Ändra routern för messages

     model() {
      return this.store.query('message', {});
     }

Inget kommer att fungera då för den försöker hämta meddelanden på /messages direkt och urlen är /api/messages.

    messages.index Adapter operation failed Error: Adapter operation failed

Vi behöver berätta för ember-data att alla apier ligger under /api/  
Det gör vi genom att skapa en adapter, application

    ember g adapter application

Öppna filen /app/adapters/application.js och lägga till raden `namespace: 'api'`


Ändra nu även routen för att visa ett meddelande så den också använder ember-data

    model(params) {
     return this.store.findRecord('message', params.message_id);
    }
