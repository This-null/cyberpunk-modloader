# Mod Loader

[English](README.md) | [Türkçe](README.tr.md) | [Русский](README.ru.md) | [Español](README.es.md) | [Português (BR)](README.pt-BR.md) | [Français](README.fr.md) | [Polski](README.pl.md) | [Deutsch](README.de.md)

Nieoficjalny menedżer modów społeczności do Cyberpunk 2077 na Windows. Wersja 0.1.9 beta.

Nie jest tworzony przez CD PROJEKT RED, Nexus Mods ani zespół NightCoop i nie jest z nimi powiązany.

## Co robi

- Instaluje mody z plików .zip, .rar i .7z. Upuść plik na okno albo kliknij Zainstaluj mod.
- Włącza mod, kopiując jego pliki do folderu gry, a wyłącza, usuwając dokładnie te pliki. Nadpisane pliki są zapisywane i przywracane.
- Ostrzega, zanim mod nadpisze plik innego moda.
- Znajduje mody zainstalowane ręcznie i pozwala je zaimportować.
- Zbiera kilka wersji jednego moda w jednej karcie, więc widać, która jest aktualna.
- Sprawdza i instaluje wersje NightCoop z oficjalnej strony oraz weryfikuje każde pobranie sumą SHA-256.
- Przegląda i przeszukuje Nexus Mods z filtrami, tagami i nieskończonym przewijaniem. Darmowe konta mogą instalować przez linki nxm albo z folderu pobranych plików.
- Pokazuje, czego wymaga każdy mod z Nexusa, i udostępnia listę modów jako profil (kod lub plik), żeby inni mogli doinstalować brakujące.
- Pokazuje logi gry, modów i launchera oraz czyści je na życzenie.
- Mówi po angielsku, turecku, rosyjsku, hiszpańsku, brazylijskim portugalsku, francusku, polsku i niemiecku.
- Ma motywy: systemowy, ciemny i jasny.
- Instaluje mody FOMOD z oknem opcji, sprawdza CET, RED4ext, ArchiveXL i inne frameworki oraz aktualizuje mody z Premium. Pytania lub pomysły? Wpadnij na nasz [Discord](https://discord.gg/EaNcFyCEqP).
- Pokazuje, który mod zastąpił pliki którego moda, zachowuje poprzednią wersję zaktualizowanego moda do przywrócenia, filtruje listę modów, grupuje mody pod własnymi nagłówkami i uruchamia grę z paska bocznego.
- Otwiera strony pobierania Nexus w aplikacji i instaluje plik z paskiem postępu, zapisuje okładki modów jako małe miniatury, żeby lista otwierała się szybko, i pozwala przeciągać mody w dowolną kolejność.
- Dodaje stronę menedżera pobierania, profile, między którymi można się przełączać, prowadzone wprowadzenie przy pierwszym uruchomieniu, okno Nexusa z przyciskami wstecz i dalej, które prowadzi przez brakujące wymagania, oraz nowy ekran startowy.
- Stabilniejsze pobieranie, bezpieczniejsze usuwanie modów, większe okładki i kilka nowych pomocników.
- Udostępniaj mody prywatnym linkiem, zarządzaj kolejnością ładowania w grze i czytaj nowości po każdej aktualizacji.
- Bardziej uporządkowany pasek narzędzi modów.
- Grupy modów można usuwać, zachowują mody po zmianie wersji, a przyciski mają ikony.
- Mody z aktualizacją zostają teraz w swojej grupie.
- Launcher nazywa się teraz Mod Loader, a wybranie moda z innej grupy czyści poprzedni wybór.
- Osobne pliki z jednej strony Nexusa zostają osobno, mody można zmieniać nazwy, a do tego dodano przycisk Pokaż w folderze.
- Mody z plikiem programu (.exe) instalują się po twojej zgodzie, strona Pobrane ma nowy wygląd, a powiadomienia o aktualizacjach są dokładniejsze.
- Motywy Night City, Crimson, Arctic, Rose i Matrix są teraz zapisywane, a automatyczne tłumaczenie wysyła zapytania wolniej, żeby rzadziej je blokowano. Udostępnianie linkiem też ponawia próbę, gdy tunel się nie otworzy. Mody o nietypowych nazwach plików już się pobierają, a wymagania pojedynczych plików są widoczne.
- Udostępnianie profilu modów za pomocą kodu ważnego 12 godzin znów działa.
- Zmiana profilu nie zawiesza już okna i pokazuje postęp.

## Instalacja

1. Pobierz plik zip ze strony [Releases](https://github.com/This-null/cyberpunk-modloader/releases).
2. Rozpakuj go i uruchom instalator.
3. Windows może pokazać ostrzeżenie SmartScreen, bo instalator nie jest podpisany. Wybierz Więcej informacji, a potem Uruchom mimo to.

## Prywatność

Nic nie jest wysyłane automatycznie. Raporty błędów zapisują się tylko na Twoim komputerze. Launcher łączy się ze stroną NightCoop i Nexus Mods, żeby wyświetlać i pobierać mody. Odczytuje też z GitHuba numer najnowszej wersji, żeby informować o aktualizacjach. Możesz to wyłączyć w ustawieniach. Notatki do wydania i opisy modów trafiają do Tłumacza Google tylko wtedy, gdy na to pozwolisz w ustawieniach. Udostępnienie profilu online wysyła na nasz serwer tylko listę Twoich modów (źródła i wersje, bez plików) i losowy identyfikator utworzony na Twoim komputerze, tylko po naciśnięciu przycisku, a kod wygasa po 12 godzinach. Twój klucz API Nexusa zostaje w Menedżerze poświadczeń Windows na Twoim komputerze.

## Budowanie ze źródeł

Potrzebujesz Node 20 lub nowszego, pnpm i stabilnego Rusta.

```
pnpm install
pnpm tauri dev
pnpm tauri build
```

## Licencja

MIT, zobacz [LICENSE](LICENSE). Pliki RAR są rozpakowywane kodem UnRAR przez pakiet unrar, który ma własną licencję.

Używaj modów na własne ryzyko i najpierw zrób kopię zapasową zapisów gry.
