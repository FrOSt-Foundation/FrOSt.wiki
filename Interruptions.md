Toutes les fonctions des drivers non privées sont accessibles via des interruptions. Si jamais le gestionnaire d'interruption recontre un problème, aucun code d'erreur ne sera retourné.
Le gestionnaire d'interruptions assume que _SP_ est correctement positionné.
Toutes les fonctions gérées par l'interrupthandler sont enregistrées dans le tableau de pointeurs int_ptr.
## Liste des interruptions
### Interruptions du hardware
* 0x6000 : Interruption déclenchée par l'horloge, vous ne devriez pas en avoir besoin.
* 0x7000 : Interruption déclenchée par le clavier, vous ne devriez pas en avoir besoin non plus.
* 0x8000 : Interruption déclenchée par la disquette, vous ne devriez pas en avoir besoin non plus.

### Interruptions vers le kernel
* 0x0000 : Demander d'allouer le nombre de blocs spécifié en _B_. L'adresse dans la RAM est retournée en _Z_. Si Z retourne 0xFFFF, cela signifie qu'il y a eu une erreur (généralement plus de mémoire disponible).
* 0x0001 : Libéré le bloc mémoire spécifié en _B_
* 0x0002 : Effacer la mémoire.

### Interruptions vers les drivers
* 0x1000 : Fonction printf. Affiche à l'écran la chaine de caractères dont le pointeur est spécifié en _B_, à la ligne spécifiée en _I_ et la colonne spécifiée en _J_. printf prend en compte le caractère de retour à la ligne (0x11) et le caractère de tabulation (0x1F).
* 0x1001 : Fonction printc. Affiche à l'écran le caractère contenu en _C_, à la ligne spécifiée en _I_ et la colonne spécifiée en _J_.
* 0x2001 : Scrolle l'écran d'une ligne.
* 0x2002 : Efface à l'écran la ligne spécifiée en _I_.
* 0x2003 : Récupère la couleur d'affiche à l'écran et l'enregistre en _B_.
* 0x2004 : Efface l'écran.

### Fonctions de gestion des programmes
* 0x3000 : Lance un programme (voir la page wiki sur la création des programmes).
* 0x4000 : Bloque le programme jusqu'à ce que un caractère soit tapé. Celui-ci sera enregistré en C.
* 0x4001 : Enregistre le prochain caractère tapé en C.
* 0x5000 : Arrête l'exécution du programme, retourne le message en B.