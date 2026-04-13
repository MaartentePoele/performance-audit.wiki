# Lighthouse Performance test

### Mobile
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6cc08f7f-9bc5-4a33-966f-3285c675c545" />
<img width="500" height="500" alt="Schermafbeelding 2026-04-13 131352" src="https://github.com/user-attachments/assets/e0c03aa9-1fed-4432-9bea-07215e1cc7d1" />

### Diagnostics
- Minify JavaScript - minder JS files vermindert payloadgroottes en uitvoertijd van de uitvoering.
- Reduce unused JavaScript - JS dat niet wordt uitgevoerd hoeft niet te worden ingeladen.

### Passed Audits
- Document request latency - de HTML wordt snel verstuurd.
- Duplicated JavaScript - er wordt geen code dubbel ingeladen.
- Font display - de tekst is zichtbaar voordat het font wordt ingeladen.
- Forced reflow - de browser hoeft niet de hele tijd de layout te berekenen.
- Improve image delivery - afbeeldingen zijn klein en hebben een goed formaat.
- Legacy JavaScript - er wordt geen tot weining oude JS code gebruikt.
- Modern HTTP - snel gebruik van het sturen van bestanden.
- Optimize viewport for mobile - de site is responsive voor mobiel.
- Minify CSS - het CSS-bestand is zo klein mogelijk gemaakt.
- Reduce unused CSS - er wordt geen onnodige CSS ingeladen.
- Avoids enormous network payloads - de totale grootte van de website is klein.
- JavaScript execution time - de JS code wordt snel uitgevoerd.
- Minimizes main-thread work - de browser engine wordt niet overbelast.
- Image elements have explicit width and height - de afbeeldingen hebben een hoogte en breedte.
- Page didn't prevent back/forward cache restoration - de pagina verschijnt meteen als je op de 'vorige' knop klikt.

### Desktop
<img width="500" height="500" alt="Schermafbeelding 2026-04-13 133613" src="https://github.com/user-attachments/assets/12d9464a-7f7e-438a-a2ab-f54c7abf297a"/>
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/fddfb7a0-144d-4b10-ad6f-0b7eb028a28c" />
Er zijn amper verschillen tussen de twee Lighthousetesten.

# PageSpeed Insights
<img width="500" height="500" alt="Schermafbeelding 2026-04-13 135424" src="https://github.com/user-attachments/assets/9f978b62-6b2a-4765-b003-bb3a516fdee6" />
<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/88cd389c-5749-4b28-9496-b692f483889c" />
Het enige (grote) verschil is dat de performance 90 is voor mobiel en hiervoor 99.

# WebPageTest
![export_04132026140916](https://github.com/user-attachments/assets/883d6868-8407-493b-8dca-75231110b938)
Voor de fonts wordt er eerst een DNS request gestuurd om het op te halen. Het kan beter zijn om de fonts lokaal mee te geven.