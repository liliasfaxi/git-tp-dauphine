---
layout: default
title: "TP8 — Contribuer chez les autres"
nav_order: 10
published: false
---

# TP8 — Contribuer chez les autres
{: .no_toc }

## Au programme
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Ce que vous allez apprendre

Jusqu'ici, vous avez travaillé chez vous, entre membres d'un même groupe. Aujourd'hui, **vous allez contribuer au projet d'un autre groupe, dont vous n'êtes pas collaborateur.**

C'est exactement ainsi que fonctionne le logiciel libre : des millions de personnes proposent chaque jour des corrections à des projets qui ne leur appartiennent pas.

À la fin de ce TP, vous saurez :

- ouvrir une **issue** pour signaler ce qui manque ou ce qui ne va pas ;
- **forker** un dépôt, et expliquer la différence avec un clone ;
- distinguer `origin` de `upstream` ;
- proposer une pull request **depuis votre fork** vers le dépôt d'origine ;
- accueillir et fusionner la contribution de quelqu'un d'extérieur.

> **Votre groupe partenaire**
> Chaque groupe est associé à un autre groupe pour cette séance. Votre enseignante vous a donné le numéro du vôtre et l'adresse de son dépôt. Notez-la, vous en aurez besoin plusieurs fois :
>
> `https://github.com/<pilote-du-groupe-partenaire>/guide-survie`
{: .note }

---

## Partie A — Signaler

### T14 · Étape 1 — Ouvrir une issue chez le partenaire

Allez sur le dépôt de votre groupe partenaire et **lisez leur guide**. Ouvrez leur `index.html`, parcourez leurs fiches.

Trouvez quelque chose à améliorer. Pas un reproche : une **proposition**.

Onglet **Issues** → **New issue**.

| Champ | Ce qu'on y met |
|:---|:---|
| **Titre** | le manque, en une ligne : « Il manque une fiche sur la bibliothèque » |
| **Description** | ce que vous proposez d'ajouter, et en quoi c'est utile. Trois phrases. |

**Chaque membre du groupe ouvre une issue, et une seule.** Mettez-vous d'accord pour ne pas proposer quatre fois la même chose.

Terminez votre description par cette ligne, qui a son importance pour la suite :

```
Je peux m'en charger.
```

Cliquez sur **Submit new issue**. Notez son **numéro** — il s'affiche à côté du titre, sous la forme `#7`.

> **Vous ne pouvez ni poser d'étiquette, ni assigner quelqu'un.** C'est normal : ces actions demandent un droit d'écriture sur le dépôt, que vous n'avez pas. N'importe qui peut **signaler** ; seuls les membres du projet **organisent**.
>
> Regardez votre propre dépôt dans quelques minutes : vous, vous pourrez le faire sur les issues que vous recevrez.
{: .note }

---

## Partie B — Forker et proposer

### T15 · Étape 2 — Forker le dépôt du partenaire

Vous ne pouvez pas pousser une branche chez eux : vous n'êtes pas collaborateur. Vous allez donc travailler sur **votre propre copie du projet**, hébergée sur votre compte.

Sur le dépôt du partenaire, bouton **Fork** en haut à droite.

> **Changez le nom du dépôt.** Vous possédez déjà un `guide-survie` sur votre compte — celui de la séance 2 — et GitHub refuse deux dépôts de même nom.
>
> Nommez-le `guide-survie-groupe<numéro-du-partenaire>`, par exemple `guide-survie-groupe3`.
{: .warning }

Puis **Create fork**.

Vous arrivez sur **votre** dépôt. Regardez la ligne sous le titre : *forked from …*. GitHub se souvient d'où il vient.

| | Clone | Fork |
|:---|:---|:---|
| Où est la copie | sur **votre machine** | sur **votre compte GitHub** |
| Qui l'a faite | `git`, en local | GitHub, côté serveur |
| À quoi ça sert | travailler | avoir un dépôt où **vous** avez le droit de pousser |

---

### T15 · Étape 3 — Cloner le fork et nommer les deux dépôts

Revenez dans votre terminal, **à côté** de vos autres dossiers :

```bash
cd ~/Desktop
git clone git@github.com:<votre-compte>/guide-survie-groupe3.git
cd guide-survie-groupe3
```

Regardez à qui vous êtes relié :

```bash
git remote -v
```

```
origin	git@github.com:<votre-compte>/guide-survie-groupe3.git (fetch)
origin	git@github.com:<votre-compte>/guide-survie-groupe3.git (push)
```

`origin`, c'est **votre fork**. C'est là que vous pousserez.

Il manque le dépôt d'origine, celui du groupe partenaire. On lui donne par convention le nom **`upstream`** — « en amont » :

```bash
git remote add upstream git@github.com:<pilote-partenaire>/guide-survie.git
git remote -v
```

