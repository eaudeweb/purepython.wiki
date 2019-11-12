# Exerciții Django views - vizualizare

1. Realizați o pagină de vizualizare a Profilului de utilizator ( nu este necesar să adăugați UserProfile în
context, acesta se găsește în user.userprofile, iar user se trimite în template automat).
Pagina trebuie să conțină afișate toate datele despre utilizatorul respectiv ( nume complet, data de naștere și țara sa).
2. Afișati pe pagina de detaliu a unei postări toate comentariile de la postarea respectivă.
Comentariile vor fi afișate sub un h4 `Comments`, vor fi sortate de la cel mai recent la cel mai vechi și
vor fi afișate pentru fiecare comentariu textul comentariului, utilizatorului care a comentat și data la care a fost postat comentariul.

3. Actualizați aplicația cu commit-urile noi de pe github
4. Realizați o pagină de vizualizare a Profilului de utilizator. Pagina trebuie să conțină afișate toate datele despre utilizatorul respectiv ( nume complet, data de naștere și țara sa).
5. Afișati pe pagina de detaliu a unei postări toate comentariile de la postarea respectivă. Comentariile vor fi afișate sub un h4 Comments, vor fi sortate de la cel mai recent la cel mai vechi și pentru fiecare comentariu vor fi afișate textul, utilizatorului care a comentat și data la care a fost postat comentariul.
6. Afisați lăngă fiecare comentariu un text italic "Edited" dacă comentariul respectiv a fost modificat( un comentariu este modificat dacă updated_at are o valoare diferită de created_at). Faceți același lucru și pentru un post pe pagina sa de detaliu.
7. Creați un link de pe pagina de profil al utilizatorului numit "See your relations". Pe pagina la care redirectează acel link trebuie să fie două liste, una cu cererile de prietenie ale utilizatorului, iar cealaltă cu prietenii acestuia.
