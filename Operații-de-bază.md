# Operații de bază

## Funcții built-in

Python are un set de funcții foarte folositoare pe care le pune la dispoziție în mod direct. Celelalte funcții sunt organizate în module, pentru a nu încărca limbajul de bază.
[Documentația oficială Python](https://docs.python.org/2/library/functions.html) descrie toate funcțiile built-in pe care acesta le oferă. 

### Funcții pentru conversie

#### str()

Poate una dintre cele mai folositoare funcții, `str` convertește un obiect pe care îl primește ca argument într-un string. String-ul returnat poate fi folosit în orice altă expresie, ca un string normal. 

    >>> str(1 + 1)                                                              
    '2'                                                                         
    >>> str(['hello', 1, {'world': 2}])                                         
    "['hello', 1, {'world': 2}]"                                                
    >>> str(1 == 1)                                                             
    'True'                                                                      
    >>> str(1 * 3) + ' mere'                                                    
    '3 mere'

#### int()

Convertește un număr sau string primit ca argument într-un întreg, sau întoarce 0 în caz că nu a primit niciun argument. Dacă argumentul primit este un număr real, conversia îl va trunchia către 0. Primește și un argument opțional care specifică baza (implicit 10) în care se află primul argument.

    >>> int(10.2)                                                               
    10                                                                          
    >>> int(-5.7)                                                               
    -5                                                                          
    >>> int('34')                                                               
    34                                                                          
    >>> int('10', 2)                                                            
    2 

#### float()

Convertește un string sau un număr într-un număr real (floating point).

    >>> float()                                                                 
    0.0                                                                         
    >>> float('5.71')                                                           
    5.71                                                                        
    >>> float('-3.2')                                                           
    -3.2                                                                        
    >>> float('inf')                                                            
    inf                                                                         
    >>> 5 / 2                                                                   
    2                                                                           
    >>> float(5) / 2                                                            
    2.5 

#### bool()

Convertește o valoare la un `Boolean` (`True` sau `False`), folosing procedura de testare standard.

    >>> bool('')                                                                
    False                                                                       
    >>> bool('hello')                                                           
    True                                                                        
    >>> bool(None)                                                              
    False                                                                       
    >>> bool([])                                                                
    False                                                                       
    >>> bool(0)                                                                 
    False                                                                       
    >>> bool(7)                                                                 
    True                                                                        
    >>> bool(1.0 == 1)                                                          
    True

### Funcția type()

Funcția `type` returnează tipul unui obiect.

    >>> type(2)                                                                 
    <type 'int'>                                                                
    >>> type([])                                                                
    <type 'list'>                                                               
    >>> type({'string': [1, 3]})                                                
    <type 'dict'>                                                               
    >>> type(fibonacci)                                                         
    <type 'function'> 

### Funcții matematice

#### pow()

Definiție: `pow(x, y[, z])`

Funcția `pow` returnează `x` la puterea `y`, modulo `z`, dacă al treilea argument este prezent. `pow(x, y)` este echivalentă operatorului putere: `x**y`.

#### sum()

Definiție: `sum(iterable[, start])`

Însumează începând cu _start_ (inclusiv) elementele dintr-un `iterable`, de la stânga la dreapta, și returnează totalul. Valoarea implicită a _start_ este `0`. Pentru o listă de string-uri, este preferată folosirea `''.join(sequence)`.

#### abs()

Definiție: `abs(x)`

Returnează valoarea absolută a unui număr. Argumentul poate să fie un întreg, un număr real sau un număr complex.

#### range() și xrange()

Definiție: `range(start=0, stop[, step])`

`range` este folosit pentru a genera o listă de numere întregi. De cele mai multe ori își găsește utilitatea în `for`-uri.

    >>> range(5)                                                                
    [0, 1, 2, 3, 4]                                                             
    >>> range(2, 5)                                                             
    [2, 3, 4]                                                                   
    >>> range(2, 10, 2)                                                         
    [2, 4, 6, 8] 

`xrange` este similar cu `range`, cu diferența că returnează un _obiect xrange_, și nu o listă. Se recomandă folosirea `xrange` când se dorește optimizarea consumului de memorie. Pentru o explicație mai detaliată asupra diferenței dintre cele două funcții, consultați [acest articol](http://www.pythoncentral.io/how-to-use-pythons-xrange-and-range/). 

## Input și output

Documentația oficială Python descrie tehnicile de input și output, de la linia de comandă dar și din fișiere. Altă documentație online pe acest subiect găsiți [aici](http://www.tutorialspoint.com/python/python_files_io.htm) și [aici](http://en.wikibooks.org/wiki/Python_Programming/Input_and_Output).

### Input

Python folosește două funcții pentru a primi date de la utilizator: `input()` și `raw_input()`.

#### raw_input()

`raw_input` afișează un mesaj pe ecran (dacă primește argument), așteaptă de la utilizator un string terminat în `newline` și îl returnează programului.

    >>> print raw_input('Introduceti numele: ')
    Introduceti numele: Ion Popescu    # "Ion Popescu" a fost introdus de la tastatură
    Ion Popescu

#### input()

`input` folosește `raw_input` pentru a citi un string de date, după care încearcă să îl evalueze ca și cum ar fi o secvență de cod Python, și apoi returnează valoarea rezultată.

    >>> x = input('Care sunt primele 10 numere patrate perfecte? ')
    Care sunt primele 10 numere patrate perfecte? [i**2 for i in range(10)]
    >>> print x
    [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
    >>> x[3]
    9

### Output

#### print

Cel mai ușor mod prin care se poate afișa ceva pe ecran este folosind `print`.

    >>> print 'Ana are mere'
    Ana are mere
    >>> print 'Ana', 'are', 'mere'
    Ana are mere
    >>> print 1, 2, 0xff, (10+5j), -1.45, input, sys
    1 2 255 (10+5j) -1.45 <built-in function input> <module 'sys' (built-in)>
    >>> for i in range(3):
    ...    print i
    0
    1
    2
    >>> for i in range (3):
    ...    print i,
    0 1 2

## Lucrul cu fișiere

### Deschiderea fișierelor

Python conține un tip de date built-in pentru lucrul cu fișiere: `file`. Fișierele se pot deschide folosind constructorul tipului, care primește ca argumente numele fișierului și modul în care acesta e deschis. Cele mai importante modurile de deschidere sunt:

* `r` pentru citire (read)
* `w` pentru scriere (write)
* `a` pentru scriere la sfârșitul fișierului (append)
* `r+` pentru citire și scriere

Modul de deschidere este opțional, valoarea default fiind `r`.

    >>> f = file('test.txt', 'w')

O altă modalitate de deschidere a unui fișier este folosirea funcției `open`:

    >>> f = open('test.txt', 'r')
    >>> f.close()  # pentru închiderea fișierului

Este recomandată folosirea construcției `with` pentru lucrul cu obiecte de tip `file`. Astfel, fișierul va fi închis după execuția blocului de cod, chiar dacă o excepție este aruncată în interiorul acestuia.

    >>> with open('test.txt', 'r') as f:
    ...     read_data = f.read()
    >>> f.closed
    True

### Citirea din fișier

Cea mai simplă modalitate pentru a citi din fisier este iterația peste liniile din fișier.

    >>> with open('test.txt', 'r') as f:                                        
    ...     for line in f:                                                      
    ...         print line,                                                 
    ...                                                                         
    acesta este un fisier de test                                               
    contine 3 linii                                                             
    ultima linie 

Următoarele exemple presupun existența unui obiect de tip file `f`.
`f.read(size)` va întoarce tot conținutul fișierului dacă `size` nu este specificat, sau un număr de caractere `<= size`, dacă `size` este specificat. `f.readlines()` întoarce o listă cu liniile fișierului.

    >>> f.read()                                                                
    'acesta este un fisier de test\ncontine 3 linii\nultima linie\n'            
                                                                                
    >>> f.read(5)                                                               
    'acest'                                                                     
                                                                                
    >>> f.readlines()                                                           
    ['acesta este un fisier de test\n', 'contine 3 linii\n', 'ultima linie\n'] 

Pentru poziționarea în fișier se folosește `f.seek(offset)`.

    >>> f.seek(15)                                                              
    >>> f.read(6)                                                               
    'fisier'

### Scrierea în fișier

Pentru scrierea în fișier se folosește metoda `write` asociată unui obiect de tip `file`.

    >>> with open('output.txt', 'w') as f:                                      
    ...     for i in range(10):                                                 
    ...         f.write(str(i)) 

## Module din biblioteca standard