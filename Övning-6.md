
## 1 Installera ember select-2

    ember install ember-select-2

## 2 Lägg select-2 på en sida

    {{select-2
        content=pizzas
        value=favouritePizza
        placeholder="Choose your pizza"
        allowClear=true
    }}

Dokumentationen hittar ni på: https://istefo.github.io/ember-select-2/

## 3 Fyll listan med användare
Lägg in den på skapa meddelande sidan och gör så man kan välja användare.

Listan med users behöver konverteras till formatet

    {
      'id' : '',
      'text': ''
    }

Detta görs enklast i controllen som en computed property


## 4 Installera tabellen

Installera addonen

    ember install ember-models-table

Dokumentation: http://onechiporenko.github.io/ember-models-table/

I dokumentationen står det att den är beroende av bootstrap.

    ember install ember-bootstrap@0.11

Dokumentation: https://simonihmig.github.io/ember-bootstrap/api/

Vi kan inte köra senaste versionen av ember-bootstrap eftersom den kräver en nyare version av ember.


## 5 Ändra om listan med kommentarer till en tabell


