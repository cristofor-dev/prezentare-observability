# Observability — conținut prezentare

> Sursă de conținut pentru `index.html` (Reveal.js). Editează acest fișier — textul, ordinea,
> valorile din diagrame — apoi cere regenerarea `index.html`/`style.css` pe baza lui. Structura
> tehnică (SVG, clase CSS, animații) nu stă aici, doar conținutul editabil.

Format: fiecare `##` e un slide. Grupurile marcate „(secțiune verticală)" sunt slide-uri
navigabile cu săgeata jos, nu stânga/dreapta.

**Total: 19 slide-uri.**

---

## 0. Titlu

- Logo: marcă circulară (SVG) + „Computacenter Romania" — după modelul templateului Computacenter
- Kicker: `Internship · Ai x DevOps`
- Titlu: **Observability**
- Subtitlu: De ce trebuie să știm ce se întâmplă în aplicațiile noastre
- Footer: `Internship AI x DevOps · 13 august 2026` — placeholder, editează cu nume/rol prezentator dacă vrei
- Notițe vorbitor: Introducere scurtă — cine ești, de ce contează subiectul ăsta pentru ei ca dezvoltatori juniori.

## 1. Agendă

Kicker: `Agenda` · Titlu: Ce acoperim azi

1. Aplicația noastră
2. Monitoring vs Observability
3. Puțină istorie
4. De ce avem nevoie de observability
5. Cei trei piloni ai observability
6. Cum lucrează împreună cei trei piloni ai observability
7. Concepte conexe & unelte
8. Rezumat

---

## 2. Aplicația noastră (secțiune verticală, 3 slide-uri)

### 2.1 Arhitectură

Kicker: `Context` · Titlu: Aplicația noastră
Subtitlu: Un magazin online simplu

Diagramă (4 cutii, apar pe rând):
- **Frontend** → **API**
- **API** → **Bază de date**
- **API** → **Serviciu de plăți**

### 2.2 Un client cumpără ceva din aplicația noastră

Kicker: `Context` · Titlu: Un client cumpără ceva din aplicația noastră

Pași (stepper numerotat):
1. Apasă „Cumpără" pe pagina produsului
2. Frontend-ul trimite request către API
3. API-ul verifică stocul în baza de date
4. API-ul cere serviciului de plăți să proceseze cardul
5. Dacă totul e OK → comanda e confirmată

### 2.3 Într-o zi... (hook, combinat)

Kicker: `Realitatea` · Titlu: Într-o zi...

Două carduri:
- „Checkout-ul e lent" / „Am primit eroare" — *userii*
- „La mine merge..." — *echipa de dezvoltare*

Trei întrebări retorice:
- Ne uităm prin cod, la întâmplare?
- Reproducem local?
- Îl întrebăm pe user ce a făcut?

Concluzie: Nimeni nu știe exact **ce**, **unde** sau **de ce** — iar metodele clasice sunt **lente**.

Notițe vorbitor: Ăsta e hook-ul — o durere familiară oricui a lucrat într-o echipă de dev. Lasă loc pentru reacții.

---

## 3. Monitoring vs Observability (secțiune verticală, 3 slide-uri)

### 3.1 Monitoring

Kicker: `Concepte cheie` · Titlu: Monitoring
Icon: gauge/vitezometru

Urmărești metrici pe care **le-ai definit dinainte**

- CPU, memorie, uptime
- Răspunde la întrebări **anticipate**: „E serverul accesibil sau nu?"
- Bun pentru alertare pe probleme deja cunoscute

Notițe vorbitor: Monitoring = "known unknowns" — știi dinainte ce vrei să măsori, pentru că știi deja ce se poate strica.

### 3.2 Observability

Kicker: `Concepte cheie` · Titlu: Observability
Icon: busolă

Capacitatea de a **înțelege starea internă** a unui sistem doar din datele pe care le emite — fără cod nou ca să investighezi

- Răspunde la întrebări **neanticipate**: „De ce a durat request-ul userului X exact 8s, azi la 14:32?"

Notițe vorbitor: Observability = "unknown unknowns" — poți pune orice întrebare nouă, iar datele deja colectate îți oferă răspunsul.

### 3.3 Monitoring vs Observability (Venn + exemplu, combinat)

Kicker: `Concepte cheie` · Titlu: Monitoring vs Observability

