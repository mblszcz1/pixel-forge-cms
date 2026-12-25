
# Pixel Forge Studio – Ghost CMS

## 1. Opis projektu

Pixel Forge Studio to projekt witryny internetowej fikcyjnego
studia zajmującego się tworzeniem gier komputerowych.

Projekt składa się z dwóch powiązanych elementów:

- Statycznej strony internetowej wykonanej w HTML i CSS,
  opublikowanej za pomocą GitHub Pages.
- Dynamicznego systemu zarządzania treścią Ghost CMS,
  uruchamianego lokalnie w środowisku Docker.

Infrastruktura została zdefiniowana jako kod (IaC)
za pomocą Docker Compose.

System umożliwia publikowanie artykułów, zarządzanie treścią,
rejestrację użytkowników oraz testowanie komunikacji e-mail.

## 2. Wykorzystane technologie

- Docker Desktop
- Docker Compose
- Ghost CMS 6
- MySQL 8.0
- Mailpit
- HTML5
- CSS3
- JavaScript
- Handlebars
- JSON
- Ghost Content API
- Git
- GitHub
- GitHub Pages
- WSL 2
- Zed Editor

## 3. Architektura środowiska

Projekt wykorzystuje trzy kontenery:

| Kontener | Przeznaczenie | Port lokalny |
|---|---|---|
| ghost | System zarządzania treścią | 2368 |
| db | Baza danych MySQL | Brak publicznego portu |
| mailpit | Testowy serwer pocztowy SMTP | 8025 |

Wszystkie kontenery komunikują się za pomocą dedykowanej
sieci Docker o nazwie cms_network.

Ghost korzysta z bazy danych MySQL do przechowywania
treści, ustawień oraz informacji o użytkownikach.

Mailpit przechwytuje wiadomości wysyłane przez Ghost
i umożliwia ich przeglądanie w lokalnym interfejsie WWW.

## 4. Struktura projektu

- pixel-forge/ – zmodyfikowany motyw Ghost CMS.
- compose.yaml – konfiguracja infrastruktury Docker.
- .env.example – wzorcowy plik konfiguracji środowiska.
- .env – lokalna konfiguracja zawierająca dane dostępowe.
- .gitignore – reguły wykluczania plików z repozytorium.
- URUCHOMIENIE.md – dokumentacja techniczna projektu.

Plik .env oraz lokalne kopie zapasowe nie są publikowane
w repozytorium GitHub.

## 5. Wymagania środowiskowe

Do uruchomienia projektu wymagane są:

- Docker Desktop z Docker Compose.
- Uruchomiony silnik Docker.
- Git.
- Przeglądarka internetowa.
- PowerShell w przypadku systemu Windows.

W środowisku projektowym wykorzystano Windows oraz WSL 2.

## 6. Konfiguracja środowiska

Po pobraniu repozytorium należy przejść do głównego
katalogu projektu.

Skopiowanie wzorcowego pliku konfiguracyjnego:

```powershell
Copy-Item .env.example .env
```

Następnie należy uzupełnić plik .env własnymi,
silnymi hasłami do bazy danych.

Adres Ghost powinien wskazywać na:

http://localhost:2368

Sprawdzenie poprawności konfiguracji:

```powershell
docker compose config --quiet
```

Brak komunikatów o błędach oznacza poprawną
walidację konfiguracji Docker Compose.

## 7. Uruchomienie środowiska

Uruchomienie wszystkich kontenerów:

```powershell
docker compose up -d
```

Sprawdzenie statusu kontenerów:

```powershell
docker compose ps
```

Adres witryny Ghost:

http://localhost:2368

Panel administracyjny Ghost:

http://localhost:2368/ghost/

Interfejs lokalnej poczty Mailpit:

http://localhost:8025

Podczas pierwszego uruchomienia na nowym komputerze
należy utworzyć konto właściciela witryny Ghost.

Dane administratora nie są udostępniane w repozytorium.

## 8. Personalizacja motywu Ghost

Na potrzeby projektu przygotowano zmodyfikowany motyw
Pixel Forge, bazujący na oryginalnym motywie Source.

Motyw znajduje się w katalogu pixel-forge.

