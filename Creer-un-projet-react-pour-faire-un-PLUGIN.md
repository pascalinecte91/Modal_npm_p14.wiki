1/  creation : 
    npx create-react-app nom_du_projet

2/ Suppression :  contenu du dossier src

3/ Avoir un compte npm ou en creer un :  être logué sur le terminal. 

4/ Fichier package.json : "private":true " :   à supprimer.

```bash
5/ connecté ? : npm whoami  

6/ ou Se connecté à npm à partir du terminal  : npm login
```

- Créez un compte npm :  Si vous n’en avez pas déjà un, rendez-vous sur le site web de npm (https://www.npmjs.com/) et créez un compte.

- Préparez votre package : Assurez-vous que votre package est prêt à être publié en vérifiant que tous les fichiers nécessaires sont inclus et que votre fichier package.json est correctement configuré. 
Votre fichier package.json doit inclure les champs name, version, main et files. Le champ name doit être unique et ne pas être déjà utilisé par un autre package sur npm. Le champ version doit suivre les règles de versionnement sémantique. Le champ main doit indiquer le fichier d’entrée de votre package (généralement index.js). Le champ files doit lister les fichiers et les dossiers à inclure dans votre package lors de la publication.

- Connectez-vous à npm : Ouvrez une fenêtre de terminal et utilisez la commande ``` npm login pour vous connecter à votre compte npm. Vous devrez saisir 
  votre nom d’utilisateur, votre mot de passe et votre adresse e-mail.```

- Publiez votre package : Utilisez la commande ```npm publish``` pour publier votre package sur npm. 
  Assurez-vous d’être dans le répertoire racine de votre package lorsque vous exécutez cette commande. Si tout se passe bien, votre package sera publié 
  sur npm et sera disponible pour être installé par d’autres utilisateurs.

- Mettez à jour votre package : Si vous apportez des modifications à votre package après l’avoir publié, vous pouvez mettre à jour la version publiée en utilisant la commande ```npm version``` pour incrémenter le numéro de version de votre package, puis en utilisant la commande ```npm publish``` pour publier la nouvelle version sur npm.