Diagramă Venn (2 cercuri imbricate, apar pe rând):
- Cerc mic, „Monitoring" — conține: dashboard-uri fixe, alerte cunoscute
- Cerc mare, „Observability" (îl conține pe cel mic) — zona în plus conține: explorare ad-hoc, întrebări noi, context extins

Concluzie: Observability **include** monitoring — dar răspunde și la întrebări pe care nu le-ai anticipat

Exemplu contrastant: „E CPU > 90%?" *(monitoring)* vs. „De ce e lent DOAR pentru userii din România, după ora 14:00?" *(observability)*

---

## 4. Istoric (secțiune verticală, 2 slide-uri, timeline cu 6 noduri — condensat)

Noduri timeline: `'90–'00` · `2008` · `2013–14` · `2010–17` · `2018–19` · `2023–25`

### 4.1 De la mainframe la cloud

Noduri active: `'90–'00`, `2008`, `2013–14` (evidențiate împreună) · restul (`2010–17`, `2018–19`, `2023–25`) — neutre

- **'90–'00** — aplicații monolitice, un singur server; debugging = SSH + `grep` prin loguri
- **2008** — apar uneltele APM (AppDynamics, Dynatrace), tot pentru aplicații monolitice
- **2013–14** — cloud, containere, microservicii: aplicațiile devin distribuite, serverele apar și dispar automat

### 4.2 De la tracing la agenți AI

Noduri active: `2010–17`, `2018–19`, `2023–25` (evidențiate împreună) · restul (`'90–'00`, `2008`, `2013–14`) — parcurse

- **2010–17** — Google publică „Dapper"; apar Zipkin (2012) și Jaeger (2017) — tracing distribuit
- **2018–19** — termenul „observability" se popularizează; apare **OpenTelemetry**, un standard comun
- **2023–25** — agenți AI corelează automat cei trei piloni — observability devine „API pentru agenți"

---

## 5. De ce avem nevoie de observability azi

Kicker: `Motivație` · Titlu: De ce avem nevoie de observability azi

4 carduri:
- **Sisteme distribuite** — Un singur request poate trece prin 10+ servicii
- **Infrastructură efemeră** — Serverele și containerele apar și dispar automat, în funcție de request-uri
- **Deploy-uri frecvente** — Mai multe schimbări = mai multe lucruri care se pot strica, mai des
- **Complexitate imprevizibilă** — Nu poți anticipa fiecare mod în care un sistem se poate strica

Notițe vorbitor: Leagă direct de exemplul webshop-ului: checkout-ul trece prin frontend, API, bază de date, plăți — exact genul de sistem distribuit descris aici.

---

## 6. Cei trei piloni (secțiune verticală, 3 slide-uri — fără overview separat)

### 6.1 Logs

Kicker: `Pilonul 1` · Titlu: Logs
Subtitlu: Îți spun **CE** s-a întâmplat detaliat la un moment dat *(text & context)*

Exemplu log (card tip terminal):
```
[ERROR] 2026-08-12 14:32:07 payment-service: timeout la gateway Stripe după 30s (order_id=8841)
```

- Foarte detaliate — bune pentru a afla exact ce s-a întâmplat, dar greu de analizat la scară mare
- **Structured logging**: log-uri ca date (JSON), nu doar text — ușor de filtrat și căutat

### 6.2 Metrics

Kicker: `Pilonul 2` · Titlu: Metrics
Subtitlu: Îți spun **CÂT** de bine funcționează sistemul și **CÂND** apare o problemă *(alerte rapide & dashboards)*

Mini grafic: 6 bare, a 4-a (roșie) marcată „12% erori" — reprezintă un vârf de erori față de restul

Citat: „Rata de erori la checkout: 12% în ultimele 5 minute"

- **Counter** — crește mereu (nr. total de request-uri)
- **Gauge** — valoare curentă (nr. de useri activi acum)
- **Histogram** — distribuție (100ms, 500ms, 2s...)

Concluzie: Ieftine de stocat, bune pentru dashboard-uri și alerte

### 6.3 Traces

Kicker: `Pilonul 3` · Titlu: Traces
Subtitlu: Îți arată **UNDE** pe parcursul sistemului distribuit a apărut întârzierea sau eroarea

Badge: `trace_id` `8f3a21c9` — același trace_id reapare pe slide-ul „Cum lucrează împreună"

