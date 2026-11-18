# mac-cleaner

Un outil CLI rapide et sûr pour récupérer de l'espace disque sous macOS.

[English](../README.md) | [Polski](README_PL.md) | [Deutsch](README_DE.md) | [Українська](README_UA.md) | [Русский](README_RU.md) | Français

## Fonctionnalités

### Caches système
- **Caches des applications** — `~/Library/Caches/` (sûr). Les dossiers de cache couverts par une option dédiée ne sont pas inclus, si bien qu'ignorer ou conserver cet élément protège aussi ses données : `com.apple.Safari` (`--safari`), `Google/Chrome` (`--chrome`), `Firefox` (`--firefox`), `yarn` (`--yarn`), `Homebrew` (`--homebrew`), `CocoaPods` (`--cocoapods`), `pip` (`--pip`), `Adobe` (`--adobe`), `com.bohemiancoding.sketch3` (`--sketch`), `com.microsoft.teams2` (`--teams`).
- **Logs utilisateur** — `~/Library/Logs/` (sûr)
- **Miniatures QuickLook** — cache QuickLook de l'utilisateur (sûr)

### Données des navigateurs
- **Cache Safari** — `~/Library/Caches/com.apple.Safari/` (modéré)
- **Cache Chrome** — `~/Library/Caches/Google/Chrome/` pour tous les profils (modéré)
- **Cache Firefox** — `~/Library/Caches/Firefox/` (modéré)

### Caches développeur
- **Xcode DerivedData** — `~/Library/Developer/Xcode/DerivedData/` (risqué)
- **Cache npm** — `~/.npm/` (modéré)
- **Cache Yarn** — `~/Library/Caches/yarn/` (modéré)
- **Cache Homebrew** — `~/Library/Caches/Homebrew/` (modéré)
- **Docker — espace récupérable** — conteneurs, images, cache de build, volumes (risqué)
- **Caches du simulateur iOS** — `~/Library/Developer/CoreSimulator/Caches/` (sûr)
- **Logs du simulateur iOS** — `~/Library/Logs/CoreSimulator/` (sûr)
- **Xcode Device Support** — `~/Library/Developer/Xcode/iOS DeviceSupport/` (modéré)
- **Xcode Archives** — `~/Library/Developer/Xcode/Archives/` (risqué)
- **Store pnpm** — `~/Library/pnpm/store/` (modéré)
- **Cache CocoaPods** — `~/Library/Caches/CocoaPods/` (modéré)
- **Cache Gradle** — `~/.gradle/caches/` (modéré)
- **Cache pip** — `~/Library/Caches/pip/` (sûr)

### Caches de projets
- **node_modules** — repertoires `node_modules/` dans les projets JavaScript/TypeScript (sur)
- **.build (Swift)** — repertoires `.build/` dans les projets Swift Package Manager (sur)
- **target (Rust)** — repertoires `target/` dans les projets Cargo/Rust (sur)
- **venv (Python)** — repertoires `venv/` et `.venv/` dans les projets Python (modere)
- **build (Java/Kotlin)** — répertoires `build/` à côté de `build.gradle` ou `build.gradle.kts` dans les projets Gradle (sûr). Un `build/` à côté d'un seul `pom.xml` n'est pas signalé : Maven écrit sa sortie dans `target/`, donc `build/` y contient généralement des fichiers écrits à la main.

Les caches de projets sont detectes en parcourant votre repertoire personnel et en validant chaque candidat par rapport a son fichier manifeste (par exemple, `package.json` pour node_modules, `Cargo.toml` pour target). Les projets inactifs depuis plus de 6 mois sont signales par un indicateur d'inactivite.

### Fichiers du repertoire personnel
- **Gros fichiers (>100 Mo)** — fichiers de plus de 100 Mo dans votre repertoire personnel (risque)
- **Anciens fichiers (>180 jours)** — fichiers de plus de 180 jours et de plus de 10 Mo dans votre repertoire personnel (risque)

