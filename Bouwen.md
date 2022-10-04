# Bouwen

In het begin had ik erg veel moeite met het bepalen hoeveel kolommen en rijen ik nodig had, toen ik dit door had gingen de basics super snel!

Alles basics heb ik gemaakt doormiddel van grid:

> `body {
>         display: grid;
>         grid-template-columns: 1fr 1fr 1fr 1fr;
>         grid-template-rows: 1fr 5fr 1fr;
>         grid-template-areas:
>           "header header header header"
>           "nav main main main"
>           "footer footer footer footer";
>         gap: 10px;
>       }`