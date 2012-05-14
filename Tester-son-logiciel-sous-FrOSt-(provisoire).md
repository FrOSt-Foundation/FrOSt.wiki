Tout d’abord, il vous faut créer une nouvelle solution. Dans cette solution, un nouveau projet. Dans ce nouveau projet, 3 fichiers. Le premier sera destiné aux routines du kernel. Le second sera pour l’allocation mémoire et le troisième pour les routines de traitement des chaînes de caractères.

Une fois ceci fait, compilez et vérifiez qu’il n’y a pas d’erreurs. Techniquement, il n’y en a pas. (J’ai testé, tout fonctionne.)

Puis vous créez un nouveau fichier, vous mettez votre projet dedans.

Ensuite, et là vient la partie “difficile”, vous cherchez dans le fichier contenant les routines du kernel le logo de FrOSt (au début du fichier). La ligne au dessus est un sub PC,1 et encore au dessus un INT 0x17. Entre ces deux lignes, vous faites un jsr VOTRE_LABEL_PROGRAMME.


Voilà, vous pouvez lancer, exécuter et votre programme fonctionnera. :D