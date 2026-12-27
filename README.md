# MFlix

Lecteur IPTV pour Android TV, box, tablette et téléphone (Android 6 ou plus récent).

L'application ne contient aucune chaîne ni aucun contenu : elle lit la liste fournie par votre abonnement.

## Télécharger

<https://github.com/rems21-mtz/henritv/raw/main/henritv.apk>

## Nouveautés de la version 0.7.2

- Plateformes : leurs logos s'affichent (fournis par TMDB, avec une clé enregistrée).
- Chaque plateforme apparaît dès qu'elle est lue. Une lecture coupée reprend seule là où elle s'était arrêtée.
- La rangée s'affiche aussi quand une catégorie masquée, ou dans une autre langue, porte le nom d'une plateforme.
- Clé TMDB gratuite et personnelle : Réglages, Playlists, « Plateformes ». Une clé donnée sur le téléphone est transmise à la box associée.

## Installer sur une box Android TV

1. Installer **Downloader** (par AFTVnews) depuis le Play Store de la box.
2. Dans les paramètres de la box, autoriser **Downloader** à installer des applications inconnues.
3. Ouvrir Downloader, saisir l'adresse ci-dessus, puis choisir **Installer**.

## Images des émissions

Quand la liste ne fournit pas d'image, l'application lit le guide public de <https://xmltvfr.fr>.

## Plateformes

Les données des plateformes viennent de [TMDB](https://www.themoviedb.org) et de [JustWatch](https://www.justwatch.com).
This application uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise approved by TMDB.

## Licences

L'application utilise AndroidX Media3 (Apache 2.0) et le décodeur audio FFmpeg de Jellyfin (GPL 3.0) :
<https://github.com/jellyfin/jellyfin-androidx-media>
