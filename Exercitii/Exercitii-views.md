# Exerciții Django views - vizualizare

1. Actualizați aplicația cu commit-urile noi de pe github.

```
  git reset --hard
```

```
  git pull --rebase origin main
```

1. Transformati view-ul post_detail intr-o clasa.

1. Realizați o pagină de vizualizare a Profilului de utilizator ( nu este necesar să adăugați UserProfile în
context, acesta se găsește în user.userprofile, iar user se trimite în template automat).
Pagina trebuie să conțină afișate toate datele despre utilizatorul respectiv ( nume complet, data de naștere și țara sa).

1. Afișati pe pagina de detaliu a unei postări toate comentariile de la postarea respectivă.
Comentariile vor fi afișate sub un h4 `Comments` și
vor fi afișate pentru fiecare comentariu textul comentariului, utilizatorului care a comentat și data la care a fost postat comentariul.

1. Afisați lăngă fiecare comentariu un text italic "Edited" dacă comentariul respectiv a fost modificat( un comentariu este
modificat dacă updated_at are o valoare diferită de created_at). Faceți același lucru și pentru un post pe pagina sa de detaliu.
