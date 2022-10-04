# Bouwen

In het begin had ik erg veel moeite met het bepalen hoeveel kolommen en rijen ik nodig had, toen ik dit door had gingen de basics super snel!

Alles basics heb ik gemaakt doormiddel van grid:

 `body {
         display: grid;
         grid-template-columns: 1fr 1fr 1fr 1fr;
         grid-template-rows: 1fr 5fr 1fr;
         grid-template-areas:
           "header header header header"
           "nav main main main"
           "footer footer footer footer";
         gap: 10px;
       }`

Door de schetsen wist ik hoeveel kolommen en rijen ik nodig had waardoor het super makkelijk ging. Via een studiegenoot kwam ik erachter dat je met een punt witruimte kreeg zodat je makkelijk kon positioneren:

`grid-template-areas:
          ". header header"
          "nav nav nav"
          ". main main"
          ". footer footer";`


***

Basic 1: 

`      body {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 5fr 1fr;
        grid-template-areas:
          "header header header header"
          "nav main main main"
          "footer footer footer footer";
        gap: 10px;
      }`

Door 4 kolommen te hebben en 3 rijen kun je er een wat breder maken dan de ander zoals 5fr.

Basic 2:

`      body {
        margin: 0 auto;
        max-width: 20em;
        display: grid;
        grid-template-columns: 1fr;
        grid-template-rows: 1.5fr 0.5fr 5fr 1fr;
        grid-template-areas:
          "header"
          "nav"
          "main"
          "footer";
        gap: 5px;
      }`


