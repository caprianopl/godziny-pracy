# Godziny

Prosta aplikacja PWA do zapisywania godzin pracy na obiektach i drukowania miesięcznego arkusza.

**Aplikacja:** https://caprianopl.github.io/godziny-pracy/

## Jak używać

Ta sama instrukcja jest w aplikacji: ekran **Wpisz** → **❓ Instrukcja**.

1. **Wpisz** – data ustawia się na dzisiejszą (można ją zmienić), podaj ilość godzin i wybierz obiekt.
   Nowy obiekt dodasz z listy rozwijanej („Dodaj nowy obiekt”). Jednego dnia może być kilka wpisów.
   Przełącznik **Sam dzień** (np. przy umowie o dzieło) zapisuje datę i obiekt bez godzin –
   w tabeli pojawia się **X**. Wiersz „Razem” sumuje tylko godziny.
   Kierowca wpisuje też **kilometry** za cały dzień (tam i z powrotem), raz dziennie. W tabeli
   pojawia się wtedy kolumna **Km** z sumą.
2. **Wpisy** – lista z wybranego miesiąca, z edycją i usuwaniem.
3. **Obiekty** – dodawanie, zmiana nazwy i usuwanie. Zmiana nazwy poprawia też zapisane wpisy,
   a usunięcie obiektu nie kasuje historii.
4. **Raport** – wpisz imię i nazwisko. Każdy miesiąc kalendarzowy to osobny raport; przy kilku
   rozwijasz wybrany. Tabela pokazuje datę, ilość godzin, obiekt i sumę godzin.
   **Usuń cały raport** kasuje wszystkie wpisy z danego miesiąca (obiekty zostają).

## Wydruk

Na ekranie **Raport** rozwiń miesiąc i naciśnij **PDF** – zawsze jedna kartka A4 (przy dużej liczbie wpisów
tabela sama się zmniejsza). Na telefonie z okna udostępniania wybierz
„Drukuj” albo wyślij plik na komputer. Przycisk **Obrazek** tworzy plik PNG, np. do komunikatora.

## Kopia zapasowa

Na ekranie **Raport**, w sekcji **Kopia zapasowa**:

- **Zapisz kopię** – jeden plik `.txt` z wpisami, obiektami i nazwiskiem. Wyślij go poza telefon
  (Dysk Google, e-mail, WhatsApp).
- **Wczytaj kopię** – dodaje dane z pliku do tego, co jest w aplikacji, bez kasowania i dublowania.
  Przy tym samym wpisie zostaje wersja z telefonu. Wpisy usunięte po zrobieniu kopii wrócą.

Gdy są nowe wpisy, a od ostatniej kopii minęło 14 dni, aplikacja o tym przypomni.

## Instalacja na telefonie

Na ekranie **Wpisz** naciśnij **📲 Zainstaluj aplikację** (przycisk widać, gdy aplikacja nie jest
jeszcze zainstalowana, a przeglądarka na to pozwala). Można też ręcznie:

- **Android (Chrome):** menu ⋮ → „Zainstaluj aplikację” / „Dodaj do ekranu głównego”.
- **iPhone (Safari):** „Udostępnij” → „Do ekranu początkowego”.

Po pierwszym otwarciu aplikacja działa także bez internetu.

## Dane

Wpisy, obiekty i nazwisko są zapisane wyłącznie w przeglądarce na danym urządzeniu – każdy widzi
tylko swoje. Nie ma konta ani serwera. **Wyczyszczenie danych przeglądarki, odinstalowanie
lub zmiana telefonu może je usunąć**, więc rób kopię zapasową.

## Pliki

| Plik | Zawartość |
|---|---|
| `index.html` | cała aplikacja (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | ustawienia instalacji PWA |
| `service-worker.js` | działanie bez internetu |
| `icons/` | ikony aplikacji |

Bez zależności i bez budowania. Lokalnie: `python3 -m http.server 8080`, potem `http://localhost:8080`.

## Publikacja (GitHub Pages)

Settings → Pages → „Deploy from a branch” → `main`, folder `/ (root)`.

## Autor

Zaprojektował i stworzył **Paweł Kaprian**
we współpracy z Claude Code.
