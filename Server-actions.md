# Cos’è una Server Action?

Una Server Action è una funzione che:
- Viene eseguita sul server
- Può essere chiamata direttamente dal client
- Gestisce azioni, come: form, invio dati, modifiche al database, login, ecc.

> ✅ È il sostituto moderno di API route + fetch, molto più comodo e sicuro.

Deve avere dei requisiti:
- Usare App Router (`/app`)
- Il file con la server action deve iniziare con:
```tsx
'use server'
```

---

## 💡 A cosa serve?

- Salvare/modificare dati nel database
- Eseguire operazioni protette (es. inviare un’email, aggiornare un profilo)
- Gestire i form senza scrivere fetch manuali
- Automatizzare azioni lato server in modo tipizzato e sicuro

### 🧪 Esempio base:

Supponiamo di voler inserire un nome nel database con un form:
📁 `/app/actions.ts`
```tsx
'use server'

export async function salvaNome(formData: FormData) {
  const nome = formData.get('nome');
  console.log("Nome ricevuto:", nome);
  // esempio: salva nel DB
}
```

📁 `/app/page.tsx`
```tsx
import { salvaNome } from './actions';

export default function HomePage() {
  return (
    <form action={salvaNome}>
      <input type="text" name="nome" placeholder="Inserisci il nome" />
      <button type="submit">Invia</button>
    </form>
  );
}
```
> 🔁 Il form invia i dati direttamente alla funzione server-side, senza passare da un’API fetch.

### Cosa puoi farci:
- Inviare messaggi
- Creare o aggiornare utenti
- Scrivere nel database
- Eseguire operazioni protette con token o JWT
- Costruire form super veloci e semplici (anche validazione)

---

## 🔐 Perché è sicuro?

Le Server Actions:
- Non vengono mai eseguite dal browser (sono sul server)
- Non inviano mai il contenuto della funzione al client
- Sono tipizzate (se usi TypeScript)
- Non devi creare route API manualmente

---

## 💡 Server Action con parametri diretti

Puoi anche creare una Server Action che non usa un form, ma viene chiamata manualmente:
📁 `/app/actions.ts`
```tsx
'use server'

export async function aggiungiContatto(nome: string, email: string) {
  // logica server-side
  console.log("Contatto:", nome, email);
}
```

E poi dal client:
📁 `/app/page.tsx`
```tsx
'use client'
import { aggiungiContatto } from './actions';

function Bottone() {
  return (
    <button onClick={() => aggiungiContatto('Simone', 'simone@email.it')}>
      Aggiungi
    </button>
  );
}
```
> ✅ In questo modo chiami una funzione server-side da un componente client. Next.js gestisce tutto sotto al cofano.

---

## 🎯 Vantaggi delle Server Actions

Vantaggio | Descrizione
-- | --
✅ Sicurezza | Il codice gira solo sul server
✅ Meno codice | Niente route API + fetch + serializzazione
✅ Migliore esperienza Dev | Tipizzazione end-to-end, meno errori
✅ Funziona con form HTML nativo | Non servono librerie aggiuntive

---

🧠 Confronto: Server Action vs API Route tradizionale

Cosa | API Route | Server Action
-- | -- | --
Dove scrivo fetch | nel client | sparisce, gestito da Next
Sicurezza | ok, ma più complesso | ✅ solo server
Tipizzazione | manuale | automatica con TypeScript
Verbosità | alta (molti file) | 🔽 ridotta al minimo