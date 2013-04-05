* Les noms de fonctions et de fichiers doivent commencer par une **minuscule**.
* les routines se tapent de cette façon :
    ```dasm
    :maRoutine
        SET B, 1
        SET B, 2
        :maRoutine_sousRoutine
            ADD B, 1
            MUl B, 5
            :maRoutine_sousRoutine_loop
                ADD B, 1
                IFN B, 100
                SET PC, maRoutine_sousRoutine_loop
        SET PC, POP
    ```
* Il est très fortement recommandé de commenter sa routine en expliquant comment elle fonctionne et de quels registres elle a besoin pour fonctionner. (Ex : <code>;A : Pointeur vers la chaîne de caractères</code>
* Les **instructions** (set, add, mul, div, etc) doivent être en ** minuscules**.
* Les **registres** (<i>A</i>, _B_, _C_, _I_, _J_, _X_, _Y_, _Z_) doivent être écrits en **majuscules**.
* **PUSH**, **POP** et **PEEK** doivent également êtres écrits en **majuscules**.
* Il y a un espace **après la virgule**, mais **pas avant**.
* Les opérateurs comme + et - doivent être entourés d'espaces. Ex : <code>SET [I + screen_address], C</code>
* Les noms de _defines_ doivent être en majsucules. Exemple : <code>#define MA_DEFINE 23</code>
* A chaque fois que l'on avance dans la hiérarchie des routines, le code doit être indenté une fois (voir exemple). La tabulation doit être le caractère dédié et non une série de 4 espaces.

## Exemple de code correct
Voici un code correct :
```dasm
:maRoutine
    set PUSH, A
    set A, 0
    :maRoutine_loop
        add A, 1
        IFN A, 100
            set PC, maRoutine
    jsr unAutreRoutine
    set [I + screen_address], C
    set PC, POP
```