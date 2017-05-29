#  Mål
Målet med övningen är att få en förståelse hur de olika delarna hänger ihop.

# Resultat
Kommer att bli en enkel ember-applikation som kan lista meddelanden och gå in på ett specifikt meddelande och se mer information.

# Steg
## 1. Förberedelse
Checka ut koden och kör 

    npm install && bower install

Starta ember 

    ember server

Öppna sidan http://localhost:4200 i din webbläsare

## 2. Messages sidan
Skapa upp messages sidan som ska visa en lista av alla meddelanden

    ember g route messages

Verifiera att sidan finns genom att gå till http://localhost:4200/messages  
Om sidan finns så står det Welcome to Ember, om den inte finns är sidan vit.

## 3. Lägg till en länk till messages från indexsidan.
Ändra texten i applications.hbs till vad du vill kalla din sida, tex: Mmail  
Skapa filen index.hbs i /app/templates  
Lägga in en länk med hjälp av link-to  

    {{#link-to 'messages'}}Meddelanden{{/link-to}}

Verifiera att länk fungerar genom att gå till http://localhost:4200 och klicka på länken

## 4. Lista meddelanden
Öppna /app/routes/messages.js  
Lägg till en model

    model() {
     return [{
       id: 1,
       title: 'Hej'
     },{
       id: 2,
       title: 'Vad bra det går'
     }]
    }

Lista meddelanden med {{#each  
Öppna /app/templates/messages.hbs  
Skriva ut alla rubriker på meddelanden i en lista.

    <ul>
    {{#each model as |message|}}
      <li>{{message.title}}</li>
    {{/each}}
    </ul>