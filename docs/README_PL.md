# mac-cleaner

Szybkie i bezpieczne narzędzie CLI do odzyskiwania miejsca na dysku w macOS.

[English](../README.md) | Polski | [Deutsch](README_DE.md) | [Українська](README_UA.md) | [Русский](README_RU.md) | [Français](README_FR.md)

## Funkcje

### Pamięci podręczne systemu
- **Pamięć podręczna aplikacji** — `~/Library/Caches/` (bezpieczne). Foldery pamięci podręcznej objęte osobną flagą nie są uwzględniane, więc pominięcie lub zachowanie tej pozycji chroni też jej dane: `com.apple.Safari` (`--safari`), `Google/Chrome` (`--chrome`), `Firefox` (`--firefox`), `yarn` (`--yarn`), `Homebrew` (`--homebrew`), `CocoaPods` (`--cocoapods`), `pip` (`--pip`), `Adobe` (`--adobe`), `com.bohemiancoding.sketch3` (`--sketch`), `com.microsoft.teams2` (`--teams`).
- **Logi użytkownika** — `~/Library/Logs/` (bezpieczne)
- **Miniatury QuickLook** — pamięć podręczna QuickLook użytkownika (bezpieczne)

### Dane przeglądarek
- **Pamięć podręczna Safari** — `~/Library/Caches/com.apple.Safari/` (umiarkowane)
- **Pamięć podręczna Chrome** — `~/Library/Caches/Google/Chrome/` dla wszystkich profili (umiarkowane)
- **Pamięć podręczna Firefox** — `~/Library/Caches/Firefox/` (umiarkowane)

### Pamięci podręczne deweloperskie
- **Xcode DerivedData** — `~/Library/Developer/Xcode/DerivedData/` (ryzykowne)
- **Pamięć podręczna npm** — `~/.npm/` (umiarkowane)
- **Pamięć podręczna Yarn** — `~/Library/Caches/yarn/` (umiarkowane)
- **Pamięć podręczna Homebrew** — `~/Library/Caches/Homebrew/` (umiarkowane)
- **Docker — zasoby do odzyskania** — kontenery, obrazy, pamięć podręczna budowania, wolumeny (ryzykowne)
- **Pamięć podręczna symulatora iOS** — `~/Library/Developer/CoreSimulator/Caches/` (bezpieczne)
- **Logi symulatora iOS** — `~/Library/Logs/CoreSimulator/` (bezpieczne)
- **Xcode Device Support** — `~/Library/Developer/Xcode/iOS DeviceSupport/` (umiarkowane)
- **Xcode Archives** — `~/Library/Developer/Xcode/Archives/` (ryzykowne)
- **Magazyn pnpm** — `~/Library/pnpm/store/` (umiarkowane)
- **Pamięć podręczna CocoaPods** — `~/Library/Caches/CocoaPods/` (umiarkowane)
- **Pamięć podręczna Gradle** — `~/.gradle/caches/` (umiarkowane)
- **Pamięć podręczna pip** — `~/Library/Caches/pip/` (bezpieczne)

### Pamięci podręczne projektów
- **node_modules** — katalogi `node_modules/` w projektach JavaScript/TypeScript (bezpieczne)
- **.build (Swift)** — katalogi `.build/` w projektach Swift Package Manager (bezpieczne)
- **target (Rust)** — katalogi `target/` w projektach Cargo/Rust (bezpieczne)
- **venv (Python)** — katalogi `venv/` i `.venv/` w projektach Python (umiarkowane)
- **build (Java/Kotlin)** — katalogi `build/` obok `build.gradle` lub `build.gradle.kts` w projektach Gradle (bezpieczne). Katalog `build/` obok samego `pom.xml` nie jest oznaczany: Maven zapisuje wyniki do `target/`, więc `build/` zawiera tam zwykle ręcznie pisane pliki.

Pamięci podręczne projektów są wykrywane przez przeszukiwanie katalogu domowego i walidację każdego kandydata względem pliku manifestu (np. `package.json` dla node_modules, `Cargo.toml` dla target). Projekty nieaktywne od ponad 6 miesięcy są oznaczane wskaźnikiem nieaktywności.

