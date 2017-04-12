## Funkcjonalności

### Maile
* Komponent odpowiedzialny jest za komunikację z użytkownikiem systemu przy pomocy wiadomości email. 
* Maile wysyłane będą w celu poinformowania użytkownika o przyznaniu punktów możliwych do rozdysponowania na konkretne problemy zgłoszone w YAIT. 
* Dostarczany jest również interfejs umożliwiający rozsyłanie maili do podanych użytkowników i o wskazanej treści umieszczanej później w domyślnym szablonie.

### Tokeny
Dla określonego adresów email i parametrów tworzone są zestawy tokenów. W systemie zapisujemy dla każdego tokenu: 
* ID tokenu
* ilość wykorzystanych punktów (konieczne)
* informację o dacie ważności
* ilość punktów możliwych do rozdysponowania na podstawie tokenu

Dla każdego tokenu tworzony jest link URL, który następnie wysyłany jest do określonego użytkownika. Tworzenie URLa będzie zrealizowanie przez stworzenie skrótu z jego ID (HMAC lub JWT). 
W systemie nie zapisujemy powiązania pomiędzy użytkownikiem a tokenem. URL może być wykorzystany do autoryzacji anonimowego użytkownika. W założeniu linki mogą być przesyłane przez użytkownika dowolnej innej osobie.

Ilość punktów przyznanych danego issue będzie zapisywane jako liczba.

## Powiązane komponenty
* Dostarcza funkcjonalności dla _komponentu backendowego_.
* Aby zapisywać tokeny potrzebne będzie powiązanie z _komponentem obsługującym bazę danych_ (ten sam co backend?).

## Wykorzystywana technologia
Java 