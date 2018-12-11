# Exerciții Django views - Create, delete, friend request system

1. 
        git reset --hard
        git pull

2. Actualizați structura bazei de date. (python manage.py migrate)
3. Realizați o pagină de creare pentru modelul `Post` conform modelului din 
proiect. Folosiți clasa `CreateView`. Adăugați un link de creare pentru o postare pe pagina principală. Acest
link este vizibil doar utilizatorilor autentificați.
4. Realizați o pagină de ștergere pentru modelul `Comment`conform modelului din
proiect. Folosiți clasa `Delete`. Pentru utilizatorii care au creat comentariile, adăugați un buton de ștergere pentru acestea.
5. Implementați funcția de "unfriend" conform modelului din curs. Pentru funcția de unfriend, trebuie eliminat utilizatorul curent din lista friend_requests a utilizatorului care a făcut cererea.