### Pliki katalogu domowego
- **Duze pliki (>100 MB)** — pliki wieksze niz 100 MB w katalogu domowym (ryzykowne)
- **Stare pliki (>180 dni)** — pliki starsze niz 180 dni i wieksze niz 10 MB w katalogu domowym (ryzykowne)

Skanowanie katalogu domowego wyklucza `~/Library`, `~/Applications`, `~/.Trash`, `~/Downloads` oraz katalogi z kropka (np. `~/.config`). Wyniki sa oznaczane jako "ryzykowne", poniewaz sa to pliki osobiste, a nie regenerowalne pamięci podręczne. Skanowanie nie wchodzi też do pakietów i bibliotek macOS (`.photoslibrary`, `.musiclibrary`, `.tvlibrary`, `.imovielibrary`, `.photolibrary`, `.aplibrary`, `.lrlibrary`, `.cocatalog`, `.band`, `.fcpbundle`, `.logicx`, `.app`, `.bundle`, `.framework`, `.sparsebundle`, `.pvm`, `.vmwarevm`, `.utm`), metadanych kontroli wersji (`.git`, `.hg`, `.svn`, `.jj`, `.bzr`, oraz repozytoria bare o nazwach `*.git`), zainstalowanych narzędzi (`~/bin`, `~/go/bin`) ani folderów multimediów Muzyki i TV (`~/Music/Music`, `~/Music/iTunes`, `~/Movies/TV/Media.localized`): usunięcie jednego pliku w ich wnętrzu uszkadza całą bibliotekę, repozytorium lub instalację. Progi rozmiaru są porównywane z faktycznie zajętym miejscem na dysku, więc plik rzadki (np. obraz dysku VM), który zajmuje mało miejsca, nie jest uznawany za duży.

> **Uwaga:** Pliki zastępcze iCloud Drive mogą wyświetlać oryginalny rozmiar, nawet gdy zostały usunięte z lokalnego dysku.

### Czyszczenie repozytoriow Git
- **Repozytoria Git** — katalogi `.git/` znalezione w katalogu domowym (umiarkowane)

Czyszczenie repozytoriow Git wykrywa katalogi `.git` w katalogu domowym, wyswietla ich rozmiar i szacowana mozliwa do odzyskania przestrzen za pomoca `git count-objects` oraz oferuje czyszczenie `git gc --aggressive`. Dla repozytoriow z Git LFS (wykrytych przez `.git/lfs`) automatycznie uruchamiane jest `git lfs prune`, gdy `git-lfs` jest zainstalowany. Repozytoria z aktywnymi operacjami (obecnosc `index.lock`) sa bezpiecznie pomijane, podobnie jak repozytoria, w ktorych nie ma nic do przepakowania (szacunek 0 B). Przed uruchomieniem `git gc` czyszczenie ponownie sprawdza kazde repozytorium i pomija je, dopoki istnieje `index.lock` lub `gc.pid`.

> **Uwaga:** Czyszczenie uruchamia `git gc --aggressive` i `git lfs prune`. Nie usuwa plikow z katalogu roboczego, ale `git gc` przepakowuje obiekty i usuwa tez nieosiagalne obiekty starsze niz okres wygasania git (np. porzucone stashe), a `git lfs prune` usuwa stare lokalne kopie LFS. Podsumowanie czyszczenia podaje zmierzone zmniejszenie `.git`, a nie szacunek ze skanu.

### Pozostałości aplikacji
- **Osierocone preferencje** — pliki `.plist` w `~/Library/Preferences/` dla odinstalowanych aplikacji (ryzykowne)
- **Kopie zapasowe urządzeń iOS** — `~/Library/Application Support/MobileSync/Backup/` (ryzykowne)
- **Stare pobrania** — pliki w `~/Downloads/` starsze niż 90 dni (umiarkowane)

