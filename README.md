# p5_ecommerce — Kanap

Site e-commerce de démonstration (vente de canapés « Kanap ») : un front statique en HTML/CSS/JavaScript sans framework, qui consomme une petite API REST Node.js/Express.

## Fonctionnalités

- **Accueil** : affichage de tous les produits renvoyés par l'API.
- **Page produit** : détail d'un produit (identifiant lu dans le paramètre d'URL `productId`), choix de la couleur et de la quantité (1 à 100), ajout au panier.
- **Panier** : stocké dans le `localStorage` du navigateur (clé `produit`) ; le prix n'y est pas enregistré, il est relu auprès de l'API à l'affichage. Modification des quantités, suppression d'un article, total des quantités et du prix.
- **Commande** : formulaire de contact (prénom, nom, adresse, ville, e-mail) validé côté client, puis envoi à l'API.
- **Confirmation** : affichage du numéro de commande reçu (paramètre d'URL `commande`).

## Stack

| Partie | Technologies |
| --- | --- |
| Front | HTML, CSS, JavaScript natif (`fetch`, `localStorage`, `URLSearchParams`) |
| Back | Node.js, Express 4, `uuid` (identifiant de commande), `nodemon` |

Il n'y a pas de base de données : les 8 produits sont déclarés en dur dans `back/models/Product.js`, et les commandes ne sont pas enregistrées (l'API renvoie seulement un identifiant généré).

## Arborescence

```
back/
  server.js              point d'entrée : serveur HTTP, port lu dans PORT (3000 par défaut)
  app.js                 application Express : en-têtes CORS, fichiers statiques /images, routes
  routes/product.js      routes montées sous /api/products
  controllers/product.js logique des trois routes
  models/Product.js      catalogue en mémoire (find, findById)
  images/                photos des produits servies par l'API
front/
  html/                  index.html, product.html, cart.html, confirmation.html
  css/                   une feuille commune (style.css) et une par page
  images/                logo, bannière, icônes
  index.js               accueil : liste des produits
  produits.js            page produit et ajout au panier
  panier.js              panier, validation du formulaire, envoi de la commande
  confirmation.js        page de confirmation
```

## API

| Méthode | Route | Rôle |
| --- | --- | --- |
| GET | `/api/products` | liste des produits |
| GET | `/api/products/:id` | un produit (404 s'il est inconnu) |
| POST | `/api/products/order` | crée une commande ; renvoie `contact`, `products` et `orderId` (201) |

Corps attendu par `POST /api/products/order` :

```json
{
  "contact": {
    "firstName": "string",
    "lastName": "string",
    "address": "string",
    "city": "string",
    "email": "string"
  },
  "products": ["identifiant de produit"]
}
```

Une requête incomplète reçoit une réponse 400.

## Installation

Prérequis : Node.js et npm.

```bash
git clone https://github.com/Oualid-coder/p5_ecommerce.git
cd p5_ecommerce/back
npm install
```

Le front n'a aucune dépendance à installer.

## Lancement

1. Démarrer l'API (le `package.json` ne définit pas de script `start`) :

```bash
cd back
node server.js
```

Ou, avec rechargement automatique :

```bash
cd back
npx nodemon server.js
```

Le serveur affiche `Listening on port 3000`.

2. Ouvrir `front/html/index.html` dans un navigateur.

Le front appelle l'API à l'adresse `http://localhost:3000`, écrite en dur dans `front/index.js`, `front/produits.js` et `front/panier.js`. Si le port de l'API est modifié, ces adresses doivent l'être aussi.

## Variables d'environnement

| Nom | Rôle |
| --- | --- |
| `PORT` | port d'écoute de l'API (optionnel, `3000` par défaut) |

## Tests

Aucun test automatisé. Le script `npm test` du back est le script par défaut de npm : il affiche une erreur et s'arrête.

## Points à confirmer

- **Origine du code** : l'historique git ne permet pas de distinguer un éventuel code fourni (par exemple par une formation) du code écrit par l'auteur. Le back et la première version du front arrivent dans un même commit ; les commits suivants ne modifient presque que le front (dans `back`, seuls `package.json` et `package-lock.json` changent, pour l'ajout de `nodemon`).
- **Version de Node.js** : aucune version n'est indiquée dans le dépôt (pas de champ `engines`, pas de `.nvmrc`).
- **Ouverture du front** : le dépôt ne précise pas s'il faut ouvrir les pages directement ou passer par un serveur de fichiers statiques.
- Les instructions ci-dessus sont déduites de la lecture du code ; elles n'ont pas été rejouées.
