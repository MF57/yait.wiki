# YAIT - GUI Wizja

## Co chcemy dostać z backendu:
1. Lista threadów
* Nazwa
* Ilość punktów
* Ilość postów w dyskusji?
* Status thread'a
* Komentarz do statusu?
* Data utworzenia
2. Konkretny thread
* Nawza
* Opis
* Autor
* Liczba glosow
* Posty dyskusji
* Flaga czy zalogowany użytkownik może dodać komentarz/post? (mozna to zrobic po stronie frontu)
* Data utworzenia
3. Sesja użytkownika (pologowaniu)
4. Ilość punktów w tokenie po użyciu linka

## Admin panel
* Modal z dwoma opcjami generowania tokenów:
1. Checkboxy z ilością użytkowników po statusie (studenci, prowadzący itd). Zaznaczanie całych grup. 
2. Textbox do wklejania maili z walidacją po stronie frontu (podkreślanie błędnych adresów?)
Do każdej opcji pole na date ważności i ilość punktów dla tokena.

## Co będziemy wysyłać do backendu:
* Post/komentarz w dyskusji danego threada
* Głos na thread (ilość przyznanych punktów)
* Nowy thread założony przez użytkownika

## WYGLĄD
* Coś na kształt reddita:
* lista threadów, 
* przy każdym threadzie widać ilość punktów, 
* strzałka pozwalająca zagłosować na thread z poziomu listy
* Status threada (w postaci jednej z 3 ikon?)
* Ilość komentarzy

Po kliknięciu w konkretny issue albo w admin panel otwierany jest modal. Pod modalem dalej lista issue, w tle.

## Pomysły na wersje 2.0
* Downvote issue! Wykorzystywanie punktów tokena na ujemne punkty głosów.
* Wyszukiwanie