Osierocone preferencje nigdy nie obejmują domen systemowych macOS (nazw bez kropki w stylu reverse-DNS, np. `loginwindow`, plików z kropką, np. `.GlobalPreferences`, wszystkiego, co zawiera `com.apple.`, `systemgroup.*` oraz `org.cups.PrintingPrefs`) ani plików `.plist` zmodyfikowanych w ciągu ostatnich 90 dni. Zainstalowane aplikacje są rozpoznawane po własnym identyfikatorze pakietu oraz po identyfikatorach zagnieżdżonych w nich aplikacji pomocniczych, elementów logowania i rozszerzeń, także dla aplikacji w `/Library/Application Support`. Jeśli identyfikatora pakietu którejkolwiek zainstalowanej aplikacji nie da się odczytać, w danym przebiegu nie są zgłaszane żadne osierocone preferencje. Folder w `~/Downloads` jest uznawany za stary tylko wtedy, gdy nic w nim nie zmieniło się w ciągu ostatnich 90 dni; foldery zbyt głębokie lub zbyt duże, by je w pełni sprawdzić, są pomijane.

### Pamięci podręczne aplikacji kreatywnych
- **Pamięć podręczna Adobe** — `~/Library/Caches/Adobe/` (bezpieczne)
- **Pamięć podręczna multimediów Adobe** — `~/Library/Application Support/Adobe/Common/Media Cache Files/` + `Media Cache/` (umiarkowane)
- **Pamięć podręczna Sketch** — `~/Library/Caches/com.bohemiancoding.sketch3/` (bezpieczne)
- **Pamięć podręczna Figma** — `~/Library/Application Support/Figma/` (bezpieczne)

### Pamięci podręczne komunikatorów
- **Pamięć podręczna Slack** — `~/Library/Application Support/Slack/Cache/` + `Service Worker/CacheStorage/` (bezpieczne)
- **Pamięć podręczna Discord** — `~/Library/Application Support/discord/Cache/` + `Code Cache/` (bezpieczne)
- **Pamięć podręczna Microsoft Teams** — `~/Library/Application Support/Microsoft/Teams/Cache/` + `~/Library/Caches/com.microsoft.teams2/` (bezpieczne)
- **Pamięć podręczna Zoom** — `~/Library/Application Support/zoom.us/data/` (bezpieczne)

### Pamięci podręczne Zdjęć i multimediów
- **Pamięć podręczna aplikacji Zdjęcia** — `~/Library/Containers/com.apple.Photos/` pamięci podręczne (bezpieczne)
- **Pamięć podręczna analizy Zdjęć** — `~/Library/Containers/com.apple.photoanalysisd/` dane modeli ML (bezpieczne)
- **Pamięć podręczna synchronizacji iCloud Zdjęcia** — `~/Library/Caches/com.apple.cloudd/` (umiarkowane)
- **Udostępnione zdjęcia z Wiadomości** — `~/Library/Messages/Attachments/` zsynchronizowane multimedia (ryzykowne)

### Dane systemowe
- **Metadane CoreSpotlight** — `~/Library/Caches/com.apple.Spotlight/` (bezpieczne)
- **Baza danych Mail** — `~/Library/Mail/` indeks kopert i dane (ryzykowne)
- **Pamięć podręczna załączników Mail** — `~/Library/Mail Downloads/` (umiarkowane)
- **Załączniki Wiadomości** — `~/Library/Messages/` multimedia i załączniki (ryzykowne)
- **Aktualizacje oprogramowania iOS** — `~/Library/iTunes/iPhone Software Updates/` (bezpieczne)
- **Lokalne snapshoty Time Machine** — lokalne metadane snapshotów TM (ryzykowne)
- **Maszyny wirtualne Parallels** — `~/Parallels/` obrazy dysków maszyn wirtualnych (ryzykowne)
- **Maszyny wirtualne UTM** — `~/Library/Containers/com.utmapp.UTM/` maszyny wirtualne (ryzykowne)
- **Maszyny wirtualne VMware Fusion** — `~/Virtual Machines.localized/` obrazy dysków (ryzykowne)

