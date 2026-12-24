
# Pixel Forge Studio – Ghost CMS

## 1. Opis projektu

Projekt przedstawia skonteneryzowany system zarządzania
treścią Ghost CMS, wykorzystujący bazę danych MySQL.
Infrastruktura została zdefiniowana jako kod (IaC)
za pomocą Docker Compose.

## 2. Wykorzystane technologie

- Docker Desktop
- Docker Compose
- Ghost CMS 6
- MySQL 8.0
- Git
- WSL 2
- Zed Editor

## 3. Konfiguracja środowiska

Skopiowanie wzorcowego pliku konfiguracyjnego:

```powershell
Copy-Item .env.example .env
```

Następnie należy uzupełnić plik .env własnymi,
silnymi hasłami do bazy danych.

Sprawdzenie poprawności konfiguracji:

```powershell
docker compose config --quiet
```

## 4. Uruchomienie środowiska

```powershell
docker compose up -d
```

Sprawdzenie statusu kontenerów:

```powershell
docker compose ps
```

Adres witryny:

http://localhost:2368

Panel administracyjny:

http://localhost:2368/ghost/

## 5. Monitorowanie logów

Podgląd logów wszystkich usług w czasie rzeczywistym:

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

Wyjście z podglądu logów: Ctrl + C.

## 6. Zatrzymanie środowiska

```powershell
docker compose stop
```

Usunięcie kontenerów bez usuwania danych:

```powershell
docker compose down
```

Ponowne uruchomienie:

```powershell
docker compose up -d
```

## 7. Trwałość danych (Persistence)

Projekt wykorzystuje dwa nazwane wolumeny:

- ghost_content – pliki i zasoby Ghost CMS.
- mysql_data – dane bazy MySQL.

Sprawdzenie wolumenów:

```powershell
docker volume ls
```

Po ponownym uruchomieniu środowiska zachowane
zostały konto administratora oraz opublikowany
artykuł dotyczący CSS Grid.

Nie należy używać polecenia docker compose down -v,
ponieważ usuwa ono również wolumeny z danymi.

## 8. Zabezpieczenia (Hardening)

Zastosowano następujące zabezpieczenia:

- Silne i niezależne hasła do bazy danych.
- Przechowywanie haseł w pliku .env.
- Wykluczenie pliku .env z repozytorium Git.
- Wzorcowy plik .env.example bez prawdziwych haseł.
- Dedykowana sieć kontenerowa cms_network.
- Brak publicznie udostępnionego portu MySQL.
- Dostęp do Ghost wyłącznie przez localhost.
- Indywidualne konto właściciela witryny.
- Brak domyślnego konta o nazwie admin.
- Ograniczenie możliwości uzyskania dodatkowych
  uprawnień przez no-new-privileges.

## 9. Kopia zapasowa bazy danych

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

Sprawdzenie ochrony kopii przed publikacją w Git:

```powershell
git check-ignore -v backup.sql
```

Kopia zapasowa została utworzona 24.12.2026.
Rozmiar pliku wynosi 240882 bajty.

Kopia zawiera dane bazy MySQL. Nie obejmuje
wszystkich plików wolumenu ghost_content.
Nie przeprowadzono testu odtwarzania kopii.

## 10. Wyniki testów

| Test | Wynik |
|---|---|
| Walidacja Docker Compose | Poprawny |
| Uruchomienie Ghost CMS | Poprawny |
| Uruchomienie MySQL | Healthy |
| Dostęp do panelu administratora | Poprawny |
| Publikacja artykułu | Poprawny |
| Zachowanie artykułu po ponownym uruchomieniu | Poprawny |
| Utworzenie kopii SQL | Poprawny |
| Ochrona poufnych plików w Git | Poprawny |

## 11. Podsumowanie

Projekt realizuje konteneryzację systemu CMS,
trwałe przechowywanie danych, separację konfiguracji
poufnej oraz podstawowe zabezpieczenia środowiska.
