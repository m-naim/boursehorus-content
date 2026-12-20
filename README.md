# 📚 Dépôt de Contenu Boursehorus (Blog, Guides, Analyses)

Ce dépôt contient l'ensemble des contenus rédigés en Markdown/MDX pour l'application **Boursehorus**.

## 📂 Structure du Contenu
- `blog/` : Articles de blog généraux (`*.mdx`)
- `guide/` : Guides pédagogiques et académie d'investissement (`*.mdx`)
- `analyse/` : Analyses fondamentales d'entreprises (`*.mdx`)
- `authors/` : Profils des auteurs (`*.md`)

## ✍️ Rédiger un nouvel article
1. Créez votre fichier `.mdx` dans le dossier approprié (`blog/`, `guide/`, `analyse/`).
2. Renseignez l'en-tête Frontmatter (titre, date, résumé, tags).
3. Effectuez un `git commit` et `git push` sur la branche `main`.
4. Le site principal **Boursehorus** sera automatiquement mis à jour via Webhook !

## Pages juridiques

Les fichiers `legal/cgu.md` et `legal/politique-de-confidentialite.md` contiennent chacun un titre H1, un paragraphe de présentation puis des titres H2 et des paragraphes séparés par des lignes vides. Le front affiche le reste en texte simple.

Dans le dépôt front voisin, lancer `pnpm run import:legal` après une modification pour actualiser `data/legal.json`. Le prébuild utilise le dossier voisin s’il existe, sinon la branche GitHub configurée pour Tina (par défaut `main`). Si GitHub est indisponible, il conserve la copie intégrée au front et affiche un avertissement.
