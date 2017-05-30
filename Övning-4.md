# Mål

Utöka applikationen med mer data.
Lära sig att hantera ember-data bättre.


# Steg
## 1 Hämta hem övningen 4
Ladda ner exercise-4 branchen.

    npm install && bower install

## 2 Kolla vad apierna returnerar

Följande apier finns nu.  
* /api/users 
* /api/users/:id
* /api/comments
* /api/comments/:id
* /api/messages
* /api/messages/:id

Öppna respektive api och se vad de returnerar
Exempel: http://localhost:4200/api/messages

## 3 Skapa nya modeller
Uppdatera messages och skapa modeller som motsvara vad apierna returnerar.

Följande relationer finns:  
DS.belongsTo  
DS.hasMany  

Tip: glöm inte att sätta {async: true} på relationerna.

## 4 Visa kommentarer
