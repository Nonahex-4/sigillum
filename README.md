# Sigillum

**Fraktale 3D w czasie rzeczywistym, w przeglądarce, w jednym pliku. Bez frameworka, bo nie był potrzebny.**

https://nonahex-4.github.io/sigillum/

<img width="1468" height="807" alt="image" src="https://github.com/user-attachments/assets/50cc5cb4-3e91-4b43-bd1f-da809a9e5e94" />

Kamera leci przez nieskończone struktury matematyczne i sama omija ściany. Ty możesz przejąć stery myszką. Nie musisz, ale możesz. Spróbuj śmiało.

## W skrócie, bo czas to zasób

- **Pięć fraktali** liczonych raymarchingiem po funkcjach odległości (SDF): gąbka Mengera, Mandelbulb, pseudo-Kleinian, pianka apolońska i kryształ IFS.
- **Autonomiczna kamera**: te same SDF-y są przepisane w JS, więc kamera sonduje przestrzeń przed sobą, wybiera najwolniejszy kierunek i wypycha się ze ściany, zanim w nią wejdzie.
- **Postprocessing w kilku przebiegach**: echo z feedbackiem, bloom z rozmyciem gaussowskim, tone mapping ACES, aberracja chromatyczna i korekcja barw.
- **Adaptacyjna rozdzielczość**: aplikacja sama pilnuje płynności.
- **Asynchroniczna kompilacja shaderów** (`KHR_parallel_shader_compile`), żeby nic nie zamrażało interfejsu.
- **Zero zależności.** Jeden `index.html`, około 1200 linii. `node_modules` waży tu dokładnie zero bajtów.

## Co potrafi

**Złudzenia optyczne**: moiré, dryf peryferyjny, zakrzywienie przestrzeni, tunel echa, „oddychanie” obrazu i lustro kalejdoskopu. Do tego stereo: wiggle albo anaglif dla posiadaczy okularów czerwono-cyjanowych, którzy wiedzieli, że kiedyś się przydadzą!

**Kolory**: 13 gotowych palet, edytor własnej, generator palet według harmonii barw (analogiczna, dopełniająca, triada, rozszczepiona) oraz import i eksport w HEX. Do tego odcień, nasycenie i jasność. Zgadywanie kolorów zostawiam innym.

**Eksport**: PNG, wideo WebM i link, który zapisuje cały stan w adresie URL. Wysyłasz komuś dokładnie to, co widzisz, bez tłumaczenia „kliknij tam, potem tam”.

## Sterowanie

```
1-5   fraktal            [ ]     paleta
C     nowa paleta        E       edytor kolorów
T     tęcza              G       głębia / stereo
K     lustro             A       autopilot
R     losuj wszystko     spacja  pauza
S V L png / wideo / link H       schowaj panel
F     pełny ekran        mysz    kierunek lotu, kółko: prędkość
```

## Wydajność

Wszystko liczy karta graficzna. Na grafice zintegrowanej rozdzielczość sama się dopasuje, a jeśli chcesz decydować sam, dopisz `?q=0.5` do adresu (zakres 0.25–1). Wymagany WebGL2, czyli każda przeglądarka, która nie jest muzealnym eksponatem.

## Uruchomienie

Otwórz `index.html`. To wszystko.

GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Licencja

MIT. Korzystaj śmiało, tylko zostaw nazwę autora.
