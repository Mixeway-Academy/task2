# Pull Request Task 2
### Anna Piasta 347429
Wybrana technologia: **Python** (aplikacja `Flask_Book_Library`).

## Zadanie 1: Weryfikacja wycieku wrażliwych danych

Celem zadania jest przetestowanie aplikacji w celu weryfikacji, czy w logach znajdują się wrażliwe dane, które niekoniecznie powinny być zawarte w logach aplikacyjnych.

Najpierw uruchomiono aplikację w Dockerze i przetestowano wszystkie funkcje: dodawanie, edycję, przegląd i usuwanie książek, klientów oraz wypożyczeń. Następnie przejrzano logi kontenera.

![Lista logów](img/t1-1.png)

![Logi z danymi wrażliwymi](img/t1-2.png)
Przy każdym dodaniu klienta aplikacja zapisuje w logach jego pełne dane, w tym **PESEL** i **adres** (miasto, ulica, numer mieszkania):


Źródłem jest konstruktor modelu `Customer` w `project/customers/models.py`, który wypisuje obiekt (`print("Getting: " + str(self))`), a metoda `__repr__` zwraca wszystkie pola jawnym tekstem.

Wykryto też drugi wyciek. Przy błędzie bazy danych (np. próba dodania klienta o istniejącej już nazwie) komunikat SQLAlchemy zawiera wszystkie wartości zapytania, a aplikacja wypisuje go do logów i zwraca w odpowiedzi HTTP:

```
[parameters: ('Jan Kowalski', 'Gdansk', '40', '99010154321', 'Polna', '7')]
```

### Poprawka

Zgodnie z treścią zadania format logów pozostał bez zmian, a wrażliwe wartości są maskowane znakiem `*` z zachowaniem długości.

1. `project/customers/models.py`: dodano funkcję `mask()` i użyto jej w `__repr__` dla pól `pesel`, `street`, `appNo` oraz `city`:
   ```python
   def mask(value):
       if value is None:
           return None
       return '*' * len(str(value))
   ```
2. `project/__init__.py`: włączono opcję SQLAlchemy `hide_parameters`, dzięki której wartości parametrów zapytań nie trafiają do komunikatów błędów:
   ```python
   app.config['SQLALCHEMY_ENGINE_OPTIONS'] = {'hide_parameters': True}
   ```

**Wynik po poprawce:**

![Po poprawce](img/t1-3.png)

### Uwaga dodatkowa

Podczas edycji klienta pola PESEL, ulica i numer mieszkania w formularzu są puste. Nie jest to utrata danych: endpoint `/customers/<id>/edit-data` nie zwraca tych pól, a `edit_customer` aktualizuje tylko imię, miasto i wiek, więc wartości w bazie pozostają bez zmian. Jest to błąd funkcjonalny formularza, niezwiązany z wyciekiem danych.

## Zadanie 2: Weryfikacja wycieku sekretów
Celem zadania jest weryfikacja, czy w repozytorium (i jego historii) znajdują się sekrety i/lub hasła, które zostały hardcodowane w kodzie źródłowym lub jednym z plików w przestrzeni dyskowej.

Do uruchomienia gitleaks skan wykonano w katalogu głównym repozytorium `task2`, obejmując całą historię commitów:

```
docker run -v "${PWD}:/path" zricethezav/gitleaks:latest detect --source="/path" -v
```

Wynik: przeskanowano 5 commitów, **wykryto 3 znaleziska**.

![Wynik gitleaks](img/t2-2.png)
![Wynik gitleaks cnd](img/t2-1.png)

### Weryfikacja wyników

| # | Plik | Commit | Reguła | Ocena | Uzasadnienie |
|---|---|---|---|---|---|
| 1 | `deployment2.key` | `de9d7b8` | private-key | **Prawdziwe trafienie** | Poprawny klucz prywatny RSA (512 bit), odczytywany przez `openssl rsa` |
| 2 | `deployment.key` | `bc17b7d` | private-key | **Prawdziwe trafienie** | Ten sam poprawny klucz prywatny RSA |
| 3 | `awscredentials.json` | `bc17b7d` | private-key | **Fałszywie pozytywne** | Plik ma strukturę konta serwisowego (`test-project`), ale klucz jest uszkodzony (wstawki `ASDASD`), a `openssl` zwraca błąd `bad base64 decode`. To dane testowe, nie działający klucz |

Pliki zostały usunięte w commicie `fd67400 remove artifacts`, ale **nadal znajdują się w historii repozytorium** i każdy, kto je sklonuje, może je odczytać. Usunięcie pliku nie usuwa wycieku. W tym przypadku należy przede wszystkim unieważnić wycieknięty klucz i ponownie go wygenerować oraz usunąć pliki z historii (np. `git filter-repo` lub BFG Repo-Cleaner).

