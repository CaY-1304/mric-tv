# TV

Un lecteur IPTV pour Android TV et Google TV : chaînes en direct, films et séries, à la télécommande.

**[Télécharger la dernière version (APK)](https://github.com/CaY-1304/mric-tv/releases/latest/download/mric-tv.apk)**

## Avant de commencer

- **Une TV ou une box sous Android TV ou Google TV**, Android 8 ou plus récent. L'app ne fonctionne pas sur Samsung (Tizen), LG (webOS) ni Apple TV.
- **Ton propre abonnement compatible « Xtream Codes »** : adresse du serveur, identifiant et mot de passe. L'app est un lecteur vide, elle ne fournit aucune chaîne ni aucun contenu.

## Installer

Les noms des menus changent un peu selon la marque de la TV.

1. Sur la TV, ouvre le **Play Store** et installe **Downloader** (par AFTVnews).
2. Autorise Downloader à installer des applis : **Paramètres → Applications → Sécurité et restrictions → Sources inconnues**, puis active **Downloader**.
3. Ouvre Downloader et saisis cette adresse :

   ```
   github.com/CaY-1304/mric-tv/releases/latest/download/mric-tv.apk
   ```

4. Quand le téléchargement est fini, choisis **Installer**.
5. Ouvre l'app. Elle s'appelle **TV** dans la liste des applis.

### Le menu « Sources inconnues » n'apparaît pas

Va dans **Paramètres → Système → À propos** et appuie 7 fois sur OK sur la ligne **Build**. Reviens ensuite à l'étape 2.

### Avec une clé USB

Télécharge l'APK sur un ordinateur, copie-le sur la clé, branche-la à la TV et ouvre le fichier avec un gestionnaire de fichiers. Autorise alors ce gestionnaire à l'étape 2, à la place de Downloader.

## Se connecter

1. Au premier lancement, choisis **Saisir mes identifiants**.
2. Remplis le serveur (par exemple `http://serveur.com:8080`), l'identifiant et le mot de passe.
3. Choisis **Enregistrer et se connecter**.

Tes identifiants sont enregistrés sur ta TV et ne servent qu'à te connecter à ton serveur. Pour les modifier : **Paramètres → Compte IPTV**.

## Mettre à jour

Refais les étapes 3 et 4 : la nouvelle version remplace l'ancienne et garde tes réglages. Les versions sont listées dans [Releases](https://github.com/CaY-1304/mric-tv/releases).

## En cas de problème

| Problème | À essayer |
|---|---|
| « Connexion impossible » | Vérifie l'adresse du serveur, port compris (`:8080` par exemple), puis l'identifiant et le mot de passe. |
| « Appli non installée » | Vérifie que la TV est sous Android 8 ou plus récent et qu'il reste de la place. |
| Play Protect affiche un avertissement | L'app ne vient pas du Play Store. Si tu fais confiance à la personne qui t'a envoyé ce lien, tu peux continuer. |
| Des chaînes ou des films manquent | Va dans **Paramètres → Pays affichés** et active les autres pays. |
