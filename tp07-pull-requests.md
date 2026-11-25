---
layout: default
title: "TP7 — Proposer, relire, fusionner"
nav_order: 9
published: true
---

# TP7 — Proposer, relire, fusionner
{: .no_toc }

## Au programme
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Ce que vous allez apprendre

Jusqu'ici, vous fusionniez vous-même votre travail dans `main`. À partir d'aujourd'hui, **vous le proposez, et quelqu'un le relit.**

À la fin de ce TP, vous saurez :

- ouvrir une **pull request** et la décrire pour qu'elle soit relisible ;
- relire le travail d'un coéquipier et commenter **une ligne précise** ;
- répondre à une demande de modification sans rouvrir une nouvelle pull request ;
- fusionner depuis GitHub, puis remettre votre dépôt local en ordre.

> **Avant de commencer**
> Placez-vous dans le dépôt du groupe :
>
> ```bash
> cd ~/Desktop/guide-groupe
> git status
> ```
>
> Vous devez lire `On branch main` et `nothing to commit, working tree clean`.
{: .note }

---

## Partie A — Proposer

### T11 · Étape 1 — Repartir d'un dépôt propre

Avant de créer quoi que ce soit, synchronisez-vous et faites le ménage.

**Tout le monde :**

```bash
git switch main
git pull
```

Les branches `fiche-<prénom>` de la séance dernière ont été fusionnées : elles ne servent plus. On les supprime, d'abord sur le serveur, puis chez soi.

**Le pilote seul**, pour chacune des quatre branches :

```bash
git push origin --delete fiche-amira
```

```
To github.com:...../guide-groupe.git
 - [deleted]         fiche-amira
```

**Tous les autres, ensuite :**

```bash
git fetch --prune
```

```
 - [deleted]         (none)     -> origin/fiche-amira
```

> **Pourquoi `--prune` ?**
> Supprimer une branche sur le serveur ne la fait pas disparaître chez vous : un simple `git fetch` ne suffit pas. Souvenez-vous de la séance dernière — `origin/fiche-amira` n'est pas la branche d'Amira, c'est **votre photographie** de sa branche. Git ne jette pas vos photographies sans qu'on le lui demande, et `--prune` est cette demande.
{: .note }

Supprimez enfin votre propre branche locale :

```bash
git branch -d fiche-<votre-prénom>
git branch
```

Il ne doit plus rester que `main`.

---

### T11 · Étape 2 — Travailler sur une branche

Vous allez ajouter une fiche au guide. Créez la branche :

```bash
git switch -c fiche-bonus-<votre-prénom>
```

Ouvrez `data/fiches.js`. **Pour éviter que vos quatre propositions ne se gênent, chacun écrit à un endroit différent du fichier :**

| Vous êtes | Insérez votre fiche juste après… |
|:---|:---|
| membre 1 | la **1re** fiche de la liste |
| membre 2 | la **2e** fiche |
| membre 3 | la **3e** fiche |
| membre 4 | le commentaire `// ===== AJOUTEZ VOS FICHES CI-DESSOUS =====` |

Écrivez une vraie fiche, pas un texte de remplissage : votre coéquipier va la relire, et un contenu réel donne une relecture réelle.

Validez :

```bash
git commit -a -m "Ajout d'une fiche sur <votre sujet>"
```

Vérifiez votre travail dans le navigateur en ouvrant `index.html` **avant** de pousser. Une proposition qui casse le site se remarque vite.

---

### T11 · Étape 3 — Pousser et ouvrir la pull request

```bash
git push -u origin fiche-bonus-<votre-prénom>
```

Allez sur la page du dépôt dans votre navigateur. Un bandeau jaune est apparu :

> **`fiche-bonus-amira` had recent pushes** — `Compare & pull request`

Cliquez dessus. Sinon : onglet **Pull requests** → **New pull request** → choisissez votre branche.

**Remplissez sérieusement les deux champs.** C'est le cœur de l'exercice.

