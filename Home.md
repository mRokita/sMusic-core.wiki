# sMusic
### Idea projektu
_sMusic_ jest autorskim oprogramowaniem udostępnionym na licencji [ruchu wolnego oprogramowania](http://www.gnu.org/philosophy/free-software-intro.pl.html) służącym do zdalnego sterowania szkolnym radiowęzłem przez aplikację webową dostosowaną do urządzeń mobilnych. Dzięki temu uprawniony użytkownik może przygotować listę odtwarzania i ustawić jej automatyczne odtwarzanie na określony przedział czasu. Konwencjonalne zarządzanie radiowęzłem wymaga stworzenia ograniczonej grupy osób z fizycznym dostępem do sprzętu i ogranicza wpływ społeczności odtwarzaną muzykę. W _sMusic_ każda klasa szkolna będzie mogła uczestniczyć w tworzeniu playlist i tworzyć audycje dla radiowęzła. Dostępne na rynku oprogramowanie do zarządzania odtwarzaniem muzyki, zakłada jednego użytkownika, nie daje możliwości automatycznego zatrzymywania odtwarzania na czas lekcji i automatycznego startu playlisty na przerwie, ani sterowania komputerem radiowęzła znajdującym się za firewall-em. W naszym rozwiązaniu zastosujemy serwer pośredni, do którego to będzie łączył się radiowęzeł i będzie on umożliwiał wygodny podział uprawnień. Jednym z założeń projektowych jest również wysoka odporność na błędy. Komputer radiowęzła musi sobie poradzić z chwilowym brakiem zasilania (automatyczny restart i przywrócenie połączenia z serwerem) i utratą połączenia z serwerem(respektowanie rozpoczęcia się lekcji pomimo braku kontaktu z serwerem i próby odzyskania tego kontaktu). Zaproponowane rozwiązanie daje możliwość współpracy z innymi szkołami. W przypadku chęci wprowadzenia tego rozwiązania w innych szkołach nie ma konieczności tworzenia całej infrastruktury od początku, a wystarczy zainstalować nasze oprogramowanie sterujące na komputerze tamtejszego radiowęzła.

### Motywacja
Radiowęzeł w naszej szkole był sterowany przez małą grupę uczniów, co ograniczało wpływ społeczności szkoły na odtwarzaną muzykę. Tradycyjne rozwiązanie jest też kłopotliwe dla opiekujących się radiowęzłem uczniów. Jeśli na danej przerwie ma być odtwarzana muzyka uczeń musi stawić się w radiowęźle włączyć sprzęt, pilnować odtwarzania i zdążyć na lekcję. Zaproponowane przez nas rozwiązanie eliminuje wszystkie te problemy.

### Rozwój
Nasze oprogramowanie umożliwia łatwe dodawanie kolejnych modułów. Już kilka dni przyszedł do nas kolega zainteresowany stworzeniem modułu do streamowania muzyki z wejścia audio dowolnego komputera do radiowęzła. Umożliwi to zaspokojenie potrzeby kolegi odtwarzającego muzykę z magnetofonu.

### Inspiracja
Postanowiliśmy rozwiązać nękające wszystkie szkoły problemy z obsługą radiowęzła. Dostrzegliśmy możliwość połączenia tradycyjnej aparatury z urządzeniem mobilnym dzięki użyciu technologii sieciowych. Chcieliśmy się dowiedzieć jakie gusta muzyczne mają nasi uczniowie i zaangażować ich do aktywności muzycznej. Przez stronę będzie można głosować na utwory z każdej listy, tworzyć toplisty. Będzie można promować utwory i audycje stworzone przez uczniów. 

### Aktualny stan projektu
Projekt jest aktualnie we wczesnej fazie beta. Powstała pełna dokumentacja projektowa określająca zawierająca koncepcję, protokół wymiany 

### Cel projektu
_sMusic_ ma przede wszystkim służyć polskim szkołom dając możliwość zdalnej kontroli nad muzyką odtwarzaną w szkolnych _radiowęzłach_

Udostępniał będzie intuicyjną, responsywną (przystosowaną do poprawnej pracy na wszystkich urządzeniach) aplikację WWW zapewniającą kontrolę nad odtwarzaniem muzyki (głośność, przełączenie na ręczną kontrolę pozwalającą na bezpośrednią kontrolę nad odtwarzaczem).
Automatyczna kontrola będzie polegała na ładowaniu kolejki odtwarzania na przerwie z kalendarza playlist tworzonego za pomocą tej aplikacji.

Kalendarz będzie miał możliwość ustawienia uprawnień dla każdego użytkownika systemu, tak, aby dana osoba mogła stworzyć własną playlistę na wybraną przerwę.
Konta w serwisie będą synchronizowane z szkolnym serwerem LDAP, więc nie będzie potrzeby zakładania dodatkowego konta.

W dalszym stadium projektu dodamy także możliwość rejestracji za pomocą adresu email, aby umożliwić korzystanie z systemu także szkołom, które nie posiadają usługi katalogowej.  

Projekt został stworzony z myślą o unowocześnieniu działania szkolnych radiowęzłów poprzez możliwość uruchamiania już wcześniej przygotowanych playlist (mogą one być także moderowane przez odpowiednie osoby) oraz możliwość zdalnej kontroli nad odtwarzaniem.
To rozwiązanie umożliwia uczniom także swego rodzaju demokrację w wybieraniu utworów.
 
### Maszyny, na których będzie oparty system
_SERWER_ - komputer hostujący usługi TCP i HTTP, najlepiej, jeśli posiada publiczne IP

_RADIO_ - komputer podłączony do głośników, musi osiągać w sieci _SERWER_
### Komponenty systemu
* Działające na _RADIO_
    * Skrypt nawiązujący połączenie z usługą nasłuchującą połączeń TCP (_SERWER_)
    * [CMUS (Zewnętrzny odtwarzacz na licencji GPL v2)](https://github.com/cmus/cmus)  
* Działające na _SERWER_
    * Aplikacja WWW udostępniający interfejs 
    * Serwis TCP udostępniający dane z _SERWER_ i stanowiący proxy w połączeniach między aplikacją WWW a _RADIO_
 
### Działanie połączenia
[Opis protokołu Radiowęzeł-Serwer 0.2](https://github.com/StaszicCode/sMusic-core/wiki/Protok%C3%B3%C5%82-Radiow%C4%99ze%C5%82-Serwer---wersja-0.2)

Opis idei połączeń:

[![](http://cw.besaba.com/upload/734119opispołączenia_2.png)](http://cw.besaba.com/upload/734119opispołączenia_2.png)

Opisy połączeń

1. Połączenie nawiązywane przez _RADIO_ uruchomione przez cały czas, od uruchomienia systemu
   * Przesyłane dane:
       * Handshake uwierzytelniający klienta jako _RADIO_ lub _WWW_
       * Asynchroniczne zapytania od _RADIA_ do _SERWER_ i przekazywane przez serwer zapytania od _WWW_ do _RADIA_ oraz odpowiedzi.
2. Połączenie nawiązywane przez instancję serwisu WWW z serwisem TCP na _SERWER_ na czas działania instancji _WWW_ (czyli do załadowania strony)
   * Przesyłane dane:
       * Zapytania od serwisu _WWW_ do _RADIO_ są przesyłane do usługi TCP na _SERWER_ i  przesłane dalej do _RADIO_
       * Odpowiedzi od _RADIO_ są przesyłane do odpowiedniej instancji _WWW_ (w oparciu o klucz [msgid](https://github.com/StaszicCode/sMusic-core/wiki/Protok%C3%B3%C5%82-Radiow%C4%99ze%C5%82-Serwer---wersja-0.2))
3. _Połączenie_ przez powłokę systemową serwisu TCP na _RADIO_ z odtwarzaczem [CMUS](https://github.com/cmus/cmus)
   * Przesyłane dane:
       * Zapytania wysyłane od klienta TCP _RADIO_ do odtwarzacza [CMUS](https://github.com/cmus/cmus) za pomocą cmus-remote.
       * Odpowiedzi są odbierane z STDOUT(np. cmus-remote -Q) lub z plików tekstowych (np. aktualna playlista)
4. Jedyne połączenie TCP przez które _RADIO_ bezpośrednio wysyła zapytania do _SERWER_
   * Przesyłane dane:
        * Zapytania wysyłane od _RADIO_ do _SERWER_ - zapytania o playlistę na daną przerwę, o zawartość bazy danych itd.
        * Odpowiedzi na zapytania _RADIO_
5. Połączenie nawiązywane przez _WWW_ z _RADIO_ na czas ładowania strony
   * Przesyłane dane:
        * Zapytania o kolejkę, odtwarzany utwór, status odtwarzacza
        * Polecenia zmiany głośności, kolejki, pauzowanie odtwarzania na żądanie użytkownika serwisu _WWW_
        * Odpowiedzi od _RADIO_ wysyłane do _WWW_