# 🔠 Componenti built-in

I componenti built-in di Next.js sono semplici componenti (come in React, leggi la guida [qui](https://github.com/AtomixDem/react-course/wiki/Componenti)) che però sono già stati creati e importati durante l'installazione del Framework.

Di seguito vedremo i principali componenti built-in importati automaticamente in `Next.js`.

---

## 🔗 Componente `Link`

Per andare in una nuova pagina da quella corrente premendo un tasto o un link, possiamo usare 2 modi simili ma differenti:

### Tag `<a>` classico:
Per spostarsi nel modo classico da una pagina all'altra possiamo linkarla usando il tag `<a>` con `href=""`. In questo modo però l'utente dovrà scaricare la nuova pagina dal web server impiegando però magari più tempo per visualizzarla.
```html
<a href="/pagina2">Pagina successiva</a>
```

### Componente `<Link>`:
Il componente built-in <Link> di Next.js permette di abilitare il prefetching automatico: quando l'utente carica una pagina, Next.js scarica in anticipo anche le pagine collegate tramite `<Link>` presenti in quella vista. Questo rende la navigazione tra le pagine quasi istantanea, dando l'impressione che l’utente resti sempre sulla stessa pagina, senza dover attendere ulteriori caricamenti dal server.

Per funzionare, **è necessario importare questo componente** in alto nella pagina in cui si vuole usare.

```tsx
import Link from "next/link";

export default function Pagina() {
    return (
        <>
            <Link href="/pagina2">Pagina successiva</Link>
        </>
    );
}
```

Possiamo utilizzare `<Link>` anche per diversi collegamenti: 
#### Link dinamici (Routing Dinamico):
```tsx
<Link href="/articoli/${articoloID}">Articolo</Link>
```
#### Link interni alla pagina:
```tsx
<Link href="/about/#team">Team Section</Link>
```
#### Utilizzo di `replace`:
Quando clicchi su un <Link>, Next.js aggiunge una nuova voce nella cronologia. Questo significa che l'utente può tornare indietro con il pulsante "Indietro" del browser.

Quando clicchi sul <Link replace>, Next.js sostituisce la voce corrente nella cronologia del browser. In questo modo, non si può tornare indietro alla pagina precedente usando il pulsante "Indietro".
```tsx
<Link href="/new-page" replace>Replace route</Link>
```

#### Utilizzo di `scroll`:
Questo attributo controlla se, dopo la navigazione, la pagina deve scrollare automaticamente in alto (top).

Se `scroll={true}`, quando clicchi su un <Link>, Next.js scrolla automaticamente in cima alla pagina (top: 0) dopo il cambio di rotta.

Se `scroll={false}`, quando clicchi su un <Link>, mantiene la posizione dello scroll attuale, quindi la nuova pagina sarà visualizzata con lo stesso offset verticale.

```tsx
<Link href="/pagina2" scroll={true}>Pagina successiva</Link>
```

#### Altri attributi:
- `prefetch`: abilita (o disabilita) il precaricamento automatico della pagina linkata in background. Questo attributo è `true` di default, quindi, Next.js inizia a scaricare la pagina linkata non appena il link entra nel viewport (cioè diventa visibile).
- `shallow `: permette di navigare verso una nuova rotta senza eseguire il data fetching lato server (come getServerSideProps, getStaticProps, o getInitialProps).
> In questo esempio, se sei già su `/profilo`, cambiando solo la query string, Next.js non ricaricherà i dati della pagina, ma aggiornerà solo l’URL e il componente se necessario.
> ```tsx
> <Link href="/profilo?tab=posts" shallow={true}>Visualizza post</Link>
> ```
- `local`: se usi la localizzazione (i18n) in Next.js, locale ti permette di forzare una lingua specifica per quel link. Viene usato se vuoi offrire link per cambiare lingua o se gestisci contenuti multi-lingua e vuoi forzare un determinato locale.

---

## 🏞️ Componente `<Image>`

Per mostrare un'immagine su una pagina, possiamo usare 2 modi simili ma differenti:

### Tag `<img>` classico:
Per mostrare un'immagine nel modo classico possiamo farlo usando il tag `<img>` con `src=""`. In questo modo però l'immagine non sarà ottimizzata come può fare il componente `<Image>`.
```html
<img src="/Logo.jpg"></img>
```

### Componente `<Image>`:

Per aggiungere delle immagini nella nostra pagina, possiamo usare il componente built-in `<Image>`.

Per funzionare, **è necessario importare questo componente** in alto nella pagina in cui si vuole usare. Inoltre è obbligatorio specificare le dimensioni dell'immagine con `width` e `height`, altrimenti la pagina produrrà un errore e non verrà caricata.

```tsx
import Image from "next/image";

export default function Immagine() {
    return (
        <>
            <Image src="/Logo.jpg" width={244} height={245} alt="Vecchio logo di AtomixDem"></Image>
        </>
    );
}
```

Questo componente è pensato per ottimizzare automaticamente le immagini. Se utilizziamo il componente `<Image>` per mostrare un'immagine, Next.js ottimizzerà il file dell'immagine convertendolo in formato `.webp`. Inoltre, possiamo aggiungere altri attributi che ci aiutano nell'ottimizzazione. Questo componente di default è responsive.


```tsx
import Image from "next/image";

export default function Immagine() {
    return (
        <>
            <Image 
            src="/Logo.jpg"
            alt="Vecchio logo di AtomixDem"
            sizes="(max-widh: 768px) 100vw, 50vw"
            fill
            style={{objectFit: "cover"}}
            ></Image>
        </>
    );
}
```
> **`sizes`** serve a dire al browser quanto spazio occuperà l'immagine a seconda della larghezza del viewport (schermo). Questo permette al browser di scaricare la versione dell'immagine più adatta, migliorando le performance.

> **`fill`** permette all'immagine di riempire tutto lo spazio disponibile sulla pagina. Quando si utilizza questo attributo, non bisogna mettere `width` e `height`, altrimenti la pagina produrrà un errore.

> **`style`** ci permette di aggiungere dello stile personalizzato all'immagine.

Altri attributi:
- `quality`: ci permette di decidere la qualità dell'immagine che ci serve (`quality={75}` va da 1 a 100)
- `priority`: possiamo decidere di dare la priorità di caricamento a questa immagine (`priority={true}`)
- `loading`: il caricamento può essere `eager` o `lazy` in base alla priorità dell'immagine
- `onLoad` e `onError`: esegue azioni per un determinato evento
> ```tsx
> <Image 
>     src="/Logo.jpg"
>     onLoad={() => console.log('Image loaded')}
>     onError={(e) => console.error('Image failed to load', e)}
> ></Image>
> ```

#### Gestire immagini con un CDN:
Per poter gestire le immagini di un sito tramite CDN e quindi prendendole da un altro server tramite URL (per evitare di occupare troppo spazio nel web server in cui risiede Next.js, per esempio in Vercel), puoi seguire la guida apposita [qui](https://github.com/AtomixDem/nextjs-course/wiki/Gestione-immagini-via-CDN).

---

## 📂 Componente `<Script>`

Per importare e caricare uno script, possiamo usare 2 modi simili ma differenti:

### Tag `<script>` classico:
Per caricare uno script possiamo farlo usando il tag `<script>` con `src=""`, ma senza la possibilità di gestire ulteriori cose.
```html
<script src="/script.js"></script>
<script src="https://kit.fontawesome.com/13b5932c36.js"></script>
```

### Componente `<Script>`:

Questo componente ci permette di:
- Caricare in modo ottimizzato script esterni
- Avere un controllo sul momento di caricamento
- Prevenire il blocco del rendering

Per funzionare, **è necessario importare questo componente** in alto nella pagina in cui si vuole usare.

Abbiamo la possibilità di decidere la "strategia" con cui caricare lo script:
- `beforeInteractive`: Carica lo script prima l'interattività
- `afterInteractive`: Carica lo script dopo l'interattività
- `lazyOnload`: Carica lo script dopo tutto il resto (usato per script pesanti da caricare)
- `worker`: carica lo script all’interno di un Web Worker, cioè fuori dal thread principale del browser (main thread). Questo significa che lo script: non blocca il rendering della pagina, viene eseguito in parallelo al resto della pagina, non ha accesso diretto al DOM ma solo a funzionalità disponibili nei Web Workers (come fetch, postMessage, ecc.).
> Per "interattività" si intende quando la pagina diventa effettivamente interattiva per l'utente.

```tsx
import Script from "next/script";

export default function Script() {
    return (
        <>
            <Script src="https://kit.fontawesome.com/13b5932c36.js" strategy="beforeInteractive"></Script>
        </>
    );
}
```

#### Scrivere il codice di uno script inline:
```tsx
import Script from "next/script";

export default function Script() {
    return (
        <>
            <Script id="show-banner">
                {`document.getElementById('banner').classList.remove('hidden')`}
            </Script>
        </>
    );
}
```

#### Eseguire codice in base a determinati eventi:
```tsx
import Script from "next/script";

export default function Script() {
    return (
        <>
            <Script
                src="/analytics.js"
                onReady={() => console.log('Script loaded')} // Quando lo script è pronto
                onLoad={() => console.log('Script loaded')} // Quando lo script è stato caricato
                onError={(e) => console.error('Script failed to load', e)} // Quando lo script genera un errore
            ></Script>
        </>
    );
}
```

#### Sicurezza CSP:

L'attributo `nonce` nel componente <Script> di Next.js è legata alla sicurezza, in particolare alla Content Security Policy (CSP).

```tsx
<Script
  src="https://example.com/tracker.js"
  nonce="mioNonceUnico123"
/></Script>
```

Il nonce (number used once) è un token univoco che può essere associato agli script inline o esterni per dire al browser “Questo script è sicuro, eseguilo.” È una contromisura contro gli attacchi XSS (Cross-Site Scripting).

Puoi usarlo se:
- Stai implementando una Content Security Policy forte che blocca script inline o esterni non autorizzati
- Vuoi permettere l’esecuzione solo di script firmati da te (tramite nonce)
- Il tuo sito è particolarmente sensibile a rischi XSS (es. gestisce dati utente, finanza, login, ecc.)

Da ricordare:
- Il `nonce` dovrebbe essere rigenerato per ogni richiesta (token casuale, lato server)
- Mai hardcodare il `nonce` se la tua applicazione è pubblica o in produzione
- Deve coincidere con il valore specificato nella tua CSP