L'analyse du repertoire personnel exclut `~/Library`, `~/Applications`, `~/.Trash`, `~/Downloads` et les repertoires de fichiers caches (par exemple, `~/.config`). Les resultats sont marques comme "risques" car ce sont des fichiers personnels, pas des caches regenerables. L'analyse n'entre jamais non plus dans les paquets et bibliothèques macOS (`.photoslibrary`, `.musiclibrary`, `.tvlibrary`, `.imovielibrary`, `.photolibrary`, `.aplibrary`, `.lrlibrary`, `.cocatalog`, `.band`, `.fcpbundle`, `.logicx`, `.app`, `.bundle`, `.framework`, `.sparsebundle`, `.pvm`, `.vmwarevm`, `.utm`), les métadonnées de gestion de versions (`.git`, `.hg`, `.svn`, `.jj`, `.bzr`, et les dépôts nus nommés `*.git`), les outils installés (`~/bin`, `~/go/bin`) ni les dossiers multimédias de Musique et TV (`~/Music/Music`, `~/Music/iTunes`, `~/Movies/TV/Media.localized`) : supprimer un seul fichier à l'intérieur corrompt toute la bibliothèque, le dépôt ou l'installation. Les seuils de taille sont comparés à l'espace disque réellement alloué, donc un fichier creux (par exemple une image disque de VM) qui occupe peu d'espace n'est pas considéré comme volumineux.

> **Remarque :** Les fichiers de remplacement iCloud Drive peuvent afficher leur taille originale meme lorsqu'ils sont supprimes du stockage local.

### Nettoyage des depots Git
- **Depots Git** — repertoires `.git/` trouves dans le repertoire personnel (modere)

Le nettoyage des depots Git decouvre les repertoires `.git` sous votre dossier personnel, affiche leur taille et l'espace recuperable estime via `git count-objects`, et propose un nettoyage `git gc --aggressive`. Pour les depots avec Git LFS (detectes via `.git/lfs`), `git lfs prune` est execute automatiquement lorsque `git-lfs` est installe. Les depots avec des operations actives (presence de `index.lock`) sont ignores en toute securite, de meme que les depots sans rien a reempaqueter (estimation de 0 B). Avant `git gc`, le nettoyage reverifie chaque depot et l'ignore tant que `index.lock` ou `gc.pid` est present.

> **Remarque :** Le nettoyage execute `git gc --aggressive` et `git lfs prune`. Il ne supprime pas les fichiers de la copie de travail, mais `git gc` reempaquette les objets et supprime aussi les objets inaccessibles plus anciens que le delai d'expiration de git (par exemple des stashes abandonnes), et `git lfs prune` supprime les anciennes copies LFS locales. Le resume du nettoyage indique la reduction mesuree de `.git`, et non l'estimation du scan.

### Restes d'applications
- **Préférences orphelines** — fichiers `.plist` dans `~/Library/Preferences/` pour les applications désinstallées (risqué)
- **Sauvegardes d'appareils iOS** — `~/Library/Application Support/MobileSync/Backup/` (risqué)
- **Anciens téléchargements** — fichiers dans `~/Downloads/` de plus de 90 jours (modéré)

Les préférences orphelines n'incluent jamais les domaines système de macOS (noms sans point de style reverse-DNS comme `loginwindow`, fichiers cachés comme `.GlobalPreferences`, tout ce qui contient `com.apple.`, `systemgroup.*` et `org.cups.PrintingPrefs`) ni les `.plist` modifiés au cours des 90 derniers jours. Les applications installées sont reconnues par leur propre identifiant de bundle et par ceux des applications d'assistance, éléments de connexion et extensions qu'elles contiennent, y compris pour les applications sous `/Library/Application Support`. Si l'identifiant de bundle d'une application installée ne peut pas être lu, aucune préférence orpheline n'est signalée pour cette exécution. Un dossier de `~/Downloads` n'est considéré comme ancien que si rien à l'intérieur n'a été modifié au cours des 90 derniers jours ; les dossiers trop profonds ou trop volumineux pour être entièrement vérifiés sont ignorés.

### Caches des applications créatives
- **Caches Adobe** — `~/Library/Caches/Adobe/` (sûr)
- **Cache média Adobe** — `~/Library/Application Support/Adobe/Common/Media Cache Files/` + `Media Cache/` (modéré)
- **Cache Sketch** — `~/Library/Caches/com.bohemiancoding.sketch3/` (sûr)
- **Cache Figma** — `~/Library/Application Support/Figma/` (sûr)

