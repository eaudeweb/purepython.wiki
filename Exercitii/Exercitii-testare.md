## Exerciții testare automată

1. Implementați funcția `is_palindrome(s)` care testează dacă șirul de caractere `s` 
este palindrom (are aceeași formă dacă e citit de la stânga la dreapta sau de la dreapta 
la stânga, de exemplu: _radar_, _elevele_, _123321_). Folosind `unittest`, scrieți o 
suită de teste pentru această funcție. Suita trebuie să includă cel puțin două teste 
**Right** și un test **Boundry**.

2. Scrieți un test pentru `CreateView`. Folosiți `self.client.post()` pentru a 
transimite un JSON cu datele din formular. Verificați că obiectul există în baza de 
date. Folosiți `objects.exists()`.

3. Scrieți un test pentru `UpdateView`. Folosiți `self.client.post()` pentru a 
transimite un JSON cu datele din formular. Verificați că obiectul există în baza de 
date și și-a modificat atributele după update. Folosiți `obj.refresh_from_db()`.

4. Scrieți un test pentru `UpdateView`. Folosiți `self.client.post()` pentru a 
transimite un JSON cu datele din formular. Verificați că obiectul există în baza de 
date și și-a modificat atributele după update.
