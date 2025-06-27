# Cos’è un CDN (Content Delivery Network)?

Un CDN è una rete globale di server che:
- Distribuisce i file statici (immagini, video, CSS, JS...)
- Serve i file dall’origine più vicina geograficamente all’utente
- Riduce drasticamente i tempi di caricamento

> Esempi di CDN famosi: Bunny.net, Cloudflare, Akamai, ImageKit, Vercel CDN (integrato in Next.js).

---

## 🎯 Perché usare un CDN per le immagini?

Vantaggio | Descrizione
-- | --
✅ Caricamento più veloce | Riduce i tempi di risposta globalmente
✅ Compressione automatica | Riduce la dimensione mantenendo la qualità
✅ Formati moderni supportati | Es. WebP, AVIF, ecc.
✅ Lazy loading integrato | Carica solo quando serve
✅ Ottimizzazione responsive | Diverse dimensioni per ogni dispositivo

---

## 🛠️ In Next.js: `next/image` + CDN

Next.js ha un componente nativo chiamato `<Image />` che ottimizza automaticamente le immagini (lazy loading, responsive, formati moderni, cache, ecc.).

### 1. Abilita il tuo CDN (es. Cloudinary, Imgix, Vercel, ecc.):
Se le immagini sono hostate esternamente con un CDN, devi configurare il dominio in `next.config.js`:
```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "res.cloudinary.com", // metti qui il dominio del tuo CDN
        pathname: "/**",                // accetta tutte le immagini
      },
    ],
  },
};

export default nextConfig;
```

### 2. Usa il componente `<Image />`:
```tsx
import Image from 'next/image';

export default function Hero() {
  return (
    <Image
      src="https://res.cloudinary.com/tuo-account/image/upload/v1234567890/foto.jpg"
      alt="Descrizione immagine"
      width={800}
      height={600}
      priority // per evitare lazy loading nella Hero
    />
  );
}
```
Next.js:
- ottimizza le dimensioni
- converte in WebP
- usa il CDN
- fa il lazy loading automatico

