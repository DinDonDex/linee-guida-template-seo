[⬅ Indice](../README.md)  ·  **Intento: Informazionale**

[← News / Articolo editoriale](04-news.md) · [FAQ / Pagina domande →](06-faq.md)

# Glossario / Definizione

> Il template della query "cos'è X": vince la **definizione secca** in apertura, in linguaggio semplice, con esempi concreti e una rete di termini correlati. Analisi di una pagina 1ª organica e citata in AI Overview — con un paradosso sui dati strutturati.

`query: "cos'è l'inflazione"` · `esemplare: Banca d'Italia` · `rilevato: 08.07.2026`


## 1. Cosa mostra la SERP

Per "cos'è X" la SERP apre in modalità **dizionario**: l'AI Overview dà la definizione (con pronuncia e audio) e cita le fonti. Chi ha la definizione più chiara e autorevole viene ripreso.


![SERP cos'è l'inflazione](../screenshots/serp-inflazione.png)

***google.it/search?q=cos'è+l'inflazione** — l'AI Overview apre con la definizione ("L'inflazione è l'aumento generalizzato e continuativo dei prezzi…") citando 10 siti; *Banca d'Italia è tra le fonti ed è il 1º organico*, con la sua definizione come snippet. Sotto, il box PAA ("Qual è la causa?", "Chi si avvantaggia?", "3 tipi?").*

- **Definizione in AI Overview** — Google genera la definizione dalle fonti. Serve una **frase-definizione secca** e citabile in cima alla pagina.
- **People Also Ask** — "causa?", "chi si avvantaggia?", "3 tipi?": sotto-domande che il glossario può coprire con una sezione FAQ.
- **Autorevolezza** — Su un tema YMYL (finanza) Google premia fonti istituzionali: qui Banca d'Italia.


## 2. Anatomia dell'ATF

Il template glossario deve rispondere nella prima riga e offrire una rete di termini correlati. Ecco gli elementi, numerati.


![ATF Banca d'Italia](../screenshots/bdi-atf.jpeg)

***economiapertutti.bancaditalia.it/…/inflazione** — l'ATF (banner cookie e email-alert chiusi per la cattura).*

1. **Breadcrumb visibile**  ✅ ok  
   "Home / Notizie e rubriche / In parole semplici / Cos'è l'inflazione?". Orientamento chiaro. Peccato non sia marcato a schema (vedi sezione 4).
2. **H1 come domanda**  ✅ ok  
   "Cos'è l'inflazione?" Ricalca esattamente la query "cos'è X".
3. **Definizione secca in apertura**  ✅ ideale  
   "L'**inflazione** è l'aumento generalizzato dei prezzi dei beni… e dei servizi…". Termine in grassetto, esempi concreti (cibo, taglio di capelli). È la frase ripresa come snippet e in AI Overview: definizione + esempi = massima estraibilità.
4. **Linguaggio "in parole semplici"**  ✅ ok  
   Spiegazione piana, senza gergo. Perfetta per featured snippet e per gli assistenti AI.
5. **Box esempio concreto**  ✅ ok  
   "Cento euro oggi non valgono come cento euro domani" (l'esempio di Mario). Fissa il concetto e aumenta il tempo di lettura.
6. **Navigazione glossario (termini correlati)**  ✅ ideale  
   Sidebar "IN PAROLE SEMPLICI": Cos'è la borsa? / il tasso di interesse? / lo spread?… Rete di voci sorelle: è l'internal linking che rende il glossario un cluster.


## 3. Below the fold

In chiusura, altri agganci al cluster e un segnale di soddisfazione utente.


![BTF Banca d'Italia](../screenshots/bdi-btf.jpeg)

***Chiusura pagina** — "Vedi altri articoli della categoria" (Inflazione, Deflazione, Risparmio), il widget *"Hai trovato utile questo contenuto? Sì/No"* e il footer istituzionale con siti correlati, contatti e social.*

1. **Termini/categorie correlate**  ✅ ok  
   Tag "Inflazione / Deflazione / Risparmio". Espande la rete semantica verso concetti adiacenti.
2. **Widget di feedback**  ✅ ok  
   "Hai trovato utile questo contenuto?" Segnale di soddisfazione e miglioramento continuo dei contenuti.
3. **Footer istituzionale (E-E-A-T)**  ✅ ok  
   Siti correlati, indirizzo, contatti, social. Rafforza l'identità dell'editore autorevole.


## 4. Dati strutturati — il paradosso

Qui la lezione più interessante: la pagina è 1ª organica e citata in AI Overview, ma **non ha alcun dato strutturato**. L'autorevolezza fa ranking anche senza schema — ma resta un'occasione persa.


> ❗ **Riscontro** — Nessun JSON-LD in pagina: **manca `DefinedTerm`**, **manca `BreadcrumbList`** (nonostante il breadcrumb sia visibile) e **manca `FAQPage`** (nonostante le PAA evidenti). Su un sito meno autorevole questi assenze peserebbero molto di più.


```json
// JSON-LD consigliato per una voce di glossario (assente nell'esemplare)
{
  "@context": "https://schema.org",
  "@type": "DefinedTerm",
  "name": "Inflazione",
  "description": "Aumento generalizzato e continuativo dei prezzi di beni e servizi, che riduce il potere d'acquisto della moneta.",
  "inDefinedTermSet": {
    "@type": "DefinedTermSet",
    "name": "In parole semplici — Glossario",       // il glossario
"url": "https://…/in-parole-semplici/"
  }
}

// + BreadcrumbList (il breadcrumb è già visibile: marcarlo)
// + FAQPage con le PAA: "Qual è la causa?", "3 tipi di inflazione?"…
```


## 5. Verdetto


**✅ Fa bene**

- H1 come domanda "Cos'è X?" allineato alla query
- Definizione secca in apertura, termine in grassetto + esempi
- Linguaggio semplice, ideale per snippet e AI
- Box esempio concreto
- Breadcrumb visibile
- Navigazione glossario (voci sorelle) + termini correlati
- Autorità istituzionale + widget di feedback

**⚠️ Migliorerei**

- Aggiungere `DefinedTerm` + `BreadcrumbList`
- Sezione FAQ con le PAA + `FAQPage`
- Mostrare una data di aggiornamento/revisione
- Isolare una frase-definizione di 1 riga per lo snippet


## 6. Checklist del template Glossario

- [ ] **ATF** · Breadcrumb visibile + `BreadcrumbList`
- [ ] **ATF** · H1 come domanda "Cos'è X?" / "Significato di X"
- [ ] **ATF** · **Definizione secca in 1-2 frasi** in apertura (termine in grassetto)
- [ ] **ATF** · Linguaggio semplice + esempio concreto
- [ ] **Corpo** · Definizione estesa, tipi/varianti, formula se pertinente
- [ ] **Corpo** · Sezione FAQ che copre le PAA del termine
- [ ] **Cluster** · Navigazione glossario + termini/sinonimi correlati (link interni)
- [ ] **BTF** · Data di aggiornamento/revisione (soprattutto YMYL)
- [ ] **Schema** · `DefinedTerm` + `inDefinedTermSet`
- [ ] **Schema** · `FAQPage` se presente sezione FAQ + `BreadcrumbList`


---

[← News / Articolo editoriale](04-news.md) · [⬆ Indice](../README.md) · [FAQ / Pagina domande →](06-faq.md)
