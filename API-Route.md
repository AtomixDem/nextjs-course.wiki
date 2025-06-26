# Cos'è un’API Route?

Un’API Route in Next.js è un file che ti permette di scrivere backend (server-side) direttamente dentro la tua app Next.js, come se fosse un mini server Express.

Serve per creare endpoint API, ovvero URL che:
- Accettano richieste (GET, POST, ecc.)
- Elaborano dati (es. salvataggio nel database)
- Restituiscono risposte JSON
> 🧠 È come avere un piccolo server Node.js integrato, senza usare Express o Fastify.

---

## 📁 Dove si trova?

Le API Route si creano solo nella cartella /pages/api, quindi funzionano solo se usi il Pages Router (non App Router).

📦 Struttura:
```
/pages
  └── /api
       └── saluta.ts     <-- API route
```
> Ogni file dentro /api diventa automaticamente un endpoint accessibile via URL!

---

## ✨ Esempio base

📁 `/pages/api/saluta.ts`
```ts
import type { NextApiRequest, NextApiResponse } from 'next';

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  res.status(200).json({ messaggio: 'Ciao Simone!' });
}
```
📡 Se vai su http://localhost:3000/api/saluta, otterrai:
```json
{
  "messaggio": "Ciao Simone!"
}
```

---

## 🔁 Supporta tutti i metodi HTTP

Puoi controllare il tipo di richiesta (GET, POST, PUT, DELETE…):
```ts
export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === 'POST') {
    const nome = req.body.nome;
    res.status(200).json({ saluto: `Ciao ${nome}!` });
  } else {
    res.status(405).end(); // Method Not Allowed
  }
}
```

---

## 🧠 Quando si usa un’API Route?

✅ Quando vuoi:
- Salvare/modificare/eliminare dati dal database
- Proteggere azioni che devono avvenire sul server
- Creare backend senza un server esterno
- Creare un webhook, un login, un upload, ecc.

---

## 🔐 Vantaggi

Vantaggio | Descrizione
-- | --
✅ Facile da usare | Basta un file .ts o .js
✅ Senza Express | Usa Node.js direttamente
✅ Sicuro | Tutto gira lato server
✅ Accessibile via fetch | Puoi chiamarla dai tuoi componenti client
✅ Scalabile | Ogni route è modulare