# Français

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

# English

FrOSt provides a great number of functions that all allow easy coding. Also, you won't need [embrace?] a device or driver manager! you have function access to a great number of them to access drivers or certain kernel functions that you need to consult with the page (https://github.com/FrOSt-Foundation/FrOSt/wiki/Interruptions) and (https://github.com/FrOSt-Foundation/FrOSt/wiki/Documentation Library documentation).

However, the structure of the device manager of FrOSt imposes these restrictions on you:
* You must respect as much of these coding conventions as possible (https://github.com/FrOSt-Foundation/FrOSt/wiki/Conventions-de-codage)
* In case of non-implemented functions, use the drivers functions provided by FrOSt, to avoid incompatibilities with the OS
* Your program must contain a label corresponding to it's name. It's this label that you provide for launching the application.
* You must launch a program in calling the function sched_addProc. This takes two parameters:
** In A, a pointer to the chain of characters containing the name of your application.
** In C, a boolean indicating if the program needs a display screen.
* Your opcodes DAT must be found at the end of your program. They must start with a triple DAT 0xDA1A and end with 3 oxED0's. Example:
	```dasm
		;Your program
		
		DAT 0xDA1A, 0xDA1A, 0xDA1A:
		:myMachine DAT "Hello, world!", 0
		:myOtherChain DAT "This is a chain!", 0
		:ageUser DAT 0
		DAT 0xE2D0, 0xE2D0, 0xE2D0
	```