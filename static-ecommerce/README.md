# NEXUS SHOP - E-commerce HTML/CSS Pur

## 🎯 Objectif du Projet

Ce projet est une **maquette statique complète** d'un site e-commerce créé **uniquement en HTML5 et CSS3**, sans aucune ligne de JavaScript. Il simule l'expérience utilisateur d'une boutique en ligne moderne avec une esthétique **violet/bleu néon** et des **animations CSS avancées**.

### Caractéristiques principales :
- ✅ Design ultra-moderne avec glassmorphism et effets néon
- ✅ Palette de couleurs violet/bleu sombre avec dégradés animés
- ✅ Animations CSS avancées (keyframes, transforms, backdrop-filter)
- ✅ 100% responsive (mobile-first)
- ✅ Accessible (ARIA, prefers-reduced-motion)
- ✅ Aucune dépendance (pas de build tools, pas de JS)

---

## 🚀 Démarrage Rapide

### Prérequis
Aucun ! Juste un navigateur web moderne.

### Installation
1. **Téléchargez** ou **clonez** ce dépôt
2. **Ouvrez** `index.html` dans votre navigateur
3. C'est tout ! ✨

```bash
# Si vous utilisez un serveur local (optionnel)
python -m http.server 8000
# Puis ouvrir http://localhost:8000
```

---

## 📁 Structure du Projet

```
static-ecommerce/
├── index.html              # Page d'accueil / Landing
├── catalog.html            # Catalogue produits (grille)
├── catalog_filtered.html   # Catalogue avec filtres appliqués
├── search_results.html     # Résultats de recherche
├── product.html            # Détail produit (avec variantes)
├── product_out_of_stock.html # Produit en rupture
├── product_added_to_cart.html # État après ajout au panier
├── cart_empty.html         # Panier vide
├── cart_with_items.html    # Panier avec articles
├── cart_coupon_applied.html # Panier avec code promo
├── checkout_step1_address.html  # Checkout étape 1
├── checkout_step2_shipping.html # Checkout étape 2
├── checkout_step3_payment.html  # Checkout étape 3
├── checkout_success.html   # Confirmation de commande
├── account_login.html      # Connexion
├── account_register.html   # Inscription
├── account_forgot.html     # Mot de passe oublié
├── profile_orders.html     # Profil - Mes commandes
├── profile_addresses.html  # Profil - Mes adresses
├── wishlist.html           # Liste de souhaits
├── vendor_login.html       # Connexion vendeur
├── vendor_dashboard.html   # Dashboard vendeur
├── vendor_products_list.html # Gestion produits vendeur
├── vendor_create_product.html # Création produit
├── vendor_product_edit.html # Édition produit
├── vendor_orders.html      # Commandes vendeur
├── 404.html                # Page erreur 404
├── 500.html                # Page erreur 500
├── styles/
│   ├── base.css           # Variables, reset, typo
│   ├── layout.css         # Grid, header, footer
│   ├── components.css     # Boutons, cards, forms
│   ├── animations.css     # Keyframes & effets
│   └── pages.css          # Styles spécifiques pages (optionnel)
└── assets/
    ├── images/            # Images produits (webp)
    └── icons/             # SVG icons
```

---

## 🎨 Palette de Couleurs

```css
--bg-900: #06070a         /* Fond principal ultra-sombre */
--bg-800: #0b1020         /* Fond secondaire */
--neon-violet: #7c3aed    /* Violet néon */
--neon-blue: #3b82f6      /* Bleu néon */
--neon-cyan: #00e5ff      /* Cyan lumineux */
--accent-warm: #ff7a59    /* Accent chaud (badges, promos) */
--glass-bg: rgba(255,255,255,0.04)   /* Glassmorphism */
--glass-border: rgba(255,255,255,0.08)
```

---

## 📚 Mapping des Pages & Flows Utilisateur

### Flow 1 : Navigation & Découverte
1. `index.html` → Page d'accueil
2. `catalog.html` → Catalogue complet
3. `catalog_filtered.html` → Catalogue filtré (ex: catégorie "Audio")
4. `product.html` → Détail d'un produit

### Flow 2 : Ajout au Panier & Checkout
1. `product.html` → Voir produit + choisir variantes
2. `product_added_to_cart.html` → Confirmation ajout (toast visuel)
3. `cart_with_items.html` → Panier avec 3 articles
4. `cart_coupon_applied.html` → Panier avec code promo appliqué
5. `checkout_step1_address.html` → Saisie adresse
6. `checkout_step2_shipping.html` → Choix livraison
7. `checkout_step3_payment.html` → Paiement
8. `checkout_success.html` → Confirmation + récapitulatif

