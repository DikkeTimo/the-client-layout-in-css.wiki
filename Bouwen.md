# Basics

In het begin had ik erg veel moeite met het bepalen hoeveel kolommen en rijen ik nodig had, toen ik dit door had gingen de basics super snel!

Alle basics heb ik gemaakt doormiddel van grid:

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

# Basic 1: 

`
        grid-template-columns: 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 5fr 1fr;
      `

Door 4 kolommen te hebben en 3 rijen kun je er een wat breder maken dan de ander zoals 5fr.

***


# Basic 2:

Hier had ik een kolom nodig, omdat alles even breed is. Met 4 rows kan je hoogte individueel aanpassen.

`
        grid-template-columns: 1fr;
        grid-template-rows: 1.5fr 0.5fr 5fr 1fr;
      }`

***

# Basic 3: 

Twee kolommen nodig voor onderste twee. Ziet er uit als volgt 

`        grid-template-columns: 1fr 1fr;
        grid-template-rows: 1fr 0.3fr 0.2fr;`


***


# Basic 4:

Met twee rows en twee kolommen te gebruiken kon je deze 2 elementen breder maken.

`        grid-template-columns: 6fr 1fr;
        grid-template-rows: 1fr 1fr;
`

***


# Basic 5:

Twee kolommen en drie rows, twee minder minder breed.

`        grid-template-columns: 1fr 1fr;
        grid-template-rows: 0.3fr 1fr 0.2fr;
`


***

# Basic 6:

Drie kolommen en twee rows, deze minder heb ik minder hoog gemaakt.

`        grid-template-columns: 1fr 1fr 1fr;
        grid-template-rows: 0.3fr 1fr;
`


***

# Basic 7:

Twee kolommen en drie rows, en zorgen dat de rechterkant breder wordt.

`
        grid-template-columns: 0.4fr 1fr;
        grid-template-rows: 1fr 5fr 1fr;
`

***

# Basic 8:

Hier moesten we de drie elementen naast elkaar zetten, daarom drie rows.

        grid-template-columns: 1fr 1fr 1fr;
        grid-template-rows: 0.4fr 1fr;`
`


***

# Basic 9:

Deze zag er wat moeilijker uit, maar ging makkelijk doormiddel element breder te maken.

`        grid-template-columns: 1fr 3fr;
        grid-template-rows: 1fr 3fr 1fr;`


***


# Advanced

Bij deze had ik veel meer moeite om voor elkaar te krijgen, door veel googelen kwam er achter veel dingen. Ook door het vragen bij mede studenten ben ik meer weten te komen. 


Hier was het veel meer spelen met kolommen en rows omdat je ook elementen over elkaar moest heen laten lopen. Ook het roteren van elementen was wel wat uitzoek werk.  

# Advanced 1:

Deze was te doen omdat ik met de 'punt' de ruimte kon opvullen die over was aan de andere kant.



`        grid-template-columns: 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr;`

Hier een voorbeeld:

`". header header"`


***

# Advanced 2:

Hier kwam ik eerst niet uit, door hulp van Sanne kwam ik erachter om deze te kruisen twee dezelfde grid-area's moest gebruiken. Anders zouden ze niet in het midden kruisen van elkaar.


`        grid-template-columns: 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr;`

`      header {
        grid-area: header;
        transform: rotate(25deg);
      }

      nav {
        grid-area: header;
        transform: rotate(-25deg);
      }`


***

# Advanced 3:



`        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr;`


***

# Advanced 4:



`        grid-template-columns: 1fr 1fr;
        grid-template-rows: 1fr 1fr;`


***

# Advanced 5:




`        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`


***

# Advanced 6:



`        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr;`


***

# Advanced 7:


`        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`


***


# Advanced 8:



`        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`


***


# Advanced 9:


`        grid-template-columns: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr 1fr;`

