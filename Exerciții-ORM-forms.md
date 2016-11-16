---
---

# Exerciții Django ORM & forms

1. Afișați toate statusurile pe prima pagină, ordonate descrescător după dată (cel mai recent sus).
1. Creați un model `Comment` cu câmpurile: `text`, `date_added`, `author`, `status` (FK către `Status`) pentru comentariile introduse de utilizatori la un status.
1. Creați o migrare pentru modelul `Comment` și aplicați-o.
1. Faceți modelul `Comment` editabil prin interfața de administrare.
1. Pe pagina dedicată unui status adăugați un formular pentru adăugare de comentarii. 
1. Afișați comentariile adăugate sub textul postării, ordonate descrescător după dată.