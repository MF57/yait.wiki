# Funkcjonalności

Komponent odpowiedzialny jest za integrację i komunikację z zewnętrznym serwisem A&A LDAP. 
Jego głównym zadaniem jest autoryzacja użytkownika w serwisie LDAP. 
Po otrzymaniu zapytania z loginem i hasłem użytkownika od innego komponentu, jego zadaniem jest sprawdzenie dostarczonych danych z LDAPem (autoryzacja) i:
- w przypadku nieudanej autoryzacji zwrócenie odpowiedniego błędu
- w przypadku poprawnej autoryzacji zwrócenie wszystkich informacji o danym użytkowniku, które dostarcza LDAP

# Powiązane komponenty

Komponent w obrębie projektu będzie wykorzystywany przez API (backend) w momencie autoryzacji użytkownika.
Poza aplikacją komponent będzie korzystał z zewnętrznego serwisu LDAP

# Technologie

Java, Spring LDAP
