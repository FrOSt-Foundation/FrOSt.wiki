* Pour permettre à une application d'être chargée n'importe où dans la ram, nous avons dû instaurer des conventions de codage. Celles-ci sont susceptibles de changer au fur et à mesure de l'avancement du projet.

* To allow for an application to be loaded anywhere in the ram, we have had to institute coding conventions. These are susceptible to change at any time during the advancement of the project.

## Restrictions
* set reg,label : ne fonctionne pas (Not functioning)
* set PC,label : fonctionne (Functioning)
* set PC,[label] : fonctionne (Functioning)
* set SP,label : fonctionne (Functioning)
* set SP,[label] : fonctionne (Functioning)
* set [label],anything : fonctionne (Functioning)
* set reg,[label] : fonctionne (Functioning)
* set [reg],anything : fonctionne (Functioning)
* set [label],[label] : fonctionne (Functioning)
* jsr label : fonctionne (Functioning)
* jsr [label] : fonctionne (Functioning)
* add reg,[label] : fonctionne (Functioning)
* add [label],reg : fonctionne (Functioning)
* add [label],[label] : fonctionne (Functioning)
* sub reg,[label] : fonctionne (Functioning)
* sub [label],reg : fonctionne (Functioning)
* sub [label],[label] : fonctionne (Functioning)
* mul [label],reg : fonctionne (Functioning)
* mul reg,[label] : fonctionne (Functioning)
* mul [label],[label] : fonctionne (Functioning)
* div [label],reg : fonctionne (Functioning)
* div reg,[label] : fonctionne (Functioning)
* div [label],[label] : fonctionne (Functioning)
* ife (avec les [label]) : fonctionne (Functioning)

## DAT
Les dat sont à déclarer obligatoirement à la fin de votre programme pour l’instant.
Il faut les entourer de trois 0xDA1A et de trois 0xE2D0 (0xE2D0 marquant la fin du programme).

the data is declared inevitably at the end of the your program to the instant. It makes the surrounding around 3 0xDA1A and 3 0xE2D0 (0xE2D0 marks the end of the program).

Exemple:

    ;programme fini, les dat -- end of program, the data.
    dat 0xDA1A,0xDA1A,0xDA1A
    :PIMC1 dat "Bienvenue dans le Calculateur d'IMC",0x11,"Veuillez entrer votre taille en centimetres",0x11,"Exemple 160",0
    :tmp_IMC dat 0
    dat 0xE2D0,0xE2ND,0xE2ND
    ;le programme est complet à partir de ce mot (pour la recopie). -- the program is complete to the word.

## Interruptions
* msg 0x0000 malloc B blocs return in Z
* msg 0x0001 free the b bloc
* msg 0x0002 efface memoire -- clears memory
* msg 0x1000 printf B-> string I-> line J-> colone 
* msg 0x1001 printc carac dans C, ligne dans I, colone dans J -- printc char in C, line in I, colone in J
* msg 0x2000 changer de couleur, couleur dans B -- change color, color in b
* msg 0x2001 scroll ecran d'une ligne -- scroll screen to a line
* msg 0x2002 efface ligne I -- clears line I
* msg 0x2003 recuperer la couleur actuelle dans B -- recover the actual color in B
* msg 0x2004 efface ecran -- clear screen
* msg 0x3000 launch a program
* msg 0x4000 ask for the keyboard (blocked) return caracter in C
* msg 0x4001 ask for the keyboard (non blocked) return caracter in C
* msg 0x5000 stop the execution of a program, return msg in B
