<div align="center">

# 🔪 Qui a tué le Serveur ?

**Une enquête interactive pour comprendre les avantages et les limites des API REST.**

[![Jouer en ligne](https://img.shields.io/badge/Jouer_en_ligne-ff3b5c?style=for-the-badge&logo=vercel&logoColor=white)](https://qui-a-tue-le-serveur.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Sans framework](https://img.shields.io/badge/framework-aucun-2ee6a0)

![L'écran d'introduction du jeu](docs/intro.png)

</div>

## À propos

> Vendredi soir, 20h00. La start-up FoodNow lance son application de livraison de repas. À 20h47, l'API REST ne répond plus. CPU à 100 %. Erreur 503. **Le Serveur est mort.**

Le joueur mène l'enquête : il interroge six suspects, analyse les pièces du dossier, puis désigne le coupable, son complice, l'arme et le mobile. Chaque suspect incarne une notion liée aux API REST, et chaque indice est un fait, un **avantage** ou une **limite** de cette architecture.

Le jeu, en français, s'adresse aux étudiants en informatique et à toute personne qui découvre les API web. Il se joue seul ou se projette en classe, avec un animateur.

## Démo

[![Démo animée : introduction, interrogatoires, carnet d'indices, logs du serveur et accusation](docs/demo.webp)](https://qui-a-tue-le-serveur.vercel.app)

## Les suspects

| # | Suspect | Surnom | Rôle dans le système |
|:-:|---------|--------|----------------------|
| 1 | **Polling** | le Harceleur | Le code mobile qui vérifie le statut de la commande |
| 2 | **Over-Fetching** | la Gourmande | La réponse de l'endpoint `GET /orders/{id}` |
| 3 | **Under-Fetching** | le Puzzle | L'écran d'accueil de l'application |
| 4 | **Le Cache** | le Gardien | Le système qui garde des copies des réponses |
| 5 | **Stateless** | l'Amnésique | Le principe d'un serveur sans mémoire entre deux requêtes |
| 6 | **WebSocket** | l'Étranger | Une technologie de communication en temps réel |

## Le déroulement

> Introduction → Interrogatoires → Enveloppes → Accusation → Révélation

1. **L'introduction** présente le crash de FoodNow.
2. **Les interrogatoires** : six suspects, trois questions chacun. Chaque réponse ajoute un indice au carnet.
3. **Les enveloppes** : les logs, les pièces à conviction et les témoignages. Chaque énigme résolue débloque l'enveloppe suivante.
4. **L'accusation** : coupable, complice, arme, mobile, avantages de REST et sauveur.
5. **La révélation** : le verdict, un score sur 12, puis un débrief sur REST et ses alternatives (WebSocket / SSE, GraphQL, gRPC).

![Le tableau d'enquête : suspects, enveloppes et carnet d'indices](docs/enquete.png)

| L'interrogatoire | Les pièces à conviction |
|:-:|:-:|
| ![Interrogatoire d'un suspect](docs/interrogatoire.png) | ![Enveloppe contenant les pièces à conviction](docs/enveloppe.png) |

## Fonctionnalités

- Six personnages animés, dessinés en SVG
- Carnet d'enquête avec 21 indices classés : fait, avantage ou limite
- Trois énigmes fondées sur des logs, du code, du JSON et des témoignages
- Chronomètre, score sur 12 et rang final
- Lecture à voix haute en français, avec une voix adaptée à chaque personnage
- Sons désactivables, plein écran et navigation au clavier
- Interface adaptée à l'ordinateur et au mobile

## Commandes

| Action | Clavier | Souris ou tactile |
|--------|---------|-------------------|
| Plein écran | `F` | Bouton « Plein écran » |
| Lecture à voix haute | `L` | Bouton « Lecture » |
| Activer ou couper le son | `M` | Bouton « Son » |
| Étape suivante ou précédente (accusation et révélation) | `→` / `←` | Boutons « Suivant » et « Précédent » |
| Fermer une fenêtre | `Échap` | Croix ou clic à l'extérieur |

## Lancer en local

Aucune installation ni compilation :

```bash
git clone https://github.com/HMotez/qui-a-tue-le-serveur.git
cd qui-a-tue-le-serveur
```

Ouvrez ensuite `index.html` dans un navigateur. Une connexion Internet sert uniquement à charger les polices Google Fonts.

## Déployer sur Vercel

```bash
npx vercel --prod
```

Ou importez le dépôt sur [vercel.com/new](https://vercel.com/new) avec le preset **Other**, sans commande de build.

## Structure du projet

```text
qui-a-tue-le-serveur/
├── index.html      # le jeu complet : styles, personnages, enquête et navigation
├── .vercelignore   # fichiers exclus du site en ligne (dont la solution)
├── docs/           # démo animée et captures d'écran du README
└── README.md
```

## Technologies

HTML, CSS et JavaScript natifs, SVG, Canvas, Web Audio API et Web Speech API. Hébergement sur Vercel.

## Solution

<details>
<summary>⚠️ Réservé à l'animateur : cliquer pour révéler la solution</summary>

- **Coupable** : Polling (pas de temps réel en REST)
- **Complice** : Over-Fetching (réponses de 2 Mo)
- **Innocents avec alibi** : Le Cache (mise en cache) et Stateless (scalabilité)
- **Innocent** : Under-Fetching (ses 7 requêtes ne partent qu'une fois par client)
- **Sauveur** : WebSocket

</details>

## Mainteneur

**Moetez Hamzaoui** · [@HMotez](https://github.com/HMotez)
