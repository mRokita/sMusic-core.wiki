# Protokół Radiowęzeł-Serwer - wersja 0.2:
Protokół nie zawiera odpowiedzi, zawiera wyłącznie zapytania. Aczkolwiek po zapytaniu następuje szczególne "zapytanie", które informuje o wykonaniu lub błędzie wykonania poprzedniego zapytania. Nie dopuszcza się wysłania kolejnego zapytania, jeśli nie otrzymano zapytania odpowiadającego na poprzednie zapytanie. Brzmi dziwnie, ale zaraz zauważysz, że działa. Polecam przykłady.
# Opis:
- TCP na porcie 3484
- Obie strony mogą wysyłać zapytania
- Odpowiedź na zapytanie musi zostać wysłana w ciągu 5 sekund
- Brak odpowiedzi na zapytanie wymagające odpowiedzi w wymaganym czasie jest błędem protokoły i należy zakończyć w takiej sytuacji połączenie
- Nie można wysłać zapytania jeśli nie otrzymano wymaganej odpowiedzi na poprzednie
- Druga strona może wystosować własne zapytanie (nie będące odpowiedzią) przez wysłaniem odpowiedzi
- Zapytania są zakończone znakiem line feed ("\n")
- Zapytania są sformatowane JSON
- Każde zapytanie składa się z pola "request" określającego rodzaj zapytania (play, pause, ok, error, vol...)
- Nadmiarowe pola powinny zostać zignorowane

# Zapytania:
## Zapytania specjalne, na które nie odpowiada się:
### "error"
Próba zastosowania się do poprzedniego zapytania zakończyła się błędem, gotowość na nowe zapytanie.
**Zapytanie**

|parametr|obowiązkowy?|zawartość|
|---|---|---|
|"type"|tak|określa rodzaj błędu (klucz błędu zrozumiały dla drugiej strony)|
|"comment"|tak|zawiera czytelny dla człowieka opis błędu|
|"cat"|tak|POLE OBOWIĄŻKOWE!!!111!!1asdakad - musi zawierać dokładnie "=^..^=". Inna treść jest niedopuszczalna! Jego istnienie jest niezbędne dla zdrowia psychicznego programisty czytającego logi!!!!|
|\*\*\*|nie|inne parametry stosowanie do typu błędu|

**Szczególne typy błędów** (mogą wystąpić dla każdego zapytania):

|typ|znaczenie|
|---|---|
|"missingParameter"|brakuje obowiązkowego parametru, prametry: "parameterName" - nazwa brakującego parametru|
|"wrongParameter"|wartość jednego z parametrów nie spełnia wymagań, parametry: "parameterName" - nazwa błędnego parametru|
|"fatal"|stało się coś bardzo złego (na przykład nieobsługowany wyjątek), można wykorzystać w dowolnym momencie, zachodzi konieczność profesjonalnej analizy przyczyny błędu|

###  "ok"
Wykonano poprzednie zapytanie z sukcesem, gotowość na nowe zapytanie.

|parametr|obowiązkowy?|zawartość|
|---|---|---|
|\*\*\*|nie|inne parametry stosownie do zapytania na które jest to odpowiedź|

## Zapytania obsługiwane przez radiowęzeł:
### "ping"
Zapytanie do testu połączenia i uzyskania informacji o serwerze

**Zapytanie**

|parametr|obowiązkowy?|zawartość|
|---|---|---|

**Odpowiedź**

|parametr|zawartość|
|---|---|
|"version"|wersja obsługiwanego przez klienta protokołu (w formie liczby całkowitej)|
|"name"|czytelna dla człowieka nazwa radiowęzła|
|"id"|jednoznaczny identyfikator radiowęzła, brak spacji, lowercase, znaki alfanumeryczne + '_' + '-'|

**Błąd**

|typ|znaczenie|
|---|---|

**Przykłady**

```python
{"request":"ping"}
{"request":"ok",version:1,name:"Staszic Music",id:"staszic_music"}
```
### "play"
Zapytanie o odtworzenie podanego utworu

**Zapytanie**

|parametr|obowiązkowy?|zawartość|
|---|---|---|
|"uri"|tak|uri utworu z punktu widzenia radiowęzła|

**Odpowiedź**

|parametr|zawartość|
|---|---|

**Błąd**

|typ|znaczenie|
|---|---|
|"locked"|odtwarzanie jest zablokowane|
|"notFound"|nie znaleziono danych pod uri|
|"formatNotRecognised"|nie obsługiwany formatNotRecognised|

**Przykłady**

```python
{"request":"play","uri":"/music/The Doors/Box Set/01 Five To One.mp3"}
{"request":"ok"}
{"request":"play","uri":"/music/The Doors/1969 - More/01 - Cirrus Minor.mp3"}
{"request":"error", "type":"notFound", "cat":"=^..^="}
```
### "vol"
Zapytanie o zmianę głośności

**Zapytanie**

|parametr|obowiązkowy?|zawartość|
|---|---|---|
|"vol"|obowiązkowe|nowa głośność, wartości całkowite procentów (od 0 do 100)|

**Odpowiedź**

|parametr|zawartość|
|---|---|

**Błąd**

|typ|znaczenie|
|---|---|

**Przykłady**

```python
{"request":"vol","vol":30}
{"request":"ok"}
{"request":"vol","vol":120}
{"request":"error", "type":"wrongParameter","parameterName":"vol","cat":"=^..^="}
```

### "stop"
Zapytanie o zatrzymanie odtwarzania

**Zapytanie**

|parametr|obowiązkowy?|zawartość|
|---|---|---|

**Odpowiedź**

|parametr|zawartość|
|---|---|

**Błąd**

|typ|znaczenie|
|---|---|

**Przykłady**

```python
{"request":"stop"}
{"request":"ok"}
```
