# Sigillum

**Sen o fraktalach. Lot przez nieskończone struktury 3D w czasie rzeczywistym, w przeglądarce, w jednym pliku.**

https://nonahex-4.github.io/sigillum/

<img width="1464" height="815" alt="image" src="https://github.com/user-attachments/assets/5c3ed130-1082-459f-ae4d-278eda596e18" />

Kliknij „Zaśnij” i daj się nieść. Kamera sama płynie przez matematyczne korytarze, baseny i schody bez końca i sama omija ściany. Kiedy zechcesz, przejmij stery i zwiedzaj na własną rękę.

> ⚠️ **Ostrzeżenie o migotaniu.** Niektóre efekty mogą wpływać na osoby z padaczką fotogenną. Na ekranie startowym jest tryb „Bez migotania”, a aplikacja respektuje systemowe ustawienie „ogranicz ruch”.

## W skrócie

- **Osiem światów** liczonych raymarchingiem po funkcjach odległości (SDF): gąbka Mengera, Mandelbulb, pseudo-Kleinian, pianka apolońska, kryształ IFS, Płaskowyż (Mandelbox), Baseny i Schody.
- **Trzy tryby**: **Sen** (autopilot sam wybiera drogę), **Ręczny** (WASD i strzałki, a na telefonie joystick i żyroskop) oraz **Kontemplacja** (powolne dryfowanie).
- **Dreamcore**: pastele, ziarno VHS i szepty w przestrzeni, do tego ambientowy dźwięk.
- **Autonomiczna kamera**: te same SDF-y są przepisane w JS, więc kamera sonduje przestrzeń przed sobą i odpycha się od ścian, zanim w nie wejdzie. Bulwę i Kryształ przelatujesz tuż nad powierzchnią.
- **Postprocessing**: echo z feedbackiem, bloom, tone mapping ACES, aberracja chromatyczna, korekcja barw i wyostrzanie.
- **Adaptacyjna rozdzielczość i oszczędzanie baterii**: aplikacja sama pilnuje płynności.
- **Zero zależności.** Jeden `index.html`. `node_modules` waży tu dokładnie zero bajtów.

## Co potrafi

**Złudzenia optyczne**: moiré, dryf peryferyjny, zakrzywienie przestrzeni, tunel echa, „oddychanie” obrazu i lustro kalejdoskopu. Do tego stereo: płynne wiggle albo anaglif dla posiadaczy okularów czerwono-cyjanowych.

**Kolory**: 13 gotowych palet, edytor własnej, generator palet według harmonii barw oraz import i eksport w HEX.

**Eksport**: PNG, wideo WebM i link, który zapisuje cały stan razem z miejscem, w którym jesteś. Wysyłasz komuś dokładnie ten zakątek snu.

**Telefon**: panel jako wysuwana szuflada, gesty dotykowe, joystick i żyroskop. Interfejs po polsku i po angielsku.

## Sterowanie

```
1-8      świat               M         tryb: Sen / Ręczny / Kontemplacja
W A S D  lot (tryb Ręczny)   strzałki  rozglądanie się
N        dźwięk              B         Dreamcore
[ ]      paleta              C         nowa paleta
E        edytor kolorów      T         tęcza
G        głębia / stereo     K         lustro
R        losuj wszystko      spacja    pauza
P        PNG                 V / L     wideo / link
H        schowaj panel       F         pełny ekran
I        licznik FPS         mysz      kierunek, kółko: prędkość
```

## Wydajność

Wszystko liczy karta graficzna. Na grafice zintegrowanej rozdzielczość sama się dopasuje, a jeśli chcesz decydować sam, dopisz `?q=0.5` do adresu (zakres 0.25–1). Wymagany WebGL2. Gdy przeglądarka zgubi kontekst grafiki (np. po uśpieniu laptopa), aplikacja sama go odtworzy.

## Uruchomienie

Otwórz `index.html`. To wszystko.

GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Licencja

MIT. Korzystaj śmiało, tylko zostaw nazwę autora.
