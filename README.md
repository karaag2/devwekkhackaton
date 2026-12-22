# DevWeek Hackathon

Plateforme de hackathon pour la DevWeek 2026 au Niger : site de l'événement, inscription des participants et tableau de bord, en français, anglais et espagnol.

**Démo :** https://devweekhackaton.vercel.app

![Page d'accueil de la DevWeek](docs/apercu.webp)

## Où en est le projet

| Partie | État |
|---|---|
| Site de l'événement et traductions | En ligne |
| Comptes (e-mail, GitHub, GitLab, Google) | En place, relié à la base |
| Formulaire d'inscription au hackathon | En place, relié à la base |
| Tableau de bord (équipes, planning, classement, soumissions) | Interface prête, avec des données d'exemple |
| Espace de travail (éditeur de code, texte, tableau blanc) | Utilisable seul, sans synchronisation entre membres |

## Stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Prisma 7, PostgreSQL, Better Auth, next-intl, Zod, React Hook Form, Monaco, TipTap, Excalidraw.

## Architecture

```text
src/
  app/[locale]/
    (auth-standard)/      connexion et création de compte
    (registration)/       inscription au hackathon
    (dashboard)/          équipes, planning, soumissions, espace de travail
  app/actions/            actions serveur (inscription, profil)
  components/             interface et outils de collaboration
  lib/                    authentification, base, validation
  messages/               textes fr, en, es
  proxy.ts                langue et protection des pages privées
prisma/schema.prisma      événements, équipes, soumissions, notation, mentorat, ateliers
```

Quelques choix :

- **Validation partagée :** les schémas Zod de `lib/validations.ts` servent aux formulaires et aux actions serveur.
- **Connexions à la base :** le pool PostgreSQL est limité à une connexion par instance, car chaque fonction serverless ouvre le sien.
- **Session :** `proxy.ts` ne la lit que pour les pages privées et les pages de connexion.

## Lancer en local

Prérequis : Node.js 20.19 ou plus récent, et une base PostgreSQL.

```bash
git clone https://github.com/karaag2/devwekkhackaton.git
cd devwekkhackaton
npm install
```

Créer un fichier `.env` :

```bash
DATABASE_URL="postgresql://utilisateur:motdepasse@localhost:5432/devweek"
BETTER_AUTH_SECRET=""      # chaîne aléatoire longue
BETTER_AUTH_URL="http://localhost:3000"
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Facultatif : connexion par un service tiers
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""
GITLAB_CLIENT_ID=""
GITLAB_CLIENT_SECRET=""
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
```

Puis créer les tables et démarrer :

```bash
npx prisma db push
npm run dev
```

Le site répond sur http://localhost:3000. La migration présente dans `prisma/migrations` date de la première version sous SQLite, d'où l'usage de `db push` avec PostgreSQL.

## Statut

Prototype en ligne. Rôle exact pendant la DevWeek (projet de concours ou plateforme utilisée) : [à confirmer].
