# Exerciții Django models
1. Clonați proiectul utilizând următoarea comanda:
```   
 git clone https://github.com/AWP2019-2020/socialapp.git
```

2. Implementați modelul `Comment` conform schemei.	
```
 * text - tip Char, obligatoriu
 * post - tip ForeignKey - Post, obligatoriu
 * created_by - tip ForeignKey - User, obligatoriu
 * created și updated - tip DATETIME, adăugate automat
```

3. Implementați modelul `Country` conform schemei.
```
 * code - tip Char, Primary Key, obligatoriu
 * name - tip Char, obligatoriu
```

4. Adăugați modelului `UserProfile` o cheie străină către `Country`, opțională.
5. Creați o migrare pentru schimbările făcute și aplicați-o.
6. Înregistrați modelele în interfața de administrare și adăugați 2-3 rânduri pentru fiecare model.
