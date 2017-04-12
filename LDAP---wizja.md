# LDAP

- w momencie uwierzytelniania odpytujemy się serwera LDAPowego czy taki user istnieje i jak istnieje to zaciągamy dane o nim
- powyższa akcja jest zapięta na endpoint, który jeśli otrzyma Basic Authentiaction od "login:password", to triggeruje powyższą akcję
- powyzszy endpoint zwraca JWT Token podpisany kluczem prywatnym, którzy klienci muszą dorzucać do headerów, aby móc korzystać z secured api