# Routing avanzato
Il routing (in italiano: _instradamento_) è il meccanismo attraverso cui un'applicazione web decide quale contenuto mostrare in base all’URL visitato dall’utente.

In pratica, quando un utente visita un indirizzo come https://tuosito.com/about, il sistema di routing capisce che deve mostrare la pagina "About". Quindi, il routing collega un percorso nell'URL (route) a un componente React o pagina da visualizzare.

> **In sintesi:**
> Il routing è il processo che permette di navigare tra diverse pagine o componenti dell'app in base all’URL, senza ricaricare l’intero sito.

In `Next.js` esistono 2 diversi tipi di Routing:
- **Route Dinamiche** (che si suddividono in "**Dinamiche**" e "**Dinamiche Catch-All**")
- **Route Raggruppate**

---

## 🔹 Route Dinamiche – `[slug]`

Una route dinamica serve per generare pagine in base a parametri variabili nell'URL.

Esempio: `/blog/[slug]/page.tsx`

Struttura dei file:
```csharp
app/
├── blog/
│   └── [slug]/
│       └── page.tsx ← (usa params.slug)
```

In Next.js, quando hai una pagina dinamica (es: `app/blog/[slug]/page.tsx`), il framework genera automaticamente un oggetto chiamato `params`, che contiene i parametri dell’URL.
```tsx
// app/blog/[slug]/page.tsx

export default function BlogPost({ params }: { params: { slug: string } }) {
  return <h1>Hai aperto il post: {params.slug}</h1>;
}

```
Quindi, se visiti `/blog/ciao` → mostra: `Hai aperto il post: ciao`.

---

## 🔸 Route Dinamiche "Catch-All" – `[...slug]`

Serve per catturare più segmenti dell’URL in un array.

Esempio: `/docs/[...slug]/page.tsx`

Questa route può corrispondere a:
```csharp
/docs/page.tsx
/docs/nextjs/page.tsx
/docs/nextjs/guide/page.tsx
/docs/nextjs/guide/italiano/page.tsx
```
> Ovviamente il file `/page.tsx` non verrà mostrato come ultima pagina, ma si vedrà solo l'ultimo pezzo dello SLUG.

Tutti questi valori saranno accessibili in:
```tsx
params.slug → string[] // (array di segmenti)
```

Questo metodo di Routing è molto utile, ma anche più complesso.

---

## 🟣 Route Raggruppate – `(cartella)`

Una cartella raggruppata serve per organizzare i file, **ma non appare nell’URL**.

Esempio struttura:
```csharp
app/
├── (blog-layout)/
│   └── blog/
│       └── [slug]/
│           └── page.tsx
```
In questo caso `(blog-layout)` è solo una cartella tecnica, usata ad esempio per layout condivisi e l’utente vedrà comunque un URL tipo `/blog/articolo`.

#### Quando usarlo?
Quando vuoi organizzare bene il progetto in cartelle senza però intaccare URL e SLUG

---

## 🧩 Confronto tra i 3 tipi di Routing

Tipo | Sintassi | Serve per | params.slug
-- | -- | -- | --
Dinamica | `[slug]` | un segmento dinamico | `string`
Catch-all | `[...slug]` | più segmenti dinamici | `string[]`
Raggruppata | `(cartella)` | organizzazione interna | —