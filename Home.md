# 📘 Guida per il Framework `Next.js`:

Questa wiki raccoglie tutte le nozioni essenziali che ti permettono di lavorare in modo efficace con **React** e **Next.js**, coprendo sia aspetti frontend che backend.

---

## 📌 Indice delle sezioni

### 🔁 API Route
Le API Route ti permettono di scrivere codice backend (server-side) all'interno di Next.js, creando endpoint RESTful senza la necessità di Express. Sono ideali per interagire con database, gestire autenticazioni, inviare email o ricevere dati da moduli.

---

### 🧱 Componenti built-in
Next.js offre componenti integrati come `<Link>`, `<Image>`, `<Head>`, `<Script>`, ecc. Questi componenti migliorano performance, SEO e UX, e sono ottimizzati per l’ambiente server/client di Next.js.

---

### 🔄 Componenti lato Client e Server
Con l’App Router, puoi specificare se un componente deve girare sul client o sul server tramite direttive come `"use client"`. Questo ti consente di ottimizzare il comportamento del codice in base al contesto di esecuzione.

---

### 📦 Data Fetching e Caching
Next.js supporta il recupero dati sia lato server che client. Include sistemi avanzati di caching automatico, revalidazione e strategie come ISR (Incremental Static Regeneration) per migliorare performance e freschezza dei dati.

---

### ⚙️ File speciali
Next.js introduce file speciali come `error.tsx`, `loading.tsx`, `not-found.tsx`, `template.tsx` e `global-error.tsx`. Ognuno di questi file gestisce comportamenti specifici per errori, caricamento, fallback o visualizzazione dinamica delle pagine.

---

### 🧩 Layout (App Router)
I layout permettono di mantenere una struttura coerente (es. navbar, sidebar, footer) tra le pagine, **preservando lo stato** durante la navigazione. Sono molto utili per non ricaricare completamente l’interfaccia a ogni cambio di rotta.

---

### 🧱 Middleware
I middleware sono funzioni che si eseguono **prima** di servire una pagina o API. Servono a gestire redirect, autenticazione, blocchi IP o localizzazione. Possono intercettare e modificare la richiesta in modo efficiente.

---

### 🌄 Ottimizzazione immagini con CDN
Utilizzando il componente `<Image />` e configurando i CDN, Next.js ottimizza automaticamente le immagini per dimensione, formato e caricamento lazy. Questo migliora sensibilmente le prestazioni e la user experience.

---

### 🖥️ Rendering delle pagine
Next.js supporta diversi metodi di rendering: SSG (Static Site Generation), SSR (Server Side Rendering) e ISR (Incremental Static Regeneration). Ogni metodo è adatto a diversi tipi di contenuti e flussi di dati.

---

### 🧭 Routing avanzato
Oltre alle rotte base, Next.js supporta routing dinamico, catch-all e raggruppamenti. Questo consente di costruire URL flessibili e gestire parametri dinamici con precisione, mantenendo una struttura chiara e scalabile.

---

### 🚀 SEO
Next.js include funzionalità SEO native come metadata dinamici, gestione dei tag `<head>`, `robots.txt`, `sitemap.xml`, Open Graph e dati strutturati. Tutti elementi fondamentali per migliorare la visibilità nei motori di ricerca.

---

### 🛠️ Server Actions
Le Server Actions sono una nuova funzionalità che consente di eseguire funzioni server-side direttamente dai componenti, senza passare da API route. Sono ideali per form submission, azioni rapide e codice backend integrato.

---

✍️ **Ultimo aggiornamento:** Giugno 2025  
👨‍💻 **Autore:** Simone Cerelli
