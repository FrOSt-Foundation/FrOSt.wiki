FrOSt fournit un grand nombre de fonctions qui vont vous permettre de coder aisément. Ainsi, vous n'aurez pas besoin de vous embarasser d'un gestionnaire de périphériques ou de gérer les drivers !
Vous avez fonc accès à un grand nombre de fonctions pour accéder aux drivers ou certaines fonctions kernel que vous pouvez consulter sur la page des (https://github.com/FrOSt-Foundation/FrOSt/wiki/Interruptions interruptions) et de la (https://github.com/FrOSt-Foundation/FrOSt/wiki/Documentation Documentation sur les librairies).

Toutefois, la structure du gestionnaire de programmes de FrOSt vous impose quelques restrictions :
* Vous devez respecter autant que faire se peu les (https://github.com/FrOSt-Foundation/FrOSt/wiki/Conventions-de-codage conventions de codage).
* À part dans le cas d'une fonction non-implémentée, utilisez les fonctions des drivers fournies par FrOSt, afin d'éviter toute incompatibilité avec l'OS.
* Votre programme doit contenir un label correspondant à son nom. C'est ce label que vous fournirez pour lancer l'application.
* Vous devez lancer un programme en appellant la fonction sched_addProc. Celle-ci prend deux paramètres :
** En A, un pointeur vers la chaine de caractères contenant le nom de votre application
** En C, un booléen indiquant si le programme a besoin d'un affichage écran.
* Vos opcodes DAT doivent se trouver à la fin de votre programme. Ils doivent débuter par un triple DAT 0xDA1A et se terminer par trois fois 0xED0. Exemple : 
	```dasm
		;Votre programme
		
		DAT 0xDA1A, 0xDA1A, 0xDA1A:
		:maChaine DAT "Hello, world !", 0
		:monAutreChaine DAT "Ceci est une chaine !", 0
		:ageUtilisateur DAT 0
		DAT 0xE2D0, 0xE2D0, 0xE2D0
	```