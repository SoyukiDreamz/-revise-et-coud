# Couture AI — serveur Cloudflare

Ce dossier contient le serveur sécurisé de l'assistant IA. La clé ou les identifiants Cloudflare ne sont jamais placés dans le site GitHub Pages.

## Mise en place (à faire par le titulaire adulte du compte)

1. Créer un Worker Cloudflare nommé `couture-ai`.
2. Déployer ce dossier avec Wrangler, ou recopier `src/index.js` dans l'éditeur du Worker.
3. Dans les paramètres du Worker, ajouter une liaison Workers AI nommée exactement `AI`.
4. Déployer le Worker et vérifier son URL HTTPS.
5. Dans `index.html`, remplacer la valeur vide de `COUTURE_AI_ENDPOINT` par l'URL HTTPS du Worker, sans ajouter de secret.
6. Redéployer le site GitHub Pages.

Le modèle choisi est `@cf/zai-org/glm-4.7-flash`, listé par Cloudflare parmi les modèles accessibles avec le forfait Workers Free au moment de la préparation. Les quotas et modèles disponibles peuvent changer.

## Confidentialité et limites

- Le Worker n'accepte que l'origine GitHub Pages de ce site.
- Les questions sont limitées à 1 500 caractères et le contenu du cours envoyé à 10 000 caractères.
- L'historique transmis est limité aux six derniers messages.
- Le Worker ne stocke pas les conversations.
- Le quota Workers AI gratuit est limité à 10 000 Neurons par jour. Une fois atteint, les demandes peuvent échouer jusqu'au renouvellement quotidien.
- Ne pas ajouter de clé API ou de secret dans `index.html`.
