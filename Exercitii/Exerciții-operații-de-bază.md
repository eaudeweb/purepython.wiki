---
---
1. Creați un fișier "input.txt" și scrieți în el, de mână, câteva linii.
Scrieți apoi o funcție în python care deschide acest fișier, numără câte linii
conține și scrie rezultatul în "output.txt"


2. Scrieți o funcție care scrie într-un fișier un număr impar random de linii
între 1 și 10. O astfel de linie random va conține un număr random par
între 100 și 1000.


3. Scrieți într-un fișier, de mână, data la care v-ați născut în formatul `'an lună zi'`
(exemplu: `'1990 8 3'`). Scrieți apoi o funcție care citește această informație și
printează la consolă câte zile au trecut de când v-ați născut.

4. Scrieți o funcție python care generează o carte random dintr-un pachet clasic
de cărți de joc. Încercați să dați două soluții diferite.

    Exemple de output:

    `'5 romb'`

    `'K trefla'`

    `'A rosie'`

    `'J negru'`

5. Scrieți o funcție care printează o mână de 5 cărți diferite (ca la macao).

    Observație: Nu puteți apela funcția precedentă de 5 ori deoarece există posibilitatea
să vă dea aceeași carte de mai multe ori

    Exemplu de output:

    `['10 romb', '4 romb', 'J negru', '7 rosie', '3 trefla']`


6. Scrieți o funcție care printează o extragere random la loto 6 din 49. Găsiți 2 soluții diferite.


7. Scrieți o funcție care citește de la tastatură un număr natural și afișează
suma pătratelor numerelor naturale impare mai mici sau egale cu acel număr.

8. Știind că `re.compile(r'0745([0-9]{6})')` este un regex pentru un număr de telefon
valid de Orange, scrieți un regex pentru un număr valid de telefon fix din București.
Scrieți apoi o funcție care primește ca parametru un text(un string). Funcția
folosește expresia regulată scrisă de voi și verifică dacă în text se găsește
vreun număr valid de telefon fix din București.

    Indiciu: prefixul de București este 021

    Exemple:

   `test_numar('numarul meu este 0740123456, sa stii') -> False`

    `test_numar('noul meu numar este 0218822555, este scris in clar') -> True`

    `test_numar('noul meu numar este 0218822sss, dar este codificat') -> False`

    `test_numar('Din numarul meu 021882255 lipseste o cifra') -> False`


9. Scrieți o funcție care primește un parametru. Dacă acesta este `'america'` sau
`'USA'` sau `'US'`, atunci se afișează ora și data actuală de forma:

    `"luna zi, an - ora:minut"`

    `Exemplu: "December 31, 1999 - 03:30 PM"`

    Dacă parametrul nu se specifică sau se specifică dar nu este niciuna dintre aceste valori, atunci afișează ora și data de forma:

    `"ora:minut / ziua.luna"`

    `Exemplu: "19:30 / 10.01"`
