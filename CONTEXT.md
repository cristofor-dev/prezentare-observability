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
- `style.css` — temă dark modernă (Space Grotesk + Inter + JetBrains Mono), gradient
  violet→cyan, carduri glass, glow-uri
- `continut.md` — **sursa de conținut editabilă**. Text, ordine slide-uri, valori din
  diagrame — totul editabil aici, fără HTML/SVG. Editează-l pe ăsta întâi când vrei să
  schimbi conținutul; apoi cere regenerarea `index.html` pe baza lui.

## Cum rulezi

Deschide `index.html` direct în browser (fără server local — nimic nu se fetch-uiește).
Săgeți stânga/dreapta între secțiuni, sus/jos în interiorul unei secțiuni (aplicație →
istoric → cei trei piloni → corelare sunt organizate ca stive verticale). `S` deschide
speaker notes.

## Structura conținutului

1. Aplicația generică (webshop) — introduce exemplul
2. Ce se întâmplă când ceva nu merge — hook-ul
3. Monitoring vs Observability — diferența cheie
4. Istoric — de la syslog/SSH la APM, microservicii, Dapper/Zipkin/Jaeger, OpenTelemetry
5. De ce e nevoie de observability azi
6. Cei trei piloni — Logs, Metrics, Traces, fiecare cu exemplu din webshop
7. Cum lucrează împreună — corelare via trace_id, de la alertă la log
8. Concepte conexe (SLI/SLO/SLA, dashboards, alerting) + unelte populare — scurt
9. Recapitulare + întrebări

## Status

**CONFIGURAT** — deck complet, gata de prezentat/editat. Nu are încă export PDF sau
deploy — dacă devine recurentă, ia în calcul Vercel pentru hosting static.

**Last updated:** 2026-08-12
