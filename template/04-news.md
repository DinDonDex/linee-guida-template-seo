[⬅ Indice](../README.md)  ·  **Intento: Informazionale**

[← How-to / Tutorial](03-howto.md) · [Glossario / Definizione →](05-glossario.md)

# News / Articolo editoriale

> Il template dell'attualità: vince chi arriva prima, con **timestamp preciso**, struttura a **piramide invertita** e schema `NewsArticle`. Analisi sul campo della notizia di punta del giorno nel box Top Stories.

`notizia: esplosione fabbrica fuochi, Rieti` · `esemplare: tg24.sky.it` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Per un fatto di cronaca la SERP apre con il box **"Notizie principali" (Top Stories)**: un carosello di testate sullo stesso evento. La valuta di scambio è la **tempestività** (ogni card mostra "2 ore fa", "36 minuti fa") e l'affidabilità della fonte.


![SERP con box Notizie principali](../screenshots/serp-news-rieti2.png)

***google.it — box "Notizie principali"** — lo stesso evento da più testate (Sky TG24 in evidenza, la Repubblica, ANSA, Adnkronos, RaiNews), ciascuna con *logo fonte, thumbnail e timestamp*. Sotto, i risultati organici con freshness ("2 ore fa —").*

- **Top Stories** — Ingresso riservato a fonti idonee a Google News. Serve `NewsArticle`, HTTPS, URL stabile e pubblicazione rapida.
- **Timestamp = ranking** — La freschezza è esplicita in SERP. Data **e ora** precise, marcate a schema, sono decisive.
- **Thumbnail** — Ogni card ha un'immagine: serve un'immagine in evidenza di qualità, `<img>` con crediti.
- **Diversità di fonti** — Google mostra più testate: l'autorevolezza del publisher e la copertura originale contano.


## 2. Anatomia dell'ATF

L'ATF di una news deve dire subito **cosa, dove, quando** e da quando. Ecco gli elementi, numerati sullo screenshot.


![ATF Sky TG24](../screenshots/sky-atf.jpeg)

***tg24.sky.it/cronaca/2026/07/08/…** — l'ATF della notizia (overlay rimossi per la cattura).*

1. **Occhiello di sezione**  ✅ ok  
   "CRONACA" in rosso sopra l'H1. Colloca la notizia; surrogato del breadcrumb (che a schema esiste come `BreadcrumbList`).
2. **H1 informativo**  ✅ ok  
   "Esplosione in una fabbrica di fuochi d'artificio in provincia di Rieti: due morti". Sintetizza il fatto con i dati chiave; ottimo per SERP e social.
3. **Timestamp preciso**  ✅ ideale  
   "08 lug 2026 - 12:21" con `datetime` ISO completo. Data **e ora**: il segnale di freschezza del template news.
4. **Immagine + credito**  ✅ ok  
   Foto in evidenza con "©Ansa". Diventa thumbnail in Top Stories; il credito è corretto per contenuti d'agenzia.
5. **Lead / sommario (standfirst)**  ✅ ok  
   Paragrafo in corsivo con capolettera che riassume il fatto. È l'occhiello esteso: risponde subito ed è estraibile.
6. **Barra Discover / Fonti Preferite**  ✅ ok  
   "Ascolta", "Google Discover", "Fonti Preferite", "Condividi". Ottimizzazione esplicita per Discover e per farsi seguire come fonte.
7. **Firma del giornalista**  ⚠️ assente  
   Nessun autore nominato. Su una news firma + ruolo rafforzano l'E-E-A-T; meglio esporli con `author`.


## 3. Corpo a piramide invertita e correlati

Il corpo mette prima l'essenziale, poi i dettagli, poi il contesto. In chiusura, i moduli che rilanciano l'utente nel flusso di attualità.


![Corpo a piramide invertita con immagine e didascalia, poi moduli Cronaca](../screenshots/sky-btf-crop.jpeg)

***Corpo + chiusura** — attacco con chi/cosa/dove/quando, poi dettagli e *contesto* (il precedente incidente del 2023); immagine con didascalia e credito; infine i moduli *"Cronaca: Ultime notizie"* e *"i più letti"*.*

1. **Piramide invertita**  ✅ ok  
   Vittime e dinamica in apertura, approfondimenti e precedente storico in coda. Massimizza l'informazione utile nei primi paragrafi (e l'estraibilità).
2. **Immagine con didascalia e credito**  ✅ ok  
   "Un'immagine del luogo… ©Ansa". Contestualizza e attribuisce correttamente.
3. **Moduli di rilancio**  ⚠️ generici  
   "Ultime notizie" e "i più letti" di sezione. Funzionano per l'engagement, ma meglio aggiungere **correlati specifici** all'evento (speciale/approfondimenti sul tema).


## 4. Dati strutturati

Il markup del template è `NewsArticle` (già presente qui) con date precise, immagine e publisher. Per una notizia in evoluzione con aggiornamenti minuto-per-minuto si usa `LiveBlogPosting`.


```json
// JSON-LD — NewsArticle (presente nell'esemplare)
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Esplosione in una fabbrica di fuochi d'artificio…: due morti",
  "image": "https://…/hero.jpg",
  "datePublished": "2026-07-08T08:45:00+02:00",   // ora precisa
"dateModified": "2026-07-08T12:21:00+02:00",
  "author": { "@type":"Person", "name":"Nome Giornalista" },  // ← da aggiungere
"publisher": {
    "@type": "NewsMediaOrganization",
    "name": "Sky TG24",
    "logo": { "@type":"ImageObject", "url":"https://…/logo.png" }
  }
}

// Notizia in diretta → @type: "LiveBlogPosting" con liveBlogUpdate[] datati
```


## 5. Verdetto


**✅ Fa bene**

- Schema `NewsArticle` + `BreadcrumbList`
- Occhiello di sezione + H1 informativo
- Timestamp preciso (data e ora, con datetime ISO)
- Immagine in evidenza con credito
- Lead/standfirst estraibile
- Corpo a piramide invertita con contesto
- Barra Google Discover / Fonti Preferite

**⚠️ Migliorerei**

- Firma del giornalista (autore) visibile + a schema
- Breadcrumb visibile oltre all'occhiello
- Correlati specifici all'evento (non solo moduli di sezione)
- Se la notizia evolve: `LiveBlogPosting` con update datati
- Alt descrittivi sulle immagini


## 6. Checklist del template News

- [ ] **ATF** · Occhiello/sezione + breadcrumb + `BreadcrumbList`
- [ ] **ATF** · H1 informativo con i dati chiave del fatto
- [ ] **ATF** · **Timestamp preciso** (data e ora) + `datetime` ISO
- [ ] **ATF** · Immagine in evidenza come `<img>` con credito e alt
- [ ] **ATF** · Lead/standfirst che riassume il fatto
- [ ] **ATF** · Firma giornalista/testata visibile
- [ ] **Corpo** · **Piramide invertita**: essenziale → dettagli → contesto
- [ ] **Corpo** · Aggiornamenti datati se la notizia evolve
- [ ] **Corpo** · Immagini/video con didascalia e credito
- [ ] **BTF** · Correlati specifici all'evento + tag di attualità
- [ ] **Schema** · `NewsArticle` (o `LiveBlogPosting`) con date, image, author, publisher
- [ ] **Tech** · Idoneità Google News: HTTPS, URL stabile, pubblicazione rapida


---

[← How-to / Tutorial](03-howto.md) · [⬆ Indice](../README.md) · [Glossario / Definizione →](05-glossario.md)