### Flow 3 : Authentification
1. `account_login.html` → Connexion
2. `account_register.html` → Inscription
3. `account_forgot.html` → Récupération mot de passe
4. `profile_orders.html` → Historique commandes
5. `profile_addresses.html` → Gestion adresses

### Flow 4 : Vendeur (Vendor)
1. `vendor_login.html` → Connexion vendeur
2. `vendor_dashboard.html` → Dashboard (stats, graphiques CSS)
3. `vendor_products_list.html` → Liste produits gérés
4. `vendor_create_product.html` → Créer nouveau produit
5. `vendor_product_edit.html` → Éditer produit existant
6. `vendor_orders.html` → Commandes à traiter

### Flow 5 : Wishlist & Recherche
1. `search_results.html` → Résultats recherche "casque"
2. `wishlist.html` → Produits favoris
3. `product_out_of_stock.html` → Produit indisponible

---

## ⚠️ Limitations Techniques

### Ce que le HTML/CSS **PEUT** faire :
- ✅ Affichage de contenus statiques
- ✅ Navigation entre pages
- ✅ Animations et transitions
- ✅ Interactions CSS-only (checkbox hack, :target, :hover)
- ✅ Formulaires visuels (non fonctionnels)
- ✅ Responsive design

### Ce que le HTML/CSS **NE PEUT PAS** faire :
- ❌ **Calculs dynamiques** (prix total, quantités, taxes)
- ❌ **Persistance de données** (panier, session utilisateur)
- ❌ **Filtres réels** (recherche, tri, filtrage dynamique)
- ❌ **Authentification réelle** (JWT, sessions, cookies)
- ❌ **Paiement réel** (Stripe, PayPal)
- ❌ **Validation de formulaires** (vérification email, mot de passe)
- ❌ **API calls** (backend, base de données)

### Solution actuelle : **Pages d'état multiples**
Chaque interaction utilisateur est représentée par une page HTML distincte.

**Exemple :** 
- Panier vide → `cart_empty.html`
- Ajouter 1 produit → `cart_with_items.html` (simule 3 produits)
- Appliquer coupon → `cart_coupon_applied.html`

Cette approche permet de **visualiser tous les états possibles** de l'application.

---

## 🔧 Techniques CSS Avancées Utilisées

### 1. Glassmorphism
```css
background: rgba(255, 255, 255, 0.04);
backdrop-filter: blur(8px);
border: 1px solid rgba(255, 255, 255, 0.08);
```

### 2. Animations Gradient
```css
@keyframes gradient-shift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
```

### 3. Card 3D Tilt (hover)
```css
.product-card:hover {
  transform: translateY(-8px) rotateX(2deg);
}
```

### 4. Neon Glow Text
```css
text-shadow: 0 0 10px rgba(124, 58, 237, 0.5),
             0 0 20px rgba(124, 58, 237, 0.3),
             0 0 30px rgba(59, 130, 246, 0.2);
```

### 5. Checkbox Hack (menu mobile)
```css
#menu-toggle:checked ~ .nav {
  transform: translateY(0);
}
```

### 6. Skeleton Loader
```css
background: linear-gradient(90deg, ...);
background-size: 200% 100%;
animation: shimmer 1.5s infinite;
```

---

## 🛠️ Comment Rendre ce Projet Fonctionnel ?

### Étape 1 : Ajouter un module JavaScript minimal

Créer un fichier `app.js` pour gérer :

```javascript
// 1. Gestion du panier (localStorage)
const cart = {
  items: [],
  add(product) { /* ... */ },
  remove(id) { /* ... */ },
  getTotal() { /* ... */ }
};

// 2. Gestion des filtres dynamiques
function filterProducts(category) {
  // Filtrer et afficher les produits
}

// 3. Recherche
function searchProducts(query) {
  // Recherche fuzzy
}

// 4. Formulaires
function validateForm(formData) {
  // Validation email, password, etc.
}
```

### Étape 2 : Intégrer un backend (optionnel)

**Option A : API REST (Node.js/Express, Python/FastAPI)**
```javascript
// Exemple: Récupérer les produits
fetch('/api/products')
  .then(res => res.json())
  .then(products => renderProducts(products));
```

**Option B : Firebase/Supabase (Backend as a Service)**
```javascript
import { getFirestore, collection, getDocs } from 'firebase/firestore';
// ...
```

### Étape 3 : Intégrer un système de paiement

**Stripe Checkout:**
```html
<script src="https://js.stripe.com/v3/"></script>
<script>
  const stripe = Stripe('pk_test_...');
  // Rediriger vers Stripe Checkout
</script>
```

### Points d'injection JavaScript recommandés