### Sekrety niewykryte przez gitleaks

Ręczny przegląd kodu wykazał sekrety, których gitleaks nie zgłosił (wyniki fałszywie negatywne):

| Plik | Wartość | Ocena |
|---|---|---|
| `Java/spring-thymeleaf-crud-example/src/main/resources/application.properties` | `spring.database.password=...` | Hasło zapisane w kodzie jawnym tekstem |
| `Java/spring-thymeleaf-crud-example/src/main/resources/application.properties` | `spring.datasource.password=h2` | Domyślne hasło lokalnej bazy H2 w pamięci, niskie ryzyko |
| `Python/Flask_Book_Library/project/__init__.py` | `SECRET_KEY = 'supersecret'` | Zahardkodowany klucz podpisujący sesje Flaska |

Przykład wyniku, który byłby fałszywie pozytywny: `StudentController.java`, linia 29, `String password = "";`. Słowo `password` jest tu nazwą pustej zmiennej lokalnej, a nie sekretem.

## Zadanie 3: Weryfikacja bezpieczeństwa bibliotek OpenSource

Celem zadania jest uruchomienie weryfikacji bezpieczeństwa bibliotek OpenSource, które są wykorzystywane w projekcie w celu oceny bezpieczeństwa badanej aplikacji.


Raport safety uruchomiono w katalogu `Python/Flask_Book_Library`:

```
docker run -it -v "${PWD}:/sources" pyupio/safety safety check -r /sources/requirements-task.txt --full-report
```
![Wynik safety](img/t3-1.png)

Sprawdzono 18 pakietów, wykryto **18 podatności w 5 pakietach**:

| Pakiet | Wersja | ID podatności | Rodzaj |
|---|---|---|---|
| flask | 2.3.3 | 86909 | Ujawnienie informacji (brak nagłówka `Vary: Cookie`) |
| jinja2 | 3.1.2 | 64227, 71591, 76378, 75976, 74735 | XSS przez filtr `xmlattr`, ucieczka z sandboxa (RCE) |
| mako | 1.2.4 | 98067, 93670 | Path traversal w `TemplateLookup` |
| werkzeug | 2.3.7 | 62019, 73969, 73889, 82196, 84324, 86908, 71595, 71594 | DoS w parserze multipart, path traversal na Windows, RCE przez debugger |
| healpy | 1.8.0 | 61774 | Dołączona biblioteka `libcurl` z podatnością o wysokiej krytyczności |


### Analiza wybranej podatności

**Pakiet:** `healpy` 1.8.0, ID 61774

![Podatność healpy](img/t3-2.png)

W pakiecie `healpy` w wersji 1.8.0 wykryto podatność wynikającą z dołączonej biblioteki `libcurl` z podatnością o wysokiej krytyczności (CVE-2023-38545, przepełnienie bufora na stercie w obsłudze proxy SOCKS5, CVSS 9.8). Wykorzystanie wymaga, aby aplikacja wykonywała przez `libcurl` połączenia sieciowe przez proxy SOCKS5 z nazwą hosta kontrolowaną przez atakującego.

Po analizie badanej aplikacji:
- `healpy` to biblioteka do obliczeń astronomicznych, niezwiązana z funkcjami aplikacji bibliotecznej,
- pakiet nie jest importowany w żadnym pliku `.py` projektu,
- pakiet nie występuje w `requirements.txt`, z którego `Dockerfile` instaluje zależności, więc nie trafia do obrazu uruchamianej aplikacji.

**Wniosek:** prawdopodobieństwo wykorzystania tej podatności w badanej aplikacji jest minimalne. Zalecenie: usunąć nieużywaną zależność z `requirements-task.txt`.

### Pozostałe pakiety (krótka ocena)

- **werkzeug 73889** (DoS w parserze `multipart/form-data`): **realnie dotyczy aplikacji**, ponieważ formularze klientów wysyłają dane POST, a parser jest używany przez każdą aplikację Flask. Zalecenie: aktualizacja Werkzeug do wersji 3.0.6 lub nowszej.
- **werkzeug 71594** (RCE przez debugger): w kontenerze aplikacja działa przez `flask run` z wyłączonym trybem debug. Ryzyko dotyczy tylko lokalnego uruchomienia `python app.py`, gdzie ustawiono `debug=True`.
- **jinja2** (sandbox, `xmlattr`, `|attr`): aplikacja nie używa `SandboxedEnvironment` ani filtrów `xmlattr` i `attr`, a szablony nie pochodzą od użytkownika. Ryzyko niskie.
- **mako**: nie jest używane bezpośrednio, jest jedynie zależnością pakietu Alembic. Ryzyko niskie.