| Champ | Ce qu'on y met |
|:---|:---|
| **Titre** | ce que fait la proposition, en une ligne — pas « modif » ni « update » |
| **Description** | ce que vous avez ajouté, et **pourquoi**. Deux ou trois phrases suffisent. |

Vérifiez la ligne en haut : `base: main` ← `compare: fiche-bonus-<prénom>`. Elle dit où va votre travail et d'où il vient.

Descendez : GitHub affiche déjà **vos modifications, ligne par ligne**. C'est exactement ce que votre relecteur va voir.

Cliquez sur **Create pull request**.

Enfin, dans la colonne de droite, **Reviewers** → désignez le coéquipier qui vous relira. Votre groupe se répartit en cercle : le membre 1 relit le 2, le 2 relit le 3, le 3 relit le 4, le 4 relit le 1.

> **Vous ne pouvez pas approuver votre propre pull request.** GitHub l'interdit. Ce n'est pas une limite technique à contourner, c'est le principe même : on ne valide pas son propre travail.
{: .warning }

---

## Partie B — Relire

### T12 · Étape 4 — Relire la proposition d'un coéquipier

Ouvrez la pull request dont vous êtes relecteur. Onglet **Files changed**.

Vous voyez le `diff` : en vert ce qui a été ajouté, en rouge ce qui a été enlevé.

**Posez un commentaire sur une ligne précise.** Survolez une ligne verte, cliquez sur le **`+` bleu** qui apparaît dans la marge, écrivez votre remarque.

C'est la différence entre GitHub et un message dans un groupe WhatsApp : votre remarque est **attachée à la ligne**, et restera attachée à elle.

Votre remarque doit être utile. Quelques pistes, choisissez-en au moins une :

- le titre est-il clair pour quelqu'un qui n'était pas là ?
- l'auteur est-il bien renseigné ?
- la virgule finale et la structure du bloc sont-elles correctes ?
- la fiche fait-elle doublon avec une autre ?

Puis en haut à droite, cliquer sur **Submit review**. Trois choix s'offrent à vous :

| Option | Quand l'utiliser |
|:---|:---|
| **Comment** | une remarque, sans verdict |
| **Approve** | c'est bon pour vous, ça peut être fusionné |
| **Request changes** | il manque quelque chose, l'auteur doit repasser dessus |

**Pour ce TP, choisissez `Request changes`**, même si la proposition vous paraît bonne — demandez une amélioration du titre, une précision, une reformulation. L'étape suivante n'a de sens que si vous avez quelque chose à corriger.

Cliquez sur **Submit review**.

---

### T12 · Étape 5 — Répondre à la relecture

Retournez sur **votre** pull request : la demande de votre relecteur s'y affiche.

Vous n'ouvrez **pas** une nouvelle pull request. Vous retournez simplement travailler sur votre branche :

```bash
git switch fiche-bonus-<votre-prénom>
```

Faites la correction demandée dans `data/fiches.js`, puis :

```bash
git commit -a -m "Précision du titre après relecture"
git push
```

**Retournez voir la pull request dans votre navigateur, sans rien cliquer d'autre.**

Votre nouveau commit y est déjà. Le `diff` s'est mis à jour tout seul.

> **C'est le point le plus important de la séance.**
> Une pull request n'est pas une photo figée : elle suit votre branche. Tant qu'elle est ouverte, tout ce que vous poussez sur cette branche y apparaît. C'est ce qui permet la discussion — proposer, discuter, corriger, re-discuter — sans jamais repartir de zéro.
{: .note }

Répondez au commentaire de votre relecteur pour lui dire ce que vous avez changé, et demandez-lui une nouvelle relecture (icône **↻** à côté de son nom, dans **Reviewers**).

**En tant que relecteur**, retournez sur la pull request que vous suiviez, aller sur **Files Changed**, vérifiez la correction, puis **Submit Review** → **Approve** → **Submit review**.

---

