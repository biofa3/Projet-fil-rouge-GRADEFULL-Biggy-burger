# Projet-fil-rouge-GRADEFULL-Biggy-burger

Repos : https://github.com/biofa3/Projet-fil-rouge-GRADEFULL-Biggy-burger

🗓️ Roadmap Fil Rouge – FastFood Project

✅ Semaine 1 – HTML & CSS (Fondations)
🎯 Objectif : créer la structure et le style de base du site.
• Créer l’arborescence du projet (index.html, style.css, images/).
• Écrire le HTML des sections :
○ Header avec menu de navigation 🍔
○ Section hero (grande image + slogan)
○ Section “Menu” (plats fictifs en liste simple)
○ Section Contact
• Styliser avec CSS (couleurs, typographie, boutons simples).
• Rendre le site responsive avec Flexbox ou Grid.
👉 Résultat attendu : une landing page statique mais jolie.

✅ Semaine 2 – JavaScript (Interactions)
🎯 Objectif : ajouter de l’interactivité.
• Navigation fluide (scroll-behavior: smooth).
• Ajouter un menu burger (ouvrir/fermer la nav sur mobile).
• Créer un tableau JS avec les produits (nom, prix, image).
• Générer dynamiquement les cartes produits avec JS.
• Effets CSS (hover sur boutons, animations légères).
👉 Résultat attendu : un site où les plats s’affichent automatiquement depuis du JS.

✅ Semaine 3 – Panier & LocalStorage
🎯 Objectif : simuler un vrai site de commande.
• Ajouter un bouton “Ajouter au panier” sur chaque produit.
• Créer un système de panier :
○ afficher les articles choisis
○ calculer le total en direct
• Sauvegarder le panier dans localStorage.
• Créer une page ou un modal "Votre commande".
👉 Résultat attendu : un site où l’on peut remplir un panier qui persiste même après rechargement.

✅ Semaine 4 – Python (Back-End)
🎯 Objectif : connecter le front à un vrai serveur.
• Installer Flask (plus simple) ou Django.
• Créer une API qui renvoie les produits (JSON).
• Consommer l’API côté JS avec fetch().
• Créer une route /order pour recevoir une commande (même simulée).
• Afficher une page de confirmation de commande avec un numéro fictif.
👉 Résultat attendu : un mini site e-commerce qui communique avec un back-end Python.

✅ Semaine 5 – Améliorations & Déploiement
🎯 Objectif : rendre le projet pro et accessible en ligne.
• Améliorer le design (animations CSS, hover, transitions).
• Ajouter un dark mode toggle 🌙/☀️ en JS.
• Déployer le front sur GitHub Pages.
• Déployer le back Python sur Render ou Railway.
👉 Résultat attendu : un vrai site accessible en ligne avec front + back.

🔥 Bonus (si tu veux pousser plus loin)
• Système d’authentification (compte client simple).
• Suivi de commande avec faux statut : "Préparation → Livraison 🚚".
• Ajouter une base de données (SQLite ou PostgreSQL avec Flask/Django).

Maquette :

🖼️ Wireframe – Landing Page "FastFood Project"

+----------------------------------------------------+
| LOGO 🍔 FastFood [Accueil] [Menu] [Contact] |
+----------------------------------------------------+
[HERO SECTION]

---

| Grande image de burger en arrière-plan 🍔🔥 |
| |
| "Le meilleur burger en ville" |
| Bouton [Commander maintenant] |

---

## [SECTION MENU]

| Nos Burgers 🍔 |
| |
| [Image Burger] Cheeseburger - 5,99 € [Ajouter] |
| [Image Burger] Double Bacon - 7,49 € [Ajouter] |
| [Image Burger] Menu Wrap - 6,99 € [Ajouter] |

---

## [SECTION CONTACT]

| Contactez-nous 📞 |
| |
| Adresse : 123 Rue du Burger, Paris |
| Tel : 01 23 45 67 89 |
| |
| Formulaire : |
| [Nom] [Email] [Message] [Envoyer] |

---

## [FOOTER]

Même fond et couleurs que le header

## | © 2025 FastFood Project - Tous droits réservés |

🎨 Idées de style CSS
• Couleurs principales :
○ Rouge 🍅 (#E63946) → énergie, appétit
○ Jaune 🌭 (#FFD166) → fun, fast food
○ Noir/Gris foncé (#222) → contraste moderne
• Police Google Fonts : Poppins ou Montserrat (moderne et lisible).
• Layout :
○ display: flex ou grid pour les cartes du menu.
○ scroll-behavior: smooth; pour la nav.
