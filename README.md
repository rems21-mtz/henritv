# MFlix

Lecteur IPTV pour Android TV, box, tablette et téléphone (Android 6 ou plus récent).

L'application ne contient aucune chaîne ni aucun contenu : elle lit la liste fournie par votre abonnement.

## Télécharger

<https://github.com/rems21-mtz/henritv/raw/main/henritv.apk>

## Nouveautés de la version 0.6.0

- Accueil : un carrousel avec les derniers films et séries ajoutés. Gauche et droite changent de titre, OK ouvre la fiche.
- Langues des films et séries : le choix est demandé une fois, à la première ouverture de Films ou de Séries. Il se change avec le bouton en haut de ces pages ou dans Réglages, Playlists.
- Affiches : la langue (FR, VOSTFR, MULTI…) et la qualité (4K, FHD, HD) s'affichent quand le fournisseur les indique.
- Recherche : les résultats sont classés par section (chaînes, films, séries), avec leur nombre.

## Installer sur une box Android TV

1. Installer **Downloader** (par AFTVnews) depuis le Play Store de la box.
2. Dans les paramètres de la box, autoriser **Downloader** à installer des applications inconnues.
3. Ouvrir Downloader, saisir l'adresse ci-dessus, puis choisir **Installer**.

## Images des émissions

Quand la liste ne fournit pas d'image, l'application lit le guide public de <https://xmltvfr.fr>.

## Licences

L'application utilise AndroidX Media3 (Apache 2.0) et le décodeur audio FFmpeg de Jellyfin (GPL 3.0) :
<https://github.com/jellyfin/jellyfin-androidx-media>