Za pomocą mechanizmu bind mount katalog motywu
jest udostępniany bezpośrednio kontenerowi Ghost.

Konfiguracja montowania:

```yaml
- ./pixel-forge:/var/lib/ghost/content/themes/pixel-forge
```

W ramach personalizacji wykonano:

- Dostosowanie kolorystyki do identyfikacji wizualnej studia.
- Zastosowanie fioletowych akcentów graficznych.
- Dostosowanie wyglądu nagłówka i nawigacji.
- Modyfikację menu rozwijanego.
- Dodanie odnośników do statycznej strony studia.
- Dostosowanie arkuszy stylów CSS.
- Modyfikację szablonów Handlebars.
- Przygotowanie polskiego tłumaczenia interfejsu.

Najważniejsze zmodyfikowane pliki:

- pixel-forge/default.hbs
- pixel-forge/assets/navigation.css
- pixel-forge/partials/components/navigation.hbs
- pixel-forge/locales/pl.json

Podczas pierwszego uruchomienia nowej instancji
należy aktywować motyw Pixel Forge w ustawieniach
wyglądu panelu administracyjnego Ghost.

Oryginalna licencja motywu została zachowana
w pliku pixel-forge/LICENSE.

## 9. Zarządzanie treścią

W środowisku projektowym opublikowano trzy artykuły:

1. CSS Grid – tworzenie responsywnych stron internetowych.
2. Docker – konteneryzacja aplikacji na przykładzie
   Ghost CMS i MySQL.
3. Tworzenie gier niezależnych – od pomysłu do realizacji.

Utworzono również stronę informacyjną Nasz zespół
oraz skonfigurowano kategorie tematyczne w postaci tagów:

- Aktualności
- Game Development
- Programowanie
- Technologie webowe

System Ghost umożliwia tworzenie, edytowanie
i publikowanie treści bez konieczności ręcznej
modyfikacji kodu HTML.

## 10. Integracja ze stroną statyczną

Statyczna strona Pixel Forge Studio została opublikowana
za pomocą GitHub Pages.

Adres strony:

https://mblszcz1.github.io/pixel-forge-studio/

Strona statyczna zawiera:

- Nasze gry.
- O nas.
- Kontakt.

W ramach integracji przygotowano dwukierunkową nawigację
pomiędzy stroną statyczną a systemem Ghost CMS.

Menu Ghost zawiera odnośniki do strony studia
oraz strony kontaktowej.

Strona statyczna zawiera przyciski umożliwiające
powrót do lokalnej witryny Ghost.

Pełna nawigacja pomiędzy obiema częściami projektu
wymaga uruchomienia lokalnego środowiska Docker.

Ghost CMS nie jest publicznie hostowany
za pomocą GitHub Pages.

## 11. Ghost Content API

W ramach projektu skonfigurowano własną integrację
Pixel Forge Studio API.

Ghost Content API umożliwia programistyczny odczyt
opublikowanych treści systemu CMS.

Przykładowy endpoint:

```text
http://localhost:2368/ghost/api/content/posts/?key=CONTENT_API_KEY&limit=all
```

W miejsce CONTENT_API_KEY należy wprowadzić klucz
Content API wygenerowany w panelu administracyjnym Ghost.

Przetestowano pobieranie artykułów w formacie JSON.

Odpowiedź API zawiera między innymi:

- Tytuły artykułów.
- Treść artykułów w formacie HTML.
- Adresy URL.
- Opisy artykułów.
- Metadane publikacji.

Test potwierdził możliwość programistycznego
pobierania opublikowanych treści.

Prywatny klucz Admin API nie powinien być publikowany
w repozytorium ani umieszczany w kodzie przeglądarkowym.

## 12. Rejestracja użytkowników i obsługa poczty

W celu umożliwienia testowania funkcji rejestracji
użytkowników skonfigurowano lokalny serwer Mailpit.

Ghost komunikuje się z Mailpit za pomocą protokołu SMTP.

Parametry konfiguracji:

| Parametr | Wartość |
|---|---|
| Serwer SMTP | mailpit |
| Port SMTP | 1025 |
| Interfejs WWW | http://localhost:8025 |
| Nadawca | newsletter@pixelforge.test |
| Szyfrowanie SMTP | Wyłączone w środowisku lokalnym |

