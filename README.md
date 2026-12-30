DockerContainerExamples

===

…or create a new repository on the command line

echo "# DockerContainerExamples" >> README.mdgit

git init

git add README.md

git commit -m "first commit"

git branch -M main

git remote add origin echo

git push -u origin main

echo



…or push an existing repository from the command line

git remote add origin https://github.com/pkpunenet/DockerContainerExamples.git

git branch -M main

git push -u origin main



…or push an existing repository from the command line

git init

git add .

git commit -m "first commit"

git push -u origin main



git pull origin main --allow-unrelated-histories

git add .

git commit -m "first commit"

git push -u origin main



…push an from main to master repository from the command line

git status

git checkout -b master

git push -u origin master
git branch -a


…if merge (main|MERGING) problem
git merge --continue\~

…if switch 

git checkout main
git switch main



git checkout master
git switch master



