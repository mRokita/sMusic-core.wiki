# sMusic
### Idea projektu
_sMusic_ jest systemem udostępnionym na licencji [ruchu wolnego oprogramowania](http://www.gnu.org/philosophy/free-software-intro.pl.html) służącym do zdalnej kontroli nad odtwarzaniem muzyki przez aplikację webową. Projekt jest aktualnie we wczesnej fazie beta.

### Cel projektu
_sMusic_ ma przede wszystkim służyć polskim szkołom dając możliwość zdalnej kontroli nad muzyką odtwarzaną w szkolnych _radiowęzłach_

### Maszyny, na których będzie oparty system
_SERWER_ - komputer hostujący usługi TCP i HTTP, najlepiej, jeśli posiada publiczne IP.

_RADIO_ - komputer podłączony do głośników, musi osiągać w sieci _SERWER_
### Komponenty systemu
* Działające na _RADIO_
    * Skrypt nawiązujący połączenie z usługą nasłuchującą połączeń TCP (_SERWER_)
    * [CMUS (Zewnętrzny odtwarzacz na licencji GPL v2)](https://github.com/cmus/cmus)  
* Działające na _SERWER_
    * Aplikacja WWW udostępniający interfejs 
    * Serwis TCP udostępniający dane z _SERWER_ i stanowiący proxy w połączeniach między aplikacją WWW a _RADIO_
 
### Działanie połączenia
Opis protokołu: [Radiowęzeł-Serwer 0.2](https://github.com/StaszicCode/sMusic-core/wiki/Protok%C3%B3%C5%82-Radiow%C4%99ze%C5%82-Serwer---wersja-0.2)
Opis idei połączeń:
[![](http://cw.besaba.com/upload/734119opispołączenia_2.png)](http://cw.besaba.com/upload/734119opispołączenia_2.png)

Opisy połączeń

1. Połączenie nawiązywane przez RADIO uruchomione przez cały czas, od uruchomienia systemu.
   Przesyłane dane:
   * Handshake uwierzytelniający klienta jako RADIO lub WWW
   * Zapytania wysyłane od RADIO do usługi TCP serwera
