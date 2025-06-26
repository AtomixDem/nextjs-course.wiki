# Cos'è un Middleware in Next.js?

Un middleware è una funzione che si esegue prima che una richiesta HTTP venga completata. Serve per intercettare, analizzare o modificare le richieste in ingresso prima che la pagina venga caricata.

> ✅ Si esegue tra l’utente e la pagina, e non mostra nulla: può solo reindirizzare, bloccare, modificare header/cookie o lasciare passare.

---

## 🔍 Esempio d’uso comune
- Controllo autenticazione (bloccare utenti non loggati)
- Localizzazione (reindirizzare in base alla lingua)
- Logging o monitoraggio richieste
- Filtri personalizzati (IP ban, referrer, ecc.)

---

## 📁 Dove si crea?

Il middleware si mette nella root del progetto:
```
/middleware.ts
```

---

## 📍 Dove si applica?

Per default il middleware si applica a tutte le rotte, ma puoi limitarlo con il file matcher.

### ✏️ Configurazione opzionale:
```ts
// middleware.ts
export const config = {
  matcher: ['/dashboard/:path*', '/profile/:path*'], // solo su queste rotte
};
```

---

## 🧠 Come funziona dietro le quinte?

Il middleware è:
- Eseguito sul server (Edge Runtime) quindi è molto veloce
- Non può accedere al DOM o a `useState`
- Può leggere: `request.url`, `headers`, `cookies`, `geo`, `ip`, `user-agent`, ecc.
- Può rispondere con: `NextResponse.redirect`, `NextResponse.rewrite` e `NextResponse.next()`

---

## 🧪 Esempi pratici

### Esempio base:
```ts
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const isLoggedIn = request.cookies.get('authToken');

  if (!isLoggedIn) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next(); // lascia passare
}
```

### Redirect se non autenticato:
```ts
if (!request.cookies.get('session')) {
  return NextResponse.redirect(new URL('/login', request.url));
}
```

### Redirect in base alla lingua:
```ts
const lang = request.headers.get('accept-language')?.split(',')[0];

if (lang?.startsWith('it')) {
  return NextResponse.redirect(new URL('/it' + request.nextUrl.pathname, request.url));
}
```

### Blocca IP bannati:
```ts
const bannedIps = ['1.2.3.4', '5.6.7.8'];

if (bannedIps.includes(request.ip ?? '')) {
  return new NextResponse('Accesso negato', { status: 403 });
}
```