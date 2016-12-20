---
---
Testarea automată este extrem de utilă pentru indentificarea și rezolvarea bug-urilor apărute în cadrul dezvoltării Web. Aveți posibilitatea să utilizați o colecție de teste (denumită și **suită de teste**) pentru a rezolva, sau a evita, o serie de probleme:

* Atunci când scrieți un nou cod, puteți utiliza teste pentru a valida funcționalitatea acestuia (se comportă cum era de așteptat).
* Atunci când refactorizați sau modificați cod vechi, puteți utiliza teste pentru a vă asigura că modificările nu au afectat comportamentul aplicației în mod neașteptat.

Metoda preferată de a scrie teste în Django este folosind modulul **[unittest](https://docs.python.org/3/library/unittest.html#module-unittest)** din librăria standard Python. 