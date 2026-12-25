# YT Studio: kanały na YouTube, które prowadzą się same

[![Horyzont Zdarzeń na YouTube](https://img.shields.io/badge/YouTube-Horyzont%20Zdarze%C5%84-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@26horyzontzdarzen)
[![AEZAKMI na YouTube](https://img.shields.io/badge/YouTube-AEZAKMI-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@4EZ4KMI)
[![Wyklipowane na YouTube](https://img.shields.io/badge/YouTube-Wyklipowane-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@wyklipowane)

**System produkcyjny, który prowadzi kanały na YouTube od początku do końca. Sam wybiera temat, robi research w sieci, pisze scenariusz jako opowieść, sprawdza każde twierdzenie, nagrywa lektora, dobiera i montuje materiał, buduje animacje z prawdziwych danych, podkłada muzykę i publikuje film o zaplanowanej godzinie. Bez udziału człowieka.**

Działają na nim trzy kanały:

- **Horyzont Zdarzeń**: polskie dokumenty popularnonaukowe o kosmosie, 11–14 minut, w każdą środę i niedzielę.
- **AEZAKMI**: polskie historie ze świata GTA (rekordy, afery, speedruny, historia serii), z gameplayem i fragmentami streamów podpiętymi dokładnie pod zdanie, w każdy wtorek i sobotę.
- **Wyklipowane**: kompilacje najśmieszniejszych i najlepszych momentów z polskich streamów, 8–15 minut, codziennie albo co drugi dzień, a w niedzielę podsumowanie tygodnia.

Wszystkie trzy publikują też pionowe shorty, robione automatycznie z każdego nowego filmu.

| | |
|---|---|
| ![Miniatura Voyager](docs/thumbnails/voyager.jpg) | ![Miniatura TON 618](docs/thumbnails/ton-618.jpg) |

> 🛠 **Status:** działa produkcyjnie, wszystkie trzy kanały publikują według grafiku. Scenariusze Horyzontu, które są teraz w kolejce, powstały wcześniej z pomocą Claude. Gdy skończą się w styczniu 2027, przejmie je opisany niżej automat.
>
> 🔒 **Kod zamknięty.** Kod (ok. 25 000 linii Pythona) jest prywatny. To repozytorium to techniczne studium przypadku.
>
> 💬 Chętnie omówię kod i architekturę na rozmowie.

---

## Co tu jest ciekawego

**Orkiestracja wielu modeli zamiast jednego LLM.** Każde zadanie trafia do modelu, który robi je najlepiej, z automatycznym zapasem:

| Zadanie | Model |
|---|---|
| Pierwszy research | Gemini z wyszukiwarką Google (zapas: Amazon Nova z web groundingiem / Wikipedia) |
| Weryfikacja i uzupełnienie researchu | **Claude Sonnet** jako agent z wyszukiwarką i czytaniem stron |
| Plan, scenariusz, wybór shortów | **Kimi K3** na **Amazon Bedrock** (zapas: GLM-5 albo Gemini) |
| Końcowy fact-check gotowego tekstu | **Claude Sonnet** (każde twierdzenie, każde porównanie przeliczone) |
| Dobór materiału, „oglądanie” klipów | Gemini vision na siatkach klatek (zapas: Claude Haiku na Bedrocku) |
| Ocena klipów ze streamów | Claude Haiku jako sito, potem **Claude Sonnet** wybiera i układa |
| Lektor | ElevenLabs, dopasowany do tekstu przez faster-whisper |

W porównaniu na tych samych tematach ta hybryda wygrała z poprzednim jednomodelowym układem pod każdym względem: więcej opowieści, mniej wykładu, świeższe fakty (prace z bieżącego roku zamiast liczb z podręcznika) i porównania z życia, które naprawdę się zgadzają.

**Działa, gdy komputer właściciela jest wyłączony.** Serwer to mały VPS, ale część pracy wymaga subskrypcji Claude albo domowego IP. Serwer wystawia zadania przez API i budzi **GitHub Actions** przez `repository_dispatch`, gdzie działa bezgłowy agent Claude Code, a na PC właściciela działa lokalny worker. Zadania są rezerwowane, więc nigdy nie robią tego samego. Każde ma termin liczony od godziny premiery, a gdy nikt go nie podejmie, maszynka łagodnie przechodzi na zapas.

**To dziennikarz, nie generator tekstu.**
- Każdy fakt ma link do źródła i poziom pewności („potwierdzone”, „szacunek”, „sporne”). Rzeczy sporne lektor mówi jako sporne.
- Fact-checker przelicza każde porównanie („szybciej niż samochód z Warszawy do Krakowa w…”) i poprawia te, które się nie zgadzają.
- Twarde zasady redakcyjne są w kodzie: bez dat i nazwisk w pierwszej minucie, max dwa nazwiska na film, zero cyfr w tekście lektora (są zapisywane słownie, z poprawną polską odmianą, przed nagraniem).

**Wybiera tematy według popytu, nie na czuja (AEZAKMI).** Agent zbiera kandydatów, mierzy popyt za granicą przez YouTube Data API (wyświetlenia na dzień, nie tylko wyświetlenia), sprawdza, co już zrobili polscy twórcy, i zostawia tematy, w których kanał ma przewagę: nowe fakty, świeższy stan rzeczy, lepszy materiał albo brakujący wątek. Każdy temat dostaje wynik, a kolejka sama się uzupełnia.

**Znajduje dokładny moment w 40-godzinnym streamie.** Dla AEZAKMI maszynka szuka VOD-ów i klipów przez Twitch Helix API, pobiera okno w niskiej rozdzielczości, wycina klatki i pyta model wizyjny, kiedy dzieje się opisana scena. Dopiero wtedy pobiera ten fragment w 1080p.

**Ma poczucie humoru, w granicach rozsądku (Wyklipowane).** Pierwsze odcinki zaczynały od 140–210 kandydatów, a wystarczająco dobrych było około 20.
- Klipy z Twitcha pochodzą z oficjalnego API. Kick nie ma API klipów, więc maszynka sama szuka momentów: po skokach aktywności czatu, a gdy nie ma danych z czatu, po głośności.
- Haiku ogląda siatkę klatek z zapisem mowy i odrzuca oczywiste pudła. Sonnet ogląda resztę, ustala dokładny początek i koniec i układa odcinek.
- Banery sponsorów wtopione w stream są namierzane, sprawdzane drugi raz, żeby czat i gra zostały widoczne, i rozmywane.
- Najazd na twarz streamera jest tylko przy reakcji i dopiero wtedy, gdy widz zobaczył, co ją wywołało.
- Każdy streamer jest podpisany na ekranie i w opisie, a na prośbę można go wykluczyć.

**Sam wycina shorty.** Model czyta gotowy film z czasami lektora, szuka puenty i buduje wokół niej historię krótszą niż minuta. Słabi kandydaci odpadają, więc z filmu może wyjść pięć shortów albo jeden. Napisy idą słowo po słowie za lektorem. W dniu premiery jeden short wychodzi wcześniej jako zapowiedź.

**Animacje z prawdziwych danych.** Orbity, drabiny skali, spojrzenia wstecz w czasie światła, porównania uderzeń i wyścigów, osie misji, przeloty ISS nad Polską i symulacje 3D powstają z prawdziwych katalogów i opublikowanych liczb, nigdy „na oko”. Twardy limit pilnuje, żeby były akcentem, a film nie zamienił się w pokaz slajdów.

---

## Przez co przechodzi odcinek z lektorem

```
temat → research → [Sonnet: weryfikacja] → plan → scenariusz → [Sonnet: fact-check] → metadane
      → lektor → obraz → render → bramki jakości → zaplanowana publikacja
```

- **Maszyna etapów, którą można wznowić.** Każdy etap zapisuje wynik w SQLite. Awaria, redeploy, limit API albo zadanie czekające na agenta tylko pauzuje odcinek, a następny tick rusza dokładnie od tego miejsca.
- **Długa praca LLM poza główną pętlą.** Model rozumujący pisze scenariusz 20–30 minut, więc robi to w wątku w tle. Wspólny harmonogram nigdy się nie blokuje.
- **Typowane błędy.** „Czekaj” (limit, agent jeszcze nie skończył) nie jest porażką, oblana bramka jakości odrzuca temat, a resztę ponawia z alertami na Telegramie.

### Horyzont Zdarzeń: oprawa

| | |
|---|---|
| ![Szklana karta](docs/frames/glass-card.jpg) | ![Głębia 2.5D](docs/frames/depth-2-5d.jpg) |
| *Zdjęcie archiwalne jako szklana karta nad własną rozmytą kopią, z paskiem rozdziału* | *Głębia 2.5D: planeta odjeżdża od tła gwiazd* |
| ![Lupa](docs/frames/magnifier.jpg) | ![Plansza rozdziału](docs/frames/chapter-card.jpg) |
| *Lupa: najazd na szczegół, o którym mówi lektor* | *Plansza rozdziału, gdy lektor czyta tytuł* |
| ![Plansza z liczbą](docs/frames/number-card.jpg) | ![Oś czasu](docs/frames/timeline.jpg) |
| *Plansza z liczbą, odliczanie dokładnie na wypowiadanym słowie* | *Oś czasu, punkty wskakują po kolei* |

### Animacje z prawdziwych danych

| | |
|---|---|
| ![W głąb Jowisza](docs/animations/jupiter-descent.jpg) | ![Wysokości](docs/animations/heights.jpg) |
| *W głąb Jowisza, z pomiarów sondy Galileo (NASA PDS)* | *Przekroje Everestu, Maxwell Montes i Olympus Mons w prawdziwej skali (dane DEM)* |
| ![Masa Układu Słonecznego](docs/animations/mass-share.jpg) | ![Zderzenie galaktyk](docs/animations/galaxy-merger.jpg) |
| *Gdzie jest masa Układu Słonecznego (NASA)* | *Zderzenie Drogi Mlecznej z Andromedą, uproszczona symulacja grawitacji (cząstki testowe, metoda Toomre'a)* |
| ![Przyszłość Słońca](docs/animations/sun-future.jpg) | ![Spojrzenie wstecz](docs/animations/lookback.jpg) |
| *Przyszłość Słońca z modelu ewolucji gwiazd (MIST)* | *Spojrzenie wstecz: jak wyglądała Ziemia, gdy wyruszyło światło* |

### AEZAKMI: kadry z odcinka „Hot Coffee”

| | |
|---|---|
| ![Oś czasu](docs/aezakmi/timeline.jpg) | ![Nagłówek prasowy](docs/aezakmi/headline.jpg) |
| *Oś czasu afery nad gameplayem* | *Prawdziwy nagłówek prasowy ze źródłem i datą* |
| ![Zmiana kategorii](docs/aezakmi/rating-card.jpg) | ![Głosowanie](docs/aezakmi/vote-card.jpg) |
| *Zmiana kategorii wiekowej M → AO* | *Plansza z liczbą na archiwalnym nagraniu z wiadomości* |
| ![Wykres](docs/aezakmi/bar-chart.jpg) | ![Ekran końcowy](docs/aezakmi/end-screen.jpg) |
| *Kto ile dostał z ugody* | *Animowany ekran końcowy* |

Każdy klip ma podpis kanału, z którego pochodzi.

### Wyklipowane i shorty

![Baner kanału Wyklipowane](docs/wyklipowane/banner.jpg)

![Cztery kadry z shortów](docs/shorts/shorts.jpg)

*Shorty wycięte automatycznie z Horyzontu Zdarzeń (po lewej) i AEZAKMI (po prawej)*

---

## Inżynierskie smaczki

**Jakość zamiast cichego pogarszania.** Gdy model ma limit, najprostszy zapas to coś gorszego (przypadkowy stock, niesprawdzone fakty). Tutaj brak odpowiedzi oznacza „czekaj i ponów” aż do terminu liczonego od premiery, a dopiero potem jawnie zgłoszony zapas.

**Routing pod koszty.** Najpierw darmowe limity, z rotacją modeli i przerwami. Pisanie na kredytach chmurowych, praca agentów na stałej subskrypcji. Bezpiecznik miesięcznego budżetu najpierw ostrzega, a potem wyłącza najdroższy model, zanim limit konta zatrzyma wszystko.

**Modele zmieniam na podstawie testów.** Każda zmiana jest najpierw sprawdzana na prawdziwych danych. Odchudzenie zapytań agenta zmniejszyło zużycie o 36–46% na 48 klipach ze streamów, a około 94% decyzji zostało takich samych, reszta to głównie klipy na granicy oceny, więc weszło. GPT-6 Luna w próbie zgodził się z obecnym układem przy 41 z 48 klipów i podał 5 poprawek faktów tam, gdzie obecny układ znalazł 10, więc nie wszedł.

**Czas co do słowa.** Lektor jest transkrybowany przez faster-whisper i dopasowany z powrotem do tekstu, więc cięcia, plansze rozdziałów i liczb trafiają dokładnie w słowo.

**Bez powtórzeń ujęć.** Hash percepcyjny łapie to samo zdjęcie z dwóch serwisów, model wizyjny odrzuca klipy z wtopionym tekstem albo z innej misji, a sąsiednie ogólne ujęcia są łączone zamiast się zapętlać.

**Licencjonowana muzyka, zmiksowana pod film.** Podkład to biblioteka utworów skomponowanych w ElevenLabs Music na licencji komercyjnej, ułożona inaczej dla każdego odcinka i sklejona płynnymi przejściami, ściszana pod lektorem kompresorem sidechain. W zapasie jest syntezator w NumPy, więc film nigdy nie wyjdzie bez muzyki.

**Zbudowane pod serwer 4 GB.** Przenikania parami zamiast jednego wielkiego grafu filtrów, ograniczone wątki ffmpeg, zwalnianie modeli po użyciu, strażnik dysku i odcisk kodu w `/health`, który po każdym deployu potwierdza, która wersja działa.

Szczegóły etap po etapie: **[ARCHITECTURE.md](ARCHITECTURE.md)** (po angielsku).

---

## Technologie

### Gdzie to działa

| Miejsce | Rola |
|---|---|
| **VPS Hetzner** (2 vCPU, 4 GB RAM, Docker, zarządzany przez **Coolify**) | API, harmonogram, baza, render dwóch kanałów z lektorem, wysyłka filmów. Wdraża się sam po każdym pushu. Na tym samym serwerze stoi moja instancja **n8n** z innymi automatyzacjami, dlatego pamięć jest tak pilnowana |
| **GitHub Actions** | Bezgłowi agenci Claude Code do researchu i fact-checku, cotygodniowy ranking tematów (cron), materiały z Twitcha i całe odcinki Wyklipowanych, od zebrania klipów do gotowego renderu |
| **Komputer z Windows** | Worker w tle uruchamiany przez Harmonogram zadań: materiały, których serwery nie pobiorą, i zadania agentów, gdy komputer jest włączony |
| **Amazon Bedrock** | Kimi, GLM, Claude Haiku i Amazon Nova, wywoływane z uprawnieniami IAM i podpisem SigV4 |

### Z czego jest zbudowane

| Obszar | Technologie |
|---|---|
| Backend | Python 3.12, **FastAPI**, Uvicorn, **SQLite**, REST API z autoryzacją kluczem, wątki w tle i pule wątków |
| Infrastruktura | **Docker**, **Coolify**, Linux (Hetzner), endpoint stanu z odciskiem wersji |
| CI i automatyzacja | **GitHub Actions**: `repository_dispatch`, `workflow_dispatch`, cron, grupy współbieżności, cache zależności i modeli, artefakty, szyfrowane sekrety; Harmonogram zadań Windows |
| Agenci AI | Bezgłowy **Claude Code** (Claude Sonnet) z wyszukiwarką, czytaniem stron i własnym narzędziem CLI; wyniki jako JSON |
| Modele językowe | **Kimi K3 / K3.1**, **GLM-5**, **Claude Haiku**, **Amazon Nova** (wyszukiwanie w sieci, klatki wideo), **Google Gemini** (wyszukiwarka Google, obraz) |
| Mowa | Lektor **ElevenLabs**, **faster-whisper** (base do dopasowania, small i large-v3 do transkrypcji streamów i napisów), dopasowanie do scenariusza przez `difflib` |
| Embeddingi | fastembed z lokalnym wielojęzycznym modelem MiniLM: dopasowanie materiału do zdań |
| Wideo | **FFmpeg** (x264, grafy filtrów, przenikania, interpolacja ruchu), **yt-dlp**, **OpenCV** (ruch kamery, perspektywa, inpainting, wykrywanie twarzy), **Pillow** i **NumPy** do plansz rysowanych klatka po klatce |
| 3D i animacje danych | Własny renderer cząstek 3D w NumPy, uproszczona symulacja grawitacji zderzenia galaktyk, orbity liczone przez SGP4 |
| Audio | ElevenLabs Music i efekty dźwiękowe, kompresja sidechain, normalizacja głośności, zapasowy syntezator w NumPy |
| Publikacja | **YouTube Data API v3** z OAuth 2.0: wznawialny upload, planowanie, miniatury, napisy, playlisty, komentarze, kontrola przetwarzania i statystyki wyświetleń |
| Platformy streamingowe | **Twitch Helix API**, **Kick API** z webhookami sprawdzanymi podpisem RSA |
| Materiały | NASA Image and Video Library, ESA/Hubble, ESA/Webb, ESO, Wikimedia Commons, Pexels, Pixabay |
| Dane naukowe | NASA/JPL Horizons, NASA GIBS, CelesTrak, Earth Impact Effects Program, Copernicus DEM, Yale Bright Star Catalog, modele gwiazd MIST, pomiary sondy Galileo (NASA PDS), Wikidata |
| Monitoring | **Telegram Bot API** (osobny bot na kanał), liczniki zużycia i kosztów płatnych usług, strażnicy dysku i pamięci |

---

## O mnie

Autor: **Bartłomiej Dobranowski**, student informatyki.

- GitHub: [@xtfee](https://github.com/xtfee)
- LinkedIn: [bartlomiej-dobranowski](https://www.linkedin.com/in/bartlomiej-dobranowski/)
- Email: ecomdobranowski@gmail.com

*English version: [README.md](README.md). Kod źródłowy jest prywatny. Chętnie przejdę przez prawdziwy kod na żywo.*
