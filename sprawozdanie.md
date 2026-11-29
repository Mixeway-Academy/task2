# Sprawozdanie – Zadanie 2 (TBO)

Wybrana technologia: **Python (Flask_Book_Library)**.

---

## Zadanie 1 – Weryfikacja wycieku wrażliwych danych

### Uruchomienie aplikacji

```bash
cd Python/Flask_Book_Library
docker build -t task1-python .
docker run -p 5000:5000 task1-python
```

Aplikacja była dostępna pod adresem http://localhost:5000. Przeszedłem przez wszystkie funkcjonalności aplikacji: dodawanie, edycję, przeglądanie i usuwanie książek, klientów (customers) oraz wypożyczeń (loans). Logi obserwowałem bezpośrednio w konsoli, w której uruchomiony był kontener (alternatywnie: `docker logs <id_kontenera>`).

### Wynik weryfikacji logów

Przy dodawaniu nowego klienta w logach pojawia się linia zawierająca pełne dane osobowe klienta, m.in. **numer PESEL** oraz **adres (ulica)**, np.:

```
Getting: Customer(ID: None, Name: Jan Kowalski, City: Warszawa, Age: 30, Pesel: 90010112345, Street: Marszalkowska 1, AppNo: 12)
```

Źródłem wycieku jest plik [project/customers/models.py](Python/Flask_Book_Library/project/customers/models.py). W konstruktorze modelu `Customer` wywoływane jest:

```python
print("Getting: " + str(self), flush=True)
```

a metoda `__repr__` zwraca wszystkie pola obiektu, w tym `pesel` i `street`:

```python
def __repr__(self):
    return f"Customer(ID: {self.id}, Name: {self.name}, City: {self.city}, Age: {self.age}, Pesel: {self.pesel}, Street: {self.street}, AppNo: {self.appNo})"
```

PESEL i adres to dane osobowe w rozumieniu RODO – nie powinny trafiać do logów aplikacyjnych, ponieważ logi są zwykle przechowywane długo, mają szerszy krąg odbiorców (administratorzy, systemy agregujące logi) i nie są chronione tak jak baza danych.

### Proponowana poprawka

Zgodnie z wymaganiami nie zmieniam formatu logu – wrażliwe wartości zostały zastąpione maską z gwiazdek w metodzie `__repr__`:

```python
def __repr__(self):
    return f"Customer(ID: {self.id}, Name: {self.name}, City: {self.city}, Age: {self.age}, Pesel: ***********, Street: **********, AppNo: {self.appNo})"
```

Po przebudowaniu obrazu i ponownym dodaniu klienta log wygląda następująco:

```
Getting: Customer(ID: None, Name: Jan Kowalski, City: Warszawa, Age: 30, Pesel: ***********, Street: **********, AppNo: 12)
```

Maska ma stałą długość, więc z logu nie da się odczytać nawet długości oryginalnej wartości. Poprawka w `__repr__` działa globalnie – obejmuje każde miejsce, w którym obiekt `Customer` jest zamieniany na tekst (`print`, `str()`, logger, komunikaty błędów).

---

## Zadanie 2 – Weryfikacja wycieku sekretów

### Uruchomienie gitleaks

Z katalogu głównego repozytorium:

```bash
docker run -v /Users/vladyslavserhieiev/Study/TBO/task2:/path zricethezav/gitleaks:latest detect --source="/path" -v
```

Gitleaks przeanalizował całą historię repozytorium i zgłosił **3 znaleziska** (`leaks found: 3`):

| # | Plik | Reguła | Commit | Opis |
|---|------|--------|--------|------|
| 1 | `deployment2.key` (linia 1) | `private-key` | `de9d7b8` | Klucz prywatny RSA (`-----BEGIN RSA PRIVATE KEY-----`) |
| 2 | `deployment.key` (linia 1) | `private-key` | `bc17b7d` | Klucz prywatny RSA (`-----BEGIN RSA PRIVATE KEY-----`) |
| 3 | `awscredentials.json` (linia 5) | `private-key` | `bc17b7d` | Pole `private_key` w pliku poświadczeń konta serwisowego (`"type": "service_account"`, `client_email: app@test-project.iam.gserviceaccount.com`) |

