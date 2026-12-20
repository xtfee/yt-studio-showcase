# YT Studio: kanały na YouTube, które prowadzą się same

[![Horyzont Zdarzeń na YouTube](https://img.shields.io/badge/YouTube-Horyzont%20Zdarze%C5%84-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@26horyzontzdarzen)
[![AEZAKMI na YouTube](https://img.shields.io/badge/YouTube-AEZAKMI-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@4EZ4KMI)

**System produkcyjny, który prowadzi kanały na YouTube od początku do końca. Sam wybiera temat, robi research w sieci, pisze scenariusz jako opowieść, sprawdza każde twierdzenie, nagrywa lektora, dobiera i montuje materiał, buduje animacje z prawdziwych danych, komponuje muzykę i publikuje film o zaplanowanej godzinie. Bez udziału człowieka.**

Działają na nim dwa kanały:

- **Horyzont Zdarzeń**: polskie dokumenty popularnonaukowe o kosmosie, 11–14 minut, w każdą środę i niedzielę.
- **AEZAKMI**: polskie historie ze świata GTA (rekordy, afery, speedruny, historia serii), z gameplayem i fragmentami streamów podpiętymi dokładnie pod zdanie.

| | |
|---|---|
| ![Miniatura Voyager](docs/thumbnails/voyager.jpg) | ![Miniatura TON 618](docs/thumbnails/ton-618.jpg) |

> 🛠 **Status:** działa produkcyjnie. Każdy odcinek Horyzontu robi ta maszynka.
>
> 🔒 **Kod zamknięty.** Kod (ok. 18 000 linii Pythona) jest prywatny. To repozytorium to techniczne studium przypadku.
>
> 💬 Chętnie omówię kod i architekturę na rozmowie.

---

## Co tu jest ciekawego

**Orkiestracja wielu modeli zamiast jednego LLM.** Każde zadanie trafia do modelu, który robi je najlepiej, z automatycznym zapasem:

| Zadanie | Model |
|---|---|
| Pierwszy research | Gemini z wyszukiwarką Google (zapas: Amazon Nova z web groundingiem / Wikipedia) |
| Weryfikacja i uzupełnienie researchu | **Claude Sonnet** jako agent z wyszukiwarką i czytaniem stron |
| Plan, scenariusz, tytuły, korekta | **Kimi K3** na **Amazon Bedrock** (zapas: GLM-5, potem Gemini) |
| Końcowy fact-check gotowego tekstu | **Claude Sonnet** (każde twierdzenie, każde porównanie przeliczone) |
| Dobór materiału, „oglądanie” klipów | Gemini vision na siatkach klatek |
| Lektor | ElevenLabs, dopasowany do tekstu przez faster-whisper |

W porównaniu na tych samych tematach ta hybryda wygrała z poprzednim jednomodelowym układem pod każdym względem: więcej opowieści, mniej wykładu, świeższe fakty (prace z bieżącego roku zamiast liczb z podręcznika) i porównania z życia, które naprawdę się zgadzają.

**Działa, gdy komputer właściciela jest wyłączony.** Serwer to mały VPS, ale część pracy wymaga subskrypcji Claude albo domowego IP. Serwer wystawia zadania przez API i budzi **GitHub Actions** przez `repository_dispatch`, gdzie działa bezgłowy agent Claude Code, a na PC właściciela działa lokalny worker. Zadania są rezerwowane, więc nigdy nie robią tego samego. Każde ma termin liczony od godziny premiery, a gdy nikt go nie podejmie, maszynka łagodnie przechodzi na zapas.

**To dziennikarz, nie generator tekstu.**
- Każdy fakt ma link do źródła i poziom pewności („potwierdzone”, „szacunek”, „sporne”). Rzeczy sporne lektor mówi jako sporne.
- Fact-checker przelicza każde porównanie („szybciej niż samochód z Warszawy do Krakowa w…”) i poprawia te, które się nie zgadzają.
- Twarde zasady redakcyjne są w kodzie: bez dat i nazwisk w pierwszej minucie, max dwa nazwiska na film, zero cyfr w tekście lektora (są zapisywane słownie, z poprawną polską odmianą, przed nagraniem).

**Wybiera tematy według popytu, nie na czuja (AEZAKMI).** Agent zbiera kandydatów, mierzy popyt za granicą przez YouTube Data API (wyświetlenia na dzień, nie tylko wyświetlenia), sprawdza, co już zrobili polscy twórcy, i zostawia tematy, w których kanał ma przewagę: nowe fakty, świeższy stan rzeczy, lepszy materiał albo brakujący wątek. Każdy temat dostaje wynik, a kolejka sama się uzupełnia.

**Znajduje dokładny moment w 40-godzinnym streamie.** Dla AEZAKMI maszynka szuka VOD-ów i klipów przez Twitch Helix API, pobiera okno w niskiej rozdzielczości, wycina klatki i pyta model wizyjny, kiedy dzieje się opisana scena. Dopiero wtedy pobiera ten fragment w 1080p.

**Animacje z prawdziwych danych.** Orbity, drabiny skali, spojrzenia wstecz w czasie światła, porównania uderzeń i wyścigów, osie misji, przeloty ISS nad Polską i symulacje 3D powstają z prawdziwych katalogów i opublikowanych liczb, nigdy „na oko”. Twardy limit pilnuje, żeby były akcentem, a film nie zamienił się w pokaz slajdów.

---

## Przez co przechodzi jeden odcinek

```
temat → research → [Sonnet: weryfikacja] → plan → scenariusz → [Sonnet: fact-check] → metadane
      → lektor → obraz → render → bramki jakości → zaplanowana publikacja
```

- **Maszyna etapów, którą można wznowić.** Każdy etap zapisuje wynik w SQLite. Awaria, redeploy, limit API albo zadanie czekające na agenta tylko pauzuje odcinek, a następny tick rusza dokładnie od tego miejsca.
- **Długa praca LLM poza główną pętlą.** Model rozumujący pisze scenariusz 20–30 minut, więc robi to w wątku w tle. Wspólny harmonogram (dwa kanały, jeden kontener) nigdy się nie blokuje.
- **Typowane błędy.** „Czekaj” (limit, agent jeszcze nie skończył) nie jest porażką, oblana bramka jakości odrzuca temat, a resztę ponawia z alertami na Telegramie.

| | |
|---|---|
| ![Oprawa](docs/frames/frame-style-control.jpg) | ![Plansza rozdziału](docs/frames/chapter-card.jpg) |
| *Oprawa „sterownia” wokół zdjęcia archiwalnego* | *Plansza rozdziału, gdy lektor czyta tytuł* |
| ![Plansza z liczbą](docs/frames/number-card.jpg) | ![Oprawa archiwalna](docs/frames/frame-style-archive.jpg) |
| *Plansza z liczbą, dokładnie na wypowiadanym słowie* | *Oprawa „archiwum” z paskiem rozdziału* |

🎧 **Próbki muzyki** (syntezowanej do każdego odcinka, z lektorem, tak jak w filmach): [dzwony](docs/audio/music-bells.mp3) · [pulsar](docs/audio/music-pulsar.mp3) · [kryształ](docs/audio/music-crystal.mp3) · [mgławica](docs/audio/music-nebula.mp3)

---

## Inżynierskie smaczki

**Jakość zamiast cichego pogarszania.** Gdy model ma limit, najprostszy zapas to coś gorszego (przypadkowy stock, niesprawdzone fakty). Tutaj brak odpowiedzi oznacza „czekaj i ponów” aż do terminu liczonego od premiery, a dopiero potem jawnie zgłoszony zapas.

**Routing pod koszty.** Najpierw darmowe limity, z rotacją modeli i przerwami. Pisanie na kredytach chmurowych, praca agentów na stałej subskrypcji, klucz przedpłacony tylko jako zapas, z monitorem wydatków i alertami.

**Czas co do słowa.** Lektor jest transkrybowany przez faster-whisper i dopasowany z powrotem do tekstu, więc cięcia, plansze rozdziałów i liczb trafiają dokładnie w słowo.

**Bez powtórzeń ujęć.** Hash percepcyjny łapie to samo zdjęcie z dwóch serwisów, model wizyjny odrzuca klipy z wtopionym tekstem albo z innej misji, a sąsiednie ogólne ujęcia są łączone zamiast się zapętlać.

**Muzyka proceduralna, zero ryzyka praw autorskich.** Każdy film dostaje własny utwór syntezowany w NumPy z ziarna (tonacja, progresja, melodia, jeden z czterech stylów), ściszany pod lektorem kompresorem sidechain.

**Zbudowane pod serwer 4 GB.** Przenikania parami zamiast jednego wielkiego grafu filtrów, ograniczone wątki ffmpeg, zwalnianie modeli po użyciu, strażnik dysku i odcisk kodu w `/health`, który po każdym deployu potwierdza, która wersja działa.

Szczegóły etap po etapie: **[ARCHITECTURE.md](ARCHITECTURE.md)** (po angielsku).

---

## Technologie

| Warstwa | Wybór |
|---|---|
| Usługa | Python 3.12, FastAPI, SQLite, Docker, Coolify na VPS |
| LLM | Claude Sonnet (Claude Code, agent bezgłowy), Kimi K3 i GLM-5 na Amazon Bedrock, Google Gemini, Amazon Nova |
| Automatyzacja | GitHub Actions (`repository_dispatch`, cron), lokalny worker na Windowsie, rezerwacja zadań przez REST |
| Głos | ElevenLabs, zapas Gemini TTS, dopasowanie faster-whisper |
| Wideo | ffmpeg, OpenCV, Pillow, renderer animacji z danych |
| Audio | synteza w NumPy, kompresja sidechain, loudnorm |
| Źródła | NASA, ESA, Wikimedia Commons, Pexels, Pixabay, Twitch Helix API, YouTube Data API |
| Publikacja | YouTube Data API v3 (wznawialny upload, planowanie, miniatury, napisy, playlisty) |
| Powiadomienia | Telegram Bot API |

---

## O mnie

Autor: **Bartłomiej Dobranowski**, student informatyki.

- GitHub: [@xtfee](https://github.com/xtfee)
- LinkedIn: [bartlomiej-dobranowski](https://www.linkedin.com/in/bartlomiej-dobranowski/)
- Email: ecomdobranowski@gmail.com

*English version: [README.md](README.md). Kod źródłowy jest prywatny. Chętnie przejdę przez prawdziwy kod na żywo.*
