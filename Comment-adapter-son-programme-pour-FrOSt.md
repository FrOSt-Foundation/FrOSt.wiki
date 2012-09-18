* Pour permettre à une application d'être chargée n'importe où dans la ram, nous avons dû instaurer des conventions de codage. Celles-ci sont susceptibles de changer au fur et à mesure de l'avancement du projet. 

## Restrictions
* set reg,label : ne fonctionne pas
* set PC,label : fonctionne
* set PC,[label] : fonctionne
* set SP,label : fonctionne
* set SP,[label] : fonctionne
* set [label],anything : fonctionne
* set reg,[label] : fonctionne
* set [reg],anything : fonctionne
* set [label],[label] : fonctionne
* jsr label : fonctionne
* jsr [label] : fonctionne
* add reg,[label] : fonctionne
* add [label],reg : fonctionne
* add [label],[label] : fonctionne
* sub reg,[label] : fonctionne
* sub [label],reg : fonctionne
* sub [label],[label] : fonctionne
* mul [label],reg : fonctionne
* mul reg,[label] : fonctionne
* mul [label],[label] : fonctionne
* div [label],reg : fonctionne
* div reg,[label] : fonctionne
* div [label],[label] : fonctionne
* ife (avec les [label]) : fonctionne

## DAT
Les dat sont à déclarer obligatoirement à la fin de votre programme pour l’instant.
Il faut les entourer de trois 0xDA1A et de trois 0xE2D0 (0xE2D0 marquant la fin du programme).

Exemple : 
`;programme fini, les dat
dat 0xDA1A,0xDA1A,0xDA1A
:PIMC1 dat "Bienvenue dans le Calculateur d'IMC",0x11,"Veuillez entrer votre taille en centimetres",0x11,"Exemple : 160",0
:tmp_IMC dat 0
dat 0xE2D0,0xE2ND,0xE2ND
;le programme est complet à partir de ce mot (pour la recopie).`

## Interruptions
* msg 0x0000 malloc B blocs return in Z
* msg 0x0001 free the b bloc
* msg 0x0002 efface memoire
* msg 0x1000 printf B-> string I-> line J-> colonne
* msg 0x1001 printc carac dans C, ligne dans I, colone dans J
* msg 0x2000 changer de couleur, couleur dans B
* msg 0x2001 scroll ecran d'une ligne
* msg 0x2002 efface ligne I
* msg 0x2003 recuperer la couleur actuelle dans B
* msg 0x2004 clear ecran
* msg 0x3000 launch a program
* msg 0x4000 ask for the keyboard (blocked) return caracter in C
* msg 0x4001 ask for the keyboard (non blocked) return caracter in C
* msg 0x5000 stop the execution of a program, return msg in B
