---
---
# Class-Based Views

## Introducere 
Class-Based Views oferă o alternativă pentru implementarea view-urilor. Față de definirea acestora sub formă de funcții, clasele oferă mai multe avantaje, printre care:
 * o organizare mai bună a codului prin utilzarea metodelor pentru rezolvarea unui anumit tip de request, față de 
   tratarea request-ului pe ramurile unei instrucțiuni condiționale
 * posibilitatea de reutilizare a codului prin utilizarea procedeelor specifice programarii orientate-obiect
   (moștenire multiplă)

## Utilizarea class-based views

Fie dat următorul view:

``
from django.http import HttpResponse

def my_view(request):
    if request.method == 'GET':
        # <view logic>
        return HttpResponse('result')
``

Pentru a transforma view-ul într-un class-based view, request-ul trebuie tratat într-o metodă.

``
from django.http import HttpResponse
from django.views import View

class MyView(View):
    def get(self, request):
        # <view logic>
        return HttpResponse('result')
``


Totuși, Django presupune că va trimite un anumit request la o funcție, nu la o clasă. Pentru a rezolva acestă problemă, class-based views au implementată o metodă **as_view()** ce returnează funcția potrivită request-ului respectiv ( în acest caz metoda _get_ a clasei **MyView**) .

Astfel url-ul va fi declarat în următorul mod:
``
    url(r'^about/$', MyView.as_view())
``

## Mixins

Mixins sunt o formă de moștenire multiplă. Acestea sunt folositoare pentru a obține un comportamentul dorit pentru view cu cât mai puțin cod, utilizând din fiecare clasă moștenită atribute sau metode.

 


 