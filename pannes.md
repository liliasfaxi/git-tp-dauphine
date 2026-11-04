---
title: Les pannes connues
nav_order: 90
published: true
---



# Les pannes connues
{: .no_toc }

<details open markdown="block">
  <summary>Sommaire</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

Cette page recense toutes les erreurs rencontrées en séance et leur
solution. **Regardez-y avant de lever la main.**

Les titres reprennent le **message d'erreur exact**. Le plus rapide est
d'utiliser la recherche, en haut de la page : copiez-y quelques mots du
message que vous voyez à l'écran.

Votre panne n'y figure pas ? Signalez-la moi en séance : je l'ajouterai
ici, et elle servira à toute la promo.

{: .note }
> Un message d'erreur n'est pas une punition. C'est la seule façon qu'a
> Git de vous parler. Lisez-le en entier avant de faire quoi que ce soit :
> il contient très souvent la solution.

---

## Le terminal et l'installation

### `git: command not found`

Aussi vu comme : *« git » n'est pas reconnu en tant que commande interne*.

**Cause.** Git n'est pas installé, ou votre terminal a été ouvert avant
l'installation et ne le voit pas encore.

**Solution.** Fermez complètement le terminal, rouvrez-le, réessayez.
Si l'erreur persiste, reprenez l'étape 2 du [TP0](tp00-installation).

Sur Windows, vérifiez aussi que vous êtes bien dans **Git Bash** et non
dans `cmd` ou PowerShell.

---

### L'affichage est bloqué et je ne peux plus rien taper

Vous voyez peut-être `:` ou `(END)` en bas de l'écran.

**Cause.** Git affiche un texte long dans un *pager*.

**Solution.** Appuyez sur `q`.

---

### Je me suis trompé dans mon nom ou mon adresse

**Solution.** Relancez simplement la commande avec la bonne valeur.
Elle écrase l'ancienne, il n'y a rien à supprimer.

```
git config --global user.name "Le bon nom"
```

---

### `Please tell me who you are`

**Cause.** Git ne connaît pas votre identité : la configuration de
l'étape 4 du TP0 n'a pas été faite, ou pas avec `--global`.

**Solution.**

```
git config --global user.name "Votre Nom"
```

```
git config --global user.email "votre.adresse@dauphine.tn"
```

---

### Ma commande échoue et je ne vois pas pourquoi

Vérifiez ces trois choses, dans l'ordre :

1. **Avez-vous copié le `$` du début ?** Il ne fait pas partie de la
   commande. Sur ce site, il n'y en a jamais : si vous en voyez un
   ailleurs, ne le copiez pas.
2. **Vos guillemets sont-ils droits ?** `"` et non `"` ou `"`. Les
   guillemets courbes viennent de Word ou d'une conversation, et Git
   ne les comprend pas. Ils sont presque impossibles à distinguer à
   l'œil nu : retapez-les à la main en cas de doute.
3. **Y a-t-il une faute de frappe ?** `git stauts` ne veut rien dire.
   Utilisez la touche **Tab** et les flèches ↑ pour rappeler une
   commande précédente.

---

## La connexion à GitHub

### `Permission denied (publickey)`

Message complet :

```
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
```

**Cause.** GitHub ne reconnaît pas votre clé SSH. Le message parle du
dépôt, mais le problème est uniquement d'authentification : ni votre
dépôt ni votre travail ne sont en cause.

**Diagnostic.**

```
ssh -T git@github.com
```

Si la réponse commence par `Hi` suivi de votre nom d'utilisateur, votre
clé fonctionne et l'erreur vient de l'adresse du dépôt.

**Solutions, dans cet ordre.**

1. La clé est-elle chargée dans l'agent ?

   ```
   ssh-add -l
   ```

   Une liste vide : rechargez-la.

   ```
   ssh-add ~/.ssh/id_ed25519
   ```

2. La clé collée sur GitHub est-elle la bonne ? Comparez avec :

   ```
   cat ~/.ssh/id_ed25519.pub
   ```

3. La clé est-elle complète et sur **une seule ligne** ? Une clé coupée
   au collage ne fonctionne jamais. Supprimez-la sur GitHub et
   recollez-la.

---

### `id_ed25519 already exists. Overwrite (y/n)?`

**Cause.** Vous avez déjà une clé sur cette machine.

**Solution.** Répondez **`n`**. Réutilisez la clé existante : elle est
parfaitement valable. L'écraser vous déconnecterait des autres services
qui l'utilisent.

---

### `ssh -T` reste bloqué sans rien afficher

**Cause.** Le réseau bloque le port SSH. C'est fréquent sur les réseaux
d'entreprise ou d'établissement.

**Solution.** Ce n'est pas réparable depuis votre machine : basculez sur
le plan B du TP2, l'authentification par token (PAT) avec des adresses
en `https://`.

