# L’Alliance

Site public de l’équipe L’Alliance sur [alliance.liut.me](https://alliance.liut.me/).
Vite compile les sept pages HTML et leurs fichiers CSS et JavaScript.

## Développement

```bash
npm ci
npm run dev
npm run build
npm run preview
```

Utiliser une version de Node compatible avec Vite 8 (20.19+ ou 22.12+).

## Publication

Le domaine public est servi par **Cloudflare Workers Static Assets**. Le Worker
`alliance-liut` publie le dossier `dist/`, selon `wrangler.jsonc`. Depuis le
commit à publier, avec l’accès Cloudflare au Worker :

```bash
npm ci
npm run build
npx wrangler deploy --message "$(git rev-parse --short HEAD)"
```

Le workflow GitHub Pages existant est indépendant du déploiement Cloudflare.
Après publication, rapprocher le commit du message de version dans **Workers &
Pages → alliance-liut → Deployments**. Vérifier les pages et les images de
partage sur le domaine public :

```bash
curl -fsSI https://alliance.liut.me/a-team-workshops
curl -sSI https://alliance.liut.me/a-team-workshops.html
curl -fsSI https://alliance.liut.me/assets/og/a-team-workshops.jpg
curl -fsS https://alliance.liut.me/sitemap.xml
```

## Pages

| URL publique | Contenu |
|---|---|
| `/` | Offres, cas terrain, expertises, équipe et formulaire de contact |
| `/a-team-workshops` | Ateliers de décision en huis clos avec le CODIR |
| `/a-team-open` | Format avec l’écosystème |
| `/manifeste` | La Grande Bifurcation |
| `/rejoindre` | Équipe et participation |
| `/mentions-legales` | Mentions légales |
| `/politique-confidentialite` | Politique de confidentialité |

Les fichiers d’entrée gardent l’extension `.html`. Cloudflare sert leurs URL
sans extension et redirige les anciennes URL. Utiliser les URL publiques dans les liens, les canoniques, les cartes de
partage et le plan de site.

## Ressources

- `src/styles/tokens.css` contient les variables de contraste, de typographie et d’espacement.
- `public/membres/` contient les portraits optimisés. Les originaux restent dans `sources/`.
- `public/assets/og/` contient les images de partage.
- Le formulaire utilise FormSubmit. Les liens de prise de rendez-vous pointent vers Cal.com.