```
origin	  git@github.com:<votre-compte>/guide-survie-groupe3.git (fetch)
origin	  git@github.com:<votre-compte>/guide-survie-groupe3.git (push)
upstream  git@github.com:<pilote-partenaire>/guide-survie.git (fetch)
upstream  git@github.com:<pilote-partenaire>/guide-survie.git (push)
```

> **Deux dépôts distants, deux rôles**
>
> | | Qui | Ce que j'y fais |
> |:---|:---|:---|
> | `origin` | **mon fork** | je pousse mes branches |
> | `upstream` | **le projet d'origine** | je récupère ce qui avance, je ne pousse rien |
>
> Souvenez-vous de la séance 3 : `origin` n'est qu'un nom par convention. Ici, la convention en impose un second.
{: .note }

---

### T15 · Étape 4 — Corriger l'issue que vous avez ouverte

Créez une branche **dans votre fork**. `<numéro-issue>` est le numéro de l'issue que vous avez ouverte à l'étape 1 — celui que GitHub affiche sous la forme `#7`, à recopier ici **sans le `#`** :

```bash
git switch -c correction-issue-<numéro-issue>
```

Si votre issue porte le numéro 7, votre branche s'appelle donc `correction-issue-7`.

Ouvrez `data/fiches.js` et ajoutez la fiche que vous aviez proposée dans votre issue. **Pour que vos quatre propositions ne se gênent pas**, chacun écrit à un endroit différent, comme au TP7 :

| Vous êtes | Insérez votre fiche juste après… |
|:---|:---|
| membre 1 | la **1re** fiche de la liste |
| membre 2 | la **2e** fiche |
| membre 3 | la **3e** fiche |
| membre 4 | le commentaire `// ===== AJOUTEZ VOS FICHES CI-DESSOUS =====` |

Vérifiez dans le navigateur, puis :

```bash
git commit -a -m "Ajout d'une fiche sur <votre sujet>"
git push -u origin correction-issue-<numéro-issue>
```

Vous poussez sur **votre fork**. Le dépôt du partenaire n'a toujours rien reçu.

---

### T15 · Étape 5 — Ouvrir la pull request vers le partenaire

**C'est vous qui ouvrez la pull request**, pas le partenaire. Lui ne sait encore rien de votre travail : votre `push` a eu lieu sur votre fork, et il n'y est pas abonné. C'est l'ouverture de la pull request qui le préviendra.

En revanche, **la page qui sert à l'ouvrir est hébergée sur son dépôt**, puisque c'est là que la pull request va vivre. Vous restez connectée avec votre compte : vous naviguez simplement sur ses pages, comme n'importe quel visiteur.

Allez donc sur le dépôt du partenaire :

1. Onglet **Pull requests** → bouton **New pull request**
2. Sur la page de comparaison, cliquez sur le lien **compare across forks**

> **Ce lien est indispensable.** Sans lui, GitHub ne vous propose que les branches du dépôt du partenaire — et la vôtre, qui est sur votre fork, semble introuvable. C'est `compare across forks` qui fait apparaître les menus permettant de choisir un **autre dépôt**.
{: .warning }

> **Un raccourci, quand il est là**
> Juste après un `git push`, un bandeau jaune **Compare & pull request** s'affiche sur votre fork et vous amène directement au bon endroit.
>
> Il est éphémère : il disparaît au bout d'un moment, et si vous vous reconnectez il aura disparu. Ce n'est pas un problème — le chemin ci-dessus marche toujours, et votre branche poussée ne risque rien.
{: .note }

Vous arrivez sur la page **Open a pull request**. Tout en haut de cette page, **au-dessus du champ du titre**, se trouve un bandeau gris contenant **quatre menus déroulants**. Lisez-le avant de remplir quoi que ce soit : c'est le cœur de l'exercice.

```
base repository: <pilote-partenaire>/guide-survie     base: main
      ←
head repository: <votre-compte>/guide-survie-groupe3  compare: correction-issue-7
```

Au TP7, ce bandeau ne contenait que **deux** menus : vos deux branches étaient dans le même dépôt, il suffisait de dire `base: main ← compare: ma-branche`.

Aujourd'hui vos deux branches sont dans **deux dépôts différents**. Il faut donc préciser **quel dépôt** *et* **quelle branche**, de chaque côté — d'où les quatre menus.

Réglez les quatre menus comme ci-dessus : *base* est le dépôt **du partenaire** et sa branche `main` ; *head* est **votre fork** et votre branche `correction-issue-<numéro-issue>`.

> **Vérifiez que `base repository` est bien celui du partenaire.** Si c'est le vôtre qui s'y trouve, vous vous proposez votre travail à vous-même : la pull request se crée, elle a l'air parfaitement normale, et le partenaire ne reçoit jamais rien.
{: .warning }

Dans la description, écrivez ce que vous proposez, puis ajoutez cette ligne :

```
Fixes #7
```

en remplaçant `7` par le numéro de **votre** issue.

Cliquez sur **Create pull request**.

