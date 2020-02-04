Vous semblez vouloir apprendre quelque chose de nouveau aujourd'hui.

Comme pour tout autre jeu, nous devons commencer par mettre en place notre environnement de développement.

J'utiliserai **IntelliJ IDEA community edition** comme IDE, qui devrait être similaire à **Android Studio**. Je n'expliquerai pas comment il fonctionne dans Eclipse car je ne recommanderais pas cet IDE à moins que vous ne travailliez sur un projet de plate-forme client riche, ce qui n'est pas le cas. La version que j'utilise pour écrire cette page est la 2019.2 avec **LibGDX 1.9.10** et **LibKTX 1.9.10-b1**.

Pour commencer, téléchargez la dernière version de **LibGDX Setup Jar** sur le site de libgdx et lancez-la. Fournissez les informations obligatoires en fonction de vos besoins mais avant de cliquer sur Générer, vous devez cliquer sur Avancé et cocher Utiliser Kotlin (voir la capture d'écran ci-dessous).

Dans mon cas, il est mentionné que j'ai une version plus récente pour plusieurs choses. Il vous suffit d'accepter les nouvelles versions et de continuer à générer vos fichiers de projet.

Ensuite, ouvrez le fichier **build.gradle** généré comme indiqué dans la fenêtre de configuration à la fin.

![](https://camo.githubusercontent.com/67376f72713b015b9672c6fb700eb6df97d386c4/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f38636c69756170743463326b3362312f73657475702e504e473f7261773d31)

