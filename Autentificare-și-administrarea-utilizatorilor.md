---
---
#Prezentare generală

Sistemul de autentificare Django se ocupă atât de autentificare cât și de autorizare. Pe scurt, autentificarea verifică dacă un utilizator este cine pretinde a fi și autorizare determină ce un utilizator autentificat este permis să facă. În acest caz, termenul de _autentificare_ este folosit pentru a se referi la ambele sarcini.

**Auth system** (**auth**entication and **auth**orization) este alcătuit din:
*  Utilizatori
*  Permisiuni: Binary (yes/no) flags care desemnează dacă un utilizator poate efectua un anumit task.
*  Grupuri: Un mod generic de a aplica "etichete" și permisiuni mai multor utilizatori în același timp.
*  Un sistem configurabil de *hashing* pentru parole.
*  Formulare și view-uri pentru autentificarea utilizatorilor.

##Instalare
Suportul de autentificare este livrat ca un modulul *contrib* Django în **django.contrib.auth**. În mod implicit, configurația necesară este deja inclusă în **settings.py** generat de **[django-admin startproject](https://docs.djangoproject.com/en/1.10/ref/django-admin/#django-admin-startproject)**, acestea sunt formate din două elemente enumerate în **INSTALLED_APPS** (în fișierul *settings.py*):

1.  **'django.contrib.auth'** conține nucleul framework-ului de autentificare și *modelele* lui predefinite (în proiectul nostru îl găsiți [aici](https://github.com/awp2016/course-project/blob/master/awp/settings.py#L35)).
1.  **'django.contrib.contenttypes'** este [content type system](https://docs.djangoproject.com/en/1.10/ref/contrib/contenttypes/)-ul Django, ce permite permisiunilor să poată fii asociate cu modele pe care le-ați creat (în proiectul nostru îl găsiți [aici](https://github.com/awp2016/course-project/blob/master/awp/settings.py#L36)).

și din elementele enumerate în **[MIDDLEWARE](https://docs.djangoproject.com/en/1.10/ref/settings/#std:setting-MIDDLEWARE)**:

1.  **[SessionMiddleware](https://docs.djangoproject.com/en/1.10/ref/middleware/#django.contrib.sessions.middleware.SessionMiddleware)** gestionează [sesiunile](https://docs.djangoproject.com/en/1.10/topics/http/sessions/) pe request-uri (în proiectul nostru îl găsiți [aici](https://github.com/awp2016/course-project/blob/master/awp/settings.py#L45)).
1.  **[AuthenticationMiddleware](https://docs.djangoproject.com/en/1.10/ref/middleware/#django.contrib.auth.middleware.AuthenticationMiddleware)** asociază utilizatorii cu requesturile lor folosind sesiuni (în proiectul nostru îl găsiți [aici](https://github.com/awp2016/course-project/blob/master/awp/settings.py#L48)).

Odată ce aceste setări au fost configurate, la rularea comenzii **manage.py migrate** se crează în baza de date tabelele necesare pentru modelele asociate și permisiuni pentru orice model definit în *INSTALLED_APPS*.