| Fonctionnalité | Fichier HTML | Action JS |
|-----------------|--------------|----------|
| Ajout au panier | `product.html` | `<button onclick="cart.add(product)">` |
| Calcul total | `cart_with_items.html` | `<span id="cart-total"></span>` |
| Filtres | `catalog.html` | `<button onclick="filterProducts('audio')">` |
| Recherche | Header | `<input oninput="searchProducts(this.value)">` |
| Validation form | `checkout_step1_address.html` | `<form onsubmit="validateForm(event)">` |

---

## 🎨 Polices Utilisées

- **Inter** : Police sans-serif moderne pour le corps de texte
- **Space Grotesk** : Police display pour les titres

Inclusion via Google Fonts (déjà dans `<head>`) :
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
```

---

## ♿ Accessibilité

- ✅ HTML5 sémantique (`<header>`, `<nav>`, `<main>`, `<footer>`, `<article>`)
- ✅ ARIA labels sur boutons/icones (`aria-label="Search"`)
- ✅ Textes alternatifs sur images (`alt="..."`) 
- ✅ Respect de `prefers-reduced-motion`
- ✅ Contrastes couleurs WCAG AA
- ✅ Navigation clavier (focus states)

---

## 📱 Responsive Design

Breakpoints principaux :
```css
/* Mobile-first par défaut */
@media (max-width: 480px) { /* Petits mobiles */ }
@media (max-width: 768px) { /* Tablettes */ }
@media (min-width: 1024px) { /* Desktop */ }
```

---

## 💸 Performance

- Images optimisées (WebP)
- Lazy loading natif (`loading="lazy"`)
- CSS minifié en production (optionnel)
- Pas de JavaScript = pas de bundle 🚀

---

## 🔐 Sécurité (pour version fonctionnelle future)

⚠️ **Important :** Ce projet statique n'a **aucune sécurité** car il n'y a pas de backend.

Pour une version réelle, implémenter :
- ✅ HTTPS obligatoire
- ✅ Authentification JWT/OAuth
- ✅ Validation backend (ne jamais faire confiance au frontend)
- ✅ Protection CSRF
- ✅ Rate limiting sur API
- ✅ Sanitization des inputs

---

## 🚀 Déploiement

### Option 1 : GitHub Pages (gratuit)
1. Push le dépôt sur GitHub
2. Activer GitHub Pages dans Settings
3. URL : `https://username.github.io/static-ecommerce/`

### Option 2 : Netlify/Vercel (gratuit)
```bash
# Avec Netlify CLI
netlify deploy --dir=. --prod
```

### Option 3 : Serveur classique
Upload via FTP/SFTP vers `/var/www/html/`

---

## 📝 Notes de Développement

### Statut du Projet
- ✅ **Phase 1 (Complétée)** : Pages principales (index, catalog, product)
- 🚧 **Phase 2 (En cours)** : Pages panier, checkout, auth
- ⏳ **Phase 3 (À venir)** : Pages vendor, admin, erreurs

### Prochaines Étapes
1. Compléter toutes les pages d'état (cart, checkout)
2. Ajouter pages vendor (dashboard, produits)
3. Créer pages erreur 404/500
4. Optimiser images (convertir en WebP)
5. Tester accessibilité (Lighthouse, axe)
6. Ajouter capture d'écran dans README

---

## 👥 Contribution

Ce projet est une **maquette statique à but pédagogique**.

Pour contribuer :
1. Fork le dépôt
2. Créer une branche (`git checkout -b feature/nouvelle-page`)
3. Commit (`git commit -m "Ajout page wishlist"`)
4. Push (`git push origin feature/nouvelle-page`)
5. Ouvrir une Pull Request

---

## 📝 Licence

MIT License - Libre d'utilisation pour projets personnels et commerciaux.

---

## ❓ FAQ

### Pourquoi HTML/CSS pur sans JavaScript ?
Pour démontrer les capacités avancées du CSS moderne et servir de base solide avant d'ajouter de l'interactivité.

### Le panier fonctionne-t-il vraiment ?
Non, c'est une **simulation visuelle**. Voir section "Limitations Techniques".

### Puis-je utiliser ce projet en production ?
Pas tel quel. Il faut ajouter JavaScript + backend. Voir section "Comment Rendre Fonctionnel".

### Les animations sont-elles trop lourdes ?
Non, elles utilisent `transform` et `opacity` (GPU-accelerated). Pour utilisateurs sensibles, `prefers-reduced-motion` désactive tout.

---

## 📧 Contact

Pour questions ou suggestions :
- **GitHub Issues** : [Ouvrir un ticket](#)
- **Email** : contact@nexusshop.example

---

**Fait avec ❤️ et CSS3 en 2025**