### Caches des applications de messagerie
- **Cache Slack** — `~/Library/Application Support/Slack/Cache/` + `Service Worker/CacheStorage/` (sûr)
- **Cache Discord** — `~/Library/Application Support/discord/Cache/` + `Code Cache/` (sûr)
- **Cache Microsoft Teams** — `~/Library/Application Support/Microsoft/Teams/Cache/` + `~/Library/Caches/com.microsoft.teams2/` (sûr)
- **Cache Zoom** — `~/Library/Application Support/zoom.us/data/` (sûr)

### Caches Photos et médias
- **Caches de l'application Photos** — caches dans `~/Library/Containers/com.apple.Photos/` (sûr)
- **Caches d'analyse Photos** — données de modèles ML dans `~/Library/Containers/com.apple.photoanalysisd/` (sûr)
- **Cache de synchronisation iCloud Photos** — `~/Library/Caches/com.apple.cloudd/` (modéré)
- **Photos partagées depuis Messages** — médias synchronisés dans `~/Library/Messages/Attachments/` (risqué)

### Données système
- **Métadonnées CoreSpotlight** — `~/Library/Caches/com.apple.Spotlight/` (sûr)
- **Base de données Mail** — index des enveloppes et données dans `~/Library/Mail/` (risqué)
- **Cache des pièces jointes Mail** — `~/Library/Mail Downloads/` (modéré)
- **Pièces jointes Messages** — médias et pièces jointes dans `~/Library/Messages/` (risqué)
- **Mises à jour logicielles iOS** — `~/Library/iTunes/iPhone Software Updates/` (sûr)
- **Instantanés locaux Time Machine** — métadonnées des instantanés TM locaux (risqué)
- **VMs Parallels** — images disque des machines virtuelles dans `~/Parallels/` (risqué)
- **VMs UTM** — machines virtuelles dans `~/Library/Containers/com.utmapp.UTM/` (risqué)
- **VMs VMware Fusion** — images disque dans `~/Virtual Machines.localized/` (risqué)

### Applications inutilisées
- **Applications inutilisées** — applications dans `/Applications` et `~/Applications` non ouvertes depuis plus de 180 jours, avec l'empreinte disque totale incluant les données `~/Library/` (risqué). Les applications en cours d'exécution, dotées d'une tâche launchd, ayant écrit des données `~/Library/` ou été installées pendant cette période, ou hébergeant des extensions (Coup d'œil, Spotlight, Safari, etc.) ne sont pas listées

Pour plus de détails, voir [Détection des applications inutilisées](unused-apps_FR.md).

## Sécurité

mac-cleaner est conçu pour protéger votre système :

- **Les chemins protégés par SIP sont bloqués** — `/System`, `/usr`, `/bin`, `/sbin` ne sont jamais touchés (`/usr/local` est autorisé)
- **Protection swap/VM** — `/private/var/vm` est toujours bloqué pour éviter les paniques du noyau
- **Résolution des liens symboliques** — tous les chemins sont résolus avant la suppression
- **Trois niveaux de risque** — chaque catégorie est classée comme **sûre**, **modérée** ou **risquée**
- **Revalidation avant suppression** — les vérifications de sécurité sont effectuées à nouveau lors de la suppression, pas seulement lors de l'analyse
- **Mode aperçu** — prévisualiser tout avant d'agir avec `--dry-run`
- **Confirmation interactive** — approbation explicite de l'utilisateur requise avant toute suppression (sauf si `--force` est utilisé)

Pour une analyse de sécurité détaillée, voir [Architecture de sécurité](SECURITY_FR.md).

## Installation

### Homebrew

```bash
brew install sp3esu/tap/mac-cleaner
```

### Compilation depuis les sources

**Prérequis :** Go 1.25+, macOS

```bash
git clone https://github.com/sp3esu/mac-cleaner.git
cd mac-cleaner
go build -o mac-cleaner .
./mac-cleaner --help
```

## Complétion shell

Générez des scripts de complétion shell pour l'auto-complétion des drapeaux et sous-commandes.