### Nieużywane aplikacje
- **Nieużywane aplikacje** — aplikacje w `/Applications` i `~/Applications` nieotwierane od ponad 180 dni, z całkowitym zajmowanym miejscem włącznie z danymi `~/Library/` (ryzykowne). Aplikacje, które działają, mają zadanie launchd, zapisały dane `~/Library/` lub zostały zainstalowane w tym okresie albo udostępniają rozszerzenia (Szybki przegląd, Spotlight, Safari itp.), nie są wymieniane

Szczegóły w dokumentacji [Wykrywanie nieużywanych aplikacji](unused-apps_PL.md).

## Bezpieczeństwo

mac-cleaner został zaprojektowany z myślą o ochronie systemu:

- **Ścieżki chronione przez SIP są blokowane** — `/System`, `/usr`, `/bin`, `/sbin` nie są nigdy modyfikowane (`/usr/local` jest dozwolone)
- **Ochrona swap/VM** — `/private/var/vm` jest zawsze blokowany, aby zapobiec panikom jądra
- **Rozwiązywanie dowiązań symbolicznych** — wszystkie ścieżki są rozwiązywane przed usunięciem
- **Trzy poziomy ryzyka** — każda kategoria jest klasyfikowana jako **bezpieczna**, **umiarkowana** lub **ryzykowna**
- **Ponowna walidacja przed usunięciem** — kontrole bezpieczeństwa są uruchamiane ponownie podczas usuwania, nie tylko podczas skanowania
- **Tryb podglądu** — podgląd wszystkiego przed zatwierdzeniem z `--dry-run`
- **Interaktywne potwierdzenie** — wymagana jawna zgoda użytkownika przed usunięciem (chyba że użyto `--force`)

Szczegółową analizę bezpieczeństwa znajdziesz w dokumencie [Architektura bezpieczeństwa](SECURITY_PL.md).

## Instalacja

### Homebrew

```bash
brew install sp3esu/tap/mac-cleaner
```

### Budowanie ze źródła

**Wymagania:** Go 1.25+, macOS

```bash
git clone https://github.com/sp3esu/mac-cleaner.git
cd mac-cleaner
go build -o mac-cleaner .
./mac-cleaner --help
```

## Autouzupełnianie powłoki

Generowanie skryptów autouzupełniania dla uzupełniania flag i podkomend klawiszem Tab.

**Bash:**
```bash
# Załaduj w bieżącej sesji:
source <(mac-cleaner completion bash)

# Zainstaluj na stałe:
mac-cleaner completion bash > /usr/local/etc/bash_completion.d/mac-cleaner
```

**Zsh:**
```bash
mac-cleaner completion zsh > "${fpath[1]}/_mac-cleaner"
# Następnie zrestartuj powłokę lub uruchom: compinit
```

**Fish:**
```bash
mac-cleaner completion fish > ~/.config/fish/completions/mac-cleaner.fish
```

**PowerShell:**
```powershell
mac-cleaner completion powershell | Out-String | Invoke-Expression
```

## Użycie

**Tryb interaktywny** (domyślny — prowadzi przez każdą kategorię):
```bash
./mac-cleaner
```

**Skanuj wszystko, tylko podgląd:**
```bash
./mac-cleaner --all --dry-run
```

**Wyczyść pamięci podręczne systemu bez potwierdzenia:**
```bash
./mac-cleaner --system-caches --force
```

**Skanuj wszystko, wyjście JSON:**
```bash
./mac-cleaner --all --dry-run --json
```

**Skanuj wszystko, ale pomiń Docker i kopie zapasowe iOS:**
```bash
./mac-cleaner --all --skip-docker --skip-ios-backups
```

**Skanuj pamięci podręczne budowania projektów (node_modules, .build, target, venv, build):**
```bash
./mac-cleaner --project-caches --dry-run
```

**Skanuj duze i stare pliki w katalogu domowym:**
```bash
./mac-cleaner --home-files --dry-run
```

**Skanuj repozytoria Git pod katem odzyskiwalnej przestrzeni cache:**
```bash
./mac-cleaner --git-repos --dry-run
```

**Skanuj tylko katalogi node_modules:**
```bash
./mac-cleaner scan --node-modules --dry-run
```