### Weryfikacja wyników (true / false positive)

- **deployment.key, deployment2.key** – **prawdziwie pozytywne (true positive)**. Są to kompletne klucze prywatne RSA w formacie PEM, a nie np. nazwa zmiennej czy placeholder.
- **awscredentials.json** – **prawdziwie pozytywne (true positive)**. Plik zawiera pełny plik poświadczeń konta serwisowego (wbrew nazwie jest to format Google Cloud, a nie AWS) z kluczem prywatnym, identyfikatorem klucza i adresem e-mail konta. Dane te pozwalają uwierzytelnić się jako to konto.

Żadne z 3 znalezisk nie jest fałszywie pozytywne. Ważna obserwacja: pliki zostały usunięte w commicie `fd67400 remove artifacts`, więc nie ma ich w bieżącej wersji repozytorium, **ale nadal są w historii gita** (`git show bc17b7d:deployment.key`). Samo usunięcie pliku nie usuwa wycieku.

Dodatkowo podczas ręcznego przeglądu znalazłem sekret, którego gitleaks **nie wykrył (false negative)** – w [Python/Flask_Book_Library/Dockerfile](Python/Flask_Book_Library/Dockerfile) jest zahardcodowane hasło:

```dockerfile
ENV PASSWORD=1qaz@WSX
```

Hasło trafia też do metadanych obrazu Dockera (widać je w `docker inspect` / `docker history`).

### Rekomendacje

1. Uznać klucze i hasło za skompromitowane: unieważnić je i wygenerować nowe (rotacja).
2. Usunąć sekrety z historii repozytorium (`git filter-repo` lub BFG Repo-Cleaner) i wykonać force push.
3. Dodać `*.key` i pliki poświadczeń do `.gitignore`.
4. Przekazywać sekrety przez zmienne środowiskowe w czasie uruchomienia (`docker run -e ...`) lub menedżer sekretów, a nie przez `ENV` w Dockerfile.
5. Dodać gitleaks jako hook `pre-commit` oraz krok w CI, żeby blokować takie commity.

---

## Zadanie 3 – Weryfikacja bezpieczeństwa bibliotek OpenSource

### Uruchomienie Safety

```bash
cd Python/Flask_Book_Library
docker run -it -v /Users/vladyslavserhieiev/Study/TBO/task2/Python/Flask_Book_Library:/sources pyupio/safety safety check -r /sources/requirements-task.txt --full-report
```

Safety sprawdził 18 pakietów z `requirements-task.txt` i wykazał podatności w następujących pakietach:

| Pakiet | Wersja | ID Safety | Typ podatności |
|--------|--------|-----------|----------------|
| flask | 2.3.3 | 86909 | Ujawnienie informacji (brak nagłówka `Vary: Cookie`) |
| jinja2 | 3.1.2 | 64227, 71591 | XSS przez filtr `xmlattr` |
| jinja2 | 3.1.2 | 76378, 75976, 74735 | Ucieczka z sandboxa → wykonanie dowolnego kodu |
| mako | 1.2.4 | 98067, 93670 | Path traversal w `TemplateLookup.get_template()` |
| werkzeug | 2.3.7 | 62019, 71595, 73889 | DoS przy parsowaniu `multipart/form-data` |
| werkzeug | 2.3.7 | 73969, 82196, 84324, 86908 | Path traversal / DoS w `safe_join()` (tylko Windows) |
| werkzeug | 2.3.7 | **71594** | **RCE przez debugger Werkzeug** |
| healpy | 1.8.0 | 61774 | Dołączona podatna wersja `libcurl` (high) |

### Analiza wybranej podatności – Werkzeug, ID 71594 (CVE-2024-34069)

**Opis:** W pakiecie `werkzeug` w wersji 2.3.7 (podatne `>=0.3,<3.0.3`) występuje podatność typu **Remote Code Execution** w interaktywnym debuggerze Werkzeug, oceniana jako **wysoka** (CVSS 7.5). Wybrałem ją, bo jest to najpoważniejszy typ skutku (wykonanie kodu) w pakiecie, z którego aplikacja faktycznie korzysta – Werkzeug jest serwerem i warstwą HTTP każdej aplikacji Flask.

