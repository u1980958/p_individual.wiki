Pràctica individual
i. Introducció
En aquesta pràctica he desenvolupat un memory que sigui infinit, per a fer això m'he trobat amb diversos problemes.
ii. Descripció del disseny del joc
El disseny de joc era un memory que podia tenir diverses dificultats i cartes en pantalla. Pel mode infinit es comença amb el nombre mínim de parelles (2) i amb el temps que triguen a girar-se màxim (1000ms) i amb la resta de vides mínima (1 per error). Primer augmenten el nombre de parelles fins al màxim (6) després es redueix el temps que es mostren, i finalment s'augmenten les vides que perds. Sempre i quan el jugador no perdi els punts es van sumant, i quan perdi se li diu amb quants punts ha perdut.
iii. Descripció de les parts més rellevants de la implementació
La principal implementació ha estat crear el menú on es pot triar quin mode es vol jugar, amb això s'ha hagut d'alterar la condició de victòria per si s'havia triat el mode infinit aquest augmentes la dificultat. Un altre error que es va haver d'arreglar va ser que les cartes es sortien del Canvas, això es va arreglar mitjançant el càlcul del Canvas i que les cartes no poguessin passar dels límits, variant les posicions x i y on es pintaven. 
iv. Conclusions i problemes trobats 
Gràcies a aquesta pràctica he pogut entendre una mica millor com funciona el localStorage, però, tot i això, a vegades se'm complica. El problema principal ha estat que no he tingut temps, per altres motius, a fer que es guardin les partides.





(escrit tard)