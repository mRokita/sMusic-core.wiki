TCP na porcie 3484
Protokół nie zawiera odpowiedzi, zawiera wyłącznie zapytania. Aczkolwiek po zapytaniu następuje szczególne "zapytanie", które informuje o wykonaniu lub błędzie wykonania poprzedniego zapytania. Nie dopuszcza się wysłania kolejnego zapytania, jeśli nie otrzymano zapytania odpowiadającego na poprzednie zapytanie. Brzmi dziwnie, ale zaraz zauważysz, że działa. Polecam przykłady.
Jeśli klient lub serwer nie odpowie na zapytanie nie będące zapytaniem nie wymagającym odpowiedzi to jest to błąd protokołu i należy zamknąć połączenie.

Specyfikacja protokołu w wersji 0.1:
Ogólny opis zapytań:
- Zapytania są zakończone znakiem line feed ("\n")
- Zapytania są sformatowane JSON

Każde zapytanie składa się z pola "request" określającego rodzaj zapytania (play, pause, ok, error, vol...). Nadmiarowe pola powinny zostać zignorowane.

Zapytania specjalne, na które nie odpowiada się:
- "error" - próba zastosowania się do poprzedniego zapytania zakończyła się błędem, gotowość na nowe zapytanie
    - "type" - pole obowiązkowe - określa rodzaj błędu (klucz błędu zrozumiały dla drugiej strony)x
    - "comment" - pole opcjonalne - zawiera czytelny dla człowieka opis błędu
    - "cat" - POLE OBOWIĄŻKOWE!!!111!!1asdakad - musi zawierać dokładnie "=^..^=". Inna treść jest niedopuszczalna! Jego istnienie jest niezbędne dla zdrowia psychicznego programisty czytającego logi!!!!
    - opcjonalnie może zawierać inne parametry stosowanie do typu błędu
    - szczególne typy błędów (mogą wystąpić dla każdego zapytania):
        - "missingParameter" - brakuje obowiązkowego parametru
            - "parameterName" - nazwa brakującego parametru
        - "wrongParameter" - wartość jednego z parametrów nie spełnia wymagań
            - "parameterName" - nazwa błędnego parametru
        - "fatal" - stało się coś bardzo złego (na przykład nieobsługowany wyjątek), można wykorzystać w dowolnym momencie, zachodzi konieczność profesjonalnej analizy przyczyny błędu
- "ok" - wykonano poprzednie zapytanie z sukcesem, gotowość na nowe zapytanie
    - opcjonalnie zawierać parametry stosownie do typu zapytania

Zapytania obsługiwane przez radiowęzeł:
- "ping"
    - info: zapytanie do testu połączenia i uzyskania informacji o serwerze
    - nie przyjmuje paramterów
    - prametry odpowiedzi:
        - "version" - obowiązkowe - wersja obsługiwanego przez klienta protokołu (w formie liczby całkowitej)
        - "name" - obowiązkowe - czytelna dla człowieka nazwa radiowęzła
        - "id" - obowiązkowe - jednoznaczny identyfikator radiowęzła, brak spacji, lowercase, znaki alfanumeryczne + '_' + '-'
    - brak możliwych błędów 
    - przykład:
    ```python
    {"request":"ping"}
    {"request":"ok",version:1,name:"Staszic Music",id:"staszic_music"}
    ```
- "play"
    - info: zapytanie o odtworzenie podanego utworu
    - parametry zapytania:
        - "uri" - obowiązkowe - uri utworu z punktu widzenia radiowęzła
    - odpowiedź nie zawiera dodatkowych parametrów
    - możliwe błędy:
        - "locked" - odtwarzanie jest zablokowane
        - "notFound" - nie znaleziono danych pod uri
        - "formatNotRecognised" - nie obsługiwany formatNotRecognised
    - przykłady:
    ```python
    {"request":"play","uri":"/music/The\ Doors/Box\ Set/01\ Five\ To\ One.mp3"}
    {"request":"ok"}
    {"request":"play","uri":"/music/The\ Doors/1969\ -\ More/01\ -\ Cirrus\ Minor.mp3"}
    {"request":"error", "type":"notFound", "cat":"=^..^="}
    ```
- "vol"
    - info: zapytanie o zmianę głośności
    - parametry zapytania:
        - "vol" - obowiązkowe - nowa głośność, wartości całkowite procentów (od 0 do 100)
    - odpowiedź nie zawiera dodatkowych parametrów
    - brak możliwych błędów
    - przykłady:
    ```python
    {"request":"vol","vol":30}
    {"request":"ok"}
    {"request":"vol","vol":120}
    {"request":"error", "type":"wrongParameter","parameterName":"vol","cat":"=^..^="}
    ```
- "stop"
    - info: zapytanie o zatrzymanie odtwarzania
        - brak paramterów
        - odpowiedź nie zawiera dodatkowych parametrów
        - brak możliwych błędów
        - przykłady:
        ```python
        {"request":"stop"}
        {"request":"ok"}
        ```