**Ukierunkowane skanowanie — tylko wybrane elementy (przez podkomendę `scan`):**
```bash
./mac-cleaner scan --npm --safari --dry-run
```

**Ukierunkowane skanowanie — pełna grupa plus pojedyncze elementy:**
```bash
./mac-cleaner scan --dev-caches --safari
```

**Ukierunkowane skanowanie — grupa bez wybranych elementów:**
```bash
./mac-cleaner scan --dev-caches --skip-docker
```

**Strukturalna pomoc dla agentów AI:**
```bash
./mac-cleaner --help-json
```

## Flagi CLI

### Kategorie skanowania

| Flaga | Opis |
|-------|------|
| `--all` | Skanuj wszystkie kategorie |
| `--system-caches` | Skanuj pamięć podręczną aplikacji, logi i miniatury QuickLook |
| `--browser-data` | Skanuj pamięci podręczne Safari, Chrome i Firefox |
| `--dev-caches` | Skanuj pamięci podręczne Xcode, npm/yarn, Homebrew i Docker |
| `--project-caches` | Skanuj pamięci podręczne budowania projektów (node_modules, .build, target, venv, build) |
| `--home-files` | Skanuj duze i stare pliki w katalogu domowym |
| `--git-repos` | Skanuj pamiec podreczna repozytoriow Git |
| `--app-leftovers` | Skanuj osierocone preferencje, kopie zapasowe iOS i stare pobrania |
| `--creative-caches` | Skanuj pamięci podręczne Adobe, Sketch i Figma |
| `--messaging-caches` | Skanuj pamięci podręczne Slack, Discord, Teams i Zoom |
| `--unused-apps` | Skanuj aplikacje nieotwierane od ponad 180 dni |
| `--photos` | Skanuj pamięci podręczne aplikacji Zdjęcia i dane analizy multimediów |
| `--system-data` | Skanuj Spotlight, Mail, Wiadomości, aktualizacje iOS, Time Machine i maszyny wirtualne |

### Wyjście i zachowanie

| Flaga | Opis |
|-------|------|
| `--dry-run` | Podgląd co zostałoby usunięte bez usuwania |
| `--json` | Wynik w formacie JSON |
| `--verbose` | Szczegółowa lista plików |
| `--force` | Pomiń monit o potwierdzenie |
| `--help-json` | Wynik strukturalnej pomocy w formacie JSON dla agentów AI |

### Sumy i podsumowanie czyszczenia

Każda linia `Total: X reclaimable` pokazuje, co czyszczenie faktycznie usuwa, przy czym każda ścieżka jest liczona raz. Gdy różni się to od wszystkiego, co policzył skan, po niej podawana jest suma policzona, na przykład `Total: 0 B reclaimable (76.8 GB counted, see --verbose)`. Policzone, ale nieusuwane są m.in. nieużywane aplikacje w `/Applications` (blokowane przez kontrolę bezpieczeństwa) i ich dane w `~/Library`, wpisy Docker i Time Machine, repozytoria git (czyszczenie uruchamia `git gc` zamiast usuwać pliki) oraz ścieżki wymienione przez więcej niż jedną kategorię. Podsumowanie dry-run pokazuje dla każdej kategorii bajty, które czyszczenie usuwa, posortowane według tego rozmiaru.

Przed usunięciem monit o potwierdzenie wymienia, co zostanie trwale usunięte (z liczbą usuwanych bajtów), które repozytoria `git gc` przepakuje (z szacunkiem) oraz co jest wymienione, ale nieusuwane (wpisy Docker i Time Machine, zablokowane pakiety i pozostawione dane, np. dane nieużywanej aplikacji w `~/Library`). Jego suma to to, co zostanie usunięte.

Po czyszczeniu `Cleanup complete: N items removed, X freed` podaje faktycznie zwolnione bajty: każdą usuniętą ścieżkę liczoną raz plus zmierzone zmniejszenie każdego katalogu `.git`. Elementy, w których nie było nic do usunięcia (wpisy Docker i Time Machine, ścieżki już usunięte lub nieistniejące, zajęte repozytoria git), są raportowane jako pominięte, osobno od błędów.