Przebieg testu rejestracji:

1. Otwarcie witryny Ghost.
2. Wprowadzenie adresu e-mail w formularzu subskrypcji.
3. Wysłanie formularza.
4. Otwarcie interfejsu Mailpit.
5. Odczytanie wiadomości potwierdzającej rejestrację.
6. Kliknięcie odnośnika potwierdzającego.
7. Sprawdzenie użytkownika w sekcji Members panelu Ghost.

Test rejestracji i potwierdzania adresu e-mail
zakończył się pomyślnie.

Mailpit służy wyłącznie do lokalnego testowania
wiadomości i nie dostarcza ich do rzeczywistych
zewnętrznych skrzynek pocztowych.

## 13. Monitorowanie logów

Podgląd logów wszystkich usług:

```powershell
docker compose logs -f
```

Podgląd logów Ghost CMS:

```powershell
docker compose logs -f ghost
```

Podgląd logów MySQL:

```powershell
docker compose logs -f db
```

Podgląd logów Mailpit:

```powershell
docker compose logs -f mailpit
```

Wyjście z podglądu logów: Ctrl + C.

## 14. Zatrzymanie środowiska

Zatrzymanie kontenerów:

```powershell
docker compose stop
```

Usunięcie kontenerów bez usuwania danych:

```powershell
docker compose down
```

Ponowne uruchomienie środowiska:

```powershell
docker compose up -d
```

## 15. Trwałość danych (Persistence)

Projekt wykorzystuje trzy nazwane wolumeny:

- ghost_content – pliki i zasoby Ghost CMS.
- mysql_data – dane bazy MySQL.
- mailpit_data – wiadomości pocztowe przechwycone przez Mailpit.

Sprawdzenie wolumenów:

```powershell
docker volume ls
```

Po ponownym uruchomieniu środowiska zachowane zostały
konto administratora oraz opublikowane treści.

Dodatkowo własny motyw Ghost przechowywany jest
w katalogu projektu i udostępniany kontenerowi
za pomocą mechanizmu bind mount.

Nie należy używać polecenia:

```powershell
docker compose down -v
```

Polecenie to usuwa również nazwane wolumeny,
co może spowodować utratę danych.

## 16. Zabezpieczenia (Hardening)

Zastosowano następujące zabezpieczenia:

- Silne i niezależne hasła do bazy danych.
- Przechowywanie haseł w pliku .env.
- Wykluczenie pliku .env z repozytorium Git.
- Wzorcowy plik .env.example bez prawdziwych haseł.
- Dedykowana sieć kontenerowa cms_network.
- Brak publicznie udostępnionego portu MySQL.
- Dostęp do Ghost wyłącznie przez localhost.
- Dostęp do Mailpit wyłącznie przez localhost.
- Indywidualne konto właściciela witryny.
- Brak domyślnego konta o nazwie admin.
- Ograniczenie możliwości uzyskania dodatkowych
  uprawnień przez no-new-privileges.
- Wykluczenie kopii zapasowych z repozytorium Git.
- Rozdzielenie konfiguracji poufnej od kodu projektu.

Zastosowane zabezpieczenia dotyczą lokalnego
środowiska projektowego.

Publiczne wdrożenie wymagałoby dodatkowej konfiguracji,
między innymi HTTPS, produkcyjnej obsługi poczty
oraz odpowiedniego zabezpieczenia serwera.

## 17. Kopie zapasowe

### 17.1. Kopia zapasowa bazy danych

Utworzenie kopii SQL:

```powershell
docker compose exec -T db sh -c 'mysqldump -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" --no-tablespaces --single-transaction "$MYSQL_DATABASE" > /tmp/backup.sql'
```

Skopiowanie pliku na komputer:

```powershell
docker compose cp db:/tmp/backup.sql ./backup.sql
```

Sprawdzenie rozmiaru kopii:

```powershell
Get-Item backup.sql | Select-Object Name, Length
```

### 17.2. Wykonane kopie zapasowe

