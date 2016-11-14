---
---
#Prima aplicație Django

Inainte de a crea prima noastra aplicație, trebuie sa ne asiguram ca avem tot ce ne trebuie:
```
$ cd /path/to/my/project/directory
$ [sudo] pip install virtualenv
$ virtaulenv venv
$ source venv/bin/activate
$ pip install -e django
```

##Creearea proiectului
Pentru a crea un nou proiect, trebuie să rulăm urmatoarea comandă:
```
$ django-admin startproject awp
```

Aceasta va crea un director numumit **awp** în directorul curent. Să vedem ce a creat comanda **startproject**:
```
awp
├── awp
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py 
└── manage.py
```
Noile fișiere apărute sunt:
* **manage.py**: un utilitar de linie de comandă care vă permite să interacționați cu acest proiect Django în diverse moduri. Mai multe detalii despre acesta puteți vedea [aici](https://docs.djangoproject.com/en/1.10/ref/django-admin/)
* Directorul **awp** interior este de fapt pachetul Python pentru proiectul nostru. Numele său este numele pachetului Python pe care va trebui să îl utilizăm pentru a importa ceva din interiorul acestuia (de exemplu **awp.urls**).