Z `--json` wynik zachowuje `total_size` (wszystko policzone) i dodaje `unique_size` (policzone, każda ścieżka raz) oraz `removable_size` (to, co czyszczenie usuwa); każda kategoria również dostaje `removable_size`. Łącz `--json` z `--dry-run`, aby uzyskać wynik samego skanu. Bez `--dry-run` `--json` przechodzi do czyszczenia, a monit o potwierdzenie i podsumowanie czyszczenia trafiają na stderr, dzięki czemu stdout pozostaje pojedynczym dokumentem JSON.

### Szczegółowy rozkład rozmiarów

Z `--verbose` każdy wpis pokazuje swoją ścieżkę. Gdy rozmiar wpisu obejmuje więcej niż tę ścieżkę albo czyszczenie by jej nie usunęło, wpis wymienia też każdą zliczoną ścieżkę z jej rozmiarem (od największej). Ścieżki, których czyszczenie nie usuwa, są oznaczone `(counted, not removed by cleanup)`, a gdy wartości się różnią, pojawia się linia `cleanup removes X of Y counted`. Przykłady: nieużywane aplikacje (pakiet plus dane w `~/Library`), Docker (szacunek z `docker system df`), repozytoria git (szacunek z `git count-objects`; czyszczenie uruchamia `git gc`) oraz migawki Time Machine (rozmiar niedostępny).

Na końcu przebiegu z `--verbose` sekcja `Counted More Than Once` wymienia każdą ścieżkę zliczoną przez więcej niż jeden wpis: ten sam plik w dużych i starych plikach albo ścieżkę zagnieżdżoną w ścieżce innej kategorii (np. pamięć podręczna Chrome w `~/Library/Caches/Google`, którą zlicza też kategoria pamięci podręcznych aplikacji). Pokazuje, które kategorie ją zliczają, sumę z każdym bajtem policzonym raz oraz ile usunęłoby czyszczenie przy każdej ścieżce policzonej raz. Sekcja pojawia się tylko wtedy, gdy takie ścieżki występują wśród skanowanych (i niepominiętych) kategorii.

```
      Docker (last used Dec 2024)  [risky]    71.4 GB
        /Applications/Docker.app
            68.8 GB  ~/Library/Containers/com.docker.docker  (counted, not removed by cleanup)  - app data in ~/Library
             2.6 GB  /Applications/Docker.app  (counted, not removed by cleanup)  - app bundle; cleanup is blocked by safety check: outside home directory
          cleanup removes 0 B of 71.4 GB counted
```

Rozmiary to miejsce faktycznie zajęte na dysku (tak jak podaje `du`), przy czym pliki z twardymi dowiązaniami są liczone raz, w jednostkach SI (1 GB = 10^9 bajtów, jak w Finderze). `du -h` używa jednostek opartych na 1024, więc liczby nieco się różnią. Klony APFS są nadal liczone w pełnym rozmiarze. Rozmiary dla Dockera i gita są szacunkowe. W wyniku `--json` ten sam rozkład jest dostępny jako opcjonalna tablica `components` przy każdym wpisie.

### Flagi pomijania kategorii

| Flaga | Opis |
|-------|------|
| `--skip-system-caches` | Pomiń skanowanie pamięci podręcznych systemu |
| `--skip-browser-data` | Pomiń skanowanie danych przeglądarek |
| `--skip-dev-caches` | Pomiń skanowanie pamięci podręcznych deweloperskich |
| `--skip-project-caches` | Pomiń skanowanie pamięci podręcznych projektów |
| `--skip-home-files` | Pomiń skanowanie plików katalogu domowego |
| `--skip-git-repos` | Pomiń skanowanie repozytoriów Git |
| `--skip-app-leftovers` | Pomiń skanowanie pozostałości aplikacji |
| `--skip-creative-caches` | Pomiń skanowanie pamięci podręcznych aplikacji kreatywnych |
| `--skip-messaging-caches` | Pomiń skanowanie pamięci podręcznych komunikatorów |
| `--skip-unused-apps` | Pomiń skanowanie nieużywanych aplikacji |
| `--skip-photos` | Pomiń skanowanie pamięci podręcznych Zdjęć |
| `--skip-system-data` | Pomiń skanowanie danych systemowych |

