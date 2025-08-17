# Budget Salaire — Dayne (PWA) — Graphs + Lock + Alerts — Push Ready

## Déploiement GitHub Pages
### Interface Web
1) Crée un dépôt **budget-salaire** sous `Dayne-urahara`.
2) Upload **tous les fichiers** (index.html, manifest.json, service-worker.js, icônes) à la **racine**.
3) Settings → Pages → *Source* = **Deploy from a branch**, *Branch* = **main** / **/(root)**.
4) Ouvre `https://Dayne-urahara.github.io/budget-salaire` sur Safari (iOS) → Partager → **Ajouter à l’écran d’accueil**.

### Ligne de commande (copier-coller)
```bash
# Dans le dossier dézippé
git init
git branch -M main
git add .
git commit -m "Initial PWA (graphs+lock+alerts)"

# Remplace <TOKEN> si tu veux pousser en HTTPS avec token, sinon utilise SSH si configuré.
git remote add origin https://github.com/Dayne-urahara/budget-salaire.git
git push -u origin main
```

## Fonctionnalités clés
- **Graphiques** :
  - Barres : **dépenses par catégorie** (mois sélectionné).
  - Ligne : **tendance 12 mois** (dépenses vs **salaire**).
- **Cagnottes** : objectifs avec progression et contributions.
- **Verrouillage** : **PIN** + **Face ID (passkey)** optionnel (HTTP**S** requis).
- **Alertes** : seuil par catégorie (bannière + **notification locale** si autorisée).
- **Offline** (service worker), **Export/Import JSON**, **Export CSV**.

## Conseils d’usage
- Donne-toi des **seuils** exigeants (ex. Courses alerte à 80%). Vois la bannière **avant** de dépasser.
- Épargne d’abord : crée une **cagnotte Épargne/Invest** avec contribution **auto** mensuelle.
- Exporte un **JSON** chaque mois (sauvegarde externe).

Bon déploiement !
