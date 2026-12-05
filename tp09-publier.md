---
layout: default
title: "TP9 — Publier et clore"
nav_order: 11
published: false
---

# TP9 — Publier et clore
{: .no_toc }

## Au programme
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Ce que vous allez faire

Dernier TP. Votre guide existe, il a été écrit à huit mains, relu, corrigé, et enrichi par un autre groupe. **Il est temps de le mettre en ligne.**

À la fin de cette séance :

- votre dépôt sera propre — plus une branche qui traîne ;
- votre guide sera **accessible par une adresse web**, que vous pourrez envoyer à qui vous voulez ;
- vous saurez lire, en une commande, qui a fait quoi dans le projet.

> **Avant de commencer**
>
> ```bash
> cd ~/Desktop/guide-groupe
> git switch main
> git status
> ```
{: .note }

---

## Étape 1 — Synchroniser et faire le ménage

### Tout le monde

```bash
git pull
git fetch --prune
git branch -a
```

Vous voyez probablement encore des branches de la séance dernière — les vôtres en local, celles de vos coéquipiers sur le serveur.

### Les branches locales déjà fusionnées

```bash
git branch -d <nom-de-la-branche>
```

Rappel de la séance 7 : `-d` refuse de supprimer une branche dont le travail n'est nulle part ailleurs. **Si Git refuse, ne forcez pas tout de suite** — c'est peut-être du travail que vous n'avez jamais poussé. Vérifiez d'abord :

```bash
git log --oneline main..<nom-de-la-branche>
```

Si cette commande n'affiche rien, la branche ne contient rien que `main` n'ait déjà : vous pouvez supprimer sans crainte.

### Les branches sur le serveur

**Le pilote seul**, pour chaque branche fusionnée qui traîne encore :

```bash
git push origin --delete <nom-de-la-branche>
```

**Puis tout le monde :**

```bash
git fetch --prune
git branch -a
```

Il ne doit plus rester que `main` et `remotes/origin/main`.

> **Un dépôt propre n'est pas de la coquetterie.** Une branche abandonnée est une question sans réponse pour celui qui arrive après vous : est-ce du travail oublié, ou un reste à jeter ? Trois mois plus tard, personne ne sait plus.
{: .note }

---

## Étape 2 — Finir le README

Le README est la première chose que verra quelqu'un qui tombe sur votre dépôt. Jusqu'ici, il contient surtout vos noms.

Chacun peut travailler directement sur `main` pour cette étape — c'est la seule fois du cours, et c'est volontaire : vous verrez que ça se télescope.

Complétez-le à quatre, en vous répartissant les parties :

| Partie | Contenu |
|:---|:---|
| En-tête | le nom du guide, et une phrase disant à qui il sert |
| Contributeurs | les quatre noms, déjà là — vérifiez l'orthographe |
| Le projet | trois lignes : ce qu'on y trouve, comment c'est organisé |
| Remerciements | le groupe partenaire qui vous a envoyé des fiches |

```bash
git commit -a -m "Complément du README"
git push
```

> **Si votre `git push` est rejeté** (`rejected`, `fetch first`), c'est que quelqu'un a poussé avant vous. Vous connaissez le geste depuis la séance 5 :
>
> ```bash
> git pull
> git push
> ```
>
> Et si un conflit apparaît, les quatre gestes de la séance 7. Vous les connaissez.
{: .warning }

---

## Étape 3 — Publier le site

### Le pilote seul

Cette étape demande les droits d'administration sur le dépôt : **seul le pilote peut la faire.** Les trois autres regardent par-dessus son épaule, puis vérifieront le résultat à l'étape 4.

1. Sur GitHub, allez sur le dépôt du groupe
2. Onglet **Settings**
3. Dans la barre latérale, cliquez sur **Pages**
4. Sous **Build and deployment**, sous **Source**, choisissez **Deploy from a branch**
5. Dans le menu déroulant des branches, choisissez **`main`**
6. Dans le menu du dossier, laissez **`/ (root)`**
7. Cliquez sur **Save**

> **Pourquoi `/ (root)` ?** Parce que votre `index.html` est à la racine du dépôt, pas dans un sous-dossier. C'est là que GitHub ira chercher la page d'accueil.
{: .note }

> **La barre latérale de *Settings* est longue, et GitHub la réorganise régulièrement.** Si vous ne trouvez pas **Pages** du premier coup, descendez : l'entrée est toujours là, parfois sous un intitulé de section, parfois seule. Ne cherchez pas un nom de section précis.
{: .note }

### Regardez la construction se faire

Allez dans l'onglet **Actions** du dépôt. Un travail vient de démarrer tout seul : GitHub est en train de construire et de déployer votre site. Comptez une à deux minutes.

Puis revenez dans **Settings → Pages**. Votre adresse s'affiche en haut :

```
https://<compte-du-pilote>.github.io/guide-survie/
```

**Ouvrez-la.** Votre guide est en ligne, accessible à n'importe qui, depuis n'importe quel téléphone.

> **Retenez ce mécanisme, il va vous servir toute votre vie.**
> À partir de maintenant, **chaque push sur `main` republie le site**. Vous n'aurez plus jamais à revenir dans ces réglages : vous poussez, le site se met à jour.
>
> C'est ce qu'on appelle un déploiement continu, et vous venez d'en installer un.
{: .note }

---

## Étape 4 — Vérifier, puis afficher l'adresse

### Tout le monde

Ouvrez l'adresse du site dans votre navigateur. Vérifiez :

