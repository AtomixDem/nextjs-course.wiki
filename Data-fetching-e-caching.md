# Data Fetching in Next.js

Il data fetching è il processo con cui un’app scarica dati da un’API, un file, un database o un’altra fonte prima di mostrarli a schermo.

Next.js ti permette di fare data fetching:
- Dal server (predefinito)
- Dal client (manualmente)
- Con caching intelligente integrato

---

## 🔹 Data Fetching lato Server (Server-side)

In Next.js 13+ con App Router, ogni `page.tsx` è server component per default, quindi puoi usare direttamente `fetch()` o accedere a dati. Essendo lato server i dati vengono caricati prima di mostrare la pagina al client.

Esempio:
```tsx
// app/blog/page.tsx

export default async function BlogPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  const posts = await res.json();

  return (
    <div>
      <h1>Blog</h1>
      <ul>
        {posts.slice(0, 5).map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```
> Il fetching avviene sul server, e l'HTML viene pre-renderizzato già con i dati.

### Vantaggi:
- Ottimo per SEO (contenuto già pronto)
- Performance migliorata
- Sicurezza (nessun accesso diretto al backend dal client)

### Caching del server:
Per default, `fetch()` in Next.js usa la cache.

**Per disabilitare il caching:**
```tsx
await fetch(url, { cache: "no-store" });
```
**Per aggiornare ogni tot secondi (ISR):**
```tsx
await fetch(url, { next: { revalidate: 10 } });
```