# ✧ Lab 08: Flutter - pierwsza aplikacja: generator nazw ✧

## ✦ Co zostało zrealizowane ✦
- Zainicjalizowano projekt mobilny we frameworku **Flutter** (`flutter create lab_08 --platforms=android,web`), usunięto domyślny test szablonu (`test/widget_test.dart`) oraz dodano zewnętrzny pakiet `english_words` poleceniem `flutter pub add english_words`.
- Zbudowano interfejs aplikacji w pliku `lib/main.dart` z wykorzystaniem widżetów **Material Design**:
  - **Widżety bez stanu i ze stanem:** utworzono główny widżet `MyApp` (`StatelessWidget`) konfigurujący aplikację oraz widżet `RandomWords` wraz z klasą stanu `_RandomWordsState` (`StatefulWidget`), przechowujący listę wylosowanych słów (`_suggestions`) oraz zbiór ulubionych par (`_saved`).
  - **Nieskończona lista z przewijaniem:** zaimplementowano metodę `_buildSuggestions()` opartą o `ListView.builder` oraz `_buildRow()` zwracającą wiersze `ListTile` z separatorami (`Divider`), dynamicznie dolosowującą kolejne 10 par słów (`WordPair.random()` w formacie `asPascalCase`) podczas przewijania ekranu.
  - **Interaktywne dodawanie do ulubionych:** dodano obsługę kliknięcia wiersza (`onTap`) wywołującą funkcję `setState()`, która aktualizuje zbiór `_saved` i dynamicznie zmienia ikonę serduszka (`Icons.favorite` / `Icons.favorite_border`) oraz jej kolor.
  - **Nawigacja między ekranami:** dodano przycisk listy w pasku `AppBar` wywołujący metodę `_pushSaved()`, która za pomocą `Navigator.of(context).push` i `MaterialPageRoute` otwiera drugi ekran (**Saved Suggestions**) z listą polubionych nazw rozdzielonych przez `ListTile.divideTiles()`.
  - **Motyw aplikacji (`ThemeData`):** dostosowano wygląd paska górnego na obu ekranach poprzez `AppBarTheme`.
- **Zadania dodatkowe (dla chętnych!!!):**
  - zaimplementowano usuwanie z ulubionych bezpośrednio na drugim ekranie (**Saved Suggestions**) po kliknięciu w wybrany wiersz (z wykorzystaniem widżetu `StatefulBuilder` do jednoczesnego odświeżenia widoku listy ulubionych oraz stanu na ekranie głównym),
  - dodano przycisk **Wyczyść** (`Icons.delete`) w pasku `AppBar` drugiego ekranu, czyszczący cały zbiór ulubionych nazw (`_saved.clear()`).

---

<div align="center">

### ❄️⛄️🎄🎁 Zrzuty ekranu ❄️⛄️🎄🎁

| Lista par słów z wybranymi ulubionymi | Ekran „Saved Suggestions” |
| :---: | :---: |
| <img src="lista_slow.png" alt="Lista par słów z zapalonymi serduszkami" width="260" /> | <img src="saved_suggestions.png" alt="Ekran Saved Suggestions" width="260" /> |

</div>

---

## ✦ Uruchomienie ✦
Wymagane środowisko: **Flutter SDK** (wraz z językiem Dart) oraz **Android Studio** (Android SDK + emulator Androida) lub przeglądarka internetowa.

1. Przejdź do folderu z projektem:
   ```bash
   cd lab_08
   ```
2. Pobierz wymagane pakiety z pliku `pubspec.yaml`:
   ```bash
   flutter pub get
   ```
3. Uruchom emulator Androida (np. przez VS Code: *Start Emulator* na dolnym pasku), a następnie uruchom aplikację:
   ```bash
   flutter run
   ```

## ✦ Trudności / refleksja ✦
❄️⛄️🎄🎁 <img src="swieta.jpg" width="260" /> ❄️⛄️🎄🎁