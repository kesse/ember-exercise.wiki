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

## 5. Visa ett meddelande
Skapa routen  

    ember g route messages/message

Öppna routern för message och lägg till

    model() {
     return {
       id: 1,
       title: 'Hej',
       body: 'Mitt första meddelande'
     }
    }

Uppdatera template filen så den visar meddelandet

    <h3>{{model.title}}</h3>
    <p>{{model.body}}</p>


Testa genom att gå till http://localhost:4200/messages/message och se att meddelandet syns.

Uppdatera listan av meddelanden så varje meddelande går till message sidan.

    {{#link-to 'messages.message'}}{{message.title}}{{/link-to}}

## 6. Lägga till meddelande id:t till urlen
Som vi såg i steg 5 så var urlen samma till alla meddelanden och vi visade upp samma meddelande.  
Ett steg på vägen mot att visa olika meddelanden är att ha olika urler per meddelande. Man skulle kunna skapa upp en route per meddelande, men det fungerar inte så bra om det är ett dynamiskt innehåll. Därför finns det stöd för routeparametrar.
  
Öppna /app/router.js  
Lägg till {path: ':message_id'} på message routen  

För att länkarna ska gå till respektive meddelande så behöver man lägga till message.id i link-to helpern.

    {{#link-to 'messages.message' message.id}}{{message.title}}{{/link-to}}

Nu har vi urler som är unika per meddelande, men vi visar fortfarande samma text. 
Lägga till meddelande-id:t i rubriken på meddelandet när det visas.
Öppna routern /app/routes/messages/message.js och uppdatera model() enligt

    model(params) {
     return {
       id: 1,
       title: 'Hej ' + params.message_id,
       body: 'Mitt första meddelande'
     }
    }

Nu kan man se att det står Hej 1, respektive Hej 2 när man klickar på de olika meddelanden.

## 7. Läsa in meddelande via ajax

Öppna routern till messages och ändra modellen till

    model() {
     return Ember.$.getJSON('/api/messages');
    }

och message routern

    model(params) {
     return Ember.$.getJSON('/api/messages/' + params.message_id)
    }

## 8. Lägga till en controller
Vi har nu gjort så vi hämtar data och visa den. För det krävs bara en route och en template, men vill man göra något mer avancerat så behövs även en controller som kan hantera tex knapp tryck.  
Nästa steg är att skapa upp en controller för message sidan.

    ember g controller messages/message 

Vi ska göra så att man kan gömma och visa bodyn på ett meddelande med hjälp av en knapp.  
För det behöver vi spara om bodyn ska synas i en property.  
Lägg till propertyn `showBody` i controllen

    export default Ember.Controller.extend({
      showBody: true
    });

För att det ska göra någon skillnad så behöver vi använda den i templaten.
Så uppdatera templaten för message 

    {{#if showBody}}
      <p>{{model.body}}</p>
    {{/if}}

Nu har vi logiken för att kunna gömma texten men inget sätt för användaren att göra det.
Lägg till en knapp i templaten för att visa/gömma bodyn

    <button {{action 'toggleBody'}}>Göm/visa bodyn</button>

Just nu finns det ingen logik i controllen som hanterar knapptryckningen.
Genom att lägga till actions och en metod med samma namn som det står på knappen kan vi köra kod när användaren klickar.

    actions: {
      toggleBody() {
        this.toggleProperty('showBody');
      }
    }
