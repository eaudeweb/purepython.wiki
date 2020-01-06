## Exerciții testare automată

1. Actualizați repo-ul personal:

        git checkout master
        vi .git/config
        
        Modificati url = https://github.com/AWP2019-2020/socialapp.git
        
        Exit vi: wq!
        
        git pull origin master
        
        vi .git/config
        
        Modificati url cu url-ul vostru
        
        Exit vi: wq!
        
        git checkout -b curs11


1. Actualizați structura bazei de date. (python manage.py migrate)
1. Scrieți un test pentru `PostCreateView`. Verificați dacă postarea este creată în urma cererii.
1. Scrieți un test pentru `CommentDeleteView`. Verificați dacă este șters comentariul în urma cererii.
1. Scrieți un test pentru funcția de `Unfriend`. Verificați ca utilizatorii să fie eliminați din ambele liste de prieteni.
