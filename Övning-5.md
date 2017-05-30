# Mål

Kunna skapa nya meddelanden


# Steg

## 1 Skapa ny route

Först behöver vi skapa en ny route där vi ska visa formuläret.

    ember g route messages/new

## 2 Skapa upp ett formulär

Använda input-helpern för att skapa upp ett formulär där man fyller i title och body.

## 3 Skapa modellen

För att ember-data ska kunna veta om att det finns ett nytt meddelande så finns det en metod som heter createRecord som skapar en ny instance av en model.

    this.store.createRecord('message', {});

Detta görs bäst i model() i routern till new.


## 4 Spara modellen
Skapa en controller som har en action som sparar modellen. För att spara modellen gör man enklast 

    this.get('model').save();

Då kommer ember-data att spara modellen till backend, om den är ny blir det en post request, om man har uppdaterat blir det en put request. Ember-data håller koll på det åt en.

## 5 Ta bort ett meddelande

    this.get('model').destroyRecord();

 