| Plik | Rozmiar w bajtach |
|---|---:|
| backup.sql | 240882 |
| backup-current.sql | 310857 |
| ghost-content-backup.tar.gz | 18219836 |

Pierwsza kopia bazy danych została utworzona 24.12.2026.

Następnie przygotowano aktualną kopię bazy danych
oraz archiwum zawartości Ghost CMS.

Kopie SQL obejmują dane bazy MySQL.

Archiwum ghost-content-backup.tar.gz obejmuje
zawartość katalogu content systemu Ghost.

Nie przeprowadzono pełnego testu odtwarzania
środowiska z kopii zapasowych.

### 17.3. Ochrona kopii zapasowych

Pliki kopii zapasowych mogą zawierać dane poufne,
dlatego nie są publikowane w repozytorium GitHub.

W pliku .gitignore zastosowano między innymi:

```gitignore
.env
*.sql
*.tar.gz
backups/
```

Sprawdzenie reguł wykluczania:

```powershell
git check-ignore -v .env backup.sql backup-current.sql ghost-content-backup.tar.gz
```

## 18. Wyniki testów

| Test | Wynik |
|---|---|
| Walidacja Docker Compose | Poprawny |
| Uruchomienie Ghost CMS | Poprawny |
| Uruchomienie MySQL | Healthy |
| Uruchomienie Mailpit | Poprawny |
| Dostęp do panelu administratora | Poprawny |
| Publikacja artykułów | Poprawny |
| Zachowanie treści po ponownym uruchomieniu | Poprawny |
| Aktywacja własnego motywu | Poprawny |
| Wyświetlanie polskiego tłumaczenia | Poprawny |
| Działanie menu nawigacyjnego | Poprawny |
| Integracja nawigacyjna ze stroną statyczną | Poprawny |
| Pobieranie artykułów przez Content API | Poprawny |
| Wysłanie wiadomości przez Ghost | Poprawny |
| Odbiór wiadomości w Mailpit | Poprawny |
| Potwierdzenie rejestracji użytkownika | Poprawny |
| Utworzenie kopii SQL | Poprawny |
| Utworzenie archiwum zawartości Ghost | Poprawny |
| Wykluczenie poufnych plików przez .gitignore | Poprawny |
| Pełne odtworzenie środowiska z kopii | Nie testowano |

## 19. Ograniczenia środowiska

Projekt został przygotowany jako lokalne środowisko
edukacyjne i demonstracyjne.

Repozytorium zawiera kod motywu, konfigurację
infrastruktury oraz dokumentację techniczną.

Nie zawiera rzeczywistych haseł, danych użytkowników,
prywatnych kluczy API ani kopii zapasowych bazy danych.

Artykuły, strony, ustawienia witryny, grafiki oraz konta
użytkowników przechowywane są w lokalnym środowisku Ghost.

Uruchomienie projektu na nowym komputerze tworzy
nową instancję CMS, która wymaga początkowej konfiguracji.

Pełne odtworzenie przygotowanej zawartości wymagałoby
dodatkowego importu treści lub przywrócenia danych
z odpowiednio zabezpieczonych kopii zapasowych.

Mailpit jest narzędziem testowym i nie zastępuje
produkcyjnego serwera pocztowego.

Publiczna strona GitHub Pages nie zapewnia hostingu
kontenerów Docker ani bazy danych MySQL.

## 20. Podsumowanie

Projekt Pixel Forge Studio realizuje:

- Konteneryzację systemu zarządzania treścią.
- Definiowanie infrastruktury jako kodu.
- Integrację Ghost CMS z bazą danych MySQL.
- Trwałe przechowywanie danych.
- Personalizację motywu systemu CMS.
- Lokalizację interfejsu na język polski.
- Integrację nawigacyjną ze stroną statyczną.
- Programistyczny dostęp do treści przez Content API.
- Rejestrację użytkowników i testowanie poczty.
- Tworzenie kopii zapasowych.
- Separację konfiguracji poufnej od kodu projektu.
- Podstawowe zabezpieczenia środowiska.
- Wykorzystanie systemu kontroli wersji Git.

Projekt stanowi przykład połączenia technologii
webowych, systemu CMS, konteneryzacji oraz zarządzania
infrastrukturą aplikacji internetowej.
