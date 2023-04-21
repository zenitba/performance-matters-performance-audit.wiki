# Performance Audit👩🏽‍💻

Voor het onderzoeken van prestaties heb ik de website van Vini Mini geanalyseerd. Om deze site te optimaliseren zoom ik in op diverse metrics en adviezen hoe deze websites sneller en ook toegankelijker worden. De opdrachtgevers waar ik voor mijn schoolopdrachten doe zijn voor Vini Mini en hiermee als ze enige problemen tonen op hun website kan ik dat aanpassen op mijn schoolopdrachten en melden bij de opdrachtgevers op de retrospect.

**Voor het onderzoek zal ik inzoomen op deze vijf metrics om prestaties/performance van een website te optimaliseren:**

* **Largest Contentful Paint (LCP)**
LCP meet wanneer het grootste inhoudselement in de viewport op het scherm wordt weergegeven. Dit benadert wanneer de hoofdinhoud van de pagina zichtbaar is voor gebruikers.

* **Cumulative Layout Shift (CLS)**
CLS meet de beweging van zichtbare elementen binnen de viewport. Het is een meting voor de grootste uitbarsting van lay-outverschuivingsscores voor elke onverwachte lay-outverschuiving die optreedt gedurende de gehele levensduur van een pagina.

* **First Contentful Paint (FCP)**
FCP meet hoe lang het duurt voordat de browser het eerste stuk DOM-inhoud weergeeft nadat een gebruiker naar de pagina heeft genavigeerd.

* **Speed Index (SI)**
Speed Index meet hoe snel inhoud visueel wordt weergegeven tijdens het laden van de pagina.

* **Total Blocking Time (TBT)**
TBT meet de totale hoeveelheid tijd dat een pagina is geblokkeerd om te reageren op gebruikersinvoer, zoals muisklikken, schermtikken of toetsenborddrukken. 

**Resultaat uit de PageSpeed Insights voor desktop**

>https://pagespeed.web.dev/analysis/https-vinimini-nl/q94ylxdkbn?form_factor=desktop

<img width="440" alt="Schermafbeelding 2023-04-20 om 19 29 45" src="https://user-images.githubusercontent.com/112856019/233443137-821e3c87-e0d3-48cb-b589-094c605f2836.png">


**Largest Contentful Paint (LCP)**

<img width="153" alt="Schermafbeelding 2023-04-20 om 21 12 50" src="https://user-images.githubusercontent.com/112856019/233464724-0aa38e42-cfc3-4412-b5d2-9d7e41d559f4.png">


**Cumulative Layout Shift (CLS)**

<img width="150" alt="Schermafbeelding 2023-04-20 om 21 12 39" src="https://user-images.githubusercontent.com/112856019/233464671-49234b81-5e69-4aff-9e06-fc96f66931c5.png">

**First Contentful Paint (FCP)**

<img width="149" alt="Schermafbeelding 2023-04-20 om 21 11 57" src="https://user-images.githubusercontent.com/112856019/233464546-372f457d-f3da-4824-88b3-c9b2884b7208.png">

**Speed Index (SI)**

<img width="151" alt="Schermafbeelding 2023-04-20 om 21 12 26" src="https://user-images.githubusercontent.com/112856019/233464636-e82b50fc-5335-4a68-8cd6-aee611078095.png">

**Hoe je de snelheid kan verbeteren is eigenlijk door Diagnostic Audits te doen.**

* Verzend alleen de code die uw gebruikers nodig hebben door codesplitsing te implementeren.

* Verklein en comprimeer uw code.

* Verwijder ongebruikte code.

**Total Blocking Time (TBT)**

<img width="156" alt="Schermafbeelding 2023-04-20 om 21 12 11" src="https://user-images.githubusercontent.com/112856019/233464587-cec1ac86-ba96-4e4f-8d49-afda1d10680b.png">




**Hieronder zijn de `Opportunities` en `Diagnostics` van Vini Mini die beter kunnen:**

<img width="572" alt="Schermafbeelding 2023-04-20 om 20 55 33" src="https://user-images.githubusercontent.com/112856019/233461332-58e67d88-c059-4355-8d13-550fc8e0a35b.png">

### ❗De problemen❗

**1. Beperk niet-gebruikt JavaScript**

Het eerste probleem wat we zien is dat er te veel ongebruikte JavScript wordt gerenderd. Hoe je dit kan oplossen is door de ongebruikte JavScript te verwijderen. Hier heb je ook tools voor zoals Code Splitting en Unused Code Eliminator.
>https://developer.chrome.com/docs/lighthouse/performance/unused-javascript/?utm_source=lighthouse&utm_medium=lr

**2.Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen.**

Gebruik de css-functie font-display om ervoor te zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen.
>https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=lr

**3.De impact van code van derden beperken.**

Code van third-parties kan de laadprestaties aanzienlijk beïnvloeden. Je kunt dit oplossen door het beperken van het aantal overbodige externe providers en probeer code van third-parties te laden nadat uw pagina grotendeels is geladen (TBT).
>https://web.dev/optimizing-content-efficiency-loading-third-party-javascript/

**4.Bepaalde resources van derden kunnen via lazy loading worden geladen met een façade**

In plaats van een insluiting van een derde partij rechtstreeks aan uw HTML toe te voegen, laadt u de pagina met een statisch element dat lijkt op de eigenlijke ingesloten derde partij. Het interactiepatroon zou er ongeveer zo uit moeten zien:
Bij laden: voeg gevel toe aan de pagina.
Bij mouseover: de façade maakt vooraf verbinding met bronnen van derden.
Bij klikken: de gevel vervangt zichzelf door het product van derden.
>https://developer.chrome.com/docs/lighthouse/performance/third-party-facades/?utm_source=lighthouse&utm_medium=lr

**5.Gebruikt geen passieve listeners om scrollprestaties te verbeteren**

Overweeg je touch- en event-listeners te markeren als passive om de scrollprestaties van je pagina te verbeteren.
>https://developer.chrome.com/docs/lighthouse/best-practices/uses-passive-event-listeners/?utm_source=lighthouse&utm_medium=lr

**6.Afbeeldingselementen hebben geen expliciete width en height.**

Een volgend probleem is dat de afbeeldingen geen expliciete width en height hebben. Hoe je dit kan oplossen is door een expliciete width en height in te stellen voor afbeeldingen om lay-out verschuivingen te verminderen en CLS te verbeteren (CLS).
>https://web.dev/optimize-cls/?utm_source=lighthouse&utm_medium=lr#images-without-dimensions

**7.Lever statische items met een efficiënt cachebeleid**

Een lange levensduur voor het cachegeheugen kan herhaalde bezoeken aan je pagina versnellen.
>https://developer.chrome.com/docs/lighthouse/performance/uses-long-cache-ttl/?utm_source=lighthouse&utm_medium=lr


