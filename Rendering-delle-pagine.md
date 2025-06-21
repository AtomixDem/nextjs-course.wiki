# Rendering delle pagine
Il rendering è il processo che trasforma il codice (JSX, dati, logica) in una pagina HTML visibile nel browser.

Next.js supporta diversi tipi di rendering, ognuno con vantaggi e casi d’uso diversi:

Tipo | Dove avviene? | Quando avviene?
-- | -- | --
**SSG** (Static) | Durante la build | Prima che l’utente visiti
**SSR** (Server) | Al momento | Ogni volta che l’utente apre la pagina
**ISR** (Static + Update) | Durante build + dopo | Statico, ma aggiornabile dopo tempo

---

## 🟢 Static Site Generation (SSG)

Con il rendering SSG, Next.js genera la pagina HTML al momento del build (deploy).

**Questo significa che:**
- I dati vengono fetchati una volta sola
- L’HTML viene creato in anticipo
- Il server serve file già pronti

**Caratteristiche:**
- Super veloce (è statico!)
- Ottimo per SEO
- Non cambia se i dati cambiano (a meno che non ricompili tutto)

Questo tipo è molto utile e comodo quando si hanno pagine con molto contenuto (come Documentazioni, Blog, ecc.).

Esempio:
```tsx
// app/page.tsx (o pages/index.js)

export default async function Home() {
  const res = await fetch("https://api.example.com/posts", {
    cache: "force-cache", // caching statico
  });
  const data = await res.json();

  return <div>{data[0].title}</div>;
}
```

---

## 🔵 Server Side Rendering (SSR)

La pagina viene generata dinamicamente sul server ogni volta che un utente la visita, quindi sul momento.

**È utile se:**
- I dati cambiano spesso
- L’utente deve sempre vedere dati aggiornati

**Caratteristiche:**
- Più lento (ogni utente riceve HTML generato in tempo reale)
- SEO ok
- Dati sempre freschi

Esempio:
```tsx
export default async function Page() {
  const res = await fetch("https://api.example.com/news", {
    cache: "no-store", // niente cache
  });
  const data = await res.json();

  return <div>{data[0].title}</div>;
}
```

## 🟡 Incremental Static Regeneration (ISR)

È una via di mezzo tra SSG e SSR:
- Next.js genera la pagina in modo statico al primo build
- Dopo un certo tempo, rigenera la pagina in background (senza bloccare gli utenti)
- Serve HTML aggiornato solo quando è il momento

**Caratteristiche:**
- Statico, ma aggiornabile (es: ogni 60 secondi)
- Ottimo per siti che si aggiornano periodicamente
- Performance eccellente

Esempio:
```tsx
export default async function BlogPage() {
  const res = await fetch("https://api.example.com/blog", {
    next: { revalidate: 60 }, // aggiorna ogni 60s
  });
  const data = await res.json();

  return <div>{data[0].title}</div>;
}
```

---

## 🧠 Quando e cosa scegliere tra SSG, SSR e ISR

Scenario | Tipo consigliato
-- | --
Pagine informative statiche (About, FAQ) | ✅ SSG
Blog o articoli aggiornati ogni giorno | ✅ ISR
Dashboard con dati personalizzati | ✅ SSR
Pagine con login o dati utente live | ✅ SSR
Landing page con contenuto fisso | ✅ SSG

## 📌 Sintesi delle performance

Tecnica | HTML generato… | Dati aggiornati? | Veloce? | SEO?
-- | -- | -- | -- | --
SSG | al build | ❌ no | ✅ sì | ✅
SSR | ogni richiesta | ✅ sì | ❌ no | ✅
ISR | al build + update | ✅ ogni x sec | ✅ sì | ✅

## 🔍 Next.js come sa quale usare?

Dipende da come usi fetch():
- `cache: "force-cache"` → SSG
- `cache: "no-store"` → SSR
- `next: { revalidate: X }` → ISR