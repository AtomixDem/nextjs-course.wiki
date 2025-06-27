# SEO

Per I framework come Next.js, la SEO non è il loro forte e i motori di ricerca (come Google, ecc.) fanno fatica ad indicizzare siti del genere. Per ovviare a questo problema, Next.js mette a disposizione dei strumenti studiati proprio per migliorare la SEO.

---

## 📦 Sitemap
Un file XML che elenca tutte le pagine del tuo sito con informazioni su quando sono state aggiornate. Aiuta i motori di ricerca come Google a scoprire e indicizzare tutte le pagine importanti.

🔧 In Next.js (App Router):
Nel file `app/sitemap.ts`, inserisci:
```ts
import { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    { url: 'https://tuosito.com/', lastModified: new Date().toISOString(), changeFrequency: 'weekly', priority: 1 },
    { url: 'https://tuosito.com/blog', lastModified: new Date().toISOString(), changeFrequency: 'daily', priority: 0.8 },
  ];
}
```
Next.js lo espone automaticamente sotto `/sitemap.xml`

### Perché è importante:
Migliora l’indicizzazione, soprattutto su siti grandi o di recente lancio.

---

## 🤖 Robots (crawler)

Un file di testo semplice che indica ai crawler cosa può o non può essere scandagliato. Si posiziona in `/public/robots.txt` o si genera dinamicamente con una route.

Esempio:
```ts
User-agent: *
Disallow: /api/
Disallow: /admin/

Sitemap: https://tuosito.com/sitemap.xml
```

### Vantaggi:
- Impedisce la scansione di file inutili (es. widget o REST API)
- Può ridurre il carico sui crawler

Nel file robots.txt puoi dare istruzioni ai crawler, dicendo:
- “Scansiona tutto il sito tranne `/admin`”
- “Non indicizzare le pagine `/api/*`”
- “Qui trovi la sitemap”

> Utile per: proteggere sezioni private, migliorare l’efficienza della scansione, evitare duplicazioni.

### Cos'è un Crawler?
Un crawler è un programma automatico creato dai motori di ricerca (come Google, Bing, Yahoo...) che:
- Scansiona il tuo sito web
- Analizza il contenuto
- Segue i link alle altre pagine e inserisce (o aggiorna) le informazioni nel motore di ricerca.
> Il crawler di Google, ad esempio, si chiama Googlebot.

---

## 🌐 Web App Manifest

File usato da tue Progressive Web App (PWA) per definire nome, icona, tema e comportamento su mobile.
🔧 In `app/manifest.ts`:
```ts
export default function manifest() {
  return {
    name: 'Il Mio Sito',
    short_name: 'MioSito',
    start_url: '/',
    display: 'standalone',
    background_color: '#ffffff',
    theme_color: '#000000',
    icons: [
      { src: '/favicon-32x32.png', sizes: '32x32', type: 'image/png' },
      { src: '/android-chrome-192x192.png', sizes: '192x192', type: 'image/png' },
    ],
  };
}
```

### Importante per:
- Avere la tua app installabile sui dispositivi.
- Impostare layout e colori adeguati nel launcher.

---

## 📝 Metadata (Meta Tags & Structured Data)

Usa il componente `Metadata` o `Head` in Next.js per gestione:
- Titolo, descrizione, robots
- Open Graph / Social Media
- Structured Data (JSON‑LD / Schema.org)

### Titolo, descrizione, robots:

```jsx
<Head>
  <title>Pagina Esempio – Mio Sito</title>
  <meta name="description" content="Descrizione per SEO" />
  <meta name="robots" content="index,follow" />
  <link rel="canonical" href="https://tuosito.com/percorso" />
</Head>
```
- `robots`: controllo di indicizzazione, es. noindex,nofollow
- `canonical`: previene contenuti duplicati

### Open Graph / Social Media:

Open Graph è uno standard creato da Facebook che serve a controllare come viene mostrata una pagina quando viene condivisa sui social.
Quando condividi un link su WhatsApp, Facebook, LinkedIn o X (Twitter), vedi:
- Titolo
- Descrizione
- Immagine
- Link cliccabile
- Tutto questo viene da meta tag Open Graph nel tuo `<head>` HTML.

```jsx
<meta property="og:title" content="Titolo Pagina" />
<meta property="og:description" content="Descrizione..." />
<meta property="og:image" content="https://tuosito.com/image.png" />
<meta property="og:url" content="https://tuosito.com/percorso" />
<meta property="og:type" content="website" />
<meta name="twitter:card" content="summary_large_image" />
```
Cruciale per l’anteprima su Facebook, Twitter, WhatsApp...

### Structured Data (JSON‑LD / Schema.org):

Gli Structured Data sono informazioni semantiche che aggiungi al tuo sito per aiutare Google e altri motori a capire meglio il contenuto.
Non sono visibili all’utente, ma vengono letti dai crawler.
Il formato più usato è JSON-LD, secondo lo standard [schema.org](https://schema.org/).

Per esempio, aggiunge alla ricerca di Google un'immagine sulla destra, le recensioni e il tempo di preparazione:
<img width="696" alt="Screenshot 2025-06-27 alle 16 59 15" src="https://github.com/user-attachments/assets/5fc9be16-1162-4e3e-a0b0-fc8337a8ddaf" />

Nel tag `<script type="application/ld+json">` inserisci strutture come `Article`, `Product`, `FAQ`, ecc:
```jsx
<script type="application/ld+json" dangerouslySetInnerHTML={{
  __html: JSON.stringify({
    "@context": "https://schema.org",
    "@type": "Article",
    headline: "Titolo articolo",
    author: { "@type": "Person", name: "Nome Autore" },
    datePublished: "2025-05-01"
  })
}}/>
```
Aiuta i motori a comprendere meglio i tuoi contenuti, attivando rich result.