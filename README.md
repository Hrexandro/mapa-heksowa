# Mapa heksowa

Prosta interaktywna mapa heksowa do kampanii RPG, szczególnie typu hexcrawl i sandbox. Pozwala mistrzowi gry stopniowo odkrywać teren, oznaczać miejsca i udostępniać graczom zebrane informacje. Nie wymaga instalacji, dodatkowych bibliotek, serwera ani bazy danych. Można ją hostować bezpłatnie na GitHub Pages.

![Podgląd mapy heksowej](screenshot.png)

## Uruchomienie

Pobierz pliki projektu na komputer (np. przez **Code → Download ZIP** lub `git clone`). Otwórz `editor.html` w przeglądarce, najlepiej na komputerze. Widok graczy można otworzyć bezpośrednio z `docs/index.html`.

## Tworzenie i aktualizowanie mapy

1. Otwórz `editor.html`. Możesz zmienić wymiary (1–60 w każdym kierunku), a na początku usunąć przykładowe dane przyciskiem „Wyczyść mapę”.
2. Klikaj heksy, ustawiaj teren, ikonę, nazwę oraz opis, po każdym używając „Zapisz heks”. Heks z zapisanym terenem jest odkryty.
3. Kliknij „Pobierz map.js”. Zastąp pobranym plikiem `docs/map.js` (upewnij się, że nazwa nie ma dopisku typu `(1)`). Dopiero wtedy zmiany są w pliku źródłowym; edytor nie zapisuje na dysku automatycznie.
4. Jeśli publikujesz mapę na GitHub Pages, zatwierdź i wypchnij aktualizację `docs/map.js` albo podmień plik w interfejsie repozytorium i zrób commit.

Jeżeli edytor był otwarty podczas podmiany pliku, odśwież go przed kolejną pracą. Można też wczytać wcześniejszy `map.js` lub JSON. Przycisk „Ukryj heks” usuwa jego publiczne dane z bieżącej mapy, ale nie usuwa wcześniejszych wersji z historii repozytorium.

**Uwaga:** zmniejszenie wymiarów mapy usuwa odkryte heksy znajdujące się poza nowymi granicami. Wyczyść mapę tylko wtedy, gdy chcesz usunąć wszystkie odkryte heksy. Warto zachować kopię `map.js` przed takimi zmianami.

## Zmiana tytułu mapy

Aby nadać mapie własną nazwę, zmień wartość `title` w pliku `docs/map.js` i odśwież edytor oraz widok graczy. Tytuł nagłówka i karty przeglądarki zostanie zaktualizowany automatycznie, a kolejny eksport zachowa tę nazwę.

Heksy mają płaskie górne krawędzie. Co druga kolumna jest przesunięta o pół wysokości heksu. Współrzędne na ekranie są numerowane od 01.01 (kolumna.wiersz), a w danych od 0,0.

## Publikacja na GitHub Pages

Jeśli chcesz udostępnić własną mapę graczom, utwórz osobne publiczne repozytorium na GitHubie. Wgraj folder `docs` wraz z jego zawartością oraz plik `LICENSE` do katalogu głównego repozytorium. Edytor pozostaw lokalnie; gracze go nie potrzebują. Jeśli natomiast udostępniasz samo narzędzie do tworzenia map, zachowaj wszystkie pliki projektu, w tym edytor, README i licencję.

W repozytorium mapy wybierz **Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /docs → Save**. Po wdrożeniu strona będzie dostępna pod adresem `https://TWOJ-LOGIN.github.io/nazwa-repozytorium/`.

Opcjonalnie w terminalu, w katalogu projektu (jeśli nie jest jeszcze repozytorium Git), po utworzeniu pustego repozytorium na GitHubie:

```sh
git init -b main
git add docs LICENSE
git commit -m "Pierwsza wersja mapy"
git remote add origin https://github.com/TWOJ-LOGIN/nazwa-repozytorium.git
git push -u origin main
```

Po sesji:

```sh
git add docs/map.js
git commit -m "Aktualizacja po sesji"
git push
```

## Prywatność i ograniczenia

W publicznym `map.js` przechowuj tylko wiedzę graczy. Publiczne repozytorium udostępnia również historię commitów, więc usunięcie sekretu po publikacji nie wystarczy. Nie ma autoryzacji ani automatycznego zapisu na GitHubie. Edytor modyfikuje dane w pamięci, eksport jest ręczny. Wersja mobilna umożliwia przesuwanie jednym palcem oraz przybliżanie i oddalanie przyciskami (bez gestu szczypania).

## Licencja

Projekt jest dostępny na licencji [MIT](LICENSE).
