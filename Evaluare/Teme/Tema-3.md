1. Scrieți o funcție care citește toate achizițiile publice din anul 2015 (CSV) și returnează un dicționar cu totalul valorii contractelor pentru fiecare județ.

1. Elaborați o funcție care scrie într-un fișier CSV (cu următoarele coloane: **Județ**, **Valoare Estimată**) valorile preluate la exercițiul 1.

1. Scrieți o funcție care exportă în formatul JSON valorile totale ale contractelor pe fiecare lună (se folosește câmpul **Data publicare**).

1. Scrieți o funcție care să funcționeze ca un convertor valutar dintr-o monedă la 
alegere în RON. Funcția va primi ca parametri un număr real (suma de convertit) și un 
string (moneda). Această funție va folosi cursurile expuse de BNR din ziua curentă.

1. Utilizați această funcție pentru a corecta valorile de la exercițiul 2, astfel încăt valoarea să fie exprimată întotdeauna în RON.

1. Scrieți o funcție care preia populația fiecărui județ de pe pagina Wikipedia și returnează un dicționar de forma {nume_județ: populație}.
   
1. Scrieți o funcție care agregă datele rezultate de la exercițiile 5 și 6, pentru a calcula valoarea totală a contractelor pe cap de locuitor, pe fiecare județ.

Link-uri utile:
* [Achiziții publice](http://data.gov.ro/dataset/achizitii-publice-2010-2015-anunturi-de-participare/resource/9e0f19f1-b4ce-4f27-b5ec-6f644145e7f3)
* [Curs Valutar XML](http://www.bnr.ro/nbrfxrates.xml)
* [Populația pe județe](https://ro.wikipedia.org/wiki/Lista_jude%C8%9Belor_Rom%C3%A2niei_dup%C4%83_popula%C8%9Bie)