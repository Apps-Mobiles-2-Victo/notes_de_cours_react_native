# Accéder à la base de données SQLite de l'émulateur Android

`react-native-nitro-sqlite` ne permet pas d'accéder à la base de données à partir de l'App
Inspector. Pour explorer la base de données, utilisez plutôt le **Device Explorer** d'Android
Studio.

!!! Note
    Les images système Android avec Google Play Store ne permettent pas par défaut d'accéder aux données privées des applications dans `/data/data` avec le Device Explorer. Cet accès est possible uniquement pour les applications installées en mode **debug**.


## Copier la base de données

1. Construisez le projet en mode **debug** :

   ```bash
   ./scripts/build-android-app-wsl.sh --debug <nom_projet>
   ```

2. Lancez l'application en mode **debug** :

   ```bash
   ./scripts/run-android-app-wsl.sh --debug <nom_projet>
   ```

3. Exécutez un écran ou une action de l'application qui crée la base de données SQLite.
4. Dans Android Studio, ouvrez **View > Tool Windows > Device Explorer**.

![dev explorer](assets/AppsMobiles2_AndroidStudio_Device_Explorer.png)

5. Parcourez le système de fichiers jusqu'au chemin suivant :

   ```text
   /data/data/<nom du package>/files/<nom_bd>.db
   ```

6. Cliquez avec le bouton droit sur le fichier, puis choisissez **Save As...** pour en
   enregistrer une copie sur votre ordinateur.

## Explorer la copie

Ouvrez la copie avec `sqlite3` en ligne de commande, DBeaver ou tout autre outil permettant
d'explorer une base de données SQLite.