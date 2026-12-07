# Rewake Branding

Les ressources de design et guidelines pour l'identité visuelle de **Rewake**.

---

## 📁 Structure

```
Branding/
├── logos/          # Logo complet « Rewake » (SVG + PNG)
├── icons/          # Logo carré / monogramme (SVG + PNG)
├── favicons/       # Favicon (SVG, PNG, ICO)
├── banners/        # Bannières
├── rewake-arrow/   # Flèche du logo seule (couleurs + animations SVG)
├── shop-icons/     # Pictos de la boutique, flèches au style Rewake
└── guidelines.md   # Règles d'utilisation
```

---

## 🎨 Éléments

| Élément | Aperçu | Fichiers | Utilisation |
|---------|--------|----------|-------------|
| Logo vert, sans fond | <img src="./logos/rewake_vert_sans_fond.svg" height="60" alt="Logo vert, sans fond"> | [`SVG`](./logos/rewake_vert_sans_fond.svg) · [`PNG`](./logos/rewake_vert_sans_fond.png) | Logo principal, fonds clairs |
| Logo vert, fond blanc | <img src="./logos/rewake_vert_fond_blanc.svg" height="60" alt="Logo vert, fond blanc"> | [`SVG`](./logos/rewake_vert_fond_blanc.svg) · [`PNG`](./logos/rewake_vert_fond_blanc.png) | Documents, supports imprimés |
| Logo blanc, sans fond | <img src="./logos/rewake_blanc_sans_fond.svg" height="60" alt="Logo blanc, sans fond"> | [`SVG`](./logos/rewake_blanc_sans_fond.svg) · [`PNG`](./logos/rewake_blanc_sans_fond.png) | Fonds sombres / footer *(invisible sur fond clair)* |
| Carré vert, sans fond | <img src="./icons/carre_vert_sans_fond.svg" height="60" alt="Carré vert, sans fond"> | [`SVG`](./icons/carre_vert_sans_fond.svg) · [`PNG`](./icons/carre_vert_sans_fond.png) | Monogramme, avatars, petits formats |
| Carré vert, fond blanc | <img src="./icons/carre_vert_fond_blanc.svg" height="60" alt="Carré vert, fond blanc"> | [`SVG`](./icons/carre_vert_fond_blanc.svg) · [`PNG`](./icons/carre_vert_fond_blanc.png) | Photo de profil réseaux sociaux |
| Carré blanc, sans fond | <img src="./icons/carre_blanc_sans_fond.svg" height="60" alt="Carré blanc, sans fond"> | [`SVG`](./icons/carre_blanc_sans_fond.svg) · [`PNG`](./icons/carre_blanc_sans_fond.png) | Monogramme sur fond sombre *(invisible sur fond clair)* |
| Favicon | <img src="./favicons/favicon.png" height="60" alt="Favicon"> | [`SVG`](./favicons/favicon.svg) · [`PNG`](./favicons/favicon.png) · [`ICO`](./favicons/favicon.ico) | Onglet navigateur, icône d'app |
| Bannière | <img src="./banners/banniere_rewake.png" height="60" alt="Bannière"> | [`PNG`](./banners/banniere_rewake.png) | En-tête LinkedIn, e-mails, présentations |
| Flèche verte | <img src="./rewake-arrow/arrow_vert.svg" height="60" alt="Flèche verte"> | [`SVG`](./rewake-arrow/arrow_vert.svg) · [`PNG`](./rewake-arrow/arrow_vert.png) | Élément graphique, puces, décoration |
| Flèche noire | <img src="./rewake-arrow/arrow_noir.svg" height="60" alt="Flèche noire"> | [`SVG`](./rewake-arrow/arrow_noir.svg) · [`PNG`](./rewake-arrow/arrow_noir.png) | Impression monochrome |
| Flèche verte, carré | <img src="./rewake-arrow/arrow_vert_carre.png" height="60" alt="Flèche verte, format carré"> | [`SVG`](./rewake-arrow/arrow_vert_carre.svg) · [`PNG`](./rewake-arrow/arrow_vert_carre.png) | Visuel carré 800×800 (site, Shopify) |
| Flèche blanche | <img src="./rewake-arrow/arrow_blanc.svg" height="60" alt="Flèche blanche"> | [`SVG`](./rewake-arrow/arrow_blanc.svg) · [`PNG`](./rewake-arrow/arrow_blanc.png) | Fonds sombres *(invisible sur fond clair)* |
| Flèche, esquisse animée | <img src="./rewake-arrow/arrow_sketch.svg" height="60" alt="Flèche qui se dessine"> | [`SVG animé`](./rewake-arrow/arrow_sketch.svg) | Web, présentations (aller-retour 4 s) |
| Flèche, reflet lumineux | <img src="./rewake-arrow/arrow_shine.svg" height="60" alt="Flèche avec reflet"> | [`SVG animé`](./rewake-arrow/arrow_shine.svg) | Web, chargement, accroche (boucle 3 s) |
| Flèche ×3, recyclage | <img src="./rewake-arrow/arrow_recycle.svg" height="60" alt="Trois flèches en cercle"> | [`SVG animé`](./rewake-arrow/arrow_recycle.svg) | Loader, économie circulaire (rotation 6 s) |
| Picto livraison | <img src="./shop-icons/livraison.svg" height="60" alt="Picto livraison"> | [`SVG`](./shop-icons/livraison.svg) · [`PNG`](./shop-icons/livraison.png) | Boutique en ligne |
| Picto mise en service | <img src="./shop-icons/mise_en_service.svg" height="60" alt="Picto mise en service"> | [`SVG`](./shop-icons/mise_en_service.svg) · [`PNG`](./shop-icons/mise_en_service.png) | Boutique en ligne |
| Picto recherche équipement reconditionné | <img src="./shop-icons/recherche_reconditionne.svg" height="60" alt="Picto recherche équipement reconditionné"> | [`SVG`](./shop-icons/recherche_reconditionne.svg) · [`PNG`](./shop-icons/recherche_reconditionne.png) | Boutique en ligne |

---

## 📖 Guidelines

Voir [guidelines.md](./guidelines.md) pour les règles détaillées :
- Utilisation du logo (tailles, espacement, variantes)
- Hiérarchie typographique
- Combinaisons de couleurs autorisées
- Exemples d'application

---

## 🛠 Utilisation

**Utiliser en CSS/JSX**
   ```jsx
   <h1 className="text-primary font-sans">Rewake</h1>
   ```

**Exemple de thème complet**  
   Voir [guidelines.md](./guidelines.md) pour les variables CSS complètes.

---

## 🔗 Ressources Externes

- [Tailwind Color Docs](https://tailwindcss.com/docs/colors)
- [Geist Font](https://vercel.com/font)
