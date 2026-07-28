# RudeBi — application Android

Ce dépôt transforme le jeu RudeBi (un seul fichier HTML) en application Android,
compilée automatiquement par GitHub — **sans rien installer sur ton ordinateur**.

## Ce qu'il contient

- `www/index.html` — le jeu complet (c'est ton `rudebi.html`).
- `www/sounds/` — les bruitages fournis avec l'application (kick, score, sifflet,
  chute). Présents dans l'APK dès l'installation, ils sont joués automatiquement ;
  personne n'a besoin de les charger à la main.
- `capacitor.config.json` — la configuration de l'application (nom, identifiant).
- `res/` — les icônes du jeu, à toutes les tailles.
- `.github/workflows/build-apk.yml` — la recette qui compile l'APK.

Le dossier `android/` n'est pas dans le dépôt : il est **reconstruit à neuf** à chaque
compilation, ce qui garde le dépôt léger et propre.

## Comment obtenir l'APK

1. **Crée un dépôt sur GitHub** (bouton « New repository »), nom au choix, en public
   ou privé. Ne coche aucune option d'initialisation.

2. **Envoie ces fichiers dans le dépôt.** Le plus simple sans ligne de commande :
   sur la page du dépôt vide, clique « uploading an existing file », glisse tout le
   contenu de ce dossier (garde bien la structure des sous-dossiers), puis « Commit ».

3. **Lance la compilation.** Va dans l'onglet **Actions** du dépôt. Si GitHub demande
   d'activer les workflows, accepte. Le workflow « Construire l'APK RudeBi » se lance
   tout seul au premier envoi ; sinon, ouvre-le et clique « Run workflow ».

4. **Récupère l'APK.** Attends quelques minutes (l'avancement est visible dans Actions).
   Quand la coche verte apparaît, ouvre la ligne du build : en bas, dans **Artifacts**,
   télécharge **RudeBi-apk**. C'est un `.zip` qui contient `app-debug.apk`.

5. **Installe-le sur la tablette.** Transfère l'APK sur la tablette, ouvre-le, et
   autorise l'installation depuis des sources inconnues si Android le demande.

## Mettre à jour le jeu plus tard

Remplace simplement `www/index.html` par la nouvelle version (sur GitHub : ouvre le
fichier, icône crayon, colle le nouveau contenu, « Commit »). La compilation se
relance automatiquement et produit un APK à jour.

## Détails techniques

- **Mode paysage** verrouillé : le workflow ajoute `android:screenOrientation="landscape"`
  au manifeste. L'option paysage du menu Réglages reste utile dans un navigateur, mais
  ici l'application est bloquée en paysage nativement.
- **Identifiant** de l'appli : `fr.assoclip.rudebi` (modifiable dans `capacitor.config.json`).
- **APK de debug** : directement installable, mais non signé pour le Play Store. Pour une
  publication sur le Store, il faudrait une clé de signature — étape séparée.
- **Version de l'appli** : Capacitor 6, cible Android moderne. Java 17, Node 20.
