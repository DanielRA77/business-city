# BUSINESS CITY — Open World 3D 14.8

Wersja przedpremierowa gry dydaktycznej dotyczącej spółek. Gra przeznaczona do pracy w zespołach; 6 misji i finał, biblioteka spółek, 30 punktów, 5 żyć oraz raport końcowy.

## Uruchomienie lokalne

Rozpakuj całe archiwum. Otwórz `index.html` w Chrome lub Edge. W razie problemów z WebGL uruchom `tryb_zgodnosci.html` (uproszczona grafika). Poczekaj na zakończenie ekranu ładowania. Pierwsze kliknięcie lub naciśnięcie klawisza umożliwia odtwarzanie dźwięków miasta. Shift podczas ruchu na zewnątrz uruchamia nowy bieg Jakuba; wewnątrz zachowano chód. Dźwięki miasta i ich głośność można zmieniać na górnym pasku. Filmy i sygnały interfejsu misji mają własne sterowanie.

## Publikacja na GitHub Pages

1. Utwórz repozytorium (np. `business-city`) lub użyj repozytorium przeznaczonego dla gry. Zachowaj kopię wcześniejszej wersji.
2. Skopiuj **zawartość** tego folderu do głównego katalogu repozytorium, włącznie z `.nojekyll`, `index.html`, `assets/`, `models/`, `misje/`. Nie przesyłaj archiwum ZIP jako jednego pliku. Zalecany Git lub GitHub Desktop, ponieważ plików jest dużo.
3. W repozytorium wybierz Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/(root)` → Save. Jeśli repozytorium wykorzystuje inną gałąź, wybierz tę, na której znajdują się pliki.
4. Po udostępnieniu strony przez GitHub otwórz adres wskazany w Pages. Upewnij się, że strona i filmy działają na komputerach szkolnych. Każdy z dziewięciu filmów jest osobnym plikiem MP4 (H.264 + AAC); nie wymagają dodatkowych bibliotek.
5. Publiczne repozytorium i publiczna strona oznaczają możliwość pobrania zasobów przez inne osoby. Przed udostępnieniem potwierdź uprawnienia do redystrybucji modeli, tekstur, logo, filmów i pozostałych materiałów. Nie zamieszczaj danych uczniów w repozytorium.

## Dane i zapis

Stan zespołu i wyniki w 14.8 zapisują się w sessionStorage bieżącej karty, gdy jest dostępny. Odświeżenie tej samej karty może zachować postęp; nowa niezależna karta rozpoczyna nową sesję. Stare zapisy z 14.7 nie są wczytywane. Przed zamknięciem karty zapisz raport. Wyniki nie są przesyłane do serwera gry. Zapis lokalny i zapis opublikowanej strony są osobne. Przy zmianie zespołu najpierw zapisz raport, następnie użyj „Nowy zespół”. Głośność miasta jest zapisywana osobno.

## Kontrola przed publikacją

- [ ] Nowy bieg Jakuba: ruch na wprost, skręt, zatrzymanie, ponowne ruszenie.
- [ ] Modele, wnętrza, panorama i wydajność WebGL na szkolnych komputerach.
- [ ] Dźwięki miasta, wyciszanie przy misji, dziewięć filmów i dźwięk dialogów.
- [ ] Pełna ścieżka sześciu misji, finał, reset, zapis po odświeżeniu i raport PDF na opublikowanym adresie.
- [ ] Weryfikacja uprawnień do publicznego udostępnienia zasobów.

## Zmiany 14.4

Oryginalna grafika i logo ekranu tytułowego wykorzystane na ekranie ładowania. Nowy proceduralny cykl biegu na szkielecie Jakuba, bez zewnętrznych bibliotek. Dźwięki kroków, szum miasta i silnik generowane lokalnie przez Web Audio; nie dodano muzyki. Oryginalny chód, logika misji i filmy zachowane. Cienie 3D domyślnie wyłączone. Nie przeprowadzono publikacji automatycznej. Testy animacji obejmują obliczenia siatki, nie pełny test wizualny WebGL.

## Obsługa telefonu (14.5)

Najwygodniej grać w poziomie. Przyciski strzałek służą do ruchu i jazdy, Bieg (przytrzymaj razem z kierunkiem) działa na ulicy, a Hamulec pojawia się w samochodzie. Kamerę można obracać gestem na scenie lub przyciskami ↶/↷. Rozmowa, Auto i Wejdź/wyjdź odpowiadają F/G/H. Menu zawiera grafikę, dźwięk, bibliotekę, raport i zmianę zespołu. Na urządzeniach dotykowych automatycznie wybierana jest grafika Mobilna; można zmienić jakość ręcznie.

- [ ] Sprawdź na rzeczywistym Androidzie i iPhonie: ruch + bieg, kamera, jazda, wejście do lokalu i misja, przewijanie biblioteki, odtwarzanie filmów, raport i zapis.
- [ ] Sprawdź zużycie pamięci i wydajność WebGL na telefonie. Tryb mobilny obniża rozdzielczość i liczbę renderowanych szczegółowych przechodniów, ale nie usuwa zasobów gry ani filmów.


14.6: Obsada spotkań zgodna z listą użytkownika, formularz zespołu przed rozpoczęciem poruszania się po mieście, filmy dopiero w miejscu misji. Zmienione HUD, oznaczenie auta, bieg i dźwięki syntetyczne. Naprawione bryły panoramy i narożniki chodników, wycofane luźne rośliny z przejść, uzupełnione dekoracje wnętrz. Ustawienia techniczne dostępne pod ikoną ⚙; na telefonie w Menu. Testy logiki i układu przeprowadzane bez rzeczywistego odtwarzania grafiki WebGL i audio.

## Zmiany 14.6
Oryginalny ekran tytułowy i rejestracja ekipy przed rozpoczęciem spaceru. Obsada spotkań zgodna z fabułą, bez podróżujących towarzyszek. Nowy HUD, ikona auta, poprawki panoramy, wnętrz, dźwięków i biegu. Szczegóły w AKTUALIZACJA_14_6.txt.

## Zmiany 14.8
Ekran tytułowy i rejestracja zespołu, ekran ładowania, film intro (01), dopiero potem miasto. Film 02 uruchamia się wyłącznie w misji 1. Nowy zapis sesji, trzy próby odczytu zasobów i diagnostyka błędów, poprawione kroki i wzmocniony silnik proceduralny, bardziej rozbudowane wnętrza, szybszy bieg, szersza strefa pełnych modeli przechodniów. Testy: 206 nagłówków/tekstur GLB, kolejność filmów i logika 6 misji z finałem, dostępność rozmówców w pomieszczeniach. Testy WebGL i odsłuchu na docelowych urządzeniach pozostają konieczne.

## Zmiany 14.8
Naprawiono reset zespołu w mieście i w ekranie misji/finału: reset obu warstw, ponowny formularz i intro. Usunięto narzędzia techniczne z interfejsu gracza (diagnostyka: `?debug=1`). Delikatnie skorygowano oświetlenie i etykiety budynków.