- les fiches s'affichent toutes, y compris celles du groupe partenaire ;
- les couleurs sont là — si la page est en noir et blanc, le fichier CSS n'est pas chargé ;
- le menu fonctionne.

### Puis, l'un d'entre vous : annoncer l'adresse sur le dépôt

Ajoutez l'adresse en haut du README, pour que quiconque arrive sur le dépôt trouve le site :

```markdown
🔗 **Le guide en ligne :** https://<compte-du-pilote>.github.io/guide-survie/
```

```bash
git pull
git commit -a -m "Ajout du lien vers le site publié"
git push
```

> **Rechargez le site : il n'a pas changé. C'est normal.**
>
> Le README **ne fait pas partie du site publié.** GitHub sert `index.html` — le README, lui, s'affiche sur la page du dépôt.
>
> | Ce fichier | Qui le voit |
> |:---|:---|
> | `README.md` | celui qui ouvre le **dépôt** sur GitHub |
> | `index.html`, `css/`, `data/` | celui qui ouvre le **site** |
>
> Deux publics, deux fichiers. Les confondre est l'erreur la plus courante des débuts.
{: .note }

Le pilote peut aussi afficher l'adresse sur la page d'accueil du dépôt. **Revenez d'abord à l'onglet `Code`** — vous êtes encore dans *Settings* depuis l'étape 3. Puis, en haut à droite, l'icône ⚙ à côté de **About**, et collez l'adresse dans le champ **Website**, ou cliquez directement sur la case _Use your GitHub Pages website_.

### Enfin, l'un d'entre vous : voir le déploiement se déclencher

Pour voir le site changer, il faut modifier ce que le site affiche.

Ouvrez `index.html`, trouvez le titre du guide :

```html
<h1 class="entete__titre">Guide de Survie</h1>
```

et ajoutez **juste en dessous** une ligne signant votre travail :

```html
<p>Publié par le groupe &lt;num&gt; — décembre 2026</p>
```

```bash
git pull
git commit -a -m "Ajout de la signature du groupe sur la page d'accueil"
git push
```

**Attendez une minute, puis rechargez le site.** Votre ligne est là.

> **Vous venez de déployer.** Aucun transfert de fichier, aucun mot de passe de serveur, aucune manipulation : un commit, un push, et la page publique a changé.
>
> Pendant que vous attendiez, l'onglet **Actions** a reconstruit et redéployé le site tout seul. C'est ce qu'on appelle le déploiement continu, et c'est désormais le fonctionnement par défaut de votre dépôt.
{: .note }

---

## Étape 5 — Lire l'histoire du projet

Vous avez maintenant dix semaines d'histoire dans ce dépôt. Regardons-la.

```bash
git log --oneline --graph --all
```

Faites défiler jusqu'en bas, jusqu'au premier commit. Entre lui et aujourd'hui : vos branches, vos fusions, vos conflits résolus, les pull requests du groupe partenaire.

Combien de commits en tout ?

```bash
git rev-list --count HEAD
```

Et qui les a faits ?

```bash
git shortlog -sn --all
```

```
    14  Amira
    12  Mehdi
    11  Sarra
     9  Youssef
     4  Nadia Karim
```

> **Ce tableau, personne ne l'a rempli à la main.** Il est calculé à partir de l'auteur de chaque commit — celui que vous avez déclaré à la séance 2 avec `git config user.name`.
>
> C'est pour cela que cette configuration comptait. Dix semaines plus tard, elle produit la seule trace fiable de qui a contribué à ce projet.
{: .note }

---

## Ce que vous savez faire, maintenant

Relisez cette liste. Il y a dix semaines, rien de tout cela ne vous disait quoi que ce soit.

| Vous savez… | Depuis la séance |
|:---|:---|
| versionner votre travail, et revenir en arrière | 1–2 |
| travailler avec un dépôt distant, vous authentifier | 3–5 |
| lire une histoire, travailler en branches | 6 |
| fusionner, et résoudre un conflit sans paniquer | 7 |
| proposer votre travail et relire celui des autres | 8 |
| contribuer à un projet dont vous n'êtes pas membre | 9 |
| publier un site, et le redéployer d'un `push` | 10 |

**C'est exactement le socle d'un développeur junior.** Pas une introduction : le socle.

---

> **Bloqué ?**
> [Si ça ne marche pas]({{ site.baseurl }}/pannes) — la page est à jour jusqu'à la dernière séance.
{: .warning }

---

> **Rendu du TP9**
> Dans `Soumissions/Groupe <num_groupe>/TP9/`, déposez, **un seul dépôt par groupe** :
>
> 1. **l'adresse de votre site publié**, dans un fichier texte `site.txt` ;
> 2. une **capture d'écran** du site ouvert dans un navigateur, avec l'adresse visible dans la barre d'adresse **et la signature de votre groupe sous le titre** ;
> 3. une **capture d'écran** de `git shortlog -sn --all` ;
> 4. une **capture d'écran** de `git branch -a`, montrant un dépôt propre.
{: .rendu }

---

## Et après ?

Votre dépôt ne s'arrête pas aujourd'hui. Trois choses que vous pouvez y faire seul, sans que personne vous les demande :

- **finir les défis** de `defis.md` — une branche, un défi, une pull request ;
- **ouvrir une issue** sur votre propre dépôt pour ce que vous aimeriez améliorer, et la traiter quand vous aurez le temps ;
- **garder le lien** : c'est un projet public, avec votre nom dans l'historique. C'est la première ligne de votre portfolio.