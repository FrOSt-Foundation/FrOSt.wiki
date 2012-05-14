## Normes générales
Les labels utilisés au sein de votre code ne doivent pas être génériques, pour éviter des problèmes lors de la compilation. Ex : <nom du projet>_<nom de la fonction>

COMMENTEZ VOTRE CODE ! Sa fait toujours plaisir et c’est plus agréable pour le faire évoluer par la suite

##Routines de l’OS
Les routines de l’OS ne doivent pas modifier les registres durant le traitement. Les routine push_regs et pop_regs servent à sauvegarder l’intégralité des registres. Si vous n’en utilisez que quelques uns, préférez une utilisation manuelle de la pile (large gain de performances)

Les routines de l’OS devraient utiliser en priorité les registres A,B et C (dans cet ordre) comme entrée et le registre C comme valeur de sortie. Cette norme est bien sûr à adapter à chaue cas.

Chaque routine de l’OS doit être accompagnée d’une documentation en commentaire avec :
* les registres utilisés I/O
* un descriptif court de son utilité
* l’annonce claire du label utilisé