## Partie C — Fusionner

### T13 · Étape 6 — Fusionner depuis GitHub

Votre pull request affiche maintenant une pastille verte : **1 approval**.

Cliquez sur **Merge pull request**, puis **Confirm merge**.

> **Trois façons de fusionner**
> Le bouton propose un menu déroulant. Pour ce TP, gardez le choix par défaut, **Create a merge commit** — c'est exactement le `git merge` que vous connaissez, avec son commit à deux parents.
>
> | Méthode | Ce qu'elle fait de l'histoire |
> |:---|:---|
> | **Create a merge commit** *(défaut)* | garde tous vos commits **et** ajoute un commit de fusion |
> | **Squash and merge** | écrase tous vos commits en **un seul** sur `main` |
> | **Rebase and merge** | rejoue vos commits un par un, **sans** commit de fusion |
>
> Aucune n'est meilleure : chaque équipe choisit. Les deux dernières sont là pour votre culture, nous n'en avons pas besoin aujourd'hui.
{: .note }

GitHub vous propose ensuite **Delete branch**. Acceptez : la branche a fait son travail.

---

### T13 · Étape 7 — Rapatrier et ranger

Tout s'est passé sur le serveur. Votre dépôt local n'en sait rien.

```bash
git switch main
git pull
```

Regardez ce que GitHub a fabriqué :

```bash
git log --oneline --graph
```

```
*   922cbd5 Merge pull request #1 from amira-dauphine/fiche-bonus-amira
|\
| * 7048457 Précision du titre après relecture
| * c79fde4 Ajout d'une fiche sur le raccourci par la cour
|/
*   0083d50 Merge remote-tracking branch 'origin/fiche-mehdi' into essai
```

Un commit de fusion ordinaire, à **deux parents** — celui que vous savez lire depuis la séance dernière. La seule différence : il porte le numéro de la pull request, et GitHub garde en mémoire la discussion qui a mené là.

Terminez le ménage :

```bash
git fetch --prune
git branch -d fiche-bonus-<votre-prénom>
git branch
```

Il ne reste que `main`, à jour, contenant le travail des quatre membres du groupe — relu et approuvé.

---

## Ce qu'une pull request vous a apporté

Comparez avec la séance dernière, où vous fusionniez directement :

| Sans pull request | Avec pull request |
|:---|:---|
| le travail entre dans `main` sans que personne ne l'ait vu | quelqu'un l'a lu avant |
| les remarques se perdent dans la discussion orale | elles sont attachées à la ligne concernée |
| on ne sait plus pourquoi un choix a été fait | la discussion reste, à côté du code |

**Git garde la mémoire de ce qui a été fait. GitHub organise ce qui reste à faire, et pourquoi on l'a accepté.**

---

> **Bloqué ?**
> Passez par la rubrique [Si ça ne marche pas]({{ site.baseurl }}/pannes) avant d'appeler.
{: .warning }

---

> **Rendu du TP7**
> Dans `Soumissions/Groupe <num_groupe>/TP7`, déposez :
>
> 1. une **capture d'écran** de votre pull request **fermée**, montrant le titre, la description et la mention `Merged` ;
> 2. une **capture d'écran** de l'onglet **Files changed**, avec le commentaire de ligne de votre relecteur visible ;
> 3. une **capture d'écran** de `git log --oneline --graph` sur votre `main` après le `git pull` final.
>
> Les trois captures sont **individuelles** : chacun dépose les siennes, dans un répertoire qui porte son nom.
{: .rendu }

---

## Pour aller plus loin

**Le fork**, que nous verrons la séance prochaine, permet de proposer une modification à un dépôt dont vous n'êtes **pas** collaborateur. C'est ainsi que fonctionne tout le logiciel libre. En attendant, allez regarder un vrai projet sur GitHub — l'onglet **Pull requests** de n'importe quel dépôt connu — et lisez une discussion. Vous comprendrez l'essentiel de ce que vous y voyez.