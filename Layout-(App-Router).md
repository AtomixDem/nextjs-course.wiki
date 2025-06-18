# Layout in Next.js

Un layout in Next.js è un componente speciale che definisce la struttura comune di tutte (o alcune) pagine della tua applicazione. Viene usato per elementi condivisi come:
- Navbar
- Footer
- Sidebar
- Struttura HTML
- Temi
- Autenticazione

### Vantaggio principale: mantiene lo stato tra le pagine:

I principali vantaggi dei layout in Next.js sono:
- Riutilizzabili su più pagine
- Possono essere Server side o Client side
- Possono fetchare dati
- Mantengono lo stato dei componenti quando cambi pagina

---

## 📁 Dove si definisce un layout?

Con l’App Router (usando /app al posto di /pages), Next.js ti permette di definire un layout in qualsiasi cartella:
```
app/
├── layout.tsx   ← layout principale (obbligatorio)
├── page.tsx     ← pagina della home
├── about/
│   └── page.tsx
├── blog/
│   └── layout.tsx ← layout secondario per tutte le pagine del blog
│   └── page.tsx
```

---

## ⚠️ Attenzione: I layout non supportano hook client-side (di default)

Poiché i layout sono componenti server, non puoi usare useState, useEffect o altri hook React al loro interno. Se vuoi farlo, devi aggiungere:
```tsx
"use client";
```
in cima al file. Ma normalmente è meglio che il layout resti "server", e che i componenti client (come la Navbar) siano separati.

---

## 🛠 Esempio di Layout

```tsx
export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="it">
      <body>

        <Navbar></Navbar>
        {children}
        <Footer></Footer>

      </body>
    </html>
  );
}
```
In questo esempio abbiamo aggiungi il componente `<Navbar>` in alto e il componente `<Footer>` in basso. L'elemento `{children}` rappresenta il contenuto della pagina che ovviamente cambierà in base alla pagina richiesta.