**Bash :**
```bash
# Charger dans la session actuelle :
source <(mac-cleaner completion bash)

# Installer de façon permanente :
mac-cleaner completion bash > /usr/local/etc/bash_completion.d/mac-cleaner
```

**Zsh :**
```bash
mac-cleaner completion zsh > "${fpath[1]}/_mac-cleaner"
# Puis redémarrez votre shell ou exécutez : compinit
```

**Fish :**
```bash
mac-cleaner completion fish > ~/.config/fish/completions/mac-cleaner.fish
```

**PowerShell :**
```powershell
mac-cleaner completion powershell | Out-String | Invoke-Expression
```

## Utilisation

**Mode interactif** (par défaut — guide à travers chaque catégorie) :
```bash
./mac-cleaner
```

**Tout analyser, aperçu uniquement :**
```bash
./mac-cleaner --all --dry-run
```

**Nettoyer les caches système sans confirmation :**
```bash
./mac-cleaner --system-caches --force
```

**Tout analyser, sortie JSON :**
```bash
./mac-cleaner --all --dry-run --json
```

**Tout analyser, mais ignorer Docker et les sauvegardes iOS :**
```bash
./mac-cleaner --all --skip-docker --skip-ios-backups
```

**Analyser les caches de build des projets (node_modules, .build, target, venv, build) :**
```bash
./mac-cleaner --project-caches --dry-run
```

**Analyser les gros et anciens fichiers du repertoire personnel :**
```bash
./mac-cleaner --home-files --dry-run
```

**Analyser les depots Git pour l'espace cache recuperable :**
```bash
./mac-cleaner --git-repos --dry-run
```

**Analyser uniquement les repertoires node_modules :**
```bash
./mac-cleaner scan --node-modules --dry-run
```

**Analyse ciblée — éléments spécifiques uniquement (via la sous-commande `scan`) :**
```bash
./mac-cleaner scan --npm --safari --dry-run
```

**Analyse ciblée — groupe complet avec éléments individuels :**
```bash
./mac-cleaner scan --dev-caches --safari
```

**Analyse ciblée — groupe sans certains éléments :**
```bash
./mac-cleaner scan --dev-caches --skip-docker
```

**Aide structurée pour les agents IA :**
```bash
./mac-cleaner --help-json
```

## Drapeaux CLI

### Catégories d'analyse

| Drapeau | Description |
|---------|-------------|
| `--all` | Analyser toutes les catégories |
| `--system-caches` | Analyser les caches des applications, les logs et les miniatures QuickLook |
| `--browser-data` | Analyser les caches Safari, Chrome et Firefox |
| `--dev-caches` | Analyser les caches Xcode, npm/yarn, Homebrew et Docker |
| `--project-caches` | Analyser les caches de build des projets (node_modules, .build, target, venv, build) |
| `--home-files` | Analyser les gros et anciens fichiers du repertoire personnel |
| `--git-repos` | Analyser le cache des depots Git |
| `--app-leftovers` | Analyser les préférences orphelines, les sauvegardes iOS et les anciens téléchargements |
| `--creative-caches` | Analyser les caches Adobe, Sketch et Figma |
| `--messaging-caches` | Analyser les caches Slack, Discord, Teams et Zoom |
| `--unused-apps` | Analyser les applications non ouvertes depuis plus de 180 jours |
| `--photos` | Analyser les caches de l'application Photos et les données d'analyse des médias |
| `--system-data` | Analyser Spotlight, Mail, Messages, les mises à jour iOS, Time Machine et les VMs |

### Sortie et comportement

| Drapeau | Description |
|---------|-------------|
| `--dry-run` | Aperçu des fichiers à supprimer sans suppression |
| `--json` | Sortie des résultats en JSON |
| `--verbose` | Liste détaillée des fichiers |
| `--force` | Ignorer la demande de confirmation |
| `--help-json` | Sortie de l'aide structurée en JSON pour les agents IA |

### Totaux et résumé du nettoyage

