# Git (sans branches) pour Unreal

Git est ce que l’on appelle un système de versionning. Cela permet de travailler à plusieurs
simultanément sur un projet, mais aussi de garder un historique des changements.

Git est créé en 2005 par Linus Torvalds (qui est aussi le créateur de Linux !).

Cela servait pour du code uniquement à l’origine, mais aujourd’hui on s’en sert pour plus que ça.

Il y a cependant quelques point un peu différents lorsque l’on travaille avec Unreal que nous allons
aborder par la suite.

Dans ce cours nous traiterons de Git via le Terminal de windows.

---

## Instructions Rapides (une fois que tout est setup)

### 0) AVANT TOUT

```bash
git fetch
git status
```

> [!WARNING]
> Et clear absolument les anciens changements s’il y en avait.
>
> Le git status ne doit rien retourner “working tree clean”.
>
> Sinon restore ou commit les anciens changements.

### A) Avant de travailler : Pull

Toujours récupérer ce qui est sur GitHub avant de modifier :

```bash
git pull
```

### B) Travailler dans Unreal

Modifiez / ajoutez des assets (Content), configs, code…

Sauvegardez dans Unreal.

### C) Voir ce qui a changé

```bash
git status
```

> [!NOTE]
> Interface de GitKraken

### D) Ajouter les changements au commit (local)

Tout ajouter :

```bash
git add .
```

Ou ajouter un fichier/dossier précis :

```bash
git add Content/MonDossier/MonAsset.uasset
```

Si vous voulez annuler des changements, vous pouvez utiliser la commande

```bash
git restore Content/MonDossier/MonAsset.uasset
```

ou bien

```bash
git reset --hard
```

> [!CAUTION]
> Attention c’est irréversible !

### E) Commit

```bash
git commit -m "Ajout du mesh de la table"
```

Bonnes pratiques de message :

- Commencer par un verbe : “Ajout…”, “Fix…”, “Update…”
- 1 idée = 1 commit (si possible)

### F) Push

Envoyer tous les commits (qui étaient jusqu’à lors en local sur la machine)

```bash
git push
```

---

## Règles de base

Pour éviter les soucis !

> [!TIP]
> - Pull avant de commencer ET avant de push.
> - Commit souvent (petits commits).
> - Push régulièrement (pour ne pas avoir un gros delta).

De manière générale, ne pas hésiter à regarder sur internet les outputs des commandes en cas
d’incompréhension. Git est beaucoup utilisé, tous les problèmes ont déjà des solutions !

La commande `git log --graph` permet de voir les commits passés ainsi que le graphe (optionnel).

---

## Première Installation

> [!NOTE]
> si le repo est déjà créé, seules les étapes 0) et 2) sont nécessaire. Une fois effectuées, vous
> pouvez aller directement aux Instructions Rapides.

### 0) Pré-requis

- Git installé ([téléchargeable ici](https://git-scm.com/)).
- Avoir un compte GitHub.

Le logiciel Git permet de faire la passerelle entre votre machine et les serveurs de GitHub.

### 1) Créer le dépôt (repo) sur GitHub

1. Sur GitHub : New repository
2. Nommer le repo (ex. `UE_MonProjet`)
3. Visibilité : Private (recommandé)
4. (Optionnel) Ajouter un README
5. (Optionnel) Ajouter un `.gitignore` pour Unreal
6. Créer le repo

### 2) Cloner le repo (repo vide → repo local)

1. Copier l’URL du repo GitHub
2. Ouvrir un terminal dans le dossier souhaité pour le repo (rentrer dans le dossier puis faire clic droit
   dedans → ouvrir dans le terminal), puis cloner :

```bash
git clone URL_DU_REPO
```

Ensuite, le repo existe localement (même s’il est encore vide).

### 3) Mettre le projet Unreal dans le repo

1. Ouvrir le dossier cloné (celui créé par `git clone`)
2. Copier/coller le contenu du projet Unreal dedans (au même niveau que le dossier `.git`, pas un
   dossier imbriqué en trop)

```text
Config/
Content/
Source/ (si C++)
Plugins/ (si besoin)
MonProjet.uproject
```

> [!IMPORTANT]
> le dossier `.git` est caché — ne le supprimez jamais.

### 4) Git LFS (obligatoire pour Unreal)

> [!NOTE]
> Inutile de l’installer s’il a déjà été installé sur le repo depuis une autre
> machine

Les fichiers Unreal (ex. `*.uasset`, `*.umap`) peuvent être volumineux : on utilise Git LFS (Large Files
Storage).

Git LFS permet de passer outre la limite de 100Mo par fichier imposée par GitHub.

Installer Git LFS :

```bash
git lfs install
```

Depuis le dossier du repo (local), activer le suivi
LFS pour Unreal. Cela permettra à tous les
fichiers de ces extensions d’êtres suivis par LFS

```bash
git lfs track "*.uasset"
git lfs track "*.umap"
```

### 5) Préparer le projet Unreal pour Git

Dans un projet Unreal, on versionne ce qui décrit le projet, pas les caches.

#### À garder dans Git

- `Config/`
- `Content/`
- `Source/` (si projet C++ ; sinon peut ne pas exister)
- `Plugins/` (si vous en avez)
- `*.uproject`

#### À NE PAS versionner

Généré automatiquement par le moteur

- `Binaries/`
- `DerivedDataCache/`
- `Intermediate/`
- `Saved/`
- `.vs/` (si Visual Studio)
- `*.sln` (souvent regénérable)

#### → Créer un fichier `.gitignore`

Si pas déjà existant)

À la racine du projet (même niveau que `MonProjet.uproject`), créer un fichier nommé `.gitignore` et mettre
par exemple :

```gitignore
# Unreal Engine - caches & builds
Binaries/
DerivedDataCache/
Intermediate/
Saved/

# IDE
.vs/
*.sln
*.VC.db
*.opendb

# OS
.DS_Store
Thumbs.db
```

Ces dossiers/fichiers seront ignorés par Git.

### 6) Premier commit

1. Ajouter les fichiers (en respectant le `.gitignore`) :

```bash
git add .
git status #pour vérifier
```

2. Faire le commit :

```bash
git commit -m "Initial commit"
```

### 7) Push : envoyer sur GitHub

Envoyer l’historique local sur le repo distant :

```bash
git push
git status #pour vérifier
```

---

## Quelques infos pratiques

## Terminal

Utiliser les flèches Haut/Bas vous permet de naviguer dans votre historiques de commandes, ainsi,
juste Haut vous permet de recupérer la dernière commande

Appuyer sur Tab permet d’autocompléter certains paramètres. Ecrivez le début d’un mot et
autocomplétez (marche super bien notamment sur les noms de dossiers ou fichiers)

Quelques commandes utiles :

```bash
git
```

vous affiche la liste des commandes git

```bash
git [commande] -h
```

vous donne de l’aide sur une commande spécifique (ex: `git restore -h`)

```bash
ls
```

affiche la liste des fichiers et dossiers contenus dans le dossier actuel

```bash
cd
```

vous permet de rentrer dans un dossier

```bash
cd ../
```

vous permet de remonter dans la hiérarchie (vous pouvez vérifier votre posiiton avec
`ls` !)

Pour les plus curieux, vous pouvez lire [cette réponse](https://stackoverflow.com/questions/58003030/what-is-git-restore-and-how-is-it-different-from-git-reset/66309040#66309040) qui explique de manière plutôt détaillée le
fonctionnement*
