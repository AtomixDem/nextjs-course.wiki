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

export default async function UsersPage() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");
  const users = await response.json();

  return (
    <div className="max-w-4xl mx-auto p-8">
        <h1 className="text-2xl font-bold mb-4">Utenti</h1>
        <div className="grid gap-4">
            {users.map((user) => (
                <div key={user.id} className="p-4 bg-slate-100 rounded">
                    <h2 className="font-bold">{user.name}</h2>
                    <p className="text-slate-400">{user.email}</p>
                </div>
            ))}
        </div>
    </div>
  );
}
```
> Il fetching avviene sul server, e l'HTML viene pre-renderizzato già con i dati.

>`async` e `await` sono strumenti per gestire codice asincrono, cioè codice che non si esegue tutto subito, ma aspetta una risposta esterna (come un’API o un file).
> **In parole semplici:**
> - `async` dice: “questa funzione può fare cose che richiedono tempo (es: fetch dati)”
> - `await` dice: “fermati e aspetta che questa cosa finisca prima di continuare”

### Vantaggi:
- Ottimo per SEO (contenuto già pronto)
- Performance migliorata
- Sicurezza (nessun accesso diretto al backend dal client)

### Caching del server:
Per default, `fetch()` in Next.js usa la cache.

**Per disabilitare il caching:**
```tsx
export default async function UsersPage() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users",
    {
      cache: "no-store", // Forza l'uso della cache
    }
  );
  const users = await response.json();
```

**Per aggiornare ogni tot secondi (ISR):**
```tsx
export default async function UsersPage() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users",
    {
      next: { revalidate: 60 }, // Rende la cache valida per 60 secondi
    }
  );
  const users = await response.json();
```

**Per forzare l'uso della cache:**
```tsx
export default async function UsersPage() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users",
    {
      cache: "force-cache", // Forza l'uso della cache
    }
  );
  const users = await response.json();
```

---

🔸 Data Fetching lato Client

Quando vuoi che il fetch avvenga dopo il caricamento della pagina, lo fai in un Client Component (con "use client"). In questa situazione, visto che la pagina è già stata caricata e bisogna aspettare solo il caricamento del fetching, la pagina `loading.tsx` non può funzionare e quindi, se vogliamo, dobbiamo gestirlo noi direttamente nella pagina.

Esempio:
```tsx
"use client";
import { useEffect, useState } from "react";

export default function ClientUsersPage() {
  const [users, setUsers] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setIsLoading(false);
      });
  }, []);

  if(isLoading) {
    return <div className="max-w-4xl mx-auto p-8">Caricamento...</div>;
  }

  return (
    <div className="max-w-4xl mx-auto p-8">
      <h1 className="text-2xl font-bold mb-4">Utenti (Client Fetch)</h1>
      <div className="grid gap-4">
        {users.map((user) => (
          <div key={user.id} className="p-4 bg-slate-100 rounded">
            <h2 className="font-bold">{user.name}</h2>
            <p className="text-slate-400">{user.email}</p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

#### Quando usare il fetching client-side?

✅ Se:
- Vuoi fare interazioni dinamiche (es. filtri, input utente)
- I dati non servono per SEO
- I dati dipendono da un’azione dell’utente (es. click)

🚫 Se vuoi prestazioni e SEO, è meglio usare il server-side.