Diagramă waterfall (4 rânduri, proporționale):
| Serviciu | Durată | Notă |
|---|---|---|
| Frontend | 8.2s total | bara completă (0.3s peste API = overhead frontend) |
| API | 7.9s | aproape tot timpul Frontend-ului; conține apelurile către DB + Plăți |
| Bază de date | 50ms | bară minusculă intenționat, contrast cu Plăți |
| Plăți | 7.8s | ← apelul către plăți (evidențiat roșu, ~99% din API) |

Concluzie: Fiecare pas = un **segment** cu durată proprie — vezi imediat unde se pierde timpul

---

## 7. Cum lucrează împreună (un singur slide — flow + concluzie combinate)

Kicker: `Corelare` · Titlu: Cum lucrează împreună

4 noduri conectate prin săgeți, în ordine (arată *ordinea investigării*):
1. **Metric: erori depășește pragul**
2. **Alertă**
3. **Trace: span „Plăți" — 7.8s, anormal**
4. **Log: timeout gateway Stripe**

Sub noduri: un fir punctat verde, cu badge `trace_id 8f3a21c9` în mijloc, care leagă vizual toate cele 4 noduri —
arată *mecanismul* de corelare (același ID), separat de săgețile de deasupra (care arată doar ordinea).

Concluzie flow: Toate legate prin același `trace_id` — de la alertă la cauza reală, în secunde.

Concluzie finală: Cei trei piloni sunt utili separat, dar **puterea reală** vine din legătura dintre ei.

Exemplu (card tip terminal): `trace_id` 8f3a21c9 → apare în alertă, în trace și în log.

Notițe vorbitor: Ăsta e momentul de „aha" al prezentării — leagă tot ce au văzut până acum într-un flux concret, de la alertă la cauza reală.

---

## 8. Roluri & unelte (dictionary + tools, combinate — organizate după rol, nu după nume)

Kicker: `Ecosistem` · Titlu: Roluri & unelte

8 carduri (grid 4×2). Titlul cardului (h3) e **rolul/funcția** — nu numele tool-ului; tool-ul concret apare
dedesubt, ca răspuns la „cine face asta":
- **Colectare metrici** — Prometheus
- **Vizualizare & dashboards** — Grafana
- **Agregare loguri** — Loki
- **Analiză loguri** — Kibana (ELK)
- **Alerting & SLA** — Zabbix — notifică automat când un prag (SLA) e depășit
- **Tracing** — Jaeger, Tempo, Zipkin
- **Standard** — OpenTelemetry
- **Cloud managed** — AWS CloudWatch+X-Ray · Azure Monitor+Application Insights

Notițe vorbitor: Organizate după rol/funcție, nu după nume — fiecare card răspunde la „ce face" înainte de „cum se numește". Scopul e să recunoască numele când le vor întâlni la job.

---

## 9. OpenTelemetry, un exemplu

Kicker: `Standard` · Titlu: OpenTelemetry, un exemplu
Subtitlu: Așa arată instrumentarea apelului către Plăți, din exemplul nostru

Exemplu cod (card tip terminal, Python, cu comentariu + 2 termeni evidențiați):
```
# payment-service — instrumentăm apelul către Stripe
from opentelemetry import trace

tracer = trace.get_tracer("payment-service")

with tracer.start_as_current_span("call_payment_gateway") as span:
    span.set_attribute("order_id", 8841)
    span.set_attribute("gateway", "stripe")
    call_stripe_api(order)
```

- **tracer** — creează span-uri pentru o parte a aplicației (aici, payment-service)
- **span** — exact pasul „Plăți" pe care l-am văzut pe waterfall-ul de mai devreme, cu nume și durată
- atributele (`order_id`, `gateway`) devin căutabile — poți filtra „toate span-urile cu gateway=stripe care au durat >5s"

---

## 10. Recapitulare

Kicker: `Recapitulare` · Titlu: De reținut

3 carduri numerotate (badge-uri albastru/violet/portocaliu):
1. **Observability** ≠ monitoring — răspunde la întrebări pe care nu le-ai anticipat
2. Cei trei piloni — **logs, metrics, traces** — sunt mai puternici împreună decât separat
3. A apărut dintr-o nevoie reală: sisteme distribuite, cloud, complexitate crescândă

---

## 11. Final

Kicker: `Mulțumesc` · Titlu: Your turn now :)
