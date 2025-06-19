# File speciali
I file speciali sono file con nomi riservati (come loading.tsx, error.tsx, not-found.tsx, ecc.) che Next.js riconosce automaticamente e usa per gestire comportamenti particolari della tua app, come:
- Mostrare un caricamento
- Gestire errori
- Gestire le pagine non trovate (404)
- Creare layout dinamici o riutilizzabili

> Non li devi importare manualmente: Next.js li usa in automatico se presenti nella struttura `/app`.

---

## ⏳ Loading file - `loading.tsx`

Il file di loading (caricamento) serve a mostrare uno skeleton o animazione di caricamento mentre una pagina o un layout sta caricando dati. React incapsula il contenuto in un wrapper `<Suspense>`, mostrando la UI definita in `loading.js` fino a quando il contenuto non è pronto. È utile per migliorare la UX, evitando che l’utente stia su una pagina vuota o con uno spin che carica.

Esempio di loading:

<img src="https://github.com/user-attachments/assets/b034f29c-b884-4f97-972d-76294525735b" alt="Descrizione" width="65%"/>

---

## 🚨 Error file - `error.tsx`

Il file di errore serve per gestire errori runtime di una pagina o layout:
- È un Error Boundary, quindi intercetta errori JavaScript
- Deve essere un client component (inizia con `"use client"`)
- Puoi usare `error.message` e un bottone `reset()` per riprovare

In poche parole, se per qualche motivo c'è un errore durante il caricamento delle pagine che si trovano insieme al file `error.tsx`, Next.js manderà l'utente su questa pagina con una schermata personalizzata da noi con l'errore.

---

## ❌ Global error file - `global-error.tsx`

È la versione "globale" di `error.js`, destinata a coprire errori nell’intera app o nelle parti root come `layout.tsx` o `template.tsx`.
È necessario includere <html> e <body> perché sovrascrive l’intera struttura root.

> Non si attiva in dev mode, dove viene mostrato l’errore overlay di React; in produzione serve per fallback restauro pagina.

---

## 🔍 Not found file - `not-found.tsx`

Gestisce gli errori 404 interni: se una pagina o risorsa non viene trovata (usando `notFound()` da `'next/navigation'`), mostra la UI definita in `not-found.js`.

Utile per creare pagine “pagina non trovata” personalizzate, oltre al comportamento predefinito di Next.js.
Può essere definito a livello globale (`app/not-found.tsx`) o in segmenti specifici come `/blog/not-found.tsx`.

---

## 🧩 Template file - `template.tsx`

È un tipo speciale di layout che viene rigenerato ad ogni navigazione, anche se non aggiorna il layout completo.
Utile quando vuoi che una parte della UI (es. sidebar dinamica) si aggiorni ad ogni accesso alla pagina figlia, mantenendo il layout, ma non permanentemente come un layout standard. Quindi **non mantiene lo stato** dei componenti.

---

## ✅ Esempio strutturale delle cartelle con i file speciali
```
app/
├─ layout.tsx
├─ loading.tsx
├─ error.tsx
├─ global-error.tsx
├─ not-found.tsx
├─ page.tsx
└─ blog/
   ├─ layout.tsx
   ├─ loading.tsx
   ├─ error.tsx
   ├─ not-found.tsx
   └─ [slug]/
      └─ page.tsx
```
- `blog/error.tsx` intercetta errori solo nelle pagine e componenti dentro `app/blog/`
- `blog/loading.tsx` mostra skeleton durante i fetch nella sezione blog
- `global-error.tsx` protegge da errori in `layout.tsx` o `template.tsx`
- `not-found.tsx` mostra pagina 404 personalizzata quando `notFound()` è invocato

---

## ⏮️ Pulsante "Riprova"

Per le pagine `error.tsx`, `global-error.tsx` e `not-found.tsx`, possiamo inserire un tasto per riprovare il caricamento del contenuto:

```tsx
<button onClick={() => reset()}>
  Riprova
</button>
```