Chaque ligne `Total: X reclaimable` indique ce que le nettoyage supprime réellement, chaque chemin étant compté une fois. Lorsque cela diffère de tout ce que le scan a compté, le total compté suit, par exemple `Total: 0 B reclaimable (76.8 GB counted, see --verbose)`. Les octets comptés mais non supprimés comprennent les applications inutilisées dans `/Applications` (bloquées par la vérification de sécurité) et leurs données dans `~/Library`, les entrées Docker et Time Machine, les dépôts git (le nettoyage exécute `git gc` au lieu de supprimer des fichiers) et les chemins listés par plusieurs catégories. Le résumé du dry-run affiche, par catégorie, les octets que le nettoyage supprime, triés selon cette taille.

Avant la suppression, la demande de confirmation liste ce qui sera définitivement supprimé (avec les octets supprimés), les dépôts que `git gc` va réempaqueter (avec l'estimation) et ce qui est listé mais non supprimé (entrées Docker et Time Machine, bundles bloqués et données laissées en place comme les données `~/Library` d'une application inutilisée). Son total correspond à ce qui sera supprimé.

Après le nettoyage, `Cleanup complete: N items removed, X freed` indique les octets réellement libérés : chaque chemin supprimé compté une fois, plus la réduction mesurée de chaque répertoire `.git`. Les éléments sans rien à supprimer (entrées Docker et Time Machine, chemins déjà supprimés ou absents, dépôts git occupés) sont signalés comme ignorés, séparément des échecs.

Avec `--json`, la sortie conserve `total_size` (tout ce qui est compté) et ajoute `unique_size` (compté, chaque chemin une fois) et `removable_size` (ce que le nettoyage supprime) ; chaque catégorie reçoit aussi `removable_size`. Combinez `--json` avec `--dry-run` pour une sortie de scan uniquement. Sans `--dry-run`, `--json` poursuit avec le nettoyage, et la demande de confirmation ainsi que le résumé du nettoyage sont envoyés sur stderr afin que stdout reste un seul document JSON.

### Détail des tailles en mode verbeux

Avec `--verbose`, chaque entrée affiche son chemin. Lorsque la taille d'une entrée couvre plus que ce chemin, ou que le nettoyage ne le supprimerait pas, l'entrée liste aussi chaque chemin compté avec sa taille (le plus grand d'abord). Les chemins que le nettoyage ne supprime pas sont marqués `(counted, not removed by cleanup)`, et une ligne `cleanup removes X of Y counted` apparaît lorsque les deux valeurs diffèrent. Exemples : applications inutilisées (bundle plus données dans `~/Library`), Docker (estimation issue de `docker system df`), dépôts git (estimation issue de `git count-objects` ; le nettoyage exécute `git gc`) et instantanés Time Machine (taille indisponible).

À la fin d'une exécution verbeuse, une section `Counted More Than Once` liste chaque chemin compté par plus d'une entrée : le même fichier dans les gros et les vieux fichiers, ou un chemin imbriqué dans le chemin d'une autre catégorie (par exemple le cache de Chrome dans `~/Library/Caches/Google`, que les caches d'applications comptent aussi). Elle indique quelles catégories le comptent, le total avec chaque octet compté une seule fois, et ce que le nettoyage supprimerait avec chaque chemin compté une seule fois. La section n'apparaît que si de tels chemins existent parmi les catégories analysées (et non ignorées).

```
      Docker (last used Dec 2024)  [risky]    71.4 GB
        /Applications/Docker.app
            68.8 GB  ~/Library/Containers/com.docker.docker  (counted, not removed by cleanup)  - app data in ~/Library
             2.6 GB  /Applications/Docker.app  (counted, not removed by cleanup)  - app bundle; cleanup is blocked by safety check: outside home directory
          cleanup removes 0 B of 71.4 GB counted
```

Les tailles correspondent à l'espace réellement alloué sur le disque (tel que l'indique `du`), les fichiers liés par des liens physiques étant comptés une seule fois, en unités SI (1 GB = 10^9 octets, comme dans le Finder). `du -h` utilise des unités de 1024, d'où des chiffres légèrement différents. Les clones APFS sont toujours comptés en taille réelle complète. Les tailles de Docker et de git sont des estimations. Dans la sortie `--json`, le même détail est disponible sous forme de tableau optionnel `components` sur chaque entrée.

