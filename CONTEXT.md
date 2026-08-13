# Context — prezentare-observability

## Ce e

Prezentare tip slide-deck despre observability, pentru un grup de 8 studenți dintr-un
program de internship. Scop: accesibilă, logică — ce e observability, de ce e nevoie de ea,
cum a evoluat istoric, conceptele de bază (logs/metrics/traces), pornind de la o aplicație
generică (un webshop simplu: Frontend → API → Bază de date → Serviciu de plăți) folosită ca
exemplu recurent pe tot parcursul.

## Stack

- Reveal.js (v5.1.0, via CDN — fără build step, fără npm install)
- `index.html` — toate slide-urile, ca HTML custom (carduri, stepper, timeline, diagrame SVG
  desenate de mână) — nu markdown, ca să permită iconițe/diagrame animate pe fragmente
- `style.css` — design system „Computacenter" (Albert Sans + JetBrains Mono, paletă
  Heritage/Foundation/Horizon Blue), fiecare slide e `light`/`dark`/`gradient` — vezi
  `data-background-color`/`data-background-gradient` pe fiecare `<section>`
- `continut.md` — **sursa de conținut editabilă**. Text, ordine slide-uri, valori din
  diagrame — totul editabil aici, fără HTML/SVG. Editează-l pe ăsta întâi când vrei să
  schimbi conținutul; apoi cere regenerarea `index.html` pe baza lui.

## Cum rulezi

Deschide `index.html` direct în browser (fără server local — nimic nu se fetch-uiește).
Săgeți stânga/dreapta între secțiuni, sus/jos în interiorul unei secțiuni (aplicație →
monitoring vs observability → istoric → cei trei piloni sunt organizate ca stive
verticale). `S` deschide speaker notes.

## Structura conținutului (19 slide-uri)

1. Titlu · Agendă
2. Aplicația generică (webshop) + hook-ul „Într-o zi..."
3. Monitoring vs Observability — definiții + diagramă Venn
4. Istoric — condensat în 2 slide-uri (mainframe→cloud, tracing→agenți AI), timeline cu 6 noduri
5. De ce e nevoie de observability azi
6. Cei trei piloni — Logs, Metrics, Traces (definite CE/CÂT+CÂND/UNDE), fiecare cu exemplu din webshop
7. Cum lucrează împreună — flow + fir vizual `trace_id` sub noduri
8. Roluri & unelte — organizate după funcție (nu nume): Prometheus, Grafana, Loki, Kibana,
   Zabbix, Jaeger/Tempo/Zipkin, OpenTelemetry, AWS/Azure
9. OpenTelemetry — exemplu de cod
10. Recapitulare · Final

## Deploy

- **Repo**: https://github.com/cristofor-dev/prezentare-observability (public)
- **Live** (GitHub Pages, branch `main`, root): https://cristofor-dev.github.io/prezentare-observability/
- Git inițializat local în acest folder (nu la rădăcina `Aplicatii/`), identitate locală
  `cristofor-dev` — nu global.

## Status

**CONFIGURAT** — deck complet (19 slide-uri), deployat live pe GitHub Pages.

**Last updated:** 2026-08-13
