1. Creați un proiect Django și o aplicație.
2. Creați structura bazei de date conform documentației. Modelul `User` va fi preluat 
din `django.contrib.auth.models`.
3. Creați o pagină inițială în care sunt prezentate toate grupurile din baza de date. 
Se va utiliza `ListView`.
4. Creați o pagină de detaliu pentru modelul `Group` la adresa `/group/(?P<pk>[0-9]+)
/$`. Se va utiliza `DetailView`.
5. Creați o pagină de detaliu pentru modelul `Task` la adresa 
`/group/(?P<pk_group>[0-9]+)/task/(?P<pk_task>[0-9]+)/$`. Se va utiliza `DetailView`.
6. Creați o pagină de adăugare pentru modelul `Task` la adresa 
`/group/(?P<pk>[0-9]+)/task/add/$`. Se va utiliza `CreateView`.
7. Creați o pagină de editare pentru modelul `Task` la adresa 
`/group/(?P<pk_group>[0-9]+)/task/(?P<pk_task>[0-9]+)/edit/$`. Se va utiliza `UpdateView`.
8. Creați o pagină de ștergere pentru modelul `Task` la adresa 
`/group/(?P<pk_group>[0-9]+)/task/(?P<pk_task>[0-9]+)/delete/$`. Se va utiliza `DeleteView`.
9. Stilizați interfața. Puteți utiliza stiluri din [Bootstrap](https://getbootstrap.com). 
Pentru a realiza legăturile dintre pagini utilizați tag-ul `url`.

