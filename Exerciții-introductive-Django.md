---
---

# Exerciții introductive Django

1. Creați un view care să afișeze detaliile unei singure postări (instanță `UserPost`). Acesta va primi ca argument `post_id` (Primary Key), și va afișa următorul text (fără un fișier template):

    ```
    You are trying to access user post <post_id>
    ```

1. Creați URL-ul la care se poate accesa acest view. Țineți cont de faptul că acest URL va conține `post_id`-ul primit de view. Mai multe pe această temă [aici](https://docs.djangoproject.com/en/1.10/topics/http/urls/#named-groups).

1. Modificați view-ul creat la exercițiul 1, astfel încât să randeze un template care va include toate detaliile unui `UserPost` (`text`, `date_added`, `author`).

1. Afișați pe prima pagină (`index.html`) doar primele 15 caractere din fiecare postare. Pentru fiecare postare introduceți un link de tipul `See more` către pagina de detalii corespunzătoare, în care va fi vizibil întregul text al postării.