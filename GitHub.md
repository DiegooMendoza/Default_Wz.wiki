reiniciar nodo git
```sh
git reflog
git reset HEAD@{7}
git push --force-with-lease origin task/IS-14981_Backend_for_recommended_challenges_and_ideas
```

reabse
```sh
git checkout master
git pull
git fetch
git checkout my_branch
git rebase master
git push --force-with-lease origin task/IS-14981_Backend_for_recommended_challenges_and_ideas
```

guardar cambios en pila
```sh
git stash 
git stash pop
```

retornar archivo a version de otra rama
```sh
git checkout origin/master -- /home/diego/wazoku/wazoku/wazoku-spotlight/spotlight/static/app/components/idea/idea-edit/idea-edit.tpl.pug
```sh