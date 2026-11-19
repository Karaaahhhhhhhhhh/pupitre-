# Pupitre – 6 boutons, 6 morceaux

Application web installable (PWA) pour Android et iPhone. Pas besoin de store ni de compte développeur.

## 1. Mettre l'application en ligne (une seule fois, gratuit)

L'appli doit être servie en **https** pour s'installer et fonctionner hors ligne. Le plus simple, c'est **GitHub Pages** :

1. Créer un compte sur github.com (gratuit).
2. Créer un dépôt public, par exemple `pupitre`.
3. « Add file » → « Upload files » : glisser **tout le contenu** du dossier (index.html, sw.js, manifest.webmanifest, le dossier icons).
4. Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)` → Save.
5. Au bout d'une minute environ, l'adresse s'affiche : `https://VOTRE-NOM.github.io/pupitre/`

(Autre solution : Netlify, Cloudflare Pages, ou n'importe quel hébergement https.)

## 2. Installer sur le téléphone

- **Android (Chrome)** : ouvrir l'adresse → menu ⋮ → « Ajouter à l'écran d'accueil » / « Installer l'application ».
- **iPhone (Safari)** : ouvrir l'adresse → bouton Partager → « Sur l'écran d'accueil ».

Ensuite, on lance Pupitre depuis son icône, comme une appli normale. Après la première ouverture, elle fonctionne **sans Internet** (sauf pour YouTube, Spotify et les liens audio).

## 3. Utilisation

- Toucher un bouton vide pour le configurer (ou ⚙︎ → choisir le bouton).
- Source : fichier du téléphone, lien YouTube, lien Spotify ou lien direct vers un fichier audio.
- « Démarrer à » : point de départ (90, 1:30, 1:02:03…). Astuce : « Écouter depuis ce point » puis « Partir d'ici » au bon moment.
- En direct : un appui lance, un nouvel appui arrête, un appui sur un autre bouton enchaîne. Le ■ en haut coupe tout.

## Bon à savoir

- **Fichiers du téléphone = la meilleure option** : départ instantané, aucune connexion, aucune pub. Les fichiers sont copiés dans l'appli ; gardez quand même les originaux.
- **YouTube** : une publicité peut passer avant le morceau ; certaines vidéos (souvent les clips officiels) refusent la lecture hors de YouTube. Sur iPhone, la toute première lecture peut demander de toucher la vidéo affichée en bas.
- **Spotify** : morceau complet seulement si vous êtes connecté à votre compte Spotify dans le navigateur du téléphone (sinon extrait de 30 s). C'est la source la moins réactive.
- **Fondu à l'arrêt** : fonctionne sur Android ; sur iPhone, le système impose un arrêt net.
- L'option « Garder l'écran allumé » évite que le téléphone se verrouille et coupe le son pendant la soirée.
- Les réglages et morceaux sont propres à chaque téléphone.
