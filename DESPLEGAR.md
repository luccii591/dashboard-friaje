# Desplegar FRIAJE+ en Vercel — 3 minutos

## Opción A — Web (sin instalar nada, la más fácil)
1. Entra a https://vercel.com y crea una cuenta gratis (con tu GitHub o email).
2. Clic en **Add New… → Project → Deploy** (o arrastra esta carpeta a https://vercel.com/new).
3. Cuando pregunte el directorio raíz, deja la carpeta tal cual (detecta `public/`).
4. Clic en **Deploy**. En ~30 s te da una URL tipo `https://friaje-plus.vercel.app`.
5. Esa URL es la que pegas en el **campo 9** del formulario.

## Opción B — Terminal (si tienes Node instalado)
```bash
npm i -g vercel
cd friaje-plus-dashboard
vercel --prod
```
Sigue el login (abre el navegador una vez) y al final imprime la URL pública.

## ¿Qué se publica?
Todo el contenido de `public/`:
- `index.html` — el tablero
- `lib/` — MapLibre GL (local)
- `data/` — datos oficiales (GeoJSON del Perú + cifras CENEPRED)

No hay build ni backend. Es un sitio estático 100% gratuito en el plan free de Vercel.
