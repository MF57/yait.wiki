## Funkcjonalności

Komponent odpowiedzialny jest za komunikację z użytkownikiem systemu przy pomocy wiadomości email. Maile wysyłane będą w celu poinformowania użytkownika o przyznaniu punktów możliwych do rozdysponowania na konkretne problemy zgłoszone w YAIT. 

Dla określonego zbioru użytkowników i parametrów tworzone są zestawy tokenów. Każdy token przypisany jest do konkretnego użytkownika i powiązana jest z nim:
* informacja o dacie ważności
* ilość punktów możliwych do rozdysponowania na podstawie tokenu
* ilość wykorzystanych punktów. 

Dla tokenu generowany jest URL przy pomocy którego użytkownik jest autoryzowany w systemie. Tokeny nie są związane bezpośrednio z kontem użytkownika dlatego mogą być przekazywane innym osobom do wykorzystania. 

Dostarczany jest również interfejs umożliwiający rozsyłanie maili do podanych użytkowników i o wskazanej treści umieszczanej później w domyślnym szablonie.

## Powiązane komponenty
* Komponent wykorzystuje komponent obsługi użytkowników (i LDAP), z którego dla użytkowników pobierane są ich adresy email i przez który przeprowadza jest autoryzacja.
* Dostarcza funkcjonalności dla komponentu backendowego.
* Aby zapisywać tokeny potrzebne będzie powiązanie z komponentem obsługującym bazę danych.

## Wykorzystywana technologia
Java 