# Canvis realitzats:
He modificat el js del menú per a convertir-lo a jQuery, i afegint la llibreria de jQuery a l'índex.htm.
## Fer que les cartes es mostrin 1s
var arr_c = [];
items.map(item => {
let carta = Object.create(card, {front: {value:item}, callback: {value:call}});
carta.current= carta.front;
carta.clickable=false;
carta.goBack();
arr_c.push(carta);
});
mitjançant el canvi d'atributs a l'inici i fent que després vagin amb el goBack (que ja és de 1s) aconsegueix l'efecte que volíem.
## Donar estil al menú i la pàgina de joc
Afegit hover als botons i canviar coses perquè es vegi més bonic
## Aplicar les opcions:
Utilitzant el local storage i uns if he pogut modificar d'acord amb la dificultat.
Canviar el total de nombres de parelles perquè es vegi afectada la partida.
Canviar els temps que es mostren les cartes