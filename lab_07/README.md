# ✧ Lab 07: Galeria zdjęć - kamera, pamięć urządzenia, geolokalizacja i REST API ✧

## ✦ Co zostało zrealizowane ✦
- Zainicjalizowano projekt mobilny oparty na **Ionic** z szablonem zakładek (`tabs`) w **React** (`ionic start lab_07 tabs --type=react --no-git`) oraz zainstalowano wtyczki **Capacitor**: `@capacitor/camera`, `@capacitor/filesystem`, `@capacitor/preferences`, `@capacitor/geolocation` i `@ionic/pwa-elements`.
- Zarejestrowano elementy PWA (`defineCustomElements(window)` w `src/main.tsx`) umożliwiające obsługę aparatu w przeglądarce oraz dostosowano drugą zakładkę w `src/App.tsx` (ikona `images` oraz etykieta **Galeria**).
- Utworzono własny hook `usePhotoGallery` (`src/hooks/usePhotoGallery.ts`) oddzielający logikę biznesową od warstwy widoku (`src/pages/Tab2.tsx`):
  - **Obsługa aparatu:** zaimplementowano funkcję `takePhoto` wykorzystującą `Camera.getPhoto()` (`CameraResultType.Uri`, `CameraSource.Camera`) do wykonywania zdjęć zarówno w przeglądarce, jak i na urządzeniu mobilnym.
  - **Trwały zapis w pamięci urządzenia:** połączono API `Filesystem` (zapis plików w formacie base64 w katalogu `Directory.Data` przy użyciu funkcji pomocniczej `base64FromPath` oraz rozróżnieniem platformy `isPlatform('hybrid')`) z magazynem klucz-wartość `Preferences` (serializacja listy zdjęć do JSON pod kluczem `photos`). Zastosowano hook `useEffect` do automatycznego wczytywania zapisanych zdjęć przy starcie aplikacji.
  - **Geolokalizacja:** utworzono funkcję `getPlace` wykorzystującą `Geolocation.getCurrentPosition()` (`enableHighAccuracy: true`, `timeout: 20000`) do odczytu współrzędnych geograficznych (`lat`, `lon`) w momencie wykonania zdjęcia wraz z obsługą błędów i odmowy uprawnień.
  - **Integracja z REST API (Open-Meteo):** rozbudowano funkcję `getPlace` o asynchroniczne zapytanie `fetch` do publicznego API pogodowego `api.open-meteo.com`, pobierające aktualną temperaturę powietrza (`current.temperature_2m`) dla odczytanych współrzędnych.
- Zbudowano responsywny układ galerii w `src/pages/Tab2.tsx` i `src/pages/Tab2.css` z wykorzystaniem siatki `IonGrid` (2 zdjęcia w rzędzie — `IonCol size="6"`), pływającego przycisku `IonFab` / `IonFabButton` oraz wyświetlaniem współrzędnych (zaokrąglonych do 4 miejsc po przecinku) i temperatury pod każdym zdjęciem.
- **Zadania dodatkowe (dla chętnych!!!):**
  - zaimplementowano usuwanie zdjęć (`deletePhoto` w `usePhotoGallery.ts` oraz komponent `IonActionSheet` w `Tab2.tsx` z opcjami *Usuń* i *Anuluj*), usuwające zarówno wpis z `Preferences`, jak i fizyczny plik z `Filesystem.deleteFile()`,
  - zamieniono współrzędne pod zdjęciem na aktywny odnośnik prowadzący bezpośrednio do mapy **OpenStreetMap** (`https://www.openstreetmap.org/?mlat=...&mlon=...&zoom=15`).
- Skonfigurowano i zbudowano natywną aplikację na system **Android** (`ionic build`, `ionic cap add android`, `ionic cap sync`):
  - dodano wymagane uprawnienia lokalizacji (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION` oraz `hardware.location.gps`) w pliku `android/app/src/main/AndroidManifest.xml`,
  - uruchomiono i przetestowano aplikację w **Android Studio** (na telefonie), weryfikując działanie aparatu, odczyt GPS, pobieranie temperatury oraz trwałość danych po zamknięciu aplikacji.

---

<div align="center">

### 🌸 Zrzuty ekranu 🌸

| Galeria w przeglądarce (widok telefonu) | Zadanie dodatkowe - pasek usuwania |
| :---: | :---: |
| <img src="galeria_przegladarka.png" alt="Galeria w przeglądarce" width="260" /> | <img src="galeria_usuwanie.png" alt="Pasek usuwania zdjęcia" width="260" /> |

| Odpowiedź Open-Meteo (DevTools → Network) | Aplikacja na Androidzie (telefon) |
| :---: | :---: |
| <img src="open_meteo_network.png" alt="Odpowiedź Open-Meteo w zakładce Network" width="420" /> | <img src="galeria_android.jpg" alt="Aplikacja uruchomiona na Androidzie" width="260" /> |

</div>

---

## ✦ Uruchomienie ✦
Wymagane środowisko: **Node.js**, **@ionic/cli** oraz **Android Studio** (do uruchomienia na Androidzie).

### 1. Uruchomienie w przeglądarce
1. Przejdź do folderu z projektem:
   ```bash
   cd lab_07
   ```
2. Zainstaluj wymagane zależności:
   ```bash
   npm install
   ```
3. Uruchom serwer deweloperski aplikacji:
   ```bash
   ionic serve
   ```
4. Podgląd w widoku mobilnym i symulacja GPS: w przeglądarce otwórz narzędzia deweloperskie (`F12`), włącz tryb responsywny (*Toggle device toolbar*), a w panelu **Sensors** (`Ctrl+Shift+P` → *Show Sensors*) wybierz lokalizację testową.

### 2. Uruchomienie na Androidzie
1. Zbuduj aplikację webową i zsynchronizuj zasoby z projektem natywnym:
   ```bash
   ionic cap sync
   ```
2. Otwórz projekt w Android Studio:
   ```bash
   ionic cap open android
   ```
3. Po zakończeniu synchronizacji Gradle wybierz emulator (lub podłączony telefon z włączonym debugowaniem USB) i uruchom aplikację przyciskiem **Run**.

## ✦ Trudności / refleksja ✦
🌸 Trzeba wykonać salto, aby otrzymać 10pkt czy fikołek wystarczy? 🌸<br>
🌸 <img src="pkt.png" width="260" /> 🌸