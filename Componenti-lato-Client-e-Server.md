# Componenti lato Client e Server

Una delle differenze più grandi tra `Next.js` e `React` è il fatto di avere di default le pagine e componenti lato server. Mentre con React il sito è totalmente tasto client come SPA (Single Page Application), in Next.js è totalmente l'opposto.

Di default quando andiamo a creare una nuova pagina o un nuovo componente in `Next.js`, esso sarà automaticamente lato server senza specificare nulla. Vediamo prima cosa significa che un componente è lato server o lato client e quali sono i pro e contro.

## 🎖️ **Pro** e **Contro** di avere componenti lato Server (Server component)

✅ Pro | ❌ Contro
-- | --
Meno JavaScript inviato al client | Niente interattività
Ottimizzato per SEO | Dipendono dal server
Accesso diretto a dati sensibili | Non supportano hook/reactivity
Possono usare caching e streaming

## ❓ Cosa sono i componenti lato Server e lato Client

Un componente **lato Server** viene utilizzato per dati che devo essere semplicemente mostrati senza interazione.

Un componente **lato Client** viene utilizzato per creare interazione tra l'utente e il sito.

#### Quando conviene utilizzarli?
- `Server Components`: mostrare dati statici o dinamici che non richiedono interazione (blog, dashboard dati, ecc.).
- `Client Components`: usare dove serve interattività (form, pulsanti, modali, conteggi dinamici).

> È consigliato lasciare la UI principale (layout, menu, dati) lato server e incapsulare le parti interattive dentro componenti client.

## Come specificare un componente lato Client

Abbiamo detto che in `Next.js` ogni componente che andiamo a creare, di default è lato Server (quindi senza possibilità di interazione). Quindi per poter specificare che un determinato componente (pulsante, form, ecc.) deve essere di lato Client, è necessario inserire la stringa `'use client';` all'inizio del codice del relativo componente (come prima riga).

```tsx
'use client'; // Aggiungi se il componente deve essere lato Client
import { useState } from 'react';

export function LikeButton({ postId }) {
  const [likes, setLikes] = useState(0);
  return <button onClick={() => setLikes(likes + 1)}>Like {likes}</button>;
}
```