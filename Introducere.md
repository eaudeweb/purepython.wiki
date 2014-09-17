# Python Intro

## De ce Python?

Python este un limbaj de programare dinamic, de nivel înalt, ce pune accent pe expresivitatea și înțelegerea ușoară a codului. Sintaxa sa permite implementări echivalente cu alte limbaje în mai puține linii de cod. Datorită acestui fapt, Python este foarte răspândit atât în programarea de aplicații, căt și în zona de scripting.

Limbajul facilitează mai multe paradigme de programare, în special paradigma imperativa (C) și pe cea orientată pe obiecte (Java). Spre deosebire de C, Python nu este um limbaj compilat, ci interpretat. Acest fapt are atât avantaje, căt și dezavantaje. Pe de-o parte, Python este mai lent decât C. Pe de altă parte, aplicațiile Python sunt foarte ușor de depanat, codul putând fi ușor inspectat în timpul rulării. De asemenea, este foarte ușor de experimentat cu mici fragmente de cod folosind interpretorul Python.

Sintaxa este gândita în așa fel încât programele Python să fie ușor de citit.
Acest lucru este obținut prin folosirea de cuvinte în locul semnelor (de exemplu, ''and'' în loc de ''&&'') și prin includerea indentării în limbaj. Astfel, în Python nu se folosesc acolade (ca în C/C++, Java), ci blocurile de cod se delimitează prin indentare. Programele Python sunt, de multe ori, foarte aproape de o "implementare" echivalentă în pseudocod.

Exemplu:

    # Write your code below!
    print "Welcome to Python!"

## Lucrul cu interpretorul

Limbajul Python este interpretat, nu compilat. Asta înseamnă că programele Python sunt transformate într-un limbaj intermediar. Acest lucru permite codul să fie ușor de portat pe diverse sisteme de operare și arhitecturi hardware.

Codul este executat linie cu linie. Astfel, dacă - de exemplu - apelăm o funcție care nu există, vom primi un mesaj de eroare abia când se încearcă executarea liniei respective. Erorile de sintaxă sunt raportate însă înainte de rularea programului.

Pentru a exersa sintaxa și elementele de bază ale limbajului, vom folosi direct interpretorul Python.

