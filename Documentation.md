Vous trouverez dans cette page une liste des différentes routines à votre disposition

## Traitement de chaines de caractères
Toutes les chaines de caractères (ici désignées par "mot") se terminent par un dat 0.
### strlen
Retourne en Z le nombre de caractères du mot [A]

### strcmp
Retourne 0 en Z si les mots [A] et [B] sont différents

### strcat
Ajoute à la fin du mot [A] le mot [B]

### strchr
Cherche si le caractère B est présent dans le mot [A]. Retourne [B] en Z, ou 0 si la lettre n'est pas présente

### strpbrk
Cherche dans le mot [A] la première occurrence des caractères mis dans la pile, avec B le nombre de caractères. Retourne en Z un pointeur vers la première occurrence, 0 aucun caractère n'est présent dans le mot [A]

### strstr
Cherche si le mot [B] est présent dans le mot [A]. Retourne un pointeur vers le second mot dans [A], 0 s'il n'est pas présent.

## Traitement des opérations complexes

### puissance
Prend les valeurs de A et B et renvoie C=A^B

### reverseab
Echange les valeurs de A et B

### pgcd
Renvoie Z=pgcd(A,B)