---

### `Are you sure you want to continue connecting (yes/no)?`

Ce n'est pas une erreur. C'est la question posée à la **première**
connexion à un serveur inconnu.

**Solution.** Écrivez `yes` en toutes lettres, puis Entrée. La question
ne reviendra plus.

---

### `Support for password authentication was removed`

**Cause.** Vous avez saisi votre mot de passe GitHub. Il n'est plus
accepté depuis 2021.

**Solution.** Utilisez SSH (TP2), ou un token à la place du mot de
passe si vous êtes en `https://`.

---

## Les commandes Git

### `fatal: not a git repository`

**Cause.** Vous n'êtes pas dans le bon dossier.

**Diagnostic.**

```
pwd
```

```
ls -a
```

Vous devez voir un dossier `.git` dans la liste. S'il n'y est pas, vous
êtes ailleurs que dans votre projet.

**Solution.** Déplacez-vous dans le bon dossier avec `cd`.

---

### `error: remote origin already exists`

**Cause.** Vous avez déjà lancé `git remote add origin` dans ce dépôt.

**Diagnostic.**

```
git remote -v
```

**Solution.** Corrigez l'adresse au lieu d'en ajouter une seconde :

```
git remote set-url origin git@github.com:VOTRECOMPTE/guide-survie.git
```

{: .note }
> `git remote` ne modifie que le fichier `.git/config` de votre dépôt.
> Supprimer ou changer une adresse **n'efface rien** sur GitHub et ne
> touche pas à vos commits.

---

### `Updates were rejected because the remote contains work`

Message complet :

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs
```

**Cause.** Le dépôt distant contient un commit que vous n'avez pas.
Le plus souvent : vous avez coché une case à la création du dépôt sur
GitHub, ou vous avez ajouté un fichier depuis l'interface web.

**Solution avant la séance 5.** Supprimez le dépôt sur GitHub
(**Settings**, tout en bas) et recréez-le **entièrement vide**, sans
README ni licence ni `.gitignore`. Reprenez ensuite à l'étape 2 du TP3.

**Solution à partir de la séance 5.**

```
git pull
```

puis, une fois l'intégration faite :

```
git push
```

---

### `src refspec main does not match any`

**Cause.** La branche `main` n'existe pas dans votre dépôt. Soit elle
porte un autre nom, soit vous n'avez encore fait aucun commit.

**Diagnostic.**

```
git branch
```

**Solution.** Si votre branche s'appelle `master`, renommez-la :

```
git branch -M main
```

Si la commande n'affiche rien, faites d'abord un commit : une branche
sans commit n'existe pas vraiment.

---

### `fatal: repository not found`

**Cause.** L'adresse du dépôt distant est erronée, ou le dépôt n'existe
pas encore sur GitHub. Cette erreur apparaît aussi quand le dépôt est
privé et que votre clé n'y donne pas accès.

**Diagnostic.** Comparez ce que Git connaît avec ce que GitHub affiche :

```
git remote -v
```

**Solution.** Vérifiez le nom d'utilisateur et le nom du dépôt, puis
corrigez :

```
git remote set-url origin git@github.com:VOTRECOMPTE/guide-survie.git
```

---

### `git push` répond `fatal: No configured push destination`

**Cause.** Aucun dépôt distant n'est configuré, ou votre distant ne
s'appelle pas `origin` et Git ne sait pas lequel utiliser.

**Solution.** Nommez-le explicitement une première fois :

```
git push -u <nom-du-distant> main
```

Les envois suivants se feront avec `git push` tout court.

---

### Mon fichier n'apparaît pas sur GitHub

**Cause la plus fréquente.** Vous avez validé en local sans envoyer.

**Diagnostic.**

```
git status
```

```
git log --oneline
```

Si `git status` indique `Your branch is ahead of 'origin/main' by 1 commit`,
tout est normal : il ne reste qu'à envoyer.

```
git push
```

**Autres causes.** Le fichier est peut-être listé dans `.gitignore`, ou
n'a jamais été ajouté avec `git add`.

## Les Branches
### `error: Your local changes would be overwritten by checkout`

**Cause.** Vous essayez de changer de branche avec des modifications non
validées qui seraient écrasées.

**Solution 1 — valider.**

```
git commit -am "Mon travail en cours"
```

**Solution 2 — mettre de côté.**

```
git stash
```

puis, une fois revenu sur la bonne branche :

```
git stash pop
```

---

### `fatal: a branch named 'x' already exists`

**Cause.** Vous avez utilisé `git switch -c` sur une branche qui existe
déjà.

**Solution.** Allez-y sans créer :

```
git switch fiche-amira
```

---

### `fatal: invalid reference: x`

**Cause.** Vous demandez une branche qui n'existe pas. Le plus souvent,
une faute de frappe ou un oubli du `-c`.

**Diagnostic.**

```
git branch -a
```

L'option `-a` montre aussi les branches présentes sur GitHub.

---

### `The current branch x has no upstream branch`

Message complet :

```
fatal: The current branch fiche-amira has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin fiche-amira
```

**Cause.** C'est le premier envoi de cette branche : Git ne sait pas
encore où la pousser.

**Solution.** Faites ce que le message propose. `-u` est la forme courte
de `--set-upstream` :

```
git push -u origin fiche-amira
```

---

### Mes fiches ont disparu du fichier

**Ce n'est pas une panne.** Vous avez changé de branche : Git a remplacé
le contenu de votre dossier par celui de la branche demandée.

**Diagnostic.**

```
git branch
```

L'astérisque indique où vous êtes. Revenez sur votre branche :

```
git switch fiche-amira
```

Rien n'est perdu : les deux versions coexistent dans le dossier `.git`.

### `error: the branch '<nom>' is not fully merged`

```
error: the branch 'essai' is not fully merged.
If you are sure you want to delete it, run 'git branch -D essai'
```

**Ce n'est pas une erreur, c'est un garde-fou.** `git branch -d` refuse de supprimer une branche dont le travail n'existe nulle part ailleurs.

Deux cas :

- **vous savez** que cette branche ne contient rien d'utile (une branche d'essai, par exemple) → `git branch -D <nom>` ;
- **vous n'êtes pas sûre** → laissez-la vivre. Une branche qui traîne ne coûte rien. Fusionnez-la d'abord, supprimez-la ensuite.


## Fusions et conflits
### `CONFLICT (content): Merge conflict in <fichier>`

```
Auto-merging css/style.css
CONFLICT (content): Merge conflict in css/style.css
Automatic merge failed; fix conflicts and then commit the result.
```

**Ce n'est pas une panne.** Deux branches ont modifié la même ligne, et Git refuse de choisir à votre place.

Les quatre gestes, dans l'ordre : `git status` → ouvrir le fichier et enlever les balises → `git add <fichier>` → `git commit`.

Et si vous préférez tout annuler : `git merge --abort`.

---

### `error: Your local changes to the following files would be overwritten by merge`

```
error: Your local changes to the following files would be overwritten by merge:
	data/fiches.js
