# AGENTS.md

## Project Overview
Astro + Tailwind v4 static site for munyaal.com.mx (marketing website for Luums and iLogs products).

## Commands
- `npm run dev` - Start dev server at localhost:4321
- `npm run build` - Build to `./dist/`
- `npm run preview` - Preview production build locally

## Deployment
Push to `main` triggers CI/CD to DigitalOcean Kubernetes:
1. Builds `dockerfile.prod` → `registry.digitalocean.com/munyaal-docr/munyaal/website:<sha7>` (DOCR)
2. Deploys to the `websites` namespace: deployment/container `munyaal-website`

- `.k8s/manifest.yaml` es la fuente de verdad: `Certificate/munyaal-website-tls`
  (Issuer `letsencrypt-munyaal`, DNS01 DigitalOcean) + Deployment, Service e
  Ingress `munyaal-website` en `websites` para `munyaal.com.mx`.
- `www.munyaal.com.mx` está preparado para redirigir (308, conserva path y
  query) al apex con `from-to-www-redirect`. Hoy no tiene registro DNS, así que
  no resuelve; al agregar el `A` correspondiente el redirect funciona sin
  volver a migrar. Nunca declarar `www` como `rules.host` en un ingress: nginx
  omite la annotation si otro ingress declara ese host.
- El wildcard `munyaal-com-mx-tls` de `websites` pertenece a
  `enlacesplaya-website-legacy` (`enlaces.munyaal.com.mx`); no estrechar sus
  SANs ni reutilizarlo para este sitio.
- El CI apunta al deployment nuevo: aplicar los cambios en el cluster **antes**
  de pushear a `main`.
- El tag del manifest es el último baseline (`c8dbb2f`); el CI lo sobrescribe
  con el SHA del commit en cada push.

## Key Files
- `src/layouts/Layout.astro` - Base layout
- `src/pages/` - Route pages (index, about, contact, luums, ilogs)
- `src/components/` - Reusable components
- `src/utils/contants.ts` - Constants (note: typo in filename)

## Notes
- Uses Tailwind v4 via Vite plugin (no tailwind.config.js needed)
- No lint/typecheck/test scripts configured
- File `src/utils/contants.ts` has typo (should be "constants")