### Drapeaux d'exclusion de catégories

| Drapeau | Description |
|---------|-------------|
| `--skip-system-caches` | Ignorer l'analyse des caches système |
| `--skip-browser-data` | Ignorer l'analyse des données des navigateurs |
| `--skip-dev-caches` | Ignorer l'analyse des caches développeur |
| `--skip-project-caches` | Ignorer l'analyse des caches de projets |
| `--skip-home-files` | Ignorer l'analyse des fichiers du repertoire personnel |
| `--skip-git-repos` | Ignorer l'analyse des depots Git |
| `--skip-app-leftovers` | Ignorer l'analyse des restes d'applications |
| `--skip-creative-caches` | Ignorer l'analyse des caches des applications créatives |
| `--skip-messaging-caches` | Ignorer l'analyse des caches des applications de messagerie |
| `--skip-unused-apps` | Ignorer l'analyse des applications inutilisées |
| `--skip-photos` | Ignorer l'analyse des caches Photos |
| `--skip-system-data` | Ignorer l'analyse des données système |

### Drapeaux d'exclusion d'éléments

| Drapeau | Description |
|---------|-------------|
| `--skip-derived-data` | Ignorer Xcode DerivedData |
| `--skip-npm` | Ignorer le cache npm |
| `--skip-yarn` | Ignorer le cache Yarn |
| `--skip-homebrew` | Ignorer le cache Homebrew |
| `--skip-docker` | Ignorer l'espace récupérable Docker |
| `--skip-safari` | Ignorer le cache Safari |
| `--skip-chrome` | Ignorer le cache Chrome |
| `--skip-firefox` | Ignorer le cache Firefox |
| `--skip-quicklook` | Ignorer les miniatures QuickLook |
| `--skip-orphaned-prefs` | Ignorer les préférences orphelines |
| `--skip-ios-backups` | Ignorer les sauvegardes d'appareils iOS |
| `--skip-old-downloads` | Ignorer les anciens téléchargements |
| `--skip-simulator-caches` | Ignorer les caches du simulateur iOS |
| `--skip-simulator-logs` | Ignorer les logs du simulateur iOS |
| `--skip-xcode-device-support` | Ignorer les fichiers Xcode Device Support |
| `--skip-xcode-archives` | Ignorer les Xcode Archives |
| `--skip-pnpm` | Ignorer le store pnpm |
| `--skip-cocoapods` | Ignorer le cache CocoaPods |
| `--skip-gradle` | Ignorer le cache Gradle |
| `--skip-pip` | Ignorer le cache pip |
| `--skip-node-modules` | Ignorer les repertoires node_modules |
| `--skip-swift-build` | Ignorer les repertoires .build (Swift) |
| `--skip-rust-target` | Ignorer les repertoires target (Rust) |
| `--skip-python-venv` | Ignorer les repertoires venv (Python) |
| `--skip-java-build` | Ignorer les repertoires build (Java/Kotlin) |
| `--skip-large-files` | Ignorer les gros fichiers du repertoire personnel |
| `--skip-old-files` | Ignorer les anciens fichiers du repertoire personnel |
| `--skip-adobe` | Ignorer les caches Adobe |
| `--skip-adobe-media` | Ignorer le cache média Adobe |
| `--skip-sketch` | Ignorer le cache Sketch |
| `--skip-figma` | Ignorer le cache Figma |
| `--skip-slack` | Ignorer le cache Slack |
| `--skip-discord` | Ignorer le cache Discord |
| `--skip-teams` | Ignorer le cache Microsoft Teams |
| `--skip-zoom` | Ignorer le cache Zoom |
| `--skip-photos-caches` | Ignorer les caches de l'application Photos |
| `--skip-photos-analysis` | Ignorer les caches d'analyse Photos |
| `--skip-photos-icloud-cache` | Ignorer le cache de synchronisation iCloud Photos |
| `--skip-photos-syndication` | Ignorer les photos partagées depuis Messages |
| `--skip-spotlight` | Ignorer les métadonnées CoreSpotlight |
| `--skip-mail` | Ignorer la base de données Mail |
| `--skip-mail-downloads` | Ignorer le cache des pièces jointes Mail |
| `--skip-messages` | Ignorer les pièces jointes Messages |
| `--skip-ios-updates` | Ignorer les mises à jour logicielles iOS |
| `--skip-timemachine` | Ignorer les instantanés locaux Time Machine |
| `--skip-vm-parallels` | Ignorer les VMs Parallels |
| `--skip-vm-utm` | Ignorer les VMs UTM |
| `--skip-vm-vmware` | Ignorer les VMs VMware Fusion |

