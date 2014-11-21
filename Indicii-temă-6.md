---
---
1. [Clauza ORDER BY](https://docs.djangoproject.com/en/dev/ref/models/querysets/#order-by)
1. În pagina dedicată unei postări trebuie să știm ID-ul postării. Îl putem trimite în view prin două modalități:
    * ca parametru GET: `127.0.0.1:8000/post?id=1`;
    * ca argument prins de URL: `127.0.0.1:8000/post/1` ([exemplu](https://docs.djangoproject.com/en/1.7/topics/http/urls/#named-groups));

    În template se poate folosi tag-ul built-in [url](https://docs.djangoproject.com/en/dev/ref/templates/builtins/#url).
1. Pentru comentarii trebuie să definim un nou model. Pentru a crea tabela corespunzătoare acestuia, trebuie să ștergem baza de date (_db.sqlite3_) și să o reinițializăm (`./manage.py syncdb`). Un comentariu ține de o postare, de aceea va fi legat de modelul UserPost prin [FOREIGN KEY](https://docs.djangoproject.com/en/dev/ref/models/fields/#foreignkey).