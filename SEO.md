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