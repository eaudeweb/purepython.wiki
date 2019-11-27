# Exerciții Django views - Create, delete, update

1. Actualizați repo-ul personal:

        git checkout master
        vi .git/config

        Modificati url = https://github.com/AWP2019-2020/socialapp.git

        Exit vi: wq!

        git pull origin master

        vi .git/config

        Modificati url cu url-ul vostru

        Exit vi: !wq

        git checkout -b curs8



1. Realizați o pagină de creare pentru modelul `Post` conform modelului din 
proiect. Implementați utilizând function based views. Adăugați un link de creare pentru o postare
pe pagina principală. Acest link este vizibil doar utilizatorilor autentificați.

1. Realizați o pagină de ștergere pentru modelul `Comment`conform modelului din
proiect. Folosiți clasa `Delete`. Pentru utilizatorii care au creat comentariile, adăugați un buton de ștergere pentru acestea.

1. Creați o pagină de editare a unui comentariu, conform modelului de la curs pentru postări. Adăugați butoane de editare pentru fiecare comentariu.

1. Modificati view-ul UserProfileView astfel incat sa afiseze profilul unui utilizator primit ca parametru in url.

1. Faceți push cu modificările voastre:

        git push --set-upstream origin curs8