# English

If you want to create a program for FrOSt and the launchable return for a disk, check this tutorial!

To start off, know that there is not a system of flags or an extension for the F-FAT16. So this is used to know which type of file it manipulates.

Now then, there is no direct .ORG for the DCPU. As such, your going to have to implement it yourself. The register Y contains the offset of your program.

Also, this program is called by FrOSt ; Don't forget the 'set PC, POP' at the end of the program! :)

Before:

    set B, helloWorld
    set I, 0
    set J, 0
    int 0x1000
    set PC, POP
    
    :helloWorld DAT "Hello, world !", 0

After:

    set B, [helloWorld + Y]
    set I, 0
    set J, 0
    int 0x1000
    set PC, POP
    
    :helloWorld DAT "Hello, world !", 0

# Français
Si vous voulez créer un programme pour FrOSt et le rendre lançable sur un disque, suivez ce tutoriel !

Pour commencer, sachez que il n'y a pas de système de flags ou d'extension pour le F-FAT16. Donc c'est à l'utilisateur de savoir quel type de fichier il manipule.

Ensuite, pas de directive .ORG pour le DCPU. Du coup, il va falloir l'implémenter vous-même. Concrètement, le registre Y contiendra l'offset de votre programme.

De plus, ce programme est appelé par FrOST ; N'oubliez pas le `set PC, POP` en fin de programme ! :)

Avant :

    set B, helloWorld
    set I, 0
    set J, 0
    int 0x1000
    set PC, POP
    
    :helloWorld DAT "Hello, world !", 0

Après :

    set B, [helloWorld + Y]
    set I, 0
    set J, 0
    int 0x1000
    set PC, POP
    
    :helloWorld DAT "Hello, world !", 0
