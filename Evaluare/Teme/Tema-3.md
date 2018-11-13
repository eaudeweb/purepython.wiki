1. Scrieți o funcție care citește toate achizițiile publice din anul 2016 (CSV) și returnează un dicționar cu totalul valorii contractelor pentru fiecare județ. Utilizați fișierul atașat "Achiziții publice".
Coloane utilizate: Judet, Valoare estimata

1. Elaborați o funcție care scrie într-un fișier CSV (cu următoarele coloane: **Județ**, **Valoare Estimată**) valorile preluate la exercițiul 1.

1. Scrieți o funcție care exportă în formatul JSON valorile totale ale contractelor pe fiecare lună (se folosește câmpul **Data publicare**).

1. Scrieți o funcție care să funcționeze ca un convertor valutar dintr-o monedă la 
alegere în RON. Funcția va primi ca parametri un număr real (suma de convertit) și un 
string (moneda). Această funție va folosi cursurile expuse de BNR în fișierul atașat "Curs Valutar".

1. Utilizați această funcție pentru a corecta valorile de la exercițiul 2, astfel încăt valoarea să fie exprimată întotdeauna în RON.

1. Scrieți o funcție care preia populația fiecărui județ de pe pagina Wikipedia și returnează un dicționar de forma {nume_județ: populație}. Utilizați bibiloteca requests.

Pentru a obține un format frumos al datelor la acest exercițiu, printați dicționarul în următorul mod:
    
    for judet, populatie in dictionar_returnat.iteritems():
        print u"{}: {}".format(judet, populatie.replace("&", "").strip("0."))

Link-uri utile:
* [Achiziții publice](https://goo.gl/2UkUZT)
* [Curs Valutar](https://goo.gl/fndb54)
* [Populația pe județe](https://ro.wikipedia.org/wiki/Lista_jude%C8%9Belor_Rom%C3%A2niei_dup%C4%83_popula%C8%9Bie)