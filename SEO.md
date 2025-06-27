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
``
Next.js lo espone automaticamente sotto `/sitemap.xml`

### Perché è importante:
Migliora l’indicizzazione, soprattutto su siti grandi o di recente lancio.

---

## 🤖 Robots (crawler)

Un file di testo semplice che indica ai crawler cosa può o non può essere scandagliato. Si posiziona in /public/robots.txt o si genera dinamicamente con una route.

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
- “Scansiona tutto il sito tranne /admin”
- “Non indicizzare le pagine /api/*”
- “Qui trovi la sitemap”

> Utile per: proteggere sezioni private, migliorare l’efficienza della scansione, evitare duplicazioni.

### Cos'è un Crawler?
Un crawler è un programma automatico creato dai motori di ricerca (come Google, Bing, Yahoo...) che:
- Scansiona il tuo sito web
- Analizza il contenuto
- Segue i link alle altre pagine e inserisce (o aggiorna) le informazioni nel motore di ricerca.
> Il crawler di Google, ad esempio, si chiama Googlebot.