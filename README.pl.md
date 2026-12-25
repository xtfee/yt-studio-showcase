# YT Studio: kanały na YouTube, które prowadzą się same

[![Horyzont Zdarzeń na YouTube](https://img.shields.io/badge/YouTube-Horyzont%20Zdarze%C5%84-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@26horyzontzdarzen)
[![AEZAKMI na YouTube](https://img.shields.io/badge/YouTube-AEZAKMI-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@4EZ4KMI)
[![Wyklipowane na YouTube](https://img.shields.io/badge/YouTube-Wyklipowane-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@wyklipowane)

**System produkcyjny, który robi research, pisze, sprawdza fakty, nagrywa lektora, montuje i publikuje filmy na trzech polskich kanałach. Ja wyznaczam kierunek, codzienną pracę robi maszynka.**

[Fragmenty kodu (EN)](docs/CODE.md) · [Architektura (EN)](ARCHITECTURE.md) · [Galeria (EN)](docs/GALLERY.md) · [English version](README.md)

| | |
|---|---|
| ![Miniatura Voyager](docs/thumbnails/voyager.jpg) | ![Miniatura TON 618](docs/thumbnails/ton-618.jpg) |

## Jak to się składa w całość

```mermaid
flowchart LR
    subgraph VPS["VPS, 4 GB RAM (Docker, Coolify)"]
        S["Harmonogram i API<br/>FastAPI"] <--> DB[("SQLite<br/>etap każdego odcinka")]
        S --> R["Render<br/>FFmpeg, OpenCV"]
    end
    subgraph GH["GitHub Actions"]
        A["Agenci Claude Code<br/>research, fact-check"]
        W["Wyklipowane<br/>cały odcinek"]
    end
    S -- "repository_dispatch" --> GH
    GH -- "wyniki przez REST" --> S
    PC["Worker na Windowsie<br/>materiały źródłowe"] <-- "lista zadań" --> S
    S <--> M["Modele<br/>AWS Bedrock, Gemini, ElevenLabs"]
    R --> YT["YouTube Data API<br/>zaplanowana publikacja"]
    S --> T["Telegram<br/>alerty"]
```

| Kanał | Co robi | Jak często |
|---|---|---|
| **Horyzont Zdarzeń** | dokumenty o kosmosie, 11–14 min | środa i niedziela |
| **AEZAKMI** | historie ze świata GTA, ok. 15 min | wtorek i sobota |
| **Wyklipowane** | kompilacje najlepszych momentów z polskich streamów, 8–15 min | codziennie albo co drugi dzień |

Każdy kanał ma też pionowe shorty, robione automatycznie z każdego nowego filmu.

## W liczbach

*Stan na 25 grudnia 2026.*

| | |
|---|---|
| **26 z 37** | rozpoczętych od października odcinków Horyzontu powstało i trafiło na YouTube. Pozostałe 11 zatrzymały bramki jakości (6) albo błędy (5) |
| **ok. 77 min** | mediana czasu pracy nad ostatnimi dziesięcioma odcinkami Horyzontu na serwerze z 2 vCPU, z tego 49 min to render. Bez pisania: ostatnie scenariusze powstały wcześniej z pomocą Claude, a automat przejmuje je w styczniu 2027 |
| **900–2100** | zdjęć i klipów branych pod uwagę przy jednym filmie Horyzontu |
| **ok. 1 h** | cały odcinek Wyklipowanych na GitHubie, od 140–210 momentów do gotowego filmu |
| **1,50–2 $** | koszt modeli przy jednym scenariuszu AEZAKMI; reszta działa głównie na darmowych limitach i stałych subskrypcjach |
| **ok. 25 000 linii** | Pythona i 230 commitów od października 2026 |

## Co się zepsuło i jak zostało naprawione

**Render zabijał serwer.** Jeden graf FFmpeg z dwunastoma przenikaniami nie mieścił się w 4 GB pamięci. Teraz przenikania powstają parami, a segmenty są zapamiętywane, więc dwa ostatnie rendery AEZAKMI zużyły w szczycie poniżej 1 GB.

**Kontrola faktów pogorszyła film.** Model z wyszukiwarką usunął pięć poprawnych akapitów i zamienił aktualny rekord speedrunu na stary. Teraz kontrola może podmienić tylko zdanie, które dokładnie zacytuje, nigdy nie kasuje akapitów, a korekta językowa jest odrzucana, jeśli zmieni się jakakolwiek liczba.

**Cztery odcinki padły na tym samym błędzie.** Model czasem zwracał listę zamiast obiektu, a kod mu ufał. Teraz kontrola faktów przyjmuje obie postaci i pomija wpisy, których nie umie odczytać, a odpowiedzi modeli traktuję jak każde niepewne dane.

**Sześć z szesnastu minut było zamrożonym obrazem.** Klipy krótsze niż ich miejsce w filmie po cichu powtarzały ostatnią klatkę. Wyłapałem to przed premierą, poprawiłem liczenie długości i dodałem bramkę, która nie wpuści na YouTube filmu z więcej niż kilkoma sekundami zamrożonego obrazu.

**Limit czasu, który nie działał.** `subprocess.run(timeout=…)` zabijał program pobierający, ale nie jego procesy potomne, i worker wisiał dwie godziny. Teraz procesy mają własną grupę i ginie całe drzewo ([kod](docs/CODE.md#a-timeout-that-really-stops-the-process)).

## Decyzje, o które warto zapytać

- **Etapy, które można wznowić, zamiast kolejki zadań.** Każdy etap zapisuje wynik w SQLite, więc awaria, wdrożenie albo limit API tylko pauzuje odcinek ([kod](docs/CODE.md#resumable-stage-machine)).
- **Różne modele do różnych zadań.** Kimi K3 pisze, Claude Sonnet sprawdza fakty w sieci, a Gemini i Claude Haiku oglądają obrazy. Każdy ma zapas, a brak odpowiedzi oznacza czekanie, nie gorszą jakość.
- **Modele zmieniam tylko na podstawie testów.** Odchudzenie zapytań agenta zmniejszyło zużycie o 36–46% na 48 klipach, a około 94% decyzji się nie zmieniło, więc weszło. GPT-6 Luna zgodził się z obecnym układem przy 41 z 48 klipów i podał 5 poprawek faktów tam, gdzie ten układ znalazł 10, więc nie wszedł.
- **Bezpiecznik budżetu.** System sam liczy wydatki w chmurze, przy pierwszym progu ostrzega, a przy drugim wyłącza najdroższy model ([kod](docs/CODE.md#budget-guard)).
- **Testy z prawdziwych awarii.** Ponad 50 automatycznych testów uruchamia się przy każdej zmianie, bez sieci i bez modeli. Dla sprawdzenia celowo przywrócono 13 błędów, w większości z historii projektu: testy złapały 12, a po wzmocnieniu jednego wszystkie 13 ([kod](docs/CODE.md#a-test-built-from-a-real-failure)).
- **Obraz trafia w słowo.** Lektor jest transkrybowany przez faster-whisper i dopasowany do scenariusza, więc cięcia i plansze z liczbami pojawiają się dokładnie na wypowiadanym słowie ([kod](docs/CODE.md#aligning-the-narrator-to-the-script)).

## Jak to wygląda

| | |
|---|---|
| ![W głąb Jowisza](docs/animations/jupiter-descent.jpg) | ![Wysokości](docs/animations/heights.jpg) |
| *Horyzont: w głąb Jowisza, z pomiarów sondy Galileo* | *Horyzont: góry w prawdziwej skali, z danych wysokościowych* |
| ![Nagłówek prasowy](docs/aezakmi/headline.jpg) | ![Wykres](docs/aezakmi/bar-chart.jpg) |
| *AEZAKMI: prawdziwy nagłówek prasowy ze źródłem i datą* | *AEZAKMI: kto ile dostał z ugody* |

![Cztery kadry z shortów](docs/shorts/shorts.jpg)

*Shorty z Horyzontu Zdarzeń (po lewej) i AEZAKMI (po prawej). Więcej kadrów w [galerii](docs/GALLERY.md).*

## Technologie

| Obszar | Technologie |
|---|---|
| Backend | Python 3.12, **FastAPI**, SQLite, REST |
| Infrastruktura | **Docker**, Coolify, VPS z Linuksem (Hetzner), automatyczne wdrożenie po pushu |
| Testy | **pytest**, uruchamiany przez GitHub Actions przy każdej zmianie w kodzie |
| Automatyzacja | **GitHub Actions** (`repository_dispatch`, cron, cache, artefakty, sekrety), Harmonogram zadań Windows |
| Chmura i modele | **AWS** (Amazon Bedrock, IAM, podpisywane zapytania): Kimi K3, GLM-5, Claude Haiku, Amazon Nova; **Google Gemini** |
| Agenci | Bezgłowy **Claude Code** z wyszukiwarką i własnym narzędziem do sprawdzania danych |
| Mowa i dopasowanie | **ElevenLabs**, **faster-whisper**, lokalne embeddingi (fastembed) |
| Wideo i audio | **FFmpeg**, **OpenCV**, NumPy, Pillow, mały własny renderer 3D |
| API | YouTube Data API v3 (OAuth 2.0), Twitch Helix, webhooki Kicka sprawdzane podpisem RSA, Telegram |
| Dane | NASA, ESA, Wikimedia Commons, JPL Horizons |

## Moja rola

Zaprojektowałem, jak ten system działa, i prowadzę go na produkcji. Główne decyzje architektoniczne są moje:

- praca idzie na serwerze i GitHubie, a nie na moim komputerze, wszędzie, gdzie się da
- zadania są podzielone między modele tak, żeby żaden limit nie zatrzymał filmów
- klipy są najpierw oceniane w niskiej rozdzielczości, a w pełnej pobierane są tylko wybrane
- model zmienia się dopiero po porównaniu na prawdziwych danych

Zbudowałem go z Claude Code, który napisał większość kodu według moich wymagań.

Pełny kod jest prywatny. Chętnie przejdę przez niego na żywo.

**Bartłomiej Dobranowski**, student informatyki · [GitHub](https://github.com/xtfee) · [LinkedIn](https://www.linkedin.com/in/bartlomiej-dobranowski/) · ecomdobranowski@gmail.com
