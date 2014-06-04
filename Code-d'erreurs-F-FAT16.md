Voici une liste des codes d'erreur potentiellement retournés par F-FAT16 (normalement dans le registre EX)
* 0x0000 : Pas d'erreur
* 0x0001 : Pas de disque / pas de lecteur de disque / disque non-compatible
* 0x0002 : Pas de disque (utilisé à l'initialisation, qui a des codes plus précis)
* 0x0003 : Erreur de malloc
* 0x0004 : Erreur de lecture/écriture sur le disque. Déclenché si une action de lecture ou d'écriture n'a pas retourné B = 1.
* 0x0005 : La chaîne d'identification du disque est incorrecte (!FFAT16) : Disque non compatible. Déclenché à l'initalisation.
* 0x0006 : Pas de fichiers (=> action impossible)
* 0x0007 : Disque plein
* 0x0008 : Fichier introuvable
* 0x0009 : Fichier trop gros pour la lecture
* 0x000A : La taille du fichier est plus petite que les données en entrée