# Klassali Terrain — publication (éditeur de Klassali uniquement)

L'appli est publiée **une seule fois** pour tous les photographes, à l'adresse **https://terrain.klassali.fr/** (GitHub Pages).
Elle ne contient aucune donnée d'élève : les noms arrivent par le fichier projet et restent dans le téléphone.

## Fichiers à publier (racine du dépôt GitHub `terrain` de l'organisation `klassali`)

`index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`.
Le fichier `CNAME` (contient `terrain.klassali.fr`) est présent dans ce dépôt officiel `klassali/terrain`. Il ne doit PAS être copié dans une copie personnelle de l'appli publiée ailleurs.
Les fichiers `LISEZMOI-*.md` peuvent rester à côté (ils ne gênent pas).

## Mise en ligne (une fois)

1. Dépôt `terrain` (public) → **Settings → Pages** : « Deploy from a branch », branche `main`, dossier `/ (root)`.
2. Toujours dans **Pages**, **Custom domain** : `terrain.klassali.fr` → Save (à faire AVANT le réglage DNS) ; ajouter le fichier `CNAME` au dépôt.
3. Chez le registraire (OVHcloud) : enregistrement **CNAME** `terrain` → `klassali.github.io.`
4. Quand le certificat est prêt : cocher **Enforce HTTPS**.

## Nouvelle version

1. Changer `APP_VERSION` dans `index.html` et le numéro `CACHE` dans `sw.js` (sinon les téléphones gardent l'ancienne version).
2. Publier les fichiers modifiés. Les téléphones affichent « Mise à jour installée » à l'ouverture suivante.
3. Ne jamais changer l'adresse `terrain.klassali.fr` : les téléphones devraient réinstaller l'appli.

## Version 1.7.0

- Téléphone à une main : bandeau « non sauvegardées » sur une ligne, barre **Exporter / + Numéro** en bas, ligne entière d'un élève touchable dans Restants, filtres qui passent à la ligne, feuille de saisie qui reste au-dessus du clavier (`interactive-widget=resizes-content` sur Android, `visualViewport` sur iPhone).
- **Enregistrer et suivant** : élève suivant de la même classe (ordre nom puis prénom, comme Klassali) encore à faire, ou classe suivante sans photo de classe pour les groupes ; touche Entrée du clavier = « suivant ».
- Tablette (au moins 760 × 560 px) : deux colonnes, saisie toujours ouverte, séries les plus récentes en haut ; passage automatique d'un écran à l'autre quand la fenêtre change de taille, la saisie commencée est gardée.
- `manifest.json` : `orientation: any`. `sw.js` : cache v10. Format des fichiers exportés et des sauvegardes inchangé.

## Version 1.6.0

- Plus d'adresse e-mail écrite dans l'appli : l'adresse de réception vient de Klassali (paramètre `&m=` du lien du QR code, champ `project.email` du fichier projet), projet par projet ; l'adresse des réglages du téléphone ne sert que par défaut.
- Les anciens QR codes (sans `&m=`) restent lus ; les anciennes versions de l'appli ignorent `&m=`.
