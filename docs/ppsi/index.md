# To Do App — System zarządzania zadaniami

Aplikacja webowa umożliwiająca rejestrację użytkowników, autoryzację, zarządzanie listą zadań oraz edycję profilu wraz ze zdjęciem profilowym. Projekt powstał zespołowo na Collegium Witelona Uczelni Państwowej w Legnicy.

* **Repozytorium:** [github.com/xNelion21/projekt_ppsi](https://github.com/xNelion21/projekt_ppsi)
* **Moja rola:** Backend Developer (architektura aplikacji, model danych, warstwa serwisów i repozytoriów, bezpieczeństwo, REST API, integracje)

---

## Stack technologiczny

| Warstwa | Technologie i narzędzia |
| :--- | :--- |
| **Backend** | Java 17+, Spring Boot (MVC & REST API), Spring Data JPA (ORM) |
| **Baza danych i wydajność** | MySQL, mechanizm buforowania danych (Cache) |
| **Bezpieczeństwo i integracje** | Autoryzacja sesyjna, routing chroniony (`/login`, `/tasks`, `/admin`), SendGrid API (reset hasła), Logger |
| **Frontend** | Thymeleaf, HTML5, CSS3, Bootstrap (RWD), JavaScript, Vue.js |
| **Narzędzia** | Gradle, Git / GitHub, IntelliJ IDEA |

---

## Architektura i zakres prac (Backend)

System opiera się na wzorcu **Model-View-Controller (MVC)** połączonym z architekturą warstwową (`Controllers` → `Services` → `Repositories` → `Models`) oraz modułem konfiguracji bezpieczeństwa i sesji:

```mermaid
flowchart LR
    Client["Przeglądarka (Thymeleaf + Vue.js / Bootstrap)"]
    Security["Warstwa bezpieczeństwa & Routing (/login, /tasks, /admin)"]
    Controllers["Kontrolery MVC & REST API"]
    Services["Serwisy logiki biznesowej + Cache"]
    JPA["Spring Data JPA (ORM)"]
    DB[("Baza danych MySQL")]
    SendGrid["SendGrid API (Mailing)"]

    Client <--> Security
    Security <--> Controllers
    Controllers <--> Services
    Services <--> JPA
    JPA <--> DB
    Services --> SendGrid
```


## Kluczowe wdrożenia po stronie serwera
* Model danych i ORM: Zaprojektowanie relacyjnej bazy danych MySQL przechowującej użytkowników i zadania oraz mapowanie encji za pomocą Spring Data JPA.

* Uwierzytelnianie i autoryzacja: Obsługa rejestracji, logowania, podtrzymywania sesji użytkownika oraz ochrony tras (m.in. /tasks, /admin).

* Hybrydowe API (MVC + REST): Obsługa klasycznych formularzy HTML renderowanych po stronie serwera (Thymeleaf) oraz udostępnienie własnych endpointów REST API na potrzeby asynchronicznych akcji w JavaScript / Vue.js (bez przeładowywania strony).

* Optymalizacja i monitoring: Implementacja warstwy Cache przyspieszającej odczyt danych oraz wbudowanego Loggera do śledzenia zdarzeń w systemie.

* Integracja z usługami zewnętrznymi i i18n: Obsługa resetowania hasła z wysyłką wiadomości e-mail przez SendGrid API oraz wsparcie lokalizacji (przełączanie interfejsu między językiem polskim a angielskim).

## Funkcjonalności systemu
* Konta użytkowników: Rejestracja, logowanie z zachowaniem sesji oraz procedura odzyskiwania hasła przez e-mail.

* Zarządzanie zadaniami (CRUD): Tworzenie, przeglądanie i usuwanie zadań przypisanych do zalogowanego użytkownika.

* Profil użytkownika: Edycja danych konta oraz przesyłanie i aktualizacja zdjęcia profilowego.

* Wielojęzyczność i responsywność: Przełączanie wersji językowej (PL/EN) oraz interfejs dostosowany do urządzeń mobilnych (RWD)

Uruchomienie lokalne
Wymagania wstępne: Zainstaluj JDK 17+, serwer MySQL oraz IntelliJ IDEA (lub inne IDE wspierające Gradle).

## Pobranie kodu:

```Bash
git clone [https://github.com/xNelion21/projekt_ppsi.git](https://github.com/xNelion21/projekt_ppsi.git)
```
## Konfiguracja bazy danych:
 Otwórz projekt jako Spring Boot project i uzupełnij dane dostępowe do lokalnej instancji MySQL w pliku konfiguracyjnym (application.properties / application.yml).

## Start aplikacji: 
Uruchom klasę główną `TaskManagerApplication.java.`

Dostęp: Otwórz przeglądarkę i przejdź pod adres: http://localhost:8080.

## Kierunki dalszego rozwoju
* System powiadomień o zbliżających się terminach zadań.

* Panel statystyk produktywności i czasu realizacji zadań.

* Moduł grup roboczych umożliwiający współdzielenie list zadań między użytkownikami.

---