### Flagi pomijania elementów

| Flaga | Opis |
|-------|------|
| `--skip-derived-data` | Pomiń Xcode DerivedData |
| `--skip-npm` | Pomiń pamięć podręczną npm |
| `--skip-yarn` | Pomiń pamięć podręczną Yarn |
| `--skip-homebrew` | Pomiń pamięć podręczną Homebrew |
| `--skip-docker` | Pomiń odzyskiwalne zasoby Docker |
| `--skip-safari` | Pomiń pamięć podręczną Safari |
| `--skip-chrome` | Pomiń pamięć podręczną Chrome |
| `--skip-firefox` | Pomiń pamięć podręczną Firefox |
| `--skip-quicklook` | Pomiń miniatury QuickLook |
| `--skip-orphaned-prefs` | Pomiń osierocone preferencje |
| `--skip-ios-backups` | Pomiń kopie zapasowe urządzeń iOS |
| `--skip-old-downloads` | Pomiń stare pobrania |
| `--skip-simulator-caches` | Pomiń pamięć podręczną symulatora iOS |
| `--skip-simulator-logs` | Pomiń logi symulatora iOS |
| `--skip-xcode-device-support` | Pomiń pliki Xcode Device Support |
| `--skip-xcode-archives` | Pomiń Xcode Archives |
| `--skip-pnpm` | Pomiń magazyn pnpm |
| `--skip-cocoapods` | Pomiń pamięć podręczną CocoaPods |
| `--skip-gradle` | Pomiń pamięć podręczną Gradle |
| `--skip-pip` | Pomiń pamięć podręczną pip |
| `--skip-node-modules` | Pomiń katalogi node_modules |
| `--skip-swift-build` | Pomiń katalogi .build (Swift) |
| `--skip-rust-target` | Pomiń katalogi target (Rust) |
| `--skip-python-venv` | Pomiń katalogi venv (Python) |
| `--skip-java-build` | Pomiń katalogi build (Java/Kotlin) |
| `--skip-large-files` | Pomiń duze pliki w katalogu domowym |
| `--skip-old-files` | Pomiń stare pliki w katalogu domowym |
| `--skip-adobe` | Pomiń pamięć podręczną Adobe |
| `--skip-adobe-media` | Pomiń pamięć podręczną multimediów Adobe |
| `--skip-sketch` | Pomiń pamięć podręczną Sketch |
| `--skip-figma` | Pomiń pamięć podręczną Figma |
| `--skip-slack` | Pomiń pamięć podręczną Slack |
| `--skip-discord` | Pomiń pamięć podręczną Discord |
| `--skip-teams` | Pomiń pamięć podręczną Microsoft Teams |
| `--skip-zoom` | Pomiń pamięć podręczną Zoom |
| `--skip-photos-caches` | Pomiń pamięć podręczną aplikacji Zdjęcia |
| `--skip-photos-analysis` | Pomiń pamięć podręczną analizy Zdjęć |
| `--skip-photos-icloud-cache` | Pomiń pamięć podręczną synchronizacji iCloud Zdjęcia |
| `--skip-photos-syndication` | Pomiń udostępnione zdjęcia z Wiadomości |
| `--skip-spotlight` | Pomiń metadane CoreSpotlight |
| `--skip-mail` | Pomiń bazę danych Mail |
| `--skip-mail-downloads` | Pomiń pamięć podręczną załączników Mail |
| `--skip-messages` | Pomiń załączniki Wiadomości |
| `--skip-ios-updates` | Pomiń aktualizacje oprogramowania iOS |
| `--skip-timemachine` | Pomiń lokalne snapshoty Time Machine |
| `--skip-vm-parallels` | Pomiń maszyny wirtualne Parallels |
| `--skip-vm-utm` | Pomiń maszyny wirtualne UTM |
| `--skip-vm-vmware` | Pomiń maszyny wirtualne VMware Fusion |