**Co powoduje podatność:** Debugger Werkzeug (`DebuggedApplication`) udostępnia w przeglądarce konsolę Pythona po wystąpieniu wyjątku. Atakujący, który kontroluje domenę i subdomenę, może skłonić programistę do odwiedzenia złośliwej strony, która wysyła żądania do debuggera działającego lokalnie (nawet na `localhost`). Jeśli programista poda PIN debuggera, a atakujący zgadnie URL, który wywoła wyjątek, uzyskuje on konsolę i może wykonać dowolny kod na maszynie programisty.

**Warunki wykorzystania:**
1. Aplikacja musi działać z **włączonym trybem debug** (`debug=True` / `--debug` / `FLASK_DEBUG=1`) – tylko wtedy debugger jest aktywny.
2. Programista musi wejść w interakcję z domeną atakującego i wpisać PIN debuggera.
3. Atakujący musi znać lub zgadnąć URL, który wywoła błąd w aplikacji.

**Analiza w badanej aplikacji:**
- W kontenerze aplikacja uruchamiana jest poleceniem `CMD ["flask", "run"]` bez flagi `--debug` i bez `FLASK_DEBUG`. W Dockerfile jest ustawione `FLASK_ENV=development`, ale ta zmienna została usunięta we Flask 2.3 (używana jest wersja 2.3.3), więc **nie włącza** trybu debug. Debugger w kontenerze jest więc wyłączony.
- W [app.py](Python/Flask_Book_Library/app.py) jest `app.run(debug=True)`, ale ten kod wykonuje się tylko przy uruchomieniu `python app.py` (blok `if __name__ == '__main__'`), czyli lokalnie u programisty, a nie w kontenerze.
- Nawet w trybie debug atak wymaga socjotechniki (podanie PIN-u przez programistę), więc nie da się go przeprowadzić zdalnie bez udziału ofiary.

**Wniosek:** W pakiecie Werkzeug 2.3.7 wykryto podatność typu RCE o wysokiej krytyczności. Wykorzystanie jest możliwe tylko przy aktywnym debuggerze Werkzeug. W badanej konfiguracji (kontener uruchamiany przez `flask run` bez trybu debug) debugger nie jest włączony, więc **prawdopodobieństwo wykorzystania podatności jest minimalne**. Ryzyko pozostaje jedynie dla programisty uruchamiającego aplikację lokalnie przez `python app.py`. Zalecane działania: aktualizacja `werkzeug` do wersji `>=3.0.3` (razem z Flaskiem do wersji ≥3.x), usunięcie `debug=True` z kodu i włączanie trybu debug wyłącznie flagą w środowisku deweloperskim.

**Uwaga do pozostałych podatności o potencjalnie wysokim skutku:**
- *Jinja2 – ucieczka z sandboxa (76378, 75976, 74735):* wymaga renderowania szablonów kontrolowanych przez atakującego w `SandboxedEnvironment`. Aplikacja używa wyłącznie własnych, statycznych szablonów z katalogu `templates` przez `render_template` i nie korzysta z sandboxa, więc ryzyko jest minimalne.
- *Jinja2 – XSS przez `xmlattr` (64227, 71591):* aplikacja nie używa filtra `xmlattr`.
- *Mako (98067, 93670):* Mako jest jedynie zależnością Alembic (migracje) – aplikacja nie przekazuje danych użytkownika do `TemplateLookup.get_template()`.
- *Werkzeug – DoS przy multipart (62019, 71595, 73889):* **realnie wykorzystywalne**, bo każdy formularz Flaska parsowany jest przez `MultiPartParser`. Skutkiem jest jednak tylko niedostępność usługi, a nie przejęcie systemu.
- *Werkzeug `safe_join` (73969, 82196, 84324, 86908):* dotyczą tylko Windows, a kontener działa na Linuksie.
- *healpy (61774):* biblioteka nie jest importowana w kodzie aplikacji.

Ogólna rekomendacja: zaktualizować zależności do wersji bez znanych podatności (`Flask>=3.1.3`, `Werkzeug>=3.1.6`, `Jinja2>=3.1.6`, `Mako>=1.3.12`) i usunąć nieużywany pakiet `healpy`.