### Sous-commande scan

La sous-commande `scan` permet une analyse ciblée au niveau des éléments. Contrairement à la commande principale (qui entre en mode interactif par défaut), `scan` nécessite des drapeaux explicites et permet de cibler des éléments individuels.

```bash
# Analyser uniquement les caches npm et yarn
mac-cleaner scan --npm --yarn --dry-run

# Analyser tous les caches développeur plus Safari
mac-cleaner scan --dev-caches --safari

# Tout analyser sauf Docker
mac-cleaner scan --all --skip-docker

# Sortie en JSON pour l'automatisation
mac-cleaner scan --npm --json --dry-run
```

Exécutez `mac-cleaner scan --help` pour la liste complète des drapeaux ciblés regroupés par catégorie.

## Nettoyage planifié

`mac-cleaner schedule` installe un agent launchd propre à l'utilisateur (`~/Library/LaunchAgents/com.mac-cleaner.plist`) qui nettoie automatiquement les caches de développement — par défaut Xcode DerivedData, chaque nuit à 03:00. Il s'exécute sous votre utilisateur, donc `sudo` n'est pas nécessaire.

```bash
# Nettoyer Xcode DerivedData tous les jours à 03:00
mac-cleaner schedule install

# Nettoyer aussi les caches du Simulateur iOS, à 22:30 le lundi et le vendredi
mac-cleaner schedule install --at 22:30 --weekdays mon,fri --simulator-caches

# Aperçu sans installation
mac-cleaner schedule install --dry-run

mac-cleaner schedule status      # planification, prochaine exécution, dernier code de sortie, journal
mac-cleaner schedule run         # exécuter la tâche maintenant
mac-cleaner schedule uninstall   # supprimer l'agent
```

| Drapeau | Description |
|---------|-------------|
| `--at HH:MM` | Heure d'exécution, format 24 h (par défaut `03:00`) |
| `--weekdays` | Jours séparés par des virgules, p. ex. `mon,wed,fri` (par défaut tous les jours) |
| `--targets` | Éléments de cache à nettoyer, avec les noms de drapeaux de `scan` (par défaut `derived-data`). Les éléments risqués ou contenant des données utilisateur sont refusés (voir ci-dessous) |
| `--simulator-caches` | Nettoyer aussi les caches du Simulateur iOS |
| `--even-if-running` | Nettoyer même si Xcode est ouvert (par défaut l'exécution est ignorée) |

Remarques :
- Si le Mac est en veille à l'heure prévue, la tâche s'exécute au réveil ; s'il est éteint, cette exécution est ignorée.
- La sortie est ajoutée à `~/Library/Logs/mac-cleaner/scheduled.log`.
- Relancer `install` remplace la planification existante. En cas d'installation via Homebrew, le chemin stable `/opt/homebrew/bin/mac-cleaner` est utilisé afin que les mises à jour continuent de fonctionner.
- Comme les exécutions planifiées suppriment sans confirmation, `install` refuse les cibles risquées ou contenant des données utilisateur, comme `large-files`, `old-files`, `orphaned-prefs`, `old-downloads`, `ios-backups`, `mail`, `messages`, `xcode-archives`, `docker` et les cibles de machines virtuelles. `derived-data` est la seule exception classée risquée, car Xcode la régénère. Une planification installée par une version antérieure qui contient encore de telles cibles les ignore à l'exécution et l'indique dans le journal ; relancez `install` pour la mettre à jour.

## Licence

MIT

## Créé avec

Ce projet a été créé avec [Claude Code](https://claude.com/product/claude-code) et le plugin [Get Shit Done](https://github.com/gsd-build/get-shit-done).
