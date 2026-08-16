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


Le code d'erreur KERNEL_SECURITY_CHECK_FAILURE (0x139) confirme que la mise à jour de sécurité Windows (KB5007651) a corrompu un pilote essentiel ou le noyau du système lors du chargement.
Comme le système plante avant de démarrer, vous devez forcer sa suppression hors-ligne depuis l'Invite de commandes de l'écran de récupération.
## Étape 1 : Trouver la lettre de votre lecteur Windows
En mode de récupération, la lettre du disque change souvent (ce n'est pas toujours C:).

   1. Dans l'invite de commandes, tapez C: et appuyez sur Entrée.
   2. Tapez dir et appuyez sur Entrée.
   3. Si vous voyez les dossiers Program Files et Windows, vous êtes sur le bon lecteur. Si ce n'est pas le cas, essayez avec D:, puis dir, jusqu'à trouver le bon. (Nous utiliserons C: dans les étapes suivantes, ajustez si nécessaire). [1, 2] 

## Étape 2 : Désinstaller la mise à jour via DISM
L'outil classique wusa échoue souvent en mode de récupération. Utilisez plutôt l'outil DISM qui cible directement le disque :

   1. Tapez la commande suivante pour lister les packages installés (remplacez C: par votre lettre de lecteur si besoin) :
   dism /Image:C:\ /Get-Packages /Format:Table
   2. Faites défiler la liste pour repérer le nom complet du package contenant KB5007651 (il ressemble à Package_for_RollupFix~31bf3856ad364e35~amd64~~...).
   3. Tapez la commande de suppression suivante en sélectionnant ou copiant le nom complet du package :
   dism /Image:C:\ /Remove-Package /PackageName:NOM_COMPLET_DU_PACKAGE
   4. Appuyez sur Entrée et attendez la confirmation de la suppression. [3] 

## Étape 3 : Désactiver temporairement l'isolation du noyau (Si le crash persiste)
La KB5007651 gère la sécurité de l'isolation du noyau (LSA). Si le bug bloque toujours le démarrage, désactivez cette option via le Registre depuis l'invite de commandes :

   1. Tapez cette commande exacte pour modifier le Registre de votre Windows et appuyez sur Entrée :
   reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v RunAsPPL /t REG_DWORD /d 0 /f
   2. Tapez ensuite celle-ci et appuyez sur Entrée :
   reg add "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v LsaCfgFlags /t REG_DWORD /d 0 /f
   3. Tapez exit, redémarrez le PC normalement. [4] 

Pour vous guider au mieux si une erreur s'affiche :

* Quelle lettre de lecteur contient vos dossiers Windows (C: ou D:) ?
* La commande DISM a-t-elle réussi à trouver et supprimer le package KB5007651 ?


[1] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/3991848/code-derreur-0x800704b3-ou-0x80070057-le-syst-me-n)](https://learn.microsoft.com/fr-fr/answers/questions/3991848/code-derreur-0x800704b3-ou-0x80070057-le-syst-me-n)
[2] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/troubleshoot/windows-server/licensing-and-activation/error-0xc004e002-during-activation)](https://learn.microsoft.com/fr-fr/troubleshoot/windows-server/licensing-and-activation/error-0xc004e002-during-activation)
[3] [[https://www.bitdefender.fr](https://www.bitdefender.fr/consumer/support/answer/45744/)](https://www.bitdefender.fr/consumer/support/answer/45744/)
[4] [[https://learn.microsoft.com](https://learn.microsoft.com/fr-fr/answers/questions/3877813/ordinateur-verrouill-par-windows-ou-microsoft-suit)](https://learn.microsoft.com/fr-fr/answers/questions/3877813/ordinateur-verrouill-par-windows-ou-microsoft-suit)