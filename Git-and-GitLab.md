# Git et GitLab

## Création d'un projet sur GitLab
Une fois sur le site de [GitLab](https://gitlab.com) et après avoir créé un nouveau projet personnel, il vous faudra ouvrir votre interface git Bash (installé au préalable, si vous ne l'avez pas sur ce site : [git download](https://git-scm.com/downloads).

## Lier GitLab et votre PC

Vous voilà avec d'un côté votre PC et de l'autre un projet sur votre compte GitLab. C'est là que le terminal git Bash va vous permettre de créer un lien entre les deux.

Tout d'abord il vous faudra donner votre nom d'utilisateur et votre email que vous avez sur GitLab, pour cela, dans git Bash vous entrerez les commandes suivantes : 

`git config --global user.name "Votre Nom d'Utilisateur"`

`git config --global user.email "Votre Adresse Mail`

une fois fait il va falloir créer un **repository**, qui sera le dossier clone ne votre projet personnel sur GitLab, que vous retrouverez sur votre PC : 

`git clone https://gitlab.com/LeNomDuLienVersVotreProjetPersonnel`

Ici, le dossier créé prendra le nom de votre projet personnel et se placera dans l'emplacement où vous vous trouvez actuellement.

Maintenant créé, vous allez vous déplacer dedans avec la commande **cd** : 

`cd NomDeVotreNouveauDossier`

Dans le dossier vous allez pouvoir créer un fichier **README.md**, qui sera, quand vous ouvrirez votre projet personnel, le premier fichier afficher et donc que tout le monde lira.

`touch README.md`

Et nous voici à la partie la plus important, le lien entre GitLab et votre PC. Pour le moment vous avez actuellement votre dossier (projet personnel) sur GitLab et votre dossier sur votre PC, avec le même nom et lié. Mais cela ne se met pas à jour par magie. Actuellement, votre fichier README.md est sur votre PC mais pas dans GitLab. Nous allons voir pour le transfère. Tout d'abord vous devez retenir les commandes **add**, **commit** et **push**, les trois commandes pour le transfère. 

Dans l'ordre, vous allez utiliser **add** ici sur le fichier README.md : 

`git add README.md`

Cela va prévenir le transfère que c'est ce fichier que vous voudrez, pour plus tard, sauvegarder comme il est maintenant et envoyer vers GitLab.
Une fois prévenu et si vous avez bien ajouter avec **add** tous les fichiers que vous voulez enregistrer et envoyer, vous allez pouvoir sauvegarder: 

`git commit -m "ajouter README"`

Avec **commit** vous sauvegarder tout ce qui est demandé de sauvegarder avec la commande **add** plutôt et le **-m** permet de rajouter un petit commentaire sur cette sauvegarde, ici juste **Ajouter README**.
Enfin il ne vous reste plus qu'à envoyer cette sauvegarde vers GitLab avec un **push**:

`git push`

Et voilà ! Si vous avez bien suivit les indication vous pourrez retrouver votre README dans votre projet GitLab.
A chaque fois que vous modifierez le README ou d'autre fichier/dossier sur votre dossier lier à votre projet personnel il vous suffira de refaire les étapes **add**, **commit** et **push**.