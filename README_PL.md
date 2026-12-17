[English](README.md) | **Polski**

# LEXIS — Informatyka śledcza urządzeń mobilnych oparta na narzędziach LEAPP

LEXIS to platforma informatyki śledczej urządzeń mobilnych dla systemu Windows, oparta na **ALEAPP** (Android) i **iLEAPP** (iOS): od surowej ekstrakcji danych do kompletnej analizy i przenośnej sprawy, której integralność można zweryfikować.
LEAPP analizuje ekstrakcję i raportuje każdy artefakt oddzielnie. LEXIS łączy wyniki, umożliwiając wyszukiwanie, korelację i oznaczanie danych z różnych artefaktów i urządzeń. Oba narzędzia są zawarte w jednym przenośnym pliku EXE: można otworzyć istniejący raport LEAPP lub wczytać nową ekstrakcję, a LEXIS uruchomi właściwe narzędzie. Nie trzeba instalować Pythona ani dodatkowego oprogramowania.

W uzupełnieniu raportów LEAPP oferuje:
- **Uporządkowane artefakty LEAPP**: wszystkie artefakty z wyników LAVA, według kategorii i rodzaju danych (Wiadomości › SMS, Połączenia › Rejestr połączeń itd.), aplikacji lub aplikacji i konta (czaty, połączenia, kontakty, multimedia). Tabele są wczytywane podczas przewijania, obsługują filtry kolumn, wyszukiwanie `/regex/`, podgląd multimediów i eksport. Komórki zawierające JSON, XML, plist lub protobuf (dekodowane według rozpoznanego schematu) otwierają się w widoku drzewa.
- **Sprawy obejmujące wiele urządzeń**: wspólna oś czasu i mapa, współobecność, wspólne kontakty, wyszukiwanie na wielu urządzeniach.
- **Statystyki wszystkich rekordów**: uczestnicy komunikacji, pozycje i aktywność obliczane dla każdego wiersza każdego artefaktu, jednorazowo w tle i zapisywane wraz z raportem.
- **Łańcuch zdarzeń (COE)**: rekordy związane z okresem, rekordem, plikiem, wartością lub kontaktem, na osobnych torach, na jednym lub wielu urządzeniach, połączone według reguł z uzasadnieniem powiązań.
- **Czaty, poczta elektroniczna, oś czasu, mapa, galeria multimediów i dokumenty** w jednym oknie, ze wspólną składnią wyszukiwania.
- **Odzyskiwanie usuniętych wiadomości**: odzyskiwanie rekordów z baz komunikatorów (WAL i wolne strony) oraz odczyt kopii zapasowych WhatsApp tak jak w aplikacji (odszyfrowywanie jest funkcją [modułu zastrzeżonego](#reserved-modules-le)); odzyskane wiersze są oznaczane.
- **System plików ekstrakcji**: przeglądarka plików, czytnik SQLite z odzyskiwaniem rekordów z WAL i wolnych stron, czytnik plist, OCR offline, wyszukiwanie w treści plików oraz inwentaryzacja wszystkich magazynów danych ze wskazaniem modułów, które je odczytują.
- **Wskaźniki**: dopasowywanie wskaźników STIX2 i zestawów skrótów, ślady rootowania i jailbreaku, adresy kryptowalut i frazy odzyskiwania. Każde uruchomienie jest zachowywane i może być analizowane pod kątem anomalii przez AI.
- **Weryfikowalny eksport**: znaczniki i notatki, manifesty SHA-256, podpisane sprawy przenośne.
- **Analiza AI**: domyślnie wyłączona. Można podłączyć Ollama, LM Studio lub dowolny model zgodny z OpenAI, aby analizować, wyjaśniać, streszczać i tłumaczyć dane, odczytywać obrazy (OCR), transkrybować dźwięk i analizować wideo (klatki i ścieżka audio na wspólnej osi czasu). Każda odpowiedź wskazuje wykorzystane rekordy. AI może również odczytywać magazyny, których nie analizuje żaden moduł LEAPP, i na podstawie ustaleń zweryfikowanych przez specjalistę tworzyć nowy moduł LEAPP. Wbudowany serwer MCP umożliwia klientom MCP zadawanie zapytań dotyczących otwartej sprawy.

**Obsługiwane dane wejściowe**
- Istniejące foldery raportów LEAPP.
- Ekstrakcje systemu plików: rozpakowany folder, ZIP (także elementy skompresowane metodą Deflate64, np. w archiwach KAPE), TAR, TAR.GZ.
- Ekstrakcje z popularnych narzędzi informatyki śledczej innych producentów (UFD, GK), w tym zaawansowane ekstrakcje logiczne iPhone w ZIP i zaszyfrowane kopie zapasowe przechowywane w niektórych z nich.
- Kopie zapasowe iTunes/Finder, w tym zaszyfrowane kopie z iOS 10.2 i nowszych.
- Kopie zapasowe Android ADB (`.ab`), niezaszyfrowane; zabezpieczone hasłem są obsługiwane z [licencją LE](#reserved-modules-le).

Materiał dowodowy nie jest modyfikowany: bazy danych otwierane są z kopii tymczasowych, dzięki czemu pliki oryginalne zachowują swoje skróty. Znaczniki i notatki zapisywane są w pliku `_reader_tags.db` obok sprawy, a wyniki AI w `_reader_ai.db`.

> [!NOTE]
> *LEXIS jest aktywnie rozwijany. Plik [CHANGELOG.md](CHANGELOG.md) zawiera wykaz zmian w kolejnych wersjach.*
>
> *Szczegóły dotyczące logiki i architektury: https://g33kf.github.io/LEXIS/*

## Pobieranie

Pobierz `LEXIS-<version>-win-x64.exe` ze strony [Releases](../../releases). Znajdujący się obok plik `.sha256` zawiera sumę kontrolną do sprawdzenia pobranego pliku:

```powershell
Get-FileHash .\LEXIS-2.1.0-win-x64.exe -Algorithm SHA256
```

Wymagany jest Windows 10/11 x64. Wersja przenośna nie wymaga instalacji — plik EXE można uruchomić z dowolnego folderu. `LEXIS-<version>-win-x64-setup.exe` instaluje ten sam plik EXE dla bieżącego użytkownika, dodaje pozycję w menu Start i deinstalator.
`LEXIS-<version>-win-x64.zip` zawiera plik EXE, jego `.sha256`, prezentację PDF, informacje o wydaniu oraz CHANGELOG. Środowisko WebView2, już obecne w Windows 11, jest potrzebne jedynie do podglądu HTML i mapy.
Interfejs jest dostępny w językach angielskim, włoskim, niemieckim i francuskim (Ustawienia). W sekcji Ustawienia > Interfejs > Motyw można wybrać motyw klasyczny lub nowoczesny (jasny albo ciemny); zmiana następuje po ponownym uruchomieniu. Ustawienia > Interfejs > Rozmiar tekstu i Rozmiar ikon (100–200%) pozwalają powiększyć cały interfejs, łącznie z menu i podpowiedziami. Ikony rysowane wektorowo zachowują ostrość.

<a name="reserved-modules-le"></a>
### Moduły zastrzeżone (LE)

LEXIS jest jeden dla wszystkich — nie ma oddzielnej edycji LE. Moduły odszyfrowujące chronione magazyny danych aplikacji **nie są publikowane** ani w postaci kodu źródłowego, ani w postaci zabezpieczonych pakietów. Każda licencja LE zawiera je w formie zaszyfrowanej własnym kluczem i oznaczonej danymi posiadacza, umożliwiając ustalenie źródła ewentualnego wycieku klucza lub modułu. Odszyfrowywanie takich magazynów może podlegać przepisom dotyczącym obchodzenia zabezpieczeń (np. Tencent zwracał się do GitHub o usunięcie narzędzi odszyfrowujących bazy WeChat na podstawie 17 U.S.C. § 1201, a ALEAPP usunął swój moduł WeChat 2026-11-26). Funkcje te są dostępne wyłącznie na podstawie licencji LE udzielanej specjalistom legalnie pracującym z danymi:

| Kod | Obsługiwane odszyfrowywanie |
| --- | --- |
| `WCdec_LE` | WeChat dla Androida: zaszyfrowana baza `EnMicroMsg.db` |
| `WAdec_LE` | Lokalne kopie WhatsApp i WhatsApp Business (`crypt12`, `crypt14`, `crypt15`), z wykorzystaniem plików kluczy z ekstrakcji |
| `ABdec_LE` | Kopie Android ADB (`.ab`) zabezpieczone hasłem |
| `KSdec_LE` | AndroidX EncryptedSharedPreferences, z eksportem magazynu kluczy dostarczonym przez specjalistę |
| `LVdec_LE` | LOCKED Secret Calculator Vault: multimedia i indeks |
| `PVdec_LE` | Secret Calculator Photo Vault: multimedia, przy znanym kodzie PIN |
| `VUdec_LE` | Odblokowanie Photo Vault w czytniku: menu kontekstowe inwentarza sejfu › *Vault*, wyszukiwanie PIN (słownikowe, numeryczne) i odszyfrowanie multimediów; wyniki trafiają do plików pomocniczych LEXIS, nigdy do raportu LEAPP |

Bez licencji wszystkie pozostałe funkcje działają: otwierane są niezaszyfrowane magazyny (WeChat Moments, pliki kont, `EnMicroMsg.db` odszyfrowana przed ekstrakcją, niezaszyfrowane kopie `.ab`, WeChat dla iOS). Zastrzeżone artefakty zawierają wykaz danych z adnotacją „reserved module”, bez odszyfrowywania, a dziennik przetwarzania wskazuje moduły wymagające licencji.
**Licencja LE** to imienny plik `.lexislicense`, instalowany przez *Narzędzia › Wtyczki LE*. Wskazuje stan każdego modułu: odblokowany, zablokowany, wygasły lub przeznaczony dla innego klucza. Jest bezpłatna i po weryfikacji udostępniana organom ścigania, wymiarowi sprawiedliwości i jego biegłym, osobom wykonującym analizy na podstawie uprawnienia prawnego oraz prowadzącym badania z zakresu informatyki śledczej ([LICENSEE.md](LICENSE.md)). **Wnioski o licencję: [info@gk-forensics.com](mailto:info@gk-forensics.com), [gk-forensics.com](https://gk-forensics.com).**

## Funkcje czytnika uzupełniające LEAPP

### Sprawy i urządzenia
- **Sprawa dochodzeniowa** (`.lexiscase`): wiele urządzeń otwartych razem, nazwa, numer postępowania oraz etykieta i kolor każdego urządzenia. Można zmieniać ich nazwy i kolejność, przenosić je między sprawami lub usuwać. Raporty otwierane oddzielnie trafiają do domyślnej sprawy.
- **Podsumowanie sprawy** dla każdego urządzenia, w zakładkach (Przegląd, Urządzenie, Karty SIM, Właściciel i konta, Użytkownicy, Raport): urządzenie, wszystkie odnotowane karty SIM wraz z pierwszą i ostatnią datą, czyszczenia i konfiguracje, użytkownicy i profile Androida, ekstrakcja, zawartość użytkownika według rodzaju, artefakty zakończone błędem wraz z komunikatem i informacja, czy raport utworzył LEXIS, czy ALEAPP/iLEAPP. Zakładka **Właściciel** wskazuje wszystkie nazwy, numery, adresy i konta identyfikujące użytkownika.
- **Przegląd kont**: jeden wiersz na konto aplikacji lub usługi, połączony z artefaktów, w których zapisano konto; każda wartość wskazuje źródłowy artefakt i kolumnę.
- **Drzewo sprawy** z artefaktami pogrupowanymi według kategorii lub aplikacji w równoległym widoku. Tabele wczytują się podczas przewijania i mają menu kolumn, filtry `/regex/` oraz eksport CSV/JSON.
- **Komunikacja według aplikacji i konta**: jeden węzeł na aplikację, następnie jej konta z czatami (prywatne, grupowe, kanały, statusy; usunięte i odzyskane), połączeniami, kontaktami, multimediami i innymi danymi. Gdy numer konta nie został odnaleziony, wyświetlany jest powód. Lokalne kopie WhatsApp mają własne węzły — po jednym na kopię.
- **Dane według aplikacji**: każda aplikacja identyfikowana przez pakiet lub bundle ID, pogrupowana według pochodzenia (zainstalowana przez użytkownika, preinstalowana, systemowa, tylko ślady). Podsumowanie instalacji, użytkowania, pamięci, uprawnień i ruchu sieciowego ze źródłem każdej wartości, następnie dane użytkownika i techniczne, multimedia w folderach i węzeł *Pliki ekstrakcji* ograniczony do folderów tej aplikacji.

### Odczyt danych
- **Czaty** z dymkami wiadomości, cytowanymi i powiązanymi odpowiedziami, reakcjami, edycjami i usunięciami, multimediami bezpośrednio w rozmowie, udostępnionymi pozycjami, dopasowaniem uczestników do kontaktów, zdjęciami czatów i wyszukiwaniem w rozmowie. Czaty prywatne i grupowe są rozróżniane, a rozmowy dzielone według konta użytkownika, karty SIM lub kopii zapasowej. Odzyskane (usunięte) wiadomości mają oznaczenie sposobu odzyskania; wiadomości głosowe WeChat (SILK) można odtwarzać. Każdy czat można wyeksportować do stronicowanego raportu HTML w stylu WhatsApp lub Telegram.
- **Poczta elektroniczna**: tabele wiadomości ze wszystkich aplikacji (Gmail, K-9, FairEmail, Proton…) w jednej liście oraz według aplikacji i konta, z nadawcami, odbiorcami, folderami, załącznikami i treścią. Treść HTML wyświetlana jest bez skryptów i dostępu do sieci.
- **Oś czasu** tworzona ze wszystkich kolumn zawierających datę i czas, filtrowana według okresu i artefaktu.
- **Mapa** (Leaflet, wewnątrz LEXIS) wszystkich rekordów ze współrzędnymi, opcjonalnie filtrowanych według zadeklarowanej dokładności, z trasami, zdjęciami z danego miejsca, strefami zainteresowania, wizytami oraz pierwszym i ostatnim czasem. Mapy działają offline po pobraniu krajów lub obszarów. Rekord z początkiem i końcem jest rysowany jako podróż; szacowana trasa drogowa jest obliczana lokalnie i oznaczana jako oszacowanie, a nie rzeczywiście przebyta droga. Funkcja **Pobierz adres** najpierw ustala adres offline, a online dopiero po potwierdzeniu.
- **Galeria multimediów** z ekstrakcji, ze wszystkimi wiadomościami, w których dany plik został wysłany lub odebrany (również kopiami o identycznej zawartości), danymi EXIF, filtrami według aplikacji, kierunku i daty oraz kolorowymi znacznikami. Każda aplikacja ma własną galerię. **Przeglądarka multimediów** powiększa obrazy, odtwarza wideo i audio oraz otwiera PDF w izolowanej przeglądarce.
- **Dokumenty**: wszystkie pliki PDF, Office, OpenDocument, RTF i iWork z ekstrakcji w jednej liście, rozpoznawane według pierwszych bajtów, ze wskazaniem artefaktów, które je odczytują; dla PDF widoczna jest pierwsza strona.
- **Statystyki**: aktywność użytkownika według dnia tygodnia i godziny, dni największej aktywności, najczęstsi uczestnicy komunikacji, kontakty, aplikacje i miejsca.
- Panel **Szczegóły** z zakładkami: skalowalny podgląd, wszystkie osadzone metadane pliku multimedialnego, źródło rekordu na urządzeniu wraz z czasami pliku, liczby interpretowane jako daty według 11 popularnych epok czasowych, odczytany tekst pliku oraz analizy AI elementu.
- **Wyszukiwanie**: wspólna składnia dla wyszukiwania, filtrów, osi czasu i czatów (`a b`, `a | b`, `-a`, dokładna fraza, `/regex/`), dla jednego urządzenia lub wielu, z usuwalną historią zapytań. Wyniki w tabeli filtrowanej według każdej kolumny. Wyszukiwana jest też treść plików ekstrakcji (PDF, Office, każdy wiersz każdej tabeli SQLite, plist, tekst) oraz wyniki AI. Wskazywane są wszystkie pliki, których nie udało się przeczytać w całości. Listy słów kluczowych można wczytywać z pliku w dowolnym języku.

### Łańcuch zdarzeń (COE)
- Rekordy wokół punktu odniesienia (okresu, wprowadzonej daty i godziny, rekordu, pliku, wartości, numeru lub konta, jednego lub wielu podmiotów, aplikacji, miejsca), na czterech torach, na jednym lub kilku urządzeniach sprawy.
- Zdarzenia łączone są według stałych reguł, podających uzasadnienie: wiadomość wysłana na jednym telefonie i odebrana na drugim w granicach tolerancji zegarów; dopasowanie skróconego odzyskanego tekstu do pełnego; pierwsza komunikacja ze wspólnym kontaktem (wskazywana jako informacja, która sama nie stanowi dowodu).
- Każda komunikacja wskazuje aplikację, także gdy konto lub uczestnik jest niezidentyfikowany. Kopie tej samej wiadomości lub połączenia stanowią jedno zdarzenie. Oznaczenia kraju (kod kraju w rejestrze połączeń, SMS roamingowy operatora, kod kraju sieci mobilnej) przedstawiane są jako kraj sieci, nie miejsce pobytu użytkownika. Zbiorcze statystyki są grupowane, aby nie zasłaniać działań użytkownika.
- COE pliku śledzi jego nazwy, pliki o identycznej zawartości na wszystkich urządzeniach oraz odwołania do nich na każdym urządzeniu; COE elementu wyszukuje go we wszystkich artefaktach wszystkich urządzeń.
- COE jest zachowywany w postaci, w której został zbudowany. Przy ponownym otwarciu pokazuje zebrane zdarzenia i informuje o późniejszych zmianach raportu. *Przebuduj* tworzy nową wersję, nigdy automatycznie. *Usuń* usuwa COE wraz z wersjami, zapisanymi zdarzeniami i odpowiedziami AI.
- Opcjonalna AI: *Wyjaśnij* (opis według stałych nagłówków), *Przejrzyj* (istotne i nieistotne zdarzenia, każde ze wskazaniem źródła), *Zapytaj* (odpowiedź, dowody, ograniczenia — każde ze źródłami); propozycje reorganizacji są stosowane wyłącznie za zgodą specjalisty. COE zbyt duży na jedno zapytanie odczytywany jest w przedziałach czasu, następnie podsumowywany (tryby *Szybki*, domyślny, *Dokładny* lub *Ciągły*). COE wielu urządzeń zachowuje ich zdarzenia oddzielnie. Ponowienie tego samego zadania na tych samych zdarzeniach, w tym samym trybie i modelu, otwiera zapisaną odpowiedź, z możliwością *Uruchom ponownie*. Czas zapytania szacowany jest z ostatnich odpowiedzi modelu. Czasy skopiowane w odpowiedzi ze zdarzeń lub pytania nie są oznaczane jako błędne. Każda zmiana tworzy nową wersję; wersje można porównywać. Widok **Historia** pokazuje osoby, kolejne etapy i potwierdzające je dane techniczne.
- Eksport do HTML i PNG z SHA-256.

### Analiza wielu urządzeń
- **Wspólna oś czasu** i **wspólna mapa** wybranych urządzeń.
- **Współobecność**: miejsca i czasy, w których co najmniej dwa urządzenia znajdowały się razem.
- **Wspólne kontakty**: numery i konta występujące na urządzeniach, z kontaktów, połączeń i wiadomości, dopasowywane z kodem kraju lub bez niego.
- **Łańcuch zdarzeń** obejmujący kilka urządzeń sprawy (opis powyżej).

### Ekstrakcja danych
- **Pliki ekstrakcji**: przeglądarka plików według ścieżek urządzenia. Typy plików rozpoznawane są na podstawie sygnatur bajtowych. Można przeglądać wnętrze archiwów, także zagnieżdżonych. JSON, XML i HTML wyświetlane są w sformatowanej postaci; dostępne są widoki szesnastkowy, tekstowy i miniatury. Można wyszukiwać zawartość plików, sprawdzać, które pliki odczytują artefakty, oraz je **oznaczać**.
- **Inwentaryzacja wszystkich magazynów danych**: przy otwarciu sprawy i zakończeniu każdego przetwarzania magazyny ekstrakcji (baza danych, plist, XML, JSON, LevelDB…) są klasyfikowane jako przetworzone przez moduł, odczytane przez moduł bez rekordów lub nieodczytane przez żaden moduł. Przegląd urządzenia podaje skróconą inwentaryzację z odnośnikiem do *Analizy nieprzetworzonych danych*.
- **Czytnik SQLite**: każdy plik SQLite otwierany jest z kopii tymczasowej wraz z plikami `-wal`, `-shm` i `-journal`. Wyświetla tabele, widoki, indeksy i schemat, rekordy odzyskane z WAL i wolnych stron oraz zapisane zapytania, jeśli istnieją odpowiednie tabele.
- **Czytnik plist**: XML i binarne plist w widoku drzewa oraz archiwa NSKeyedArchiver rozwiązane do postaci obiektów.
- **OCR offline**: obrazy i skanowane PDF odczytywane przez Tesseract (dołączony do LEXIS) lub mechanizm OCR Windows. Tekst trafia do wyszukiwarki.
- **Manifest zawartości**: SHA-256 każdego pliku i jeden skrót główny całej ekstrakcji. Skrót główny jest identyczny dla folderu i odpowiadającego mu ZIP.
- **Czasy i skróty plików**: czasy zapisane w ekstrakcji dla każdego pliku odczytanego przez moduły są zachowywane w raporcie; obliczanie skrótów jest opcjonalne (MD5, SHA-1 lub SHA-256).
- **Eksport źródła danych**: zweryfikowane kopie plików źródłowych artefaktu z `SHA256SUMS.txt` i `PROVENANCE.txt`.
- **Odblokowanie Photo Vault** (moduł zastrzeżony `VUdec_LE`, licencja LE): menu kontekstowe inwentarza Secret Calculator Photo Vault › *Vault* umożliwia wyszukiwanie PIN (słownikowe, numeryczne) i odszyfrowanie multimediów; wyniki trafiają do plików pomocniczych LEXIS obok sprawy, nigdy do raportu LEAPP. Bez licencji akcja nie jest dostępna.
- Plik pozyskania danych (`.ufd`) znajdujący się obok ekstrakcji jest odczytywany pod kątem informacji o urządzeniu, ekstrakcji i skrótach.

### Wskaźniki (IOC)
- Pliki wskaźników STIX2 i zestawy skrótów MD5/SHA-1/SHA-256, porównywane z każdą komórką tekstową i listą plików ekstrakcji. Nierozpoznane wzorce są zliczane i wskazywane.
- Ślady rootowania i jailbreaku, w tym aktualnych narzędzi (moduły Magisk, KernelSU, APatch, LSPosed, Dopamine, checkra1n…). Osłabione ustawienia zabezpieczeń (odblokowany bootloader, stan verified boot, kompilacje z debugowaniem, urzędy certyfikacji użytkownika, profile konfiguracyjne), wiek poprawki zabezpieczeń, role aplikacji z podwyższonymi uprawnieniami, administratorzy urządzenia, globalny serwer proxy, aplikacje instalowane spoza sklepu.
- Adresy kryptowalut i frazy odzyskiwania BIP-39 raportowane tylko po pozytywnej weryfikacji sumy kontrolnej. Rodzaje adresów: Bitcoin (segwit sprawdzany według wersji witness), Litecoin, Dogecoin, Tron, Ethereum (EIP-55) i Monero. Portfele według pakietu, bundle ID, rozszerzenia przeglądarki i pliku portfela.
- Oznaczanie według reguł słów kluczowych lub regex.
- Każde uruchomienie zachowywane jest wraz z czasem, wersją LEXIS i SHA-256 danych wejściowych, bez późniejszych zmian; jeden wiersz na funkcję. Opcja „Run shown” ponownie pokazuje wcześniejsze uruchomienie.
- Anomalie (AI): elementy wyróżniające się w uruchomieniu, ze wskazaniem rekordu, kolumny i wartości; ustalenie bez rekordu oznaczane jest jako BRAK ŹRÓDŁA (NO SOURCE), a odwołujące się do wartości, której rekord nie zawiera — jako NIE ZNALEZIONO WARTOŚCI (VALUE NOT FOUND).

### Znaczniki, notatki i eksport
- **Znaczniki i notatki** dotyczące rekordów, czatów, multimediów i plików ekstrakcji, z kolorami i skrótami klawiszowymi. **Oznaczone elementy** zawierają ich kompletną listę z operacjami na wielu wierszach jednocześnie.
- **Stan analizy**: eksport i import znaczników i notatek, przenoszonych do nowego przetwarzania na podstawie skrótów.
- **Dziennik eksportu**: wszystkie eksporty sesji z czasem, urządzeniem źródłowym i lokalizacją docelową. Dziennik można zapisać jako CSV.
- **Sprawa przenośna**: ZIP zawierający sprawę, z czytnikiem obok. Może zawierać:
  - pliki źródłowe uwzględnionych artefaktów lub wszystkie pliki odczytane podczas przetwarzania;
  - oznaczone pliki ekstrakcji.
  Każdy plik jest weryfikowany przez SHA-256 względem kopii utworzonej przez LEAPP. `SHA256SUMS.txt` podpisywany jest kluczem ECDSA P-256 specjalisty, przechowywanym w magazynie kluczy Windows. Funkcja **Weryfikuj pakiet** sprawdza otrzymaną sprawę przenośną.

### AI (opcjonalna, z preferencją przetwarzania lokalnego)
- Wyłączona do czasu skonfigurowania serwera modeli. Domyślne opcje to **Ollama** i **LM Studio**; można dodać dowolny punkt końcowy zgodny z OpenAI, z kluczami API zabezpieczonymi przez DPAPI (serwer zdalny wyłącznie przez HTTPS). **Claude CLI** również może pełnić funkcję serwera modelu.
- Dla zaznaczonych rekordów, czatów lub multimediów: streszczanie, tłumaczenie, wyjaśnianie, opisywanie obrazów z OCR i kompletna analiza wybranych kategorii danych według określonego celu. Każda odpowiedź wskazuje wykorzystane rekordy. Zapytanie zbyt duże dla modelu jest dzielone na części stosownie do rozmiaru załadowanego kontekstu; odpowiedzi nie są pozostawiane niekompletne.
- Funkcja **Wyjaśnij** dla rekordu opisuje jego znaczenie i każdą zawartą w nim wartość.
- **Analiza wideo**: klatki pobierane co N% czasu trwania lub co N sekund, opisywane przez model wizyjny, oraz transkrypcja ścieżki audio na wspólnej osi czasu, ze skrótem SHA-256 każdej wysłanej klatki.
- **Pseudonimizacja** danych przekazywanych do każdego serwera, Claude CLI i MCP; obrazy, klatki i nagrania głosowe są najpierw wskazywane i wymagają potwierdzenia. Tłumaczenia zachowywane są przy rekordach; wynik można wyeksportować do HTML, Word lub PDF z ponumerowanymi źródłami.
- Specjalista może skorygować lub wykluczyć dowolną analizę AI; oryginalny tekst modelu pozostaje zachowany, nic nie jest usuwane.
- **Analiza nieprzetworzonych danych według aplikacji**: aplikacje z inwentaryzacji wraz z magazynami, których żaden moduł nie odczytuje. AI tworzy schemat odczytu każdego magazynu (czym jest aplikacja i magazyn, kategoria każdej tabeli, dekoder każdej kolumny BLOB) i proponuje połączenia tabel aplikacji. LEXIS weryfikuje każdą nazwę względem schematu, ocenia każde połączenie na wszystkich wierszach i stosuje wyłącznie połączenia osiągające próg ustalony przez specjalistę, z opcjami **Zatwierdź** i **Odrzuć**. Dla magazynu już odczytywanego przez moduł opcja **Pogłęb analizę z AI** dotyczy tylko danych pomijanych przez moduł.
- **Widok AI już odczytanej aplikacji**: z sekcji *Dane według aplikacji* artefakty danej aplikacji przekazywane są do AI jako fakty zapisane w kolumnach. LEXIS sprawdza zaproponowany widok, odczytuje każdy wiersz i wyświetla go w sekcji *Analiza AI*, wiążąc każdy wiersz z jego źródłowym wierszem raportu. Jednocześnie wykonywana jest jedna analiza AI. **Zatrzymaj** na pasku stanu przerywa analizę, a zapisane już wyniki pozostają w sprawie. Aplikacja przekraczająca rozmiar kontekstu modelu jest analizowana w kilku zapytaniach, bez ucinania danych.
- **Sprawdź, czy wygenerowano przez AI** (obrazy): menu kontekstowe obrazów w galerii, miniatur artefaktu lub czatu. LEXIS odczytuje wskaźniki samego pliku bez modelu: poświadczenia zawartości C2PA, typ źródła cyfrowego IPTC, parametry generowania w tekście PNG, nazwę generatora lub aplikacji do edycji AI w EXIF/XMP, historię edycji, daty i rozmiary. Dwie oceny — wygenerowania i edycji — od braku do bardzo wysokiej, nigdy w procentach. Przy aktywnej AI model wizyjny wydaje dodatkową opinię o obrazie i jego wskaźnikach w maksymalnie jednym kroku. Znacznik miniatury pokazuje wynik, a Szczegóły wymieniają wszystkie wskaźniki. Plik HEIC wyświetlany jako JPEG jest sprawdzany na podstawie pliku z urządzenia. Jest to pomoc w ocenie, nie ustalenie dowodowe.
- **Moduł LEAPP ze zweryfikowanych schematów odczytu**: LEXIS tworzy moduł ALEAPP lub iLEAPP dla magazynów SQLite aplikacji oraz jego test, uruchamia go z LEAPP na tej samej ekstrakcji, porównuje każdy wiersz z odczytem LEXIS i instaluje moduł tylko wtedy, gdy wszystkie wiersze są zgodne. **Importuj moduł…** sprawdza importy modułu i wczytuje go samodzielnie przed instalacją.
- Transkrypcja audio przy użyciu **whisper.cpp** na tym komputerze, konfigurowana w ustawieniach AI (każdy plik zachowywany jest tylko przy zgodności SHA-256 z opublikowaną wartością). Opus, AMR, M4A i MP3 konwertowane są przez FFmpeg dołączony do LEXIS.
- **Serwer MCP** wewnątrz uruchomionego LEXIS: LM Studio, Claude Desktop lub dowolny klient MCP może za jego pośrednictwem odczytywać otwartą sprawę, w tym czaty.

## Moduły dodane do ALEAPP i iLEAPP

Oba narzędzia są dołączone w katalogach `ALEAPP/` i `ILEAPP/`:

| Dołączona kopia | Repozytorium źródłowe | Wersja bazowa |
| --- | --- | --- |
| `ALEAPP/` | [abrignoni/ALEAPP](https://github.com/abrignoni/ALEAPP) | commit `f8912f91` (2026-12-16) |
| `ILEAPP/` | [abrignoni/iLEAPP](https://github.com/abrignoni/iLEAPP) | commit `d7993962` (2026-12-16) |

Publiczny kod pozostaje niezmieniony. Moduły LEXIS znajdują się w `scripts/lexis_artifacts/` i są wczytywane po oryginalnych artefaktach narzędzia:
- artefakt LEXIS o kluczu publicznego artefaktu zastępuje go; jeśli zakończy się błędem, uruchamiany jest moduł publiczny, dzięki czemu nic nie jest raportowane dwukrotnie, a LEXIS nigdy nie dostarcza mniej niż LEAPP;
- rozszerzenie wczytuje aktualny moduł publiczny, stosuje jego `patches/<name>.diff` w pamięci i publikuje wynik pod tymi samymi kluczami; jeśli poprawki nie można już zastosować, wykonywany jest moduł publiczny, a raport o tym informuje. Kolumny projektu źródłowego zachowują jego wartości, odczyty LEXIS trafiają do dodatkowych kolumn, a rozszerzenie nigdy nie zwraca mniej wierszy niż moduł publiczny;
- moduł LEXIS, którego dane są już w całości odczytywane przez projekt źródłowy, zostaje wycofany i uruchamiany jest moduł publiczny;
- nieliczne zmiany w głównych plikach narzędzi przechowywane są jako osobne pliki diff dla każdego pliku w `lexis_patches/`, stosowane do każdej nowej kopii źródłowej, nigdy wymuszane.

Pole `notes` każdego modułu opisuje, co zweryfikowano na rzeczywistych danych, a co jedynie na plikach syntetycznych. Moduły LEXIS wraz z rozszerzeniami podlegają licencji LEXIS ([LICENSE.md](LICENSE.md)); moduły ALEAPP i iLEAPP oraz fragmenty ich kodu powielane przez moduły LEXIS zachowują licencję oficjalnych repozytoriów (obecnie MIT, patrz [NOTICE](NOTICE)). Moduły oznaczone poniżej jako *zastrzeżone* odszyfrowują dane wyłącznie z licencją LE.

### ALEAPP

| Moduł | Artefakty |
| --- | --- |
| `LEXIS_WhatsApp.py` (zastępuje `WhatsApp.py`, `whatsAppBusiness.py` i `whatsAppExtended.py`, z `patches/WhatsApp.diff`) | WhatsApp i WhatsApp Business, według aplikacji i użytkownika Androida, z ID konta i aplikacją · Wiadomości z odpowiedziami, reakcjami i zdarzeniami systemowymi · Kontakty · Rejestry połączeń · Szczegóły grup · Kanały · Wizytówki kontaktów · Multimedia jednokrotnego wyświetlenia · Mapa LID · Kopie zapasowe WhatsApp (`msgstore*.db.crypt12/14/15`, odszyfrowywane plikami kluczy z ekstrakcji przez moduł zastrzeżony `WAdec_LE`; bez licencji LE wymieniane jako nieodszyfrowane), każda odczytywana przez wszystkie artefakty `msgstore.db` · Identyfikacja kont · Zdjęcia profilowe · Odzyskane czaty · Odzyskane rekordy bez przypisania |
| `LEXIS_Carved.py`, `sqlite_carver.py`, `lexis_carving.py` | Usunięte rekordy komunikatorów odzyskiwane z SQLite (wersje stron, WAL, wolna przestrzeń), w tych samych tabelach i czatach z kolumnami odzyskiwania · `<App> - Unattributed Carved Records` — odzyskane rekordy bez przypisania |
| `LEXIS_WeChatMultiAccount.py`, `base/weChat.py` (usunięty z projektu źródłowego, zachowany w całości; odszyfrowanie `EnMicroMsg.db` wykonuje moduł zastrzeżony `WCdec_LE`, patrz [Moduły zastrzeżone](#reserved-modules-le)) | WeChat — wiadomości · kontakty · rozmowy · konto · połączenia · przelewy i czerwone koperty · udostępnione lokalizacje · Moments · polubienia i komentarze Moments · członkowie grup; wszystkie konta urządzenia, ID/nazwa konta dla każdej wiadomości · odzyskane czaty · odzyskane rekordy bez przypisania |
| `LEXIS_Signal.py` (rozszerza `signalAndroid.py`) | Signal — wiadomości: dodano stan rekordu, czas edycji i historię edycji · wiadomości, połączenia, grupy, kontakty i załączniki: osoby identyfikowane w kolejności stosowanej przez Signal (najpierw nazwa kontaktu), kontakty dodatkowo z nazwą profilu · edycje wiadomości · relacje |
| `LEXIS_Session.py` (rozszerza `sessionMessages.py`) | Session — wiadomości: dodano plik źródłowy |
| `LEXIS_Threema.py` (rozszerza `Threema.py`) | Threema — wiadomości: dodano informację o modyfikacji · kontakty: stan ID · grupy i listy dystrybucyjne · wiadomości list dystrybucyjnych |
| `base/FacebookMessenger.py` (odczytywany przez `LEXIS_Carved.py`) | Facebook Messenger — czaty: dodano typ czatu |
| `patches/instagram.diff` (rozszerza `instagram.py`, odczytywany przez `LEXIS_Carved.py`), `LEXIS_InstagramThreadsApp.py` | Instagram — wiadomości bezpośrednie: ID konta, typ czatu, kontekst, tekst JSON przy pustej kolumnie tekstowej oraz udostępniony tytuł, tekst, link i podgląd; publiczne artefakty odczytują również Threads from Instagram · Threads from Instagram — konto |
| `LEXIS_SmsViews.py`, `wrapped/recoveredSms.py`, `recoveredCalls.py`, `lexis_sms_sim.py`, `LEXIS_SimInfo.py` (rozszerza `siminfo.py`), `LEXIS_SmsMmsBackup.py` (rozszerza `smsmmsBackup.py`) | Wiadomości SMS i rejestry połączeń — odzyskane rekordy, SMS również jako czaty · SMS i MMS według karty SIM · siminfo: MCC i MNC ze starszych kolumn całkowitoliczbowych · kopie SMS i MMS: również plik kopii w folderze mirror (lustro Magisk), jeśli jest jedyną kopią |
| `LEXIS_AirtagAndroid.py` (rozszerza `airtagAndroid.py`) | Skanowania AirTag w Androidzie: rekordy odzyskiwane z dziennika WAL |
| `LEXIS_RecoveryApps.py` (rozszerza `recoveryApps.py`) | Aplikacje odzyskujące wiadomości — przechwycone wiadomości: również 18 aplikacji typu „odzyskaj usunięte wiadomości” i dzienników powiadomień bez opublikowanego schematu, odczytywanych heurystycznie i odpowiednio oznaczanych |
| `LEXIS_AccountsCe.py` (rozszerza `accounts_ce.py`), `LEXIS_Wellbeing.py` (rozszerza `wellbeing.py`) | Dodatkowe dane konta: tabela extras bez jednej z kolumn jest odczytywana bez błędu · Cyfrowa równowaga — ustawienia aplikacji: wszystkie pakiety z `app_config`, również bez limitu czasu, ostrzeżenia lub zawieszenia |
| `LEXIS_ChatGPT.py` (rozszerza `chatgpt.py`), `LEXIS_ChatGPT2.py` (rozszerza `chatgpt2.py`) | ChatGPT — multimedia w pamięci podręcznej: również PDF, dokumenty biurowe, audio i wideo · rozmowy: wiadomości nienależące do żadnego fragmentu, starszy układ, rozmowy bez zapisanych wiadomości, załączniki i ich nazwy |
| `LEXIS_ChromeShortcuts.py` (rozszerza `chromeShortcuts.py`), `LEXIS_chromeAccounts.py` (rozszerza `chromeAccounts.py`), `LEXIS_HeyTapBrowser.py` (rozszerza `androidBrowser.py`) | Chromium — skróty Omnibox i konta Chrome: również Samsung Internet, Opera i Android System WebView · przeglądarka Android — historia, zakładki i wyszukiwane hasła: typ historii, źródło iflow i nadrzędna zakładka; odzyskiwanie usuniętych rekordów · HeyTap Browser — historia szybkiego wyszukiwania |
| `LEXIS_Gmail.py` (rozszerza `gmailEmails.py`), `LEXIS_HonorEmail.py` (rozszerza `androidEmail.py`), `LEXIS_GoogleMapsGmm.py` (rozszerza `googleMapsGmm.py`), `LEXIS_FirebaseInstallations.py` (rozszerza `firebaseInstallations.py`) | Gmail — poczta aplikacji: folder, stan odczytu, wszyscy odbiorcy To, adresy pola 3 i plik źródłowy · Android Email — wiadomości: czas serwera, fragment treści i szczegóły załączników; odzyskiwanie usuniętych rekordów · HONOR Email — konta (informacja o zapisaniu hasła, nigdy jego wartość) · Google Maps — trasy: punkty pośrednie, kopie, ID wierszy, odczyt URL i plik źródłowy · Firebase Installations: token uwierzytelniania, token odświeżania i plik źródłowy |
| `LEXIS_AllTrails.py` (rozszerza `allTrails.py`), `LEXIS_Skout.py`, `LEXIS_TextNow.py` (rozszerza `textnow.py`) | AllTrails: publiczne artefakty także w układach bez niektórych kolumn, według użytkownika Androida, odzyskiwanie rekordów · punkty mapy i śladu · recenzje · zapisane listy · udostępnianie bezpieczeństwa Lifeline · wiadomości Lifeline · pozycje z dziennika · sesje aplikacji · preferencje · Skout — wiadomości i użytkownicy: odzyskiwanie rekordów · Text Now — rejestry połączeń, wiadomości, kontakty i pliki rozmów: dodatkowe zapisane kolumny, odzyskiwanie rekordów · rozmowy · członkowie grup · zablokowane kontakty · identyfikacja rozmówcy |
| `LEXIS_SkypeS4l.py`, `LEXIS_Venmo.py` (rozszerza `venmo.py`), `LEXIS_CoverMe.py` (rozszerza `coverMe.py`), `LEXIS_PrivateSmsBox.py` (rozszerza `privateSmsBox.py`) | Magazyn Skype s4l (konto, wiadomości, rejestr połączeń, rozmowy, książka adresowa, profile) · Venmo: zapisane kolumny i plik źródłowy, odzyskiwanie rekordów · wyszukiwania transakcji · CoverMe: publiczne artefakty z zapisanymi kolumnami i plikiem źródłowym, odzyskiwanie rekordów · logowania do sejfu, nieudane logowania, hasła sejfu, ustawienia konta i ochrony, preferencje ochrony, powiadomienia sekretarza · Private SMS Box — wiadomości, rejestr połączeń i kontakty: plik źródłowy i odzyskiwanie rekordów |
| `LEXIS_CalculatorPlusVault.py` (rozszerza `calculatorPlusVault.py`), `LEXIS_LockedSecretCalculatorVault.py`, `LEXIS_SecretCalculatorPhotoVault.py` (rozszerza `secretCalculatorPhotoVault.py`) | Calculator+ — ukryte zdjęcia i PIN sejfu: dodano odszyfrowane kopie, folder sejfu i plik PIN starszych wersji · ukryte filmy · Locked Secret Calculator Vault — ukryte multimedia i tabele indeksu (zastrzeżony moduł `LVdec_LE`) · Secret Calculator Photo Vault — inwentarz plików z kolumnami sejfu · klucz sejfu · odblokowanie na żądanie (zastrzeżone moduły `PVdec_LE` oraz `VUdec_LE` w czytniku); bez licencji LE wymieniane z adnotacją „reserved module” |
| `LEXIS_ColorOSCalculator.py` (rozszerza `googleCalculator.py`), `LEXIS_ColorOSFileManager.py` (rozszerza `colorOSFileManager.py`), `LEXIS_ColorOSGallery.py` (rozszerza `colorOSGallery.py`), `LEXIS_OplusDocumentsReader.py` (rozszerza `oplusDocumentsReader.py`) | Kalkulator — historia: zapisane bajty, także kalkulator ColorOS · ColorOS File Manager, ColorOS Gallery i OPPO Documents: plik źródłowy i odzyskiwanie rekordów · menedżer plików — dziennik gromadzenia danych prywatnych · galeria — historia wyszukiwania · OPPO Documents — kosz |
| `LEXIS_HonorLogServiceEvents.py`, `LEXIS_HonorMediaLibrary.py` (rozszerza `honorMediaLibrary.py`), `LEXIS_HonorVideoEditor.py` | HONOR — zdarzenia HiView i ich podsumowanie · biblioteka multimediów (galeria): pakiet i nazwa aplikacji usuwającej, ID wiersza, odzyskiwanie rekordów · interakcje ze zdjęciami w galerii: ID wiersza · projekty edytora wideo |
| `LEXIS_GoogleWalletTapAndPay.py` (rozszerza `googleWalletTapAndPay.py`) | Portfel Google (metody płatności, karty, transakcje i płatności zbliżeniowe, przechowywane środki, Smart Tap, przepustki): plik źródłowy i odzyskiwanie rekordów |
| `LEXIS_BluetoothStores.py`, `LEXIS_bluetoothGatt.py` (rozszerza `bluetoothGatt.py`), `LEXIS_QcrilRadio.py` (rozszerza `qcrilRadio.py`), `LEXIS_NetworkPolicy.py` (rozszerza `networkPolicy.py`), `LEXIS_WifiSupplicant.py` (rozszerza `wifiSupplicant.py`) | Kopia konfiguracji Bluetooth — urządzenia · pamięć podręczna Bluetooth GATT — atrybuty · Qualcomm RIL — wyjątki MBN ICCID i IMSI, rodzaje i właściwości operatorów · zasady sieciowe — wpisy listy dozwolonych i plany abonamentowe, publiczne artefakty z dodatkowymi polami · Wi-Fi Direct — tożsamość urządzenia ze wszystkimi ustawieniami globalnymi · Wi-Fi Supplicant — sieci |
| `LEXIS_Keystore2.py`, `android_keystore.py`, `encryptedSharedPreferences.py`, `LEXIS_Magisk.py` (rozszerza `magiskDaemon.py`), `LEXIS_DeviceAdmins.py` (rozszerza `deviceAdmins.py`) | Wpisy kluczy Keystore i starszy magazyn Keystore z odzyskanymi rekordami (bez odczytywania materiału kluczowego) · Encrypted Shared Preferences, odszyfrowywane kluczami z eksportu Keystore dostarczonego przez specjalistę (moduł zastrzeżony `KSdec_LE`) · Magisk: plik źródłowy każdego artefaktu i odzyskiwanie usuniętych rekordów `magisk.db` · administratorzy urządzenia: również właściciel urządzenia i właściciele profili |
| `android_backup.py`, `androidBackupApps.py`, `LEXIS_BackupManager.py` (rozszerza `backupManager.py`) | Wejście `-t ab`: odczyt kopii ADB według formatu AOSP, zabezpieczonych hasłem z modułem zastrzeżonym `ABdec_LE` · kopia Android — aplikacje · menedżer kopii zapasowych |
| `LEXIS_BootBuildRecords.py`, `LEXIS_DeviceUsageLogcat.py`, `LEXIS_PackageManagerLogs.py`, `LEXIS_PackageUsageLists.py`, `LEXIS_PreRebootDumps.py`, `LEXIS_ProcessExitInfo.py`, `LEXIS_SyncStatus.py`, `LEXIS_UpdateEngine.py` (wszystkie poza pierwszym rozszerzają moduł publiczny) | Rekordy kompilacji rozruchowej — ostatni nagłówek · użycie urządzenia: również dzienniki raportów błędów · dzienniki menedżera pakietów · użycie pakietów, dynamiczne ładowanie kodu i statystyki dysku · zrzut sprzed restartu — pliki, sesje instalacji i wycofania · informacje o zakończeniu procesów — nieznane pola · statystyki synchronizacji — dni · mechanizm aktualizacji |
| `LEXIS_AppOpsHistoryXml.py` (rozszerza `appOpsHistoryXml.py`), `LEXIS_PersistentProp.py` (rozszerza `persistentProp.py`) | Historia operacji aplikacji (XML): układ Androida 10 i nazwy operacji · trwałe właściwości: magazyn większy niż limit odczytu 16 MiB wymieniany jest w dzienniku uruchomienia |
| `LEXIS_WePlanSdk.py`, `LEXIS_SamsungSecureWifi.py`, `LEXIS_SamsungFindMyMobileScans.py` | WePlan SDK — lokalizacje i komórki sieci · WePlan SDK — zeskanowane sieci Wi-Fi · Samsung Secure Wi-Fi — zdarzenia systemowe · Samsung Find My Mobile — zeskanowane urządzenia |

### iLEAPP

| Moduł | Artefakty |
| --- | --- |
| `LEXIS_WhatsApp.py` (rozszerzony) | WhatsApp i WhatsApp Business odczytywane według kontenera grupy aplikacji, z własnym JID i nazwą konta · wiadomości z odpowiedziami, reakcjami, wynikami połączeń i zdarzeniami systemowymi · historia połączeń · kontakty · reakcje na wiadomości, zestawienia reakcji kanałów, zdarzenia grup i zmiany członkostwa · identyfikacja kont · zdjęcia profilowe · odzyskane czaty · odzyskane rekordy bez przypisania · wpisy indeksu wyszukiwania nieobecne w ChatStorage · ostatnio wyszukiwane czaty · powiązania wiadomości nadrzędnych · profile firmowe |
| `LEXIS_WeChat.py` (rozszerzony), `sqlite_carver.py` | WeChat — wiadomości: plik źródłowy, widok rozmowy i odzyskane usunięte wiersze z historią edycji · pliki multimedialne: plik takiego wiersza oznaczony jako usunięty · Moments: plik źródłowy · odzyskane wiadomości (starsze wersje stron, wolna przestrzeń, indeks wyszukiwania) |
| `LEXIS_Carved.py` (rozszerzony), `lexis_carving.py`, `base/sms.py` | Odzyskane usunięte rekordy SQLite z Telegram, SMS i iMessage, TikTok, Facebook Messenger, Google Chat i Voice, Proton Mail, Microsoft Teams i innych komunikatorów, w tych samych tabelach i czatach · `<App> - Unattributed Carved Records` · SMS i iMessage — odzyskane czaty · wiadomości Telegram z ID użytkownika konta, nazwą, nazwą użytkownika, telefonem, typem czatu i podglądem zapisanym w wiadomości, gdy multimedia nie występują w ekstrakcji · SMS z typem czatu |
| `LEXIS_Keychain.py` (rozszerzony) | Metadane rekordów Keychain: etykieta, opis i dane |
| `LEXIS_ChatGPT.py` (rozszerzony) | ChatGPT — metadane rozmów: widok rozmowy grupuje pliki jednego ID rozmowy |
| `LEXIS_MapsSync.py` (rozszerzony), `LEXIS_CalendarAll.py` (rozszerzony) | Maps Sync: informacja o nieprawidłowej pozycji podróży · zdarzenia kalendarza: zaproszeni i uczestnicy udostępniania również z magazynów bez niektórych kolumn |
| `LEXIS_IosDiagnosticReports.py` (rozszerzony) | Raporty diagnostyczne iOS — wersje systemu operacyjnego (metadane `.ips` i Analytics-Journal) |
| `LEXIS_WebkitResourceLoadStatistics.py` (rozszerzony) | Statystyki ładowania zasobów WebKit: nieprawidłowo odczytany plist nie przerywa już przetwarzania artefaktu |
| `LEXIS_FindMySearchpartyd.py` (rozszerzony) | Find My — nazwy nadajników i bezpieczne lokalizacje: klucze searchpartyd wyszukiwane są również w Keychain odczytywanym przez artefakty Keychain; dodano plik źródłowy |
| `LEXIS_GoogleAppSearchHistory.py` (rozszerzony), `LEXIS_GlobalPreferences.py` (rozszerzony) | Aplikacja Google — historia wyszukiwania i przeglądania oraz preferencje globalne: plik źródłowy |
| `LEXIS_ApplePush.py` (rozszerzony), `LEXIS_ApplePushChannels.py`, `LEXIS_IdentityServices.py` (rozszerzony), `LEXIS_KeyTransparency.py` (rozszerzony), `LEXIS_StatusKit.py` (rozszerzony) | Apple Push, Identity Services, Key Transparency i StatusKit: plik źródłowy · kanały Apple Push |
| `LEXIS_DeviceName.py` (rozszerzony), `LEXIS_DeviceLifecycle.py` (rozszerzony), `LEXIS_NsurlsessiondTasks.py` (rozszerzony) | Nazwa urządzenia i Lockdown Data Ark: także klucze ewidencyjne, z czasem i plikiem źródłowym · daty aktualizacji i przywracania oprogramowania mobilnego: plik źródłowy · zadania sesji URL w tle: adres URL bieżącego żądania |
| `LEXIS_AppContainers.py`, `LEXIS_CoreFollowUp.py` (rozszerzony), `LEXIS_SharedAlbums.py` (rozszerzony), `LEXIS_AppleWeather.py` (rozszerzony), `LEXIS_HealthOtherSamples.py` | Bundle ID według kontenera aplikacji · systemowe zadania uzupełniające i udostępniane albumy iCloud: plik źródłowy · pogoda — ostatnie pobranie według współrzędnych, także z tabeli lastFetch bez kolumn szerokości i długości geograficznej · zdrowie — pozostałe próbki |
| `LEXIS_FileSystemEvents.py` (rozszerzony), `LEXIS_WazeVoiceFiles.py` | FSEvents: współdzielona pamięć podręczna jest zamykana po odczycie, aby można ją było usunąć · Waze — komunikaty głosowe w pamięci podręcznej (VoiceFilesDataModel) |

Zmiany w rdzeniu (`lexis_patches/`, jeden diff na plik): katalog modułów LEXIS w mechanizmie wczytywania wtyczek, pomijanie modułu z nieudanym importem i wskazywanie w dzienniku rozszerzenia, którego nie można zastosować; `--hash md5|sha1|sha256` dla plików odczytywanych przez moduły; odczyt nazw ZIP zapisanych w UTF-8 bez flagi UTF-8 zgodnie z UTF-8; wyjście konsoli w UTF-8; wejście `-t ab` i dostarczony eksport `--keystore` (ALEAPP); hasło zaszyfrowanej kopii iTunes pobierane ze zmiennej środowiskowej lub pliku, nigdy nie zapisywane w dzienniku ani raporcie; pliki `-wal`, `-shm` lub `-journal` obok bazy kopii zapasowej wymieniane oddzielnie, aby SQLite nie stosował do niej kopii z aktywnego systemu plików (iLEAPP).

Nieobsługiwane: starsze zaszyfrowane kopie iTunes (`Manifest.mbdb`, iOS wcześniejszy niż 10.2).

## Kompilacja

Wymagany jest .NET 10 SDK i Python 3.10+. Każde narzędzie LEAPP wymaga własnego środowiska wirtualnego `python -m venv .venv`, utworzonego w folderach `ALEAPP\` i `ILEAPP\`.

```powershell
.\build.ps1              # PyInstaller dla ALEAPP i iLEAPP, następnie czytnik z oboma narzędziami
.\build.ps1 -SkipLeapp   # wykorzystanie ostatniej kompilacji LEAPP
dotnet test              # testy Core
```

Wynikiem jest `release\LEXIS-<version>-win-x64.exe` i jego `.sha256`. Wersja pochodzi z `<Version>` w `src/AleappReader.App/AleappReader.App.csproj`. Pliki wydania publikowane są w GitHub Releases i nigdy nie są dodawane do historii Git.

## Struktura projektu

```
src/AleappReader.Core/        odczyt spraw, wyszukiwanie, wskaźniki, manifest, COE (bez UI)
src/AleappReader.App/         aplikacja WPF (MVVM)
tests/AleappReader.Core.Tests/
ALEAPP/  ILEAPP/              dołączone narzędzia LEAPP z powyższymi modułami
tools/                        synchronizacja LEAPP, poprawki, kompilacje ffmpeg i SILK, mapy, tłumaczenia
build.ps1                     kompilacja wydania
release/                      wynik kompilacji (ignorowany przez Git)
```

## Podziękowania i współtwórcy

LEXIS opiera się na **projekcie LEAPP autorstwa Alexisa Brignoniego i jego współtwórców** (MIT):
- [ALEAPP](https://github.com/abrignoni/ALEAPP)
- [iLEAPP](https://github.com/abrignoni/iLEAPP)

- **Alessio Ferrara** ([@Medvjed80](https://github.com/Medvjed80)), współtwórca posiadający [własny fork LEXIS](https://github.com/Medvjed80/LEXIS). Z jego kodu pochodzi obsługa zaawansowanych ekstrakcji logicznych iOS w ZIP (`UfedLogical`, z hasłem kopii zapasowej odczytanym z pliku pozyskania danych) oraz eksport i import stanu analizy (`AnalysisState`, znaczniki i notatki przenoszone do nowego przetwarzania na podstawie skrótów). Podziękowania również za pomysły wykorzystane do naprawy i ulepszenia kodu oraz funkcji.

Podziękowania dla wszystkich, którzy przyczynili się do projektu!

# Polecane narzędzia informatyki śledczej o otwartym kodzie

Narzędzia o otwartym kodzie, które dobrze uzupełniają LEXIS, głównie na etapie pozyskiwania danych.

## iCloudKit Extractor

**[iCloudKit Extractor](https://github.com/GiordanoSconti/iCloudKitExtractor)** — autor Giordano Sconti (Forensis-Lab) — MIT.

Laboratoryjne narzędzie śledcze WPF do logowania Apple ID, odblokowania Escrow/PCS, pobierania kopii urządzenia i eksportu danych CloudKit, oparte na nieudokumentowanych protokołach Apple. **Polecane dla danych iCloud:** umożliwia stabilne, pełne pobieranie osobistych kopii iCloud nawet przy wyłączonym dostępie iCloud.com, włączonej zaawansowanej ochronie danych lub trybie izolacji — w sytuacjach, w których narzędzia komercyjne często zawodzą. Eksportuje dane iCloud Keychain (hasła, notatki, OTP, Wi-Fi, certyfikaty, klucze, passkeys) oraz CloudKit. Pobrana kopia ma układ iTunes/Finder i może zostać otwarta bezpośrednio w LEXIS do pełnej analizy.
Oprogramowanie badawcze/laboratoryjne: nieudokumentowane API Apple i ryzyko blokady konta — używaj tylko własnego Apple ID i na własne ryzyko.

## UFADE

**[UFADE](https://github.com/prosch88/UFADE)** — Universal Forensic Apple Device Extractor — autor C. Peter ([@prosch88](https://github.com/prosch88)).

Narzędzie Python (oparte na pymobiledevice3 i iOSbackup) automatyzujące pozyskiwanie danych z urządzeń Apple (iPhone, iPad): informacje o urządzeniu i lista zainstalowanych aplikacji, logiczne kopie w stylu iTunes (z opcjonalnym wyszukiwaniem nieznanego hasła kopii metodą brute force), odszyfrowane kopie Logical+, eksport ZIP w stylu UFED możliwy do wczytania w Cellebrite Physical Analyzer, kopie PRFS, pełne kopie systemu plików urządzeń po jailbreaku oraz zbieranie dzienników Apple Unified Log.
Finalista SANS Difference Makers Award 2024 („Innovation of the Year — Open-Source or Product Tool”). Wymaga Pythona ≥ 3.11; kompilacje Windows publikowane są na stronie wydań.

## Avilla Forensics

**[Avilla Forensics](https://github.com/AvillaDaniel/AvillaForensics)** — autor Daniel Avilla (funkcjonariusz policji stanu São Paulo).

Bezpłatne narzędzie informatyki śledczej urządzeń mobilnych Android (ADB), napisane w C# dla Windows 10/11: ekstrakcje logiczne, konwersja kopii zapasowych do formatów zgodnych z IPED i Cellebrite Physical Analyzer, moduł APK Downgrade dla ponad 400 aplikacji (WhatsApp, Telegram, Messenger, Instagram i innych) bez roota, pełna ekstrakcja danych aplikacji z partycji DATA (także profili dodatkowych), równoczesne pozyskiwanie z wielu urządzeń oraz szyfrowane AES-256 dzienniki integralności z podpisami HMAC (pliki .avilla). Laureat Forensics 4:Cast w kategorii najlepszego narzędzia niekomercyjnego. Licencja GPL.

---

Narzędzia te są polecane, ponieważ uzupełniają LEXIS na etapie pozyskiwania danych i mają otwarty kod źródłowy. LEXIS pozostaje warstwą analizy zebranego przez nie materiału.

### Inne projekty

Przeanalizowano funkcje tych projektów. Kod przenoszono wyłącznie w zakresie dopuszczonym przez licencję, ze wskazaniem autorstwa. Pozostałe funkcje zaimplementowano od nowa na podstawie samego pomysłu.

| Projekt | Licencja | Wkład |
| --- | --- | --- |
| [MVT – Mobile Verification Toolkit](https://github.com/mvt-project/mvt) | MVT License 1.1 | Tylko pomysł: dopasowywanie wskaźników STIX2, heurystyki root/jailbreak, kontrola ustawień zabezpieczeń, magazyny iOS (WebKit, addaily, Global Preferences, Shortcuts, Analytics-Journal) |
| [mvt-indicators](https://github.com/mvt-project/mvt-indicators) | — | Format danych wskaźników (pliki wczytywane przez specjalistę, nic nie jest pobierane) |
| [FFS-Explorer](https://github.com/KlasScripts/FFS-Explorer) | GPL | Tylko pomysł: przeglądarka surowych plików, rozpoznawanie według sygnatur bajtowych, widok plist, odzyskiwanie SQLite z WAL i wolnych stron, dekodowanie znaczników czasu, zestawy skrótów, wyszukiwanie w treści |
| [SignalToALEAPP](https://github.com/AndroidIosForensik/SignalToALEAPP) | MIT | Reakcje Signal |
| [ThreemaToALEAPP](https://github.com/AndroidIosForensik/ThreemaToALEAPP) | MIT | Grupy Threema, listy dystrybucyjne i reakcje |
| [peach-forensics](https://github.com/kalink0/peach-forensics) | Apache-2.0 | Wyszukiwanie regex, histogram aktywności dziennej, oznaczanie według reguł, eksport JSON |
| [android-crypto-wallet-forensics](https://github.com/GabrielNeves24/android-crypto-wallet-forensics) | Nie określono | Tylko pomysł: wyszukiwanie adresów portfeli i fraz odzyskiwania z weryfikacją sumy kontrolnej |
| [verichron-epoch](https://github.com/vermiliontides/verichron-epoch) | Nie określono | Tylko pomysł: manifest materiału dowodowego z jednym skrótem głównym |

Dane, formaty i biblioteki:
- [Angielska lista słów BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt), osadzona w programie.
- Format kopii Androida z [AOSP frameworks/base](https://android.googlesource.com/platform/frameworks/base) (Apache-2.0).
- Formaty WebKit `ResourceLoadStatistics` ze źródeł [WebKit](https://github.com/WebKit/WebKit).
- Kody krajów sieci mobilnych z listy ITU-T E.212.
- [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) (MIT) i [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

Dołączone do pliku EXE (pełne informacje licencyjne w [NOTICE](NOTICE)):
- [Microsoft.Data.Sqlite](https://github.com/dotnet/efcore) (MIT), z [SQLitePCLRaw](https://github.com/ericsink/SQLitePCL.raw) (Apache-2.0) oraz [SQLite](https://sqlite.org/copyright.html) (domena publiczna).
- [PdfPig](https://github.com/UglyToad/PdfPig) (Apache-2.0): tekst stron PDF.
- [MetadataExtractor](https://github.com/drewnoakes/metadata-extractor-dotnet) (Apache-2.0) i [XmpCore](https://github.com/drewnoakes/xmp-core-dotnet) (BSD-3, z Adobe XMP Toolkit): metadane multimediów.
- [Itinero](https://github.com/itinero/routing) 1.5.1 (Apache-2.0, z MoonSharp, MIT), [OsmSharp](https://github.com/OsmSharp/core) i [Reminiscence](https://github.com/itinero/reminiscence) (MIT), protobuf-net (Apache-2.0): lokalnie szacowane trasy.
- [Leaflet](https://leafletjs.com) (BSD-2), [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) (MIT), [protomaps-leaflet](https://github.com/protomaps/protomaps-leaflet) (BSD-3) i [cytoscape](https://js.cytoscape.org) (MIT, graf COE), osadzone w EXE i sprawdzane pod kątem integralności względem rejestru npm.
- Prostokąty ograniczające kraje Natural Earth (domena publiczna) oraz włoskie kody pocztowe GeoNames ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) (Apache-2.0), [Leptonica](https://github.com/DanBloomberg/leptonica) (BSD-2) i modele [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) (Apache-2.0), z pakietu [Tesseract NuGet](https://github.com/charlesw/tesseract).
- [FFmpeg](https://github.com/FFmpeg/FFmpeg) 9.0.2 (LGPL-2.1+, skompilowany bez części GPL i niewolnych przy użyciu `tools/ffmpeg/build.sh`).
- Dekoder SILK z [kn007/silk-v3-decoder](https://github.com/kn007/silk-v3-decoder) (MIT; SILK SDK © Skype Limited, licencja typu BSD), do wiadomości głosowych WeChat.
- ALEAPP i iLEAPP działają w osadzonym środowisku Python ([licencja PSF](https://docs.python.org/3/license.html)) spakowanym za pomocą [PyInstaller](https://github.com/pyinstaller/pyinstaller) (GPL-2.0 z wyjątkiem dotyczącym programu rozruchowego).

Pobierane lub odpytywane wyłącznie na żądanie specjalisty:
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT) z jego wydań GitHub oraz modele OpenAI Whisper (MIT) w formacie ggml z [ggerganov/whisper.cpp na Hugging Face](https://huggingface.co/ggerganov/whisper.cpp), każdy plik zachowywany wyłącznie przy zgodności SHA-256 z opublikowaną wartością.
- Mapy offline z kompilacji [Protomaps](https://protomaps.com) danych OpenStreetMap przy użyciu [go-pmtiles](https://github.com/protomaps/go-pmtiles) (BSD-3); dane drogowe z [Geofabrik](https://download.geofabrik.de), weryfikowane według MD5; numery budynków i miejsca z [Overture Maps Foundation](https://docs.overturemaps.org/attribution/). Dane mapowe © współtwórcy [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL).
- Online, po każdorazowym potwierdzeniu: adresy [Nominatim](https://nominatim.openstreetmap.org) i trasy [OSRM](https://project-osrm.org) udostępniane przez FOSSGIS (routing.openstreetmap.de), maksymalnie jedno zapytanie na sekundę. Kafelki map online można wyłączyć.

LEXIS jest niezależnym projektem. Nie jest powiązany z projektem LEAPP ani przez niego zatwierdzony, ale własne moduły mogą być aktualizowane tak, aby współpracowały z oficjalnym projektem źródłowym LEAPP.
