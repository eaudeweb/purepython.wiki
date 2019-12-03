# Exerciții Django auth
1. Actualizați repo-ul personal:

        git checkout master
        vi .git/config

        Modificati url = https://github.com/AWP2019-2020/socialapp.git

        Exit vi: wq!

        git pull origin master

        vi .git/config

        Modificati url cu url-ul vostru

        Exit vi: wq!

        git checkout -b curs9

1. Actualizați structura bazei de date. (python manage.py migrate)
1. Implementați funcționalitatea de logout. Adaugați url-ul în meniul de navigare.
1. Implementați funcționalitatea de Send friend request. Pentru aceasta, adăugați utilizatorul cerut la lista `friend_requests` a utilizatorului curent (utilizatorul autentificat). Adăugați link-ul în locul potrivit în template-ul `userprofile.html`.
1. Adăgați decoratorul login_required sau mixin-ul LoginRequiredMixin (în funcție de tipul view-ului) pentru:
  - crearea/actualizarea/ștergerea unei postări
  - crearea/actualizarea/ștergerea unui comentariu
  - vizualizarea unui profil/editarea profilului
  - toate view-urile folosite pentru funcționalitatea de friends
1. Pe pagina post_detail, afișați formularul pentru crearea unui comentariu numai pentru un utilizator autentificat.
1. Afișați link-ul către pagina `Admin` numai pentru administratori. (user.is_superuser)
1. Afisati butoanele de editare si stergere a unui comentariu numai daca utilizatorul autentificat este utilizatorul care a create comentariul respectiv
1. Afisați detaliile unui profil numai pentru prietenii acestuia.