### Podkomenda scan

Podkomenda `scan` umożliwia ukierunkowane skanowanie na poziomie elementów. W przeciwieństwie do komendy głównej (która domyślnie uruchamia tryb interaktywny), `scan` wymaga jawnych flag i obsługuje celowanie w poszczególne elementy.

```bash
# Skanuj tylko pamięci podręczne npm i yarn
mac-cleaner scan --npm --yarn --dry-run

# Skanuj wszystkie pamięci podręczne deweloperskie plus Safari
mac-cleaner scan --dev-caches --safari

# Skanuj wszystko z wyjątkiem Docker
mac-cleaner scan --all --skip-docker

# Wynik w formacie JSON do automatyzacji
mac-cleaner scan --npm --json --dry-run
```

Uruchom `mac-cleaner scan --help`, aby zobaczyć pełną listę flag ukierunkowanych pogrupowanych według kategorii.

## Zaplanowane czyszczenie

`mac-cleaner schedule` instaluje agenta launchd dla bieżącego użytkownika (`~/Library/LaunchAgents/com.mac-cleaner.plist`), który automatycznie czyści cache deweloperskie — domyślnie Xcode DerivedData, każdej nocy o 03:00. Działa z uprawnieniami użytkownika, więc `sudo` nie jest potrzebne.

```bash
# Czyść Xcode DerivedData codziennie o 03:00
mac-cleaner schedule install

# Czyść także cache symulatora iOS, o 22:30 w poniedziałki i piątki
mac-cleaner schedule install --at 22:30 --weekdays mon,fri --simulator-caches

# Podgląd bez instalacji
mac-cleaner schedule install --dry-run

mac-cleaner schedule status      # harmonogram, następne uruchomienie, ostatni kod wyjścia, ścieżka logu
mac-cleaner schedule run         # uruchom zadanie teraz
mac-cleaner schedule uninstall   # usuń agenta
```

| Flaga | Opis |
|-------|------|
| `--at HH:MM` | Godzina uruchomienia, format 24-godzinny (domyślnie `03:00`) |
| `--weekdays` | Dni rozdzielone przecinkami, np. `mon,wed,fri` (domyślnie codziennie) |
| `--targets` | Elementy cache do czyszczenia, wg nazw flag `scan` (domyślnie `derived-data`). Elementy ryzykowne i zawierające dane użytkownika są odrzucane (patrz niżej) |
| `--simulator-caches` | Czyść także cache symulatora iOS |
| `--even-if-running` | Czyść nawet gdy Xcode jest uruchomiony (domyślnie uruchomienie jest pomijane) |

Uwagi:
- Jeśli Mac śpi o zaplanowanej godzinie, zadanie uruchomi się po wybudzeniu; jeśli jest wyłączony, to uruchomienie zostanie pominięte.
- Wyjście jest dopisywane do `~/Library/Logs/mac-cleaner/scheduled.log`.
- Ponowne `install` zastępuje istniejący harmonogram. Przy instalacji przez Homebrew używana jest stała ścieżka `/opt/homebrew/bin/mac-cleaner`, więc aktualizacje nie psują harmonogramu.
- Ponieważ zaplanowane przebiegi usuwają bez pytania, `install` odrzuca cele ryzykowne lub zawierające dane użytkownika, np. `large-files`, `old-files`, `orphaned-prefs`, `old-downloads`, `ios-backups`, `mail`, `messages`, `xcode-archives`, `docker` i cele maszyn wirtualnych. `derived-data` to jedyny wyjątek oznaczony jako ryzykowny, bo Xcode odtwarza go samodzielnie. Harmonogram zainstalowany przez starszą wersję, który nadal zawiera takie cele, pomija je podczas przebiegu i odnotowuje to w logu; uruchom ponownie `install`, aby go zaktualizować.

## Licencja

MIT

## Zbudowano z pomocą

Ten projekt został zbudowany przy użyciu [Claude Code](https://claude.com/product/claude-code) i wtyczki [Get Shit Done](https://github.com/gsd-build/get-shit-done).
