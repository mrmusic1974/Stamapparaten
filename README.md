# Stämapparaten

Kromatisk stämapparat i webbläsaren, byggd för Johan. Mörk studiolook med orange accent, inspirerad av proffsiga stämapparater i DAW:ar – helt egen design, inga Apple-tillgångar.

**v1.0** · En enda `index.html`, inga externa beroenden.

## Funktioner

- 🎙️ Mikrofon via `getUserMedia` (kräver HTTPS), ljudet analyseras lokalt och lämnar aldrig enheten
- Tonhöjdsdetektering med YIN-algoritm (autokorrelationsbaserad), FFT 8192, brusgrind, medianfiltrering, 30–1200 Hz – klarar basens låga E (41 Hz)
- Stor tonvisning med internationell notation (B♭/B), oktav, centmätare −50…+50 med nål
- Grönt sken + ”✓ Stämd” inom ±3 cent, annars ”♭ För låg – stäm upp ↑” / ”♯ För hög – stäm ner ↓”
- Frekvens i Hz med en decimal
- Referensfrekvens A4 justerbar 430–450 Hz
- Lägen: **Kromatisk**, **Gitarr** (E A D G B E), **Bas** (E A D G), **Ukulele** (G C E A)
  - I stränglägen: tryck på en sträng för referenston (WebAudio, övertoner), närmaste sträng markeras automatiskt
- Wake lock så skärmen inte slocknar under stämning (där det stöds)
- PWA-meta för ”Lägg till på hemskärmen” på iPhone

## Användning

Öppna sidan, tryck **🎙️ Starta mikrofonen**, tillåt mikrofonåtkomst och spela en ton i taget. På iPhone: Dela → *Lägg till på hemskärmen* för appkänsla.

## Verifiering

Tonmatematik och YIN testade i Node mot syntetiska signaler (grundton + övertoner + brus): 20/20 tester godkända, bl.a. A4=440 → A ±0 cent, 445 Hz → +19,6 cent, E2/B♭3 korrekt, referens 442 Hz flyttar centvärdet rätt, och YIN inom ±3 cent vid 41,20 / 82,41 / 110 / 196 / 329,63 / 440 / 659,25 / 987,77 Hz samt tystnad/brus under brusgrinden.
