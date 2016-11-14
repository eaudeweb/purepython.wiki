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
* **awp/__init__.py**: un fișier gol care îi spune lui Python ca directorul părinte trebuie considerat un pachet Python.(_Mai multe detalii despre pachetele Python [aici](https://docs.python.org/3/tutorial/modules.html#tut-packages)_)
* **awp/settings.py**: Setările/Configurările pentru proiectul nostru. [Aici](https://docs.djangoproject.com/en/1.10/topics/settings/) puteți citi tot ce trebuie să știți despre cum funcționează aceste setări.
* **awp/urls.py**: Declarațiile URL-urilor folosite pentru proiectul nostru.(_Mai multe detalii despre URL-uri [aici](https://docs.djangoproject.com/en/1.10/topics/http/urls/)_)
* **awp/wsgi.py**: Un _entry-point_ pentru web serverele compatibile WSGI. (_Mai multe delalii [aici](https://docs.djangoproject.com/en/1.10/howto/deployment/wsgi/)_)

Pentru a verifica ca proiectul funcționează, putem rula urmatoarea comandă. Aceasta va porni un server de development.
```
$ python manage.py runserver
```

##Crearea aplicației
Fiecare aplicație pe care o scriem în Django este formată dintr-un pachet Python care respectă anumite convenții. Django folosește un utilitar care generează automat structura de bază a directorului unei aplicații.

Pentru a crea aplicația, asigurați-vă că sunteți în același director cu **manage.py** și rulați urmatoarea comandă.

```
$ python manage.py startapp socialapp
```

Aceasta va crea directorul **socialapp**. Astfel, structura proiectului va fi următoarea:
```
awp
├── awp
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
└── socialapp
    ├── admin.py
    ├── apps.py
    ├── __init__.py
    ├── migrations
    │   └── __init__.py
    ├── models.py
    ├── tests.py
    └── views.py
```

##Primul view:

În fișierul **socialapp/views.py** scrieți următorul cod:

```python
from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")
```

Pentru ca acest view să fie apelat, trebuie să îl asociem cu un URL.
În fișierul **socialapp/urls.py** scrieți următorul cod:

```python
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^$', views.index, name='index'),
]
```

Următorul pas este să includem url-urile aplicației noastre în cele ale proiectului.
În fișierul **awp/urls.py** scrieți următorul cod:

```python
from django.conf.urls import include, url
from django.contrib import admin

urlpatterns = [
    url(r'^polls/', include('polls.urls')),
    url(r'^admin/', admin.site.urls),
]
```

##Primul model
În fișierul **socialapp/models.py** scrieți următorul cod:

```python
from __future__ import unicode_literals

from django.db import models


class Status(models.Model):
    text = models.CharField(max_length=200)
    date_added = models.DateTimeField(auto_now_add=True)
    author = models.CharField(default="Eau de Web", max_length=50)

    def __unicode__(self):
        return '{} by {}'.format(self.text, self.author)
```

