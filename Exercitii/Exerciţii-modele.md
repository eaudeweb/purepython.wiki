# Exerciții Django models

1. Implementați modelul `Task` conform documentației. Utilzați `DateField`, 
`DateTimeField`, `choices=`.
	
```
 * title - tip CHAR, obligatoriu
 * description - tip TEXT, opțională
 * deadline - tip DATETIME, opțional
 * category - tip CHOICE (variante disponibile: Mandatory, Nice to have, Urgent, ș.a.m
.d.)
 * group - tip FK, obligatoriu
 * responsible - tip FK, opțional
 * created și updated - tip DATETIME, adăugate automat
```

2. Creați o migrare pentru modelul `Task` și aplicați-o.
3. Înregistrați modelul în interfața de administrare.