Please commit your changes or stash them before you merge.
```

Vous avez des modifications **non commitées**, et la fusion veut toucher les mêmes fichiers. Git protège votre travail en cours.

Deux sorties :

```bash
git add .
git commit -m "Travail en cours"
```

ou, si ces modifications n'étaient qu'un essai :

```bash
git stash
```

Puis relancez votre `git merge`.

---

### `fatal: There is no merge to abort`

Vous avez tapé `git merge --abort` alors qu'aucune fusion n'est en cours. Soit vous l'avez déjà annulée, soit la fusion s'est bien passée et il n'y avait rien à annuler.

Un `git status` vous dira où vous en êtes réellement.

---

### `error: Committing is not possible because you have unmerged files`

```
error: Committing is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
fatal: Exiting because of an unresolved conflict
```

Vous essayez de commiter alors qu'un conflit n'est pas réglé. Il manque l'étape 3 des quatre gestes :

```bash
git status            # quel fichier est encore en "both modified" ?
git add <ce-fichier>  # après avoir enlevé les balises
git commit
```

> Si `git add` ne suffit pas, c'est qu'il reste des `<<<<<<<`, `=======` ou `>>>>>>>` dans le fichier. Cherchez-les, il en reste toujours un.

---

### Le site est cassé après une résolution de conflit

Page blanche, fiches disparues, couleurs parties : vous avez presque certainement oublié une balise de conflit dans le fichier. Un `<<<<<<< HEAD` au milieu d'un `.js` ou d'un `.css`, et le navigateur abandonne.

Ouvrez le fichier et cherchez les chevrons. S'il reste un doute :

```bash
git diff
```

Les balises oubliées y sautent aux yeux.

## Pull Requests
### Le bouton `Merge pull request` est grisé

La cause est presque toujours la même : **GitHub annonce des conflits**. Voir l'entrée suivante.

Si le dépôt a été configuré pour exiger des relectures, deux autres causes s'ajoutent :

- **personne n'a encore approuvé** ;
- **votre relecteur a demandé des modifications** et ne les a pas levées. Dans ce cas, seule une nouvelle approbation **de cette même personne** débloque la fusion.

---

### Mon relecteur a demandé des modifications, et je peux quand même fusionner

Oui, et ce n'est pas un bug.

Par défaut, `Request changes` est **purement informatif** : GitHub ne bloque pas la fusion. Le refus ne devient bloquant que si le dépôt a été configuré pour exiger des relectures.

**Ce n'est donc pas la technique qui vous en empêche, c'est la règle que votre équipe s'est donnée.** Et c'est le cas dans la grande majorité des projets réels.

Fusionner malgré un `Request changes` sans en avoir parlé à son relecteur est, dans une équipe, une faute — pas une erreur de manipulation.

---

### `This branch has conflicts that must be resolved`

Quelqu'un a modifié la même zone que vous et sa pull request a été fusionnée **avant** la vôtre. Votre branche est partie d'un `main` qui a changé depuis.

La façon la plus sûre de s'en sortir est de régler le conflit **chez vous**, où vous avez vos outils :

```bash
git switch main
git pull
git switch <votre-branche>
git merge main
```

Vous retrouvez un conflit ordinaire : les quatre gestes de la séance 7 s'appliquent (`git status`, enlever les balises, `git add`, `git commit`). Puis :

```bash
git push
```

La pull request se met à jour toute seule et le bouton redevient vert.

---

### Je ne peux pas approuver ma propre pull request

Normal, et ce n'est pas un bug : GitHub l'interdit. On ne valide pas son propre travail.

Si personne n'est disponible pour vous relire, vous pouvez toujours fusionner sans approbation — mais ce n'est pas l'exercice.

---

### J'ai corrigé, mais la pull request affiche encore l'ancienne version

Deux vérifications :

```bash
git branch        # suis-je bien sur MA branche, pas sur main ?
git status        # mon commit est-il fait ?
git log --oneline -2
```

Puis `git push`. Une pull request ne voit que ce qui est **poussé** : un commit resté en local n'y apparaît pas.

> Si vous avez corrigé en étant sur `main` par erreur, ne recommencez pas tout : prévenez, on récupère le commit ensemble.

---

### La branche a disparu de GitHub mais elle est encore chez moi

Normal. Le bouton `Delete branch` de GitHub ne supprime la branche que **sur le serveur**.

```bash
git fetch --prune              # efface la photographie devenue inutile
git branch -d <la-branche>     # supprime votre branche locale
```

## Fork et Contributions

### `The repository guide-survie already exists on this account`

Vous possédez déjà un dépôt de ce nom — celui de la séance 2. GitHub refuse les doublons sur un même compte.

Dans la fenêtre de fork, **changez le champ *Repository name*** avant de valider :

```
guide-survie-groupe3
```

---

### J'ai poussé, mais rien n'apparaît chez le groupe partenaire

Normal. `git push` envoie votre branche sur **`origin`**, c'est-à-dire sur **votre fork** — pas chez eux.

Pour que votre travail leur parvienne, il faut **ouvrir une pull request** depuis votre fork vers leur dépôt. Tant que vous ne l'avez pas fait, ils ne voient rien.

---

### `remote: Permission to <partenaire>/guide-survie.git denied`

```
remote: Permission to pilote-groupe3/guide-survie.git denied to mon-compte.
fatal: unable to access '...': The requested URL returned error: 403
```

Vous essayez de pousser **directement chez le partenaire**, où vous n'avez aucun droit. C'est précisément ce que le fork est là pour éviter.

Vérifiez où vous êtes et vers qui vous poussez :

```bash
pwd
git remote -v
```

Vous devez être dans votre fork (`guide-survie-groupe3`), et pousser vers `origin`. Si vous aviez tapé `git push upstream`, recommencez avec :

```bash
git push origin <votre-branche>
```

> On ne pousse **jamais** vers `upstream`. On lui propose, par une pull request.

---

### Ma pull request vise le mauvais dépôt

Avant de cliquer sur *Create pull request*, quatre informations s'affichent, pas deux :

```
base repository: partenaire/guide-survie    base: main
head repository: moi/guide-survie-groupe3   compare: ma-branche
```

Si `base repository` est le vôtre, vous vous proposez votre propre travail à vous-même. Les deux menus déroulants sont modifiables : corrigez-les sur place.

Si la pull request est déjà créée, fermez-la et recommencez — on ne peut pas changer le dépôt cible d'une pull request existante.

---

### Mon fork est en retard sur le projet d'origine

GitHub affiche : *This branch is N commits behind*.

```bash
git fetch upstream
git switch main
git merge upstream/main
git push
```

> Les trois premières commandes ne mettent à jour que votre copie **locale**. Sans le `git push`, votre fork sur GitHub reste en retard.

---

### L'issue ne s'est pas fermée toute seule après la fusion

Vérifiez d'abord l'orthographe dans la description de la pull request : `Fixes #3`, avec le `#` collé au numéro.

Et surtout : le mot-clé ne fonctionne **que** si la pull request visait la branche par défaut (`main`). Vers une autre branche, il est ignoré.

Si le lien n'a pas pris, ce n'est pas grave : fermez l'issue à la main avec **Close issue**, en commentant quelle pull request l'a résolue.