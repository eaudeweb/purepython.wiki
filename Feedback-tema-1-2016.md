---
---

# Feedback tema 1

## PEP8 warnings & code style

* E111 indentation is not a multiple of four
* E211 whitespace before '('
* E225 missing whitespace around operator
* E231 missing whitespace after ','
* E302 expected 2 blank lines, found 0
* E701 multiple statements on one line (colon)
* E703 statement ends with a semicolon
* numele de variabile și funcții -> *snake_case*
* inițializați numai variabile ce urmează să fie folosite în program
* nu combinați tab-urile și spațiile în același fișier
* nu importați pachete pe care nu le folosiți
* evitați importul *wildcard*: `from module import *`; mai multe detalii
  [aici](http://docs.quantifiedcode.com/python-code-patterns/maintainability/from_module_import_all_used.html)
* variabilele trebuie denumite, preferabil, în engleză
* nu folosiți [cuvinte rezervate](https://docs.python.org/2/reference/lexical_analysis.html#keywords)
  sau numele [funcțiilor built-in](https://docs.python.org/2/library/functions.html)
  ca nume de variabile, funcții, clase
* instrucțiunea `return` (fără valoare returnată) la finalul unei funcții este
  redundantă și poate fi omisă
* parantezele în jurul condiției la `if` sau `while` sunt redundante.


## Erori de logică

* Primul exercițiu trebuia făcut cu regex, soluția în care acceptăm o listă de
  sufixuri (domenii) valide și nu verificăm în niciun fel partea dinaintea `@`
  nu se acceptă

* Pentru a verifica dacă un număr este prim este suficient să se verifice
  numerele până la radical din numărul dat.

* Calea fișierelor nu trebuie hardcodată.

* Atenție!
  ```
  range(1, n) = [1, 2, 3, ... , n-1]
  ```

* Fișierele pot fi deschise în modul `r+` pentru citire-scriere (de preferat în
  locul a două deschideri succesive ale fișierului). Lista completă cu modurile
  de deschidere [aici](http://www.manpagez.com/man/3/fopen/).

* Atenție la cerințe; funcțiile trebuie să returneze ceea ce se cere

* Considerând un file object `f`, `f.closed` este o proprietate ce returnează
  un boolean; nu are niciun efect ca statement

* Instrucțiunile scrise după `return` nu sunt executate


## Python best practice

* Este de preferat să iterăm direct pe file object, în detrimentul metodei
  `readlines()`

* Un fișier deschis cu with este închis automat la ieșirea din bloc - nu este
  nevoie să fie închis explicit `f.close()`

* În Python putem multiplica string-uri, deci apendarea unei linii de 10
  caractere `#` se face (cel mai simplu) astfel:

  ```
  f.write(10 * '#')
  ```

* Inițializarea unei liste goale se face astfel:

  ```
  l = []  # varianta de preferat
  # SAU
  l = list()  # funcția built-in care, fără parametri, returnează o listă goală
  ```

* O listă se concatenează într-un singur string astfel:

  ```
  s = ''.join(lista)
  ```

* Atenție la operațiile redundante de genul:

  ```
  str(s)  # unde s este deja string
  ```

* Comparația cu valorile `None`, `True`, `False` se face cu operatorii `is` și
  `is not`, și nu cu cel de egalitate.

* Este de preferat iterația direct peste elementele unei liste sau ale unui
  string, fără a folosi indici (este mai ușor de citit, deci mai pythonic):

  ```
  for i in range(0, len(s)):
      do_something(s[i])
  ```

  devine:

  ```
  for element in s:
      do_something(element)
  ```

  Și în cazul în care vrem să iterăm peste elementele pare, de exemplu:

  ```
  for i in range(0, len(l), 2):
      do_something(s[i])
  ```

  devine:

  ```
  for element in l[::2]:
      do_something(element)
  ```

* O funcție returnează întotdeauna un obiect (în lipsa instrucțiunii `return`
  returnează `None`); orice expresie este evaluată ca un obiect, de exemplu
  `a == b` este evaluată fie ca `True`, fie ca `False`; de aceea:

  ```
  if sum == number:
      return True
  return False
  ```

  devine:

  ```
  return sum == number
  ```

## Rezolvare

[Acesta](https://gist.github.com/iuliachiriac/b37a742ffa232bc3def3e2f5ec4db64a) este un exemplu de rezolvare folosind noțiunile învățate la primele două cursuri. Desigur, nu este singura rezolvare corectă, dar este un bun exemplu care respectă coding style-ul Python și face diverse operații în mod optim.