Python poate fi instalat conform ghidului de [aici](https://wiki.python.org/moin/BeginnersGuide/Download). După instalare, putem porni aplicația "IDLE", care ne oferă un interpretor Python în mediul grafic.

Interpretorul seamăna foarte mult cu o linie de comanda (cmd.exe, bash). Prompt-ul (''%%>>>%%'') apare când se așteaptă input din partea utilizatorului. După ce este introdusă o instrucțiune, aceasta este evaluată și dacă exista output, este afișat în continuare, începând cu o linie noua. Expresiile sunt evaluate și afișate.

    >>> # Comentariile incep cu '#'si tot ce se afla la dreapta va fi ignorat
    >>> 3 # 3 este o expresie - este evaluata si se afiseaza rezultatul
    3
    >>> 2 + 4 # alta expresie
    6
    >>> a = 3 # aceasta instructiune declara variabila a in sesiunea curenta si ii atribuie valoarea 3
    >>> a # introducand o expresie, i se va afisa valoarea
    3
    >>> a + 4
    7
    >>> a = 'hi' # a poate lua orice valoare
    >>> a
    'hi'
    >>>

## Fișiere sursă

Pentru experimente simple, putem folosi interpretorul interactiv, dar dacă scriem programe complexe, e mai comod să ne salvăm programul într-un fișier, și să îl executăm de acolo. Fisierele sursa Python au extensia ".py". Pentru a executa un fisier Python putem folosi comanda:

    $ python hello.py user

Se executa hello.py cu argumentele var1 si var2. Nu sunt necesari pasi suplimentari pentru compilare.

    #!/usr/bin/python

    # prima data importam modulele necesare
    # modului sys este util pentru accesarea variabilelor
    import sys

    print 'Hello, ', sys.argv[1]
    # Variabilele le gasim in sys.argv[1], sys.argv[2] ...
    # sys.argv[0] este numele scriptului si poate fi ignorat in acest caz

Exemplu de apel:

    $ python hello.py 'Iulia'
    $ ./hello.py 'Iulia'     # fara a mai fi nevoie de 'python' (Unix)

## Sintaxa

### Instrucțiuni si variabile

In Python nu este necesara folosirea de ";" la sfarsitul unei instructiuni. Folosim o linie pentru fiecare instructiune. In cazul in care dorim sa scriem mai multe instructiuni pe aceeasi linie, putem folosi ";" ca in exemplu:

    >>> a = 2; b = 3; c = 4 

O caracteristica a limbajului Python este faptul ca identarea cu spatii poate influenta rezultatul unei secvente de cod. Acest lucru poate parea neobisnuit pentru incepatori, dar este foarte logic. Recomandarea oficiala pentru identare este de 4 spatii [PEP8](http://legacy.python.org/dev/peps/pep-0008/)  

Cum am spus in sectiunea Lucrul cu interpretorul, Python este un limbaj dinamic si nu lucram direct cu tipuri. Ele exista, 2 este in continuare "int", dar programatorul nu trebuie sa specifice acest lucru.

    a = 3 # declaram variabila a, cu valoarea 3
    b = 4 # declaram variabila b, cu valoarea 4
    suma = a + b # declaram variabila suma, cu valoarea sumei dintre a si b

Din acest motiv este foarte util sa dam nume relevante variabilelor pentru a ne aminti rolul lor. De multe ori putem avea erori daca uitam tipul fiecare variabile. 

### Condiționale

Conditionalele sunt expresii care intorc o valoare A sau o valoare B in functie de valoarea de adevar a unei expresii. Precum in majoritatea limbajelor de programare, si in Python există structura if/else.

    if conditie:
        succes()
    else:
        esec()
        numar_esecuri += 1

După cum se observă, este folosit ":" în loc de "{", iar blocurile de cod ce vor fi executate pe ramurile respective sunt indentate. De asemenea, nu este nevoie de paranteze în jurul condiției verificate.

In acest caz, trebuie sa avem grija la identare:

    a = 1
    if conditie:
        a = 2
        b = a + 2

nu este echivalent cu:

    a = 1
    if conditie:
        a = 2
    b = a + 2

De multe ori, în C/C++ se folosește un șablon precum:

    if (conditie1) {
        functie1();
    } else if (conditie2) {
        functie2();
    } else if (conditie3) {
        functie3();
    } else {
        functie4();
    }

Echivalentul Python este:

    if conditie1:
         functie1()
    elif conditie2:
        functie2()
    elif conditie3:
        functie3()
    else:
        functie4()

După cum se observa, nu există "else if" în Python, ci "elif". Acest șablon de cod este aproape identic cu o structura "switch". În Python nu exista "switch", folosindu-se blocuri cu "elif".

In Python o conditie se poate exprima si astfel:

    x = true_value if condition else false_value

## Bucle 

Pentru a repeta un bloc de cod avem doua opțiuni: while și for.

### While 

Structura while din Python este la fel ca cea din C, ținând cont de diferențele de sintaxă:

    while conditie:
       instructiune1
       instructiune2

### For 

For este diferit în Python. Sintaxa este:

    for elem in colectie:
        instructiune1
        instructiune2

"elem" va lua pe rand ca valoare fiecare element din colecție.

Astfel, codul C:

    int i;
    for (i = 0; i < 4; i++) {
        instr;
    }

este echivalent cu:

    for i in [0, 1, 2, 3]:
        instr

Pentru a obține o lista cu numerele de la A la B (fără B), se poate folosi range(A, B). Dacă A este 0, putem folosi direct range(B).

Astfel, codul devine:

    for i in range(4):
        instr

Funcția range primește și un parametru opțional ce reprezinta diferența între doua valori consecutive.

De exemplu, pentru a obține:

    int i;
    for (i = 0; i < 10; i += 2) {
        ...
    }

Folosim:

    for i in range(0, 10, 2):
        ...

## Print 

Instrucțiunea ''print'' afișează mesaje la standard output. Putem afișa valoarea oricărei expresii:

    >>> print 1 + 1
    2
    >>> print "hello world"
    'hello world'
    >>> a = 10
    >>> print a
    10

## Tipuri de date

### Numere

Cele mai comune tipuri numerice în Python sunt ''int'' si ''float''.

    2 # int
    2.0 # float - similar cu double in C

Tipul ''int'' nu are valori minime și maxime, poate fi reprezentată orice valoare întreagă.

### Tipuri Boolean

Se numesc True și False, și putem executa operații logice cu ele:

    >>> 1 < 2
    True
    >>> 1 > 2
    False
    >>> True and 1 < 2
    True
    >>> True and 1 > 2
    False
    >>> False or True
    True

==== Șiruri de caractere ====

Spre deosebire de C, Python oferă suport built-in pentru string-uri. Șirurile date ca intrare pentru o operație sunt 'immutable', deci nu pot fi modificate si orice operațiune returnează string-uri noi. Pot fi scrise cu ghilimele simple sau duble la alegere. 

    "hello, world"

Pentru a extinde un string pe mai multe linii putem folosi fie backslash, fie ghilimelele triple.

    my_str = 'prima linie \
    'a doua linie'

sau 

    my_str = """prima linie
    a doua linie"""

String-urile pot fi accesate aleator:

    >>> 'hello'[2]
    "l"

Nu există tipul "caracter". Se folosesc string-uri cu un element, sau reprezentările numerice directe. Se poate trece de la caracter la număr și invers folosind funcțiile ord și chr.

    >>> ord('a')
    97
    >>> chr(97)
    'a'

String-urile pot fi concatenate folosind operatorul ''+'':

    "hello, " + "world" == "hello, world"

Totusi, sintaxa urmatoare nu este corecta:

    age = 5
    "I am " + age + "years old" != "I am 5 years old"

Putem folosi:

    "I am " + str(age) + "years old"

Lungimea unui sir o aflam cu functia len()

    >>> len("Iulia")
    5

Alte [functii utile](https://docs.python.org/2/library/stdtypes.html) cu stringuri.

Putem construi string-uri folosind operatorul ''%'', asemănător funcțiilor ''printf'' și ''sprintf'' din biblioteca standard C:

    >>> "numar: %d" % 13
    'numar: 13'
    >>> "string: %s" % "foo"
    'string: foo'

### Liste (Vectori) 

Listele sunt echivalentul vectorilor dinamici din STL (din C++). Ele sunt similare cu string-urile.

Se pot declara folosind sintaxa:

    a = [1, 2, 3]

Pot fi concatenate cu +:

    >>> [1, 2, 3] + [4, 5, 6]
    [1, 2, 3, 4, 5, 6]

Pot fi accesate în funcție de index:

    >>> [1, 2, 3, 4][2]
    3

Se pot adaugă elemente la sfârșit folosind metoda "append":

    >>> a = [1, 2, 3]
    >>> a
    [1, 2, 3]
    >>> a.append(4)
    >>> a
    [1, 2, 3, 4]

Este de remarcat faptul că elementele unei liste nu trebuie să fie de același tip.

    >>> a = [1, "foo"]
    >>> a.append(["bar", 22])
    >>> a
    [1, 'foo', ['bar', 22]]

### Dicționare 

Dictionarele sunt asocieri "cheie, valoare", asemanator hashmap-ului din STL. Cheile pot fi string-uri, numere, sau alte obiecte nemodificabile (de exemplu nu putem folosi o listă drept cheie). Valorile pot fi orice.

    >>> alex = {"nume": "Alex", "rol": "student", "an": 3}
    >>> alex["nume"]
    'Alex'
    >>> alex["an"]
    3
    >>> alex["an"] = 4
    >>> alex["an"]
    4
    >>> alex
    {'nume': 'Alex', 'rol': 'student', 'an': 4}
    >>> alex["medie"] = 10
    >>> alex
    {'nume': 'Alex', 'rol': 'student', 'medie': 10, 'an': 4}
