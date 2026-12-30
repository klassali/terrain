# Klassali Terrain — installation (version 1.7.0)

Appli mobile qui note le numéro de la première photo de chaque élève, fratrie ou classe pendant la prise de vue. Elle fonctionne sans réseau et ne contient aucune donnée d'élève : les noms restent dans le téléphone.

## 1. L'adresse de l'appli

Rien à publier : l'appli est en ligne à l'adresse **https://terrain.klassali.fr/**, déjà connue de Klassali.
Il suffit d'indiquer dans Klassali, **Paramètres → E-mail qui reçoit les fichiers Terrain**, l'adresse à laquelle le téléphone enverra ses fichiers. Elle voyage avec le QR code et le fichier projet : chaque projet sait à qui renvoyer ses séries.

(Ceux qui préfèrent publier leur propre copie de l'appli peuvent toujours indiquer son adresse dans **Paramètres → Adresse personnalisée**.)

## 2. Installer sur le téléphone

- **Android (Chrome)** : ouvrir l'adresse → menu ⋮ → **Ajouter à l'écran d'accueil** (ou « Installer l'application »).
- **iPhone (Safari)** : ouvrir l'adresse → bouton Partager → **Sur l'écran d'accueil**.

Ensuite l'appli s'ouvre depuis son icône, plein écran, même sans réseau.

## 3. Charger un projet

- **Photographe principal** : dans Klassali, menu **Terrain** → scanner le QR « Photographe principal » avec l'appareil photo du téléphone (il ouvre l'appli avec l'école et les classes). Puis **Exporter le fichier projet** dans Klassali, l'envoyer sur le téléphone (Drive, WhatsApp, câble) et le charger dans l'appli : ⚙ **Paramètres → Charger le fichier projet**. Les noms des élèves apparaissent.
- **2ᵉ photographe** : scanner le QR « 2ᵉ photographe ». Rien d'autre à faire : l'appli s'ouvre directement sur les photos de classe. Aucun nom d'élève n'est transmis.
- **Si le QR se lit mal** : dans Klassali, cliquer sur le QR (plein écran), ou « Copier le lien » et l'envoyer par WhatsApp : en touchant le lien, le projet se crée. On peut aussi coller le **code** (« Copier le code ») dans l'appli : écran d'accueil ou ⚙ Paramètres → « Code projet ».

## 4. Sur le terrain

**Le plus rapide au téléphone, à une main (version 1.7.0)** : onglet **Restants**, toucher le nom de l'enfant → l'enfant est déjà choisi, le clavier s'ouvre → taper le numéro → **Enregistrer et suivant** (ou la touche « suivant » du clavier). L'appli enregistre et prépare tout de suite **l'enfant suivant de la même classe** (dans l'ordre de la liste) : il ne reste qu'à taper son numéro. Un enfant absent ? **Changer** pour en choisir un autre, ou ✕ pour fermer. À la fin de la classe : « tout le monde a un numéro ».
Les boutons **Exporter** et **+ Numéro** sont en bas de l'écran, sous le pouce. Le rappel « Dernière série : n° … » aide à ne pas sauter de numéro.

**Sur tablette (version 1.7.0)** : l'écran se partage en deux colonnes, la liste des élèves à gauche, la saisie toujours ouverte à droite avec les séries en dessous (la dernière en haut). Toucher un élève à gauche, taper le numéro, Entrée : l'élève suivant est prêt. Pour les photos de groupe, ce sont les classes qui sont à gauche. Tablette couchée ou debout, les deux marchent ; un téléphone couché garde l'écran simple.

- **Séance principale** ou **Rattrapage (date)** : après chaque enfant, **+ Numéro** → taper le numéro de la première photo (26 pour R62A0026) → choisir Élève, Fratrie ou Classe → Enregistrer (ou **Enregistrer et suivant**).
  - Élève absent de la liste : **+ Nouvel élève** (classe déjà remplie) ou « Nom inconnu » pour un élève générique.
  - Fratrie : cochez les enfants, le **nom de la fratrie est proposé** (modifiable ; un nom tapé à la main est gardé). Enfants liés facultatifs.
  - Le bouton **Enregistrer** reste en bas de l'écran, même avec une longue liste de noms.
  - L'onglet **Restants** (version 1.5.0) : filtre par classe, et vues **À faire · Faits · Fratries · Absents · Refus · Tous**.
    Sur chaque élève à faire : toucher son nom pour lui donner un numéro, **Absent**, **Refus** (« Annuler » pour revenir en arrière). Un absent noté à la séance principale est proposé dans les rattrapages ; s'il arrive finalement, son numéro efface l'absence. Les absents / refus partent dans le fichier exporté et Klassali met à jour le statut des élèves au **Renommage** (sauf ceux qui ont des photos).
  - **Projet repris en cours de route** (version 1.5.1) : quand le fichier projet est exporté par Klassali alors que la séance est déjà commencée, les élèves qui ont déjà une photo dans Klassali sont rangés dans **Faits** (étiquette « 📷 Klassali »), et ceux notés absents dans Klassali dans **Absents** (« Absent (Klassali) »). **À faire** ne montre donc que les élèves sans photo, ni absent, ni refus : c'est là qu'on note les absents. Réexportez le fichier projet depuis Klassali juste avant de partir, pour qu'il soit à jour.
  - **Vente en ligne : enfants non autorisés** (version 1.5.2) : un élève marqué « 🚫 Non autorisé » dans Klassali (grille des autorisations) est rangé dans **Refus** avec l'étiquette « 🚫 Non autorisé » : il n'apparaît ni dans **À faire** ni en rattrapage, et la liste « + Numéro » le signale.
- **Groupes (2ᵉ photographe)** : **+ Numéro** → numéro → classe. Tout est rangé en g1. **Enregistrer et suivant** passe à la classe suivante qui n'a pas encore sa photo.
- Toucher une série pour la modifier (changer l'élève, le numéro) ou la supprimer.

## 5. Au retour

**Exporter** → **Envoyer par e-mail** : le partage Android s'ouvre avec le fichier joint et l'objet déjà rempli (« École Jules Ferry 2026-2027 — groupes (Prénom) »). Choisir Gmail : le destinataire est l'adresse indiquée par Klassali pour ce projet (rappelée dans le message), envoyer. Deux fichiers partent : `….json` (lu par Klassali) et `….csv` (lisible dans Excel). « Télécharger » reste possible.

Noms des fichiers : `Principale_École_Année`, `Rattrapage_École_AAAA-MM-JJ`, `Groupes_École_AAAA-MM-JJ_Prénom`.

Dans Klassali : menu **Terrain → Importer le fichier du téléphone**. Le fichier est rangé dans « Fichiers reçus » et rien ne bouge tant que vous ne cliquez pas **Renommage** : à ce moment Klassali demande où sont les photos et fait la correspondance (étape suivante du développement).

## 6. Sauvegarde des séries (version 1.4.0)

Les séries sont gardées **dans la mémoire du navigateur** du téléphone. Elles ne disparaissent pas toutes seules, mais **« Effacer les données de navigation › Cookies et données des sites »** (Chrome) les supprime définitivement.

- **Installez l'appli sur l'écran d'accueil** (§ 2) : le navigateur protège alors son stockage (⚙ Paramètres affiche « ✓ Stockage protégé »).
- **Bandeau orange « N modifications non sauvegardées »** : touchez **💾 Sauvegarder**. Un fichier `Klassali_Terrain_Sauvegarde_AAAA-MM-JJ_HHMM.csv` est déposé dans **Téléchargements** (tous les projets, toutes les séances). Faites-le à la fin de chaque séance, et avant tout nettoyage du téléphone.
- **Exporter** une séance vers Klassali compte aussi comme sauvegarde de cette séance (le fichier envoyé contient tout).
- **Restaurer** : ⚙ Paramètres (ou l'écran d'accueil si l'appli est vide) → **Restaurer depuis un fichier** → choisir la sauvegarde, **ou** un export envoyé à Klassali (Principale_…, Rattrapage_…, Groupes_…, retrouvé dans Gmail ou Téléchargements). Les séries sont ajoutées à celles du téléphone, sans doublon ; rien n'est effacé.

## Réglages utiles (⚙)

- **Adresse e-mail par défaut** : utilisée seulement si le projet n'en indique pas (sinon, c'est l'adresse envoyée par Klassali avec le QR code ou le fichier projet).
- **Votre prénom** : ajouté au nom du fichier des groupes et à l'objet du message.
- **Préfixe du boîtier** (R62A) : affichage seulement, le fichier contient toujours le numéro seul.
- Plusieurs projets peuvent cohabiter sur le téléphone ; **Effacer ce projet** après export et sauvegarde.
