# 🎤 RockVoc – strona projektu

Strona informacyjna aplikacji **RockVoc** – darmowego studia nagraniowego w przeglądarce, z trybem **Studio** dla dorosłych i **Trybem dziecięcym** do zabawy w śpiewanie.

| | |
|---|---|
| 🌐 **Strona projektu** | https://nalatomojpies-maker.github.io/RockVoc-web/ |
| 🎙️ **Aplikacja RockVoc** | https://nalatomojpies-maker.github.io/RockVoc-app/ |
| 📡 **Inne projekty autora (SP5EOE)** | https://nalatomojpies-maker.github.io/sp5eoe/ |

## Co jest na stronie

- **Dwie wersje treści** przełączane w górnym pasku:
  - 🎛️ **Studio** – opis trybu Studio (z zaleceniem używania na komputerze): nagrywanie z metronomem i miernikiem poziomu, wiele ścieżek, efekty, edycja, import i eksport (MP3, WAV, M4A, WebM), 10 motywów, PL / EN;
  - 🧒 **Dla dzieci** – opis trybu dziecięcego: duże przyciski, 22 zabawne głosy, własny podkład lub śpiewanie bez podkładu, „Moje nagrania” oraz sekcja **Dla rodziców**.
- **Skrót na pulpicie i telefonie** – jak dodać RockVoc jako aplikację bez instalowania programu (Windows, Android, iPhone / iPad), praca bez internetu i pełny ekran.
- **Jak to działa** – trzy kroki: śpiewaj od razu, nagraj swój występ, wybierz podkład ze swoich plików.
- **Licencja i prywatność** – licencja MIT, prawa do muzyki, prywatność (nagrania nie opuszczają przeglądarki) oraz pełna treść licencji i informacja o komponentach zewnętrznych (bez linków do kodu źródłowego aplikacji).
- **FAQ** – najczęstsze pytania, w tym formaty zapisu i co zrobić przy błędzie 404.
- Przyciski **„Otwórz RockVoc”** i **„Zaczynam śpiewać”** prowadzą do aplikacji.

## Wygląd

- **Motyw jasny i ciemny** – domyślnie zgodny z ustawieniem systemu i przełączany na żywo, gdy system zmieni motyw. Ręczny wybór (☀️ / 🌙) zapamiętuje się tylko wtedy, gdy różni się od systemowego.
- **Każda wersja ma własne kolory** w obu motywach (Studio: czerwono-turkusowa, dziecięca: pomarańczowo-fioletowa).
- **Układ responsywny** – telefon, tablet, komputer. Na telefonie w górnym pasku jest przycisk „Otwórz ↗”.
- **Animacje** wyłączają się, gdy w systemie włączono ograniczenie ruchu.

## Budowa

- Jeden plik `index.html` (HTML, CSS i JavaScript), bez kroku budowania i bez zależności.
- Czcionki: Google Fonts (Space Grotesk, Inter, Baloo 2).
- `.nojekyll` – GitHub Pages publikuje plik bez przetwarzania przez Jekyll.

### Pamięć przeglądarki

Strona i aplikacja leżą w tej samej domenie (`nalatomojpies-maker.github.io`), więc współdzielą `localStorage`. Dlatego strona używa własnych kluczy, innych niż aplikacja:

| Klucz | Wartości | Do czego |
|---|---|---|
| `rockvoc-web-theme` | `light` / `dark` | ręcznie wybrany motyw strony |
| `rockvoc-web-mode` | `normal` (Studio) / `kids` | ostatnio wybrana wersja strony |

Nie używaj kluczy aplikacji (`rockvoc-theme`, `rockvoc-mode`, `rockvoc-lang` itd.) – nadpisałoby to ustawienia RockVoc.

## Publikacja (GitHub Pages)

1. W repozytorium wejdź w **Settings → Pages**.
2. W **Build and deployment → Source** wybierz **Deploy from a branch**.
3. Gałąź **main**, folder **/ (root)** → **Save**.
4. Po 1–2 minutach strona będzie dostępna pod adresem podanym wyżej.

Aplikacja w repozytorium `RockVoc-app` musi mieć włączone GitHub Pages w ten sam sposób – inaczej przyciski prowadzące do aplikacji pokażą błąd 404.

## Podgląd lokalny

```
python3 -m http.server 8000
```

i otwórz http://localhost:8000

Funkcje eksperymentalne aplikacji (odblokowywane hasłem) celowo nie są opisane na stronie.

## Licencja

Kod aplikacji RockVoc © 2026 Bartek (SP5EOE), licencja MIT.
