Ce blocage (écran noir avec message de redémarrage en boucle) indique un crash du système de démarrage (Boucle de BSOD / Boot loop). [1] 
Pour débloquer la situation, suivez ces étapes dans l'ordre :
## Étape 1 : Forcer l'accès à l'invite de commandes

   1. Éteignez le PC de force en restant appuyé 10 secondes sur le bouton d'alimentation.
   2. Allumez-le, puis éteignez-le à nouveau de force dès que le logo du constructeur ou le message d'erreur apparaît.
   3. Répétez cette opération 3 fois de suite pour forcer l'affichage de l'écran bleu de récupération.
   4. Cliquez sur Options avancées > Dépannage > Options avancées > Invite de commandes. [2, 3, 4] 

## Étape 2 : Réparer les fichiers système corrompus
Dans la fenêtre noire de l'invite de commandes qui s'ouvre, tapez la commande suivante et appuyez sur Entrée :
sfc /scannow [5] 
Laissez l'analyse se terminer (cela prend quelques minutes). Si des fichiers corrompus sont trouvés, Windows les réparera automatiquement. [6, 7] 
## Étape 3 : Supprimer la mise à jour KB5007651 manuellement
Si l'outil de désinfection automatique des mises à jour échoue, vous pouvez forcer sa suppression via l'invite de commandes.

   1. Tapez la commande suivante pour lister les dernières mises à jour installées :
   wmic qfe list brief /format:table
   2. Repérez la ligne contenant KB5007651.
   3. Tapez la commande de désinstallation suivante (remplacez 5007651 par le numéro exact s'il diffère légèrement) :
   wusa /uninstall /kb:5007651 /quiet
   4. Fermez l'invite de commandes et cliquez sur Continuer vers Windows 11. [8] 

## Étape 4 : Restaurer le système à un état antérieur
Si le PC ne redémarre toujours pas, retournez dans le menu Options avancées et choisissez Restauration du système. Sélectionnez un point de restauration daté d'avant l'installation de la mise à jour. Vos fichiers personnels ne seront pas supprimés. [9, 10, 11] 
Si vous êtes bloqué, dites-moi :

* L'invite de commandes s'ouvre-t-elle correctement ?
* Quel message ou code d'erreur exact s'affiche sur l'écran noir avant le redémarrage manqué ?


[1] [[https://www.clubic.com](https://www.clubic.com/actualite-570477-windows-va-perdre-l-un-de-ses-elements-les-plus-iconiques-et-je-ne-sais-pas-si-je-vais-m-en-remettre.html)](https://www.clubic.com/actualite-570477-windows-va-perdre-l-un-de-ses-elements-les-plus-iconiques-et-je-ne-sais-pas-si-je-vais-m-en-remettre.html)
[2] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/3880714/lorsque-jallume-mon-ordinateur-le-message-suivant)](https://learn.microsoft.com/fr-fr/answers/questions/3880714/lorsque-jallume-mon-ordinateur-le-message-suivant)
[3] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/3767236/la-surface-sallume-affiche-l-cran-bleu-et-s-teint)](https://learn.microsoft.com/fr-fr/answers/questions/3767236/la-surface-sallume-affiche-l-cran-bleu-et-s-teint)
[4] [[https://www.ontrack.com](https://www.ontrack.com/fr-fr/blog/windows-ne-demarre-plus)](https://www.ontrack.com/fr-fr/blog/windows-ne-demarre-plus)
[5] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/4074021/je-suis-bloquer-sur-l-cran-de-verrouillage)](https://learn.microsoft.com/fr-fr/answers/questions/4074021/je-suis-bloquer-sur-l-cran-de-verrouillage)
[6] [[https://www.dell.com](https://www.dell.com/support/contents/fr-ca/article/product-support/self-support-knowledgebase/fix-common-issues/blue-screen)](https://www.dell.com/support/contents/fr-ca/article/product-support/self-support-knowledgebase/fix-common-issues/blue-screen)
[7] [[https://www.zebulon.fr](https://www.zebulon.fr/depannage/ordinateur-ne-s-eteint-pas-solutions.html)](https://www.zebulon.fr/depannage/ordinateur-ne-s-eteint-pas-solutions.html)
[8] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/3854777/je-narrive-pas-migrer-mon-pc-windows-10-version-22)](https://learn.microsoft.com/fr-fr/answers/questions/3854777/je-narrive-pas-migrer-mon-pc-windows-10-version-22)
[9] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/3880714/lorsque-jallume-mon-ordinateur-le-message-suivant)](https://learn.microsoft.com/fr-fr/answers/questions/3880714/lorsque-jallume-mon-ordinateur-le-message-suivant)
[10] [[https://jt-informatique.fr](https://jt-informatique.fr/actualites/rapport-de-probleme-dans-lentree-de-demarrage-windows-solutions/)](https://jt-informatique.fr/actualites/rapport-de-probleme-dans-lentree-de-demarrage-windows-solutions/)
[11] [[https://support.lenovo.com](https://support.lenovo.com/ca/fr/solutions/ht117129)](https://support.lenovo.com/ca/fr/solutions/ht117129)