                 #Exo1

##First Repo & Simple Commit

==> Créez un nouveau repo GitHub appelé git-learning-1.
gh repo create git-learning-1 --public --confirm

==> Clonez le localement
git clone https://github.com/mahamadouamine/git-learning-1.git

==> Créez un fichier README.md with some text (exemple: "Mon premier projet Git") 
cd git-learning-1
echo "# Mon premier projet Git" > README.md
nano README.md

==> Ajoutez une autre ligne au README.md (votre nom et le numéro de votre MAc), puis faites un commit, puis un push final
echo Mon_nom:Mahamadou_Amine Mac_num:57 >> README.md
git add . 
git commit -m "creation d'un repo git-learning-1"
git push -u origin main
 
==> Sur GitHub, vérifier l'historique des commits
sur github , dans mon repo se trouve un bouton sur lequel , il est ecrit commit .

                 #Exo2

##Branching & Merging

==> Depuis un repo clonez du nom: git-learning-2 que vous aurez créez créez une nouvelle branche du nom de myself.
gh repo create git-learning-2 --public --confirm
git clone https://github.com/mahamadouamine/git-learning-2.git
cd git-learning-2
touch README.md
git add . 
git commit -m "pour voir main"
git push -u origin main
git checkout -b myself
git branch

==> Créez un fichier about.txt avec des infos sur vous (nom, prénom, lieu de naissance...) 
echo Nom:Mahamadou Amine Prenom:Mamoudou Souley Lieu de naissance:Madaoua > about.txt


==> Faites un commit puis, puis pushez la branche myself.
git add .
git commit -m "pousser la branche muyself"
git push -u origin myself

==>Faites un pull request de git-learning-2/myself -> main. 
gh pr create --base main --head myself --title "Fusion de myself dans main" --body "Ajout d'une modification de test"

==> Mergez le pull request
gh pr list 
gh pr merge 1 

==> Sur GitHub, vérifier l'historique
sur github , dans mon repo se trouve un bouton sur lequel , il est ecrit commit .

                  #Exo3

##Gestion des conflits durant le merging
==> Créez un nouveau repo GitHub appelé git-learning-3.
gh repo create git-learning-3 --public --confirm
git clone https://github.com/mahamadouamine/git-learning-3.git

==>Sur la branche main, ajoutez un nouveau fichier notes.txt avec pour contenu "Ligne écrite depuis la branche main".
cd git-learning-3
echo Ligne écrite depuis la branche main > notes.txt
nano notes.txt

==> Faites un commit et pushez.
git add .
git commit -m "creation du troixieme repo"
git push -u origin main

==> Créez une branche conflict-test
git checkout -b conflict-test

==> Editez note.txt depuis la branche conflict-test et insérez y la phrase "Ligne écrite depuis la branche conflict-test".
echo Ligne écrite depuis la branche conflict-test >> notes.txt 

==> Faites un commit et pushez.
git add .
git commit -m "inseration d'un contenu dans le fichier notes.txt depuis la branche conflict-test"
git push -u origin conflict-test


==>Revenez à la branche main et remodifiez notes.txt différemment avec la phrase "Ligne écrite depuis la branche main pour la seconde fois".
git checkout main
git branch
echo Ligne écrite depuis la branche main pour la seconde fois > notes.txt

==> Faites un commit et pushez.
git add .
git commit -m "modification au niveau de la branche main"
git push -u origin main

==> Essayez de merger la branche conflict-test dans main.
git merge conflict-test

==> Ouvrez notes.txt depuis votre éditeur de code, et résolvez le conflit manuellement (décidez de gardez les deux lignes)
nano notes.txt
suppression du conflit manuellement tout en gardans les deux lignes

==> Vérifiez la version finale sur Github en ouvrant note.txt.
sur github la version final du contenu du fichiet notes.txt a les deux lignes comme prevu.


