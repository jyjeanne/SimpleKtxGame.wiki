Vous semblez vouloir apprendre quelque chose de nouveau aujourd'hui.

Comme pour tout autre jeu, nous devons commencer par mettre en place notre environnement de développement.

J'utiliserai **IntelliJ IDEA community edition** comme IDE, qui devrait être similaire à **Android Studio**. Je n'expliquerai pas comment il fonctionne dans Eclipse car je ne recommanderais pas cet IDE à moins que vous ne travailliez sur un projet de plate-forme client riche, ce qui n'est pas le cas. La version que j'utilise pour écrire cette page est la 2019.2 avec **LibGDX 1.9.10** et **LibKTX 1.9.10-b1**.

Pour commencer, téléchargez la dernière version de **LibGDX Setup Jar** sur le site de libgdx et lancez-la. Fournissez les informations obligatoires en fonction de vos besoins mais avant de cliquer sur Générer, vous devez cliquer sur Avancé et cocher Utiliser Kotlin (voir la capture d'écran ci-dessous).

Dans mon cas, il est mentionné que j'ai une version plus récente pour plusieurs choses. Il vous suffit d'accepter les nouvelles versions et de continuer à générer vos fichiers de projet.

Ensuite, ouvrez le fichier **build.gradle** généré comme indiqué dans la fenêtre de configuration à la fin.

![](https://camo.githubusercontent.com/67376f72713b015b9672c6fb700eb6df97d386c4/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f38636c69756170743463326b3362312f73657475702e504e473f7261773d31)


Il est fort probable que votre IDE mentionnera des avertissements concernant les déprédations et d'autres choses. Il suffit de les ignorer. La raison en est que LibGDX essaie de supporter tous les IDE importants, y compris Eclipse, et qu'il essaie également de rester compatible avec les anciens appareils/versions d'Android/IOS, et il faut donc s'attendre à ces avertissements.

Convertissez votre DesktopLauncher et votre classe de jeu en Kotlin, ajoutez lateinit au lot et à la variable img de votre classe de jeu et configurez une configuration d'exécution. Si tout fonctionne, vous devriez voir la fenêtre de jeu libgdx vide habituelle avec la mauvaise texture logique et un fond rouge.

