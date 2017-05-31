# Mål

Kunna skapa nya meddelanden


# Steg

## 1 Skapa ny route

Först behöver vi skapa en ny route där vi ska visa formuläret.

    ember g route messages/new

## 2 Skapa modellen

För att ember-data ska kunna veta om att det finns ett nytt meddelande så finns det en metod som heter createRecord som skapar en ny instance av en model.

    this.store.createRecord('message', {});

Detta görs bäst i model() i routern till new.

## 3 Skapa upp ett formulär

Använda input-helpern för att skapa upp ett formulär där man fyller i title och body.

     {{input value=model.title }}
     {{textarea value=model.body}}

Dokumentation: https://guides.emberjs.com/v1.13.0/templates/input-helpers/

## 4 Spara modellen
Skapa en controller som har en action som sparar modellen. För att spara modellen gör man enklast 

    this.get('model').save();

Då kommer ember-data att spara modellen till backend, om den är ny blir det en post request, om man har uppdaterat blir det en put request. Ember-data håller koll på det åt en.

Skapa en controller för new sidan

    ember g controller messages/new


Vi behöver ha en spara knapp 

    <button {{action 'save'}}>Spara</button>

För att de ska fungera att spara behövs det även en action i controllen

    actions: {
      save() {
        // Spara modellen
      }
    }

## 5 Ta bort ett meddelande

Skapa en controller till meddelande listan

    ember g controller messages

Lägg till en knapp i listan av meddelanden som har en action som tar bort ett meddelande.

    <button {{action 'deleteMessage' message}}>ta bort</button>

I actionen gör du följande.

    message.destroyRecord();

## 6 Ändra meddelanden

Skapa en ny route som är messages/message/change

    ember g route messages/message/change

Lägg till en i listan av meddelanden som går till change sidan.

    {{#link-to messages.message.change message.id}}Ändra{{/link-to}}

För att inte behöva skapa upp samma template igen så kan du göra följande i routern

    renderTemplate() {
      this.render('messages/new');
    },

Hämta modellen från parent

    model() {
      return this.modelFor('messages.message');
    }

Återanvänder controllen

    controllerName: 'messages.message.new'

    setupController: function(controller, model) {
        this.controllerFor('message.message.new').set('model', model);
    }






 