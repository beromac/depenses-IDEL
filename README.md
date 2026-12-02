# Registre de dépenses

Application web (installable sur Android et ordinateur) pour enregistrer **uniquement vos dépenses** :

- saisie par mois, avec 5 rubriques : Achats, Entretien et réparation, Petit outillage, Frais de réception, Fournitures de bureau ;
- photo ou scan du justificatif, **recadré** sur le ticket ou la facture, enregistré en **PDF A4** (plusieurs pages possibles) ;
- récapitulatif mensuel et annuel (totaux par rubrique, graphique, tableau) ;
- export PDF (avec ou sans justificatifs), export CSV pour Excel, impression, sauvegarde JSON.

Les données restent **sur l'appareil** (dans le navigateur). Rien n'est envoyé sur GitHub : le dépôt ne contient que le code de l'application.

## Mettre l'application en ligne avec GitHub Pages

1. Sur [github.com](https://github.com), créez un compte puis **New repository** (nom au choix, par exemple `registre-depenses`).
2. Dans le dépôt, **Add file > Upload files** et déposez tous les fichiers de ce dossier : `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`. Validez avec **Commit changes**.
3. Ouvrez **Settings > Pages**. Sous **Build and deployment**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une à deux minutes, l'adresse apparaît en haut de la page : `https://VOTRE-NOM.github.io/registre-depenses/`.

Pour **mettre à jour** une version déjà en ligne, déposez de nouveau les fichiers du dossier (ils remplacent les anciens). Vos dépenses ne sont pas touchées, elles sont dans le navigateur.

## Installer sur le téléphone et l'ordinateur

- **Android (Chrome)** : ouvrez l'adresse, menu ⋮ puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
- **Ordinateur (Chrome ou Edge)** : ouvrez l'adresse puis cliquez sur l'icône d'installation dans la barre d'adresse.

## Photographier un justificatif

1. **Dépense** puis **Prendre une photo** (ou **Photo ou scan existant**). L'écran de recadrage s'ouvre.
2. Faites glisser les coins ou les bords du cadre pour ne garder que le ticket (et pas la table). Vous pouvez pivoter à gauche ou à droite, ou revenir à l'image entière.
3. **✓ Valider (PDF)** enregistre la photo recadrée en PDF A4, nommé par exemple « Justificatif 2026-12-01 22h14.pdf ».
4. **＋ Page suivante** ouvre l'appareil photo pour une autre photo, ajoutée au même PDF (justificatif de plusieurs pages).
5. **Garder la photo (sans PDF)** conserve l'image telle quelle, sans recadrage. **Annuler** ignore la photo.

Touchez ensuite le trombone d'une dépense pour ouvrir le PDF ou l'enregistrer sur l'appareil. Les justificatifs déjà enregistrés ne sont pas modifiés.

## Retrouver ses données sur un autre appareil

Chaque appareil garde ses propres données. Pour les copier : **Exporter / imprimer > Sauvegarder (JSON)** sur le premier appareil, puis **Restaurer une sauvegarde** sur le second. Faites aussi une sauvegarde de temps en temps par précaution : vider les données du navigateur efface le registre.

## Remarques

- Dépôt public : n'importe qui peut ouvrir l'application, mais ne voit jamais vos dépenses, qui ne quittent pas votre appareil.
- La bibliothèque jsPDF (génération des PDF) est chargée depuis cdnjs.cloudflare.com au premier lancement, puis mise en cache.
