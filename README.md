# Mettaton Starter — Hugo Portfolio

Starter Hugo autonome pour un site portfolio / landing personnel.

- **Thème** : [Hugo Serif](https://github.com/zerostaticthemes/hugo-serif-theme) (zerostatic.io), **vendoré** dans `themes/serif/` — aucun submodule, dépôt 100 % autonome.
- **Hugo** : v0.145 extended (min. 0.55, extended requis).

## Démarrer

```bash
hugo server -D
```

Puis ouvrir http://localhost:1313.

## Build de production

```bash
hugo --gc --minify
```

Le site statique est généré dans `public/`.

## Structure

- `content/` — pages (accueil, services, team, about, contact).
- `data/` — données du thème (contact, social, features).
- `static/images/` — illustrations, logos, images d'équipe.
- `hugo.toml` — configuration (titre, menu, couleurs, polices).
- `themes/serif/` — thème vendoré (modifiable librement).

## Personnaliser

Éditez `hugo.toml` (titre, `baseURL`, couleurs, menu) et le contenu sous `content/`.