> **Regardez ce que GitHub affiche sous votre pull request.** L'issue y apparaît comme liée. Le mot-clé `Fixes` établit le lien, et la fermeture automatique de l'issue à la fusion est le comportement attendu lorsque la pull request vise la branche par défaut.
>
> Observez si cela se produit tout à l'heure. Si l'issue ne se ferme pas d'elle-même, ce n'est pas grave : le partenaire la fermera à la main. **L'essentiel est le lien, pas l'automatisme.**
{: .note }

Votre pull request est maintenant sur **le dépôt du partenaire**, pas sur le vôtre. C'est toujours là que vivent les pull requests : chez celui qui reçoit.

---

## Partie C — Accueillir

### T16 · Étape 6 — Recevoir la contribution de l'autre groupe

Retournez sur **votre** dépôt de groupe. Onglet **Pull requests** : les propositions du groupe partenaire vous attendent.

Chaque membre prend en charge **une** pull request reçue. Vous faites maintenant ce que vous avez appris la séance dernière, mais pour quelqu'un d'extérieur :

1. aller à **Pull Requests** et cliquer sur la pull request en question ;
2. onglet **Files changed**, lisez la proposition ;
3. posez **au moins un commentaire de ligne** ;
4. donnez votre verdict : cliquer sur **Submit review**, puis choisir  **Approve** si c'est bon, **Request changes** sinon.

> **Vous recevez du travail d'inconnus.** Trois réflexes de mainteneur :
>
> - **est-ce que ça marche ?** Lisez le code, vérifiez la virgule, la structure du bloc ;
> - **est-ce que ça a sa place ici ?** Une proposition peut être correcte et ne pas convenir au projet ;
> - **est-ce poli ?** La personne a donné de son temps. Même un refus se formule avec égards.
{: .note }

Quand c'est bon : **Merge pull request** → **Confirm merge**.

**Allez immédiatement voir l'issue correspondante.** S'est-elle fermée toute seule ?

Sur les issues que vous avez reçues, vous pouvez maintenant faire ce que le contributeur ne pouvait pas : posez une **étiquette** : `enhancement`, `documentation`, etc. (dans la bannière à droite de l'issue, partie Labels), puisque vous, vous avez le droit d'écriture.

---

### T16 · Étape 7 — Mettre son fork à jour

Pendant que vous relisiez, le partenaire a fusionné **votre** contribution. Son dépôt a donc avancé, et votre fork ne le sait pas.

```bash
cd ~/Desktop/guide-survie-groupe3
git fetch upstream
git switch main
git merge upstream/main
```

```
Updating 63b8bdf..a1b2c3d
Fast-forward
```

Vous reconnaissez le message de la séance 7 : votre `main` n'avait pas bougé, Git avance l'étiquette.

> **Attention** : cela ne met à jour que votre copie **locale**. Pour que votre fork sur GitHub soit à jour lui aussi :
>
> ```bash
> git push
> ```
>
> GitHub propose aussi un bouton **Sync fork** sur la page de votre fork, qui fait la même chose côté serveur.
{: .warning }

Enfin, revenez dans le dépôt de votre groupe récupérer ce que le partenaire vous a apporté :

```bash
cd ~/Desktop/guide-groupe
git pull
```

Ouvrez `index.html`. **Des fiches écrites par des gens qui ne sont pas de votre groupe sont dans votre projet.** Personne n'a eu à leur donner les clés.

---

## Ce que le fork a résolu

| | Collaborateur | Contributeur extérieur |
|:---|:---|:---|
| Peut pousser une branche sur le dépôt | **oui** | non |
| Peut ouvrir une issue | oui | **oui** |
| Peut proposer du code | directement | **par un fork** |
| Peut fusionner | oui | non |

> C'est ce modèle qui permet à un projet de recevoir des contributions du monde entier **sans donner les droits d'écriture au monde entier**.

---

> **Bloqué ?**
> Passez par la rubrique [Si ça ne marche pas]({{ site.baseurl }}/pannes) avant d'appeler.
{: .warning }

---

> **Rendu du TP8**
> Dans `Soumissions/Soumission TP8/Groupe <num_groupe>`, déposez, **individuellement** :
>
> 1. une capture de **l'issue que vous avez ouverte** chez le partenaire ;
> 2. une capture de **votre pull request fusionnée**, où l'on voit `base repository` et `head repository` ;
> 3. une capture de la **pull request que vous avez relue**, avec votre commentaire de ligne ;
> 4. le résultat de `git remote -v` dans votre fork, montrant `origin` **et** `upstream`.
>
> Nommez vos fichiers `<prénom>-1.png` à `<prénom>-4.png`.
{: .rendu }

---

## Pour aller plus loin

Allez sur un vrai projet libre — par exemple celui d'une bibliothèque que vous utiliserez l'an prochain — et ouvrez son fichier `CONTRIBUTING.md`. C'est le mode d'emploi que les mainteneurs écrivent à l'intention des gens comme vous. Vous reconnaîtrez tout ce que vous venez de faire.