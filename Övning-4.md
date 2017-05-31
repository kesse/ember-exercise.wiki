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

    ember g model user
    ember g model comment

Lägg till fälten som i modellerna som finns i apit  
Tex: Comment  

     text: DS.attr('string')


Följande relationer finns:  
DS.belongsTo  
DS.hasMany  

Tip: glöm inte att sätta {async: true} på relationerna.

Tex: messages relation till user

    user: DS.belongsTo('user', {async: true})

## 4 Visa kommentarer

Lista kommentarer under bodyn när man visar ett meddelande.


    Kommentarer:
    {{#each model.comments as |comment|}}
      <div>{{comment.text}}</div>
    {{/each}}


## 5 Vem som har skrivit kommentaren

I svaret från /api/comments så kommer även det med vilken användare som har skrivit kommentaren.  
Visa det i samband med kommentaren.

## 6 Computed properties

Användaren har ett för och efternamn. För att vi alltid ska visa det likadant så är det smidigt att skapa en computed property för detta i modellen.

    Ember.computed('firstName', 'lastName', function() {
      return this.get('firstName') + ' ' + this.get('lastName');
    })
