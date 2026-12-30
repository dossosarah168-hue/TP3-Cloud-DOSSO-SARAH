```markdown
# 🚀 TP3 — Déploiement d'une Architecture Multi-Services avec Docker Compose

**Auteur(s) :** [TON NOM] & [NOM DU BINÔME]
**Date :** [Date]
**Dépôt Git :** [Lien de ton dépôt]

---

## 📋 Sommaire
1. [Introduction & Architecture](#1-introduction--architecture)
2. [Partie 0 : Préparation de l'infrastructure](#partie-0--préparation-de-linfrastructure)
3. [Partie 1 : Orchestration & Lancement](#partie-1--orchestration--lancement)
4. [Partie 2 : Persistance des données](#partie-2--persistance-des-données)
5. [Partie 3 : Microservices (API, DB, Stockage)](#partie-3--microservices-api-db-stockage)
6. [Partie 4 : Gestion des Secrets & Nettoyage](#partie-4--gestion-des-secrets--nettoyage)
7. [Conclusion](#conclusion)

---

## 1. Introduction & Architecture

L'objectif de ce TP est de concevoir, déployer et sécuriser une application basée sur une **architecture microservices**. L'application est composée de trois briques indépendantes :

- **API (Flask)** : Gère la logique métier et expose les routes HTTP (version 2.0).
- **Base de données (PostgreSQL 17)** : Stocke les données structurées (métadonnées des fichiers).
- **Stockage Objet (MinIO)** : Stocke les fichiers binaires de manière scalable (compatible Amazon S3).

> 💡 **Note technique :** L'image officielle MinIO n'étant plus maintenue en communauté depuis octobre 2025, nous avons utilisé l'image sécurisée maintenue par **Chainguard** (`cgr.dev/chainguard/minio`).

---

## Partie 0 — Préparation de l'infrastructure

La VM `ubuntu-srv` a été reconfigurée via PowerShell (hôte Windows) pour allouer **3 Go de RAM** (nécessaire pour 3 services) et exposer les ports de l'API (5000) et de la console MinIO (9001).

```powershell
# Configuration VirtualBox
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
VBoxManage controlvm ubuntu-srv acpipowerbutton
VBoxManage modifyvm ubuntu-srv --memory 3072
VBoxManage modifyvm ubuntu-srv --natpf1 "minio,tcp,127.0.0.1,9001,,9001"
VBoxManage modifyvm ubuntu-srv --natpf1 "api,tcp,127.0.0.1,5000,,5000"
VBoxManage startvm ubuntu-srv --type headless
```

Dans la VM, l'environnement est initialisé et les images sont récupérées :
```bash
docker rm -f $(docker ps -aq) 2>/dev/null
mkdir -p ~/tp3 && cp -r ~/api ~/tp3/api && cd ~/tp3
docker pull postgres:17
docker pull cgr.dev/chainguard/minio:latest
```

![alt text](<1 image de docker image -3.png>)
## Partie 1 — Orchestration & Lancement

### 1.1 Lancement de l'application
Le fichier `docker-compose.yml` orchestre les trois services. L'API est configurée pour attendre que la base de données soit `healthy` avant de démarrer.

**Résultat de `docker compose up -d --build` et `docker compose ps` :**

> ![alt text](<2 DOCKER COMPOSE UP -2.png>)

**Logs de MinIO et test de l'API :**
Les logs de MinIO confirment que l'API interne écoute sur le port 9000 et la WebUI sur le port 9001. L'API répond correctement sur `http://localhost:5000` avec le JSON `{"binome":"...","conteneur":"...","message":"API fil rouge"}`.

> 🖼️ ![alt text](<3 docker log-2.png>)

### 1.2 Exploration Réseau et DNS
- **`docker network ls`** : Le réseau `tp3_default` est bien présent.
- **`docker network inspect`** : Les conteneurs ont des IP internes (ex: `172.18.0.2`, `.3`, `.4`).
- **Résolution DNS** : Depuis l'API, les noms `db` et `minio` se résolvent correctement vers leurs IP internes.
- **`nc -zv localhost 5432`** : *Connection refused*. La base n'est pas exposée sur la VM, ce qui est une excellente pratique de sécurité.

> 🖼️ ![alt text](<4 nc-1.png>)

### Réponses aux questions
- **Q1.** Les conteneurs sont `tp3-api-1`, `tp3-db-1`, `tp3-minio-1`. Le préfixe `tp3` vient du nom du dossier du projet (utilisé par Compose pour isoler les ressources et éviter les collisions).
- **Q2.** Les IP sont dans le sous-réseau `172.18.0.X`. L'API résout `db` vers l'IP interne du conteneur de base de données.
- **Q3.** Le port 5432 est injoignable depuis la VM. C'est un excellent choix de sécurité, équivalent à un sous-réseau privé dans le cloud.
- **Q4.** Le `healthcheck` vérifie que PostgreSQL est prêt. Sans `service_healthy`, l'API démarrerait avant la base, échouerait à se connecter et planterait en boucle.

---

## Partie 2 — Persistance des données

Nous avons prouvé le rôle crucial des volumes Docker face au cycle de vie des conteneurs.

1. Création de la table `test` et insertion de la ligne `bonjour TP3`.
2. **`docker compose down`** : détruit les conteneurs et le réseau, mais **conserve les volumes**. Après `up -d`, la ligne `bonjour TP3` est toujours présente.
3. **`docker compose down -v`** : détruit **aussi les volumes**. Après relance, la table n'existe plus (erreur `relation "test" does not exist`).

>  ![alt text](<5 docker compose exec-1.png>)
>
> ![alt text](<6 docker down-1.png>)

>
> ![alt text](<7 docker down -v-1.png>)
> 

### Réponses aux questions
- **Q1. Tableau comparatif :**

| Action | `docker compose down` | `docker compose down -v` |
| :--- | :--- | :--- |
| **Conteneurs** | Supprimés | Supprimés |
| **Réseau** | Supprimé | Supprimé |
| **Volumes** | **Conservés** | **Supprimés** |
| **Données (table test)** | **Présentes** | **Perdues** |

- **Q2.** Les données sont stockées dans `/var/lib/docker/volumes/tp3_db-data/_data`. En cloud, cela correspond au **stockage bloc** (ex: Amazon EBS).
- **Q3.** `down -v` efface définitivement les volumes. En production, c'est une perte de données irréversible sans sauvegarde préalable.

---

## Partie 3 — Microservices (API, DB, Stockage)

L'API a été mise à jour avec `psycopg` (PostgreSQL) et `boto3` (MinIO). Elle crée la table et le bucket au démarrage.

- `POST /fichiers` : Envoie le fichier vers MinIO et enregistre les métadonnées dans PostgreSQL.
- `GET /fichiers` : Liste les fichiers depuis PostgreSQL.
- `GET /fichiers/<id>` : Récupère le fichier depuis MinIO.

**Reconstruction et vérification :**

> 🖼️ ![alt text](<docker compose up build api-1.png>)
> ![alt text](<8 la suite de docker compose up build api-1.png>)

**Tests fonctionnels :**

> 🖼️ ![alt text](<9 echo releve-1.png>)
>

### Justification architecturale
Séparer les métadonnées (PostgreSQL, optimisé pour les requêtes) des fichiers (MinIO, optimisé pour le stockage volumineux) est le principe même des microservices. L'usage de l'API S3 via `boto3` permet de remplacer MinIO par Amazon S3 en séance 7 sans réécrire le code.

---

## Partie 4 — Gestion des Secrets & Nettoyage

Les mots de passe en clair dans le code source sont une faille de sécurité majeure. Ils ont été déplacés.

1. Création du fichier `.env` contenant `POSTGRES_PASSWORD` et `MINIO_ROOT_PASSWORD`.
2. Sécurisation : `chmod 600 .env` (seul le propriétaire peut lire/écrire).
3. Exclusion de Git : `echo ".env" >> .gitignore`.
4. Remplacement dans `docker-compose.yml` par des variables (`${POSTGRES_PASSWORD}`, `${MINIO_ROOT_PASSWORD}`).

> 🖼️ ![alt text](<10 CAT-1.png>)
>

5. Vérification avec `docker compose config -q` : aucune erreur, le fichier est valide.

> 🖼️ ![alt text](<11 docker compose config-1.png>)
> 

**Nettoyage final :**
`docker compose down` (sans `-v`). Les conteneurs et le réseau sont supprimés, mais `docker volume ls` confirme que les volumes `tp3_db-data` et `tp3_minio-data` sont conservés pour la prochaine séance.

> 🖼️ ![alt text](<12 docker down jusqu'a volume-1.png>)
> *Capture d'écran montrant le `docker compose down` (suppression des conteneurs/réseau) ET le `docker volume ls | grep tp3` (montrant les volumes toujours présents).*

### Réponses aux questions
- **Q1.** `docker compose config` affiche la valeur résolue (ex: `app_mdp`). Le secret n'a pas disparu de la machine (il est dans `.env`), il a seulement disparu du dépôt Git.
- **Q2.** Deux solutions plus sûres : 1. **Gestionnaires de secrets managés** (AWS Secrets Manager, Azure Key Vault). 2. **Coffres-forts de secrets** (HashiCorp Vault, Kubernetes Secrets).

---

## Conclusion

Ce TP a permis d'assembler une application multi-services complète et sécurisée. Nous avons maîtrisé les concepts clés de Docker Compose (réseaux isolés, volumes persistants, gestion des dépendances, secrets). Grâce à l'abstraction offerte par l'API S3, cette architecture locale est prête à être déployée dans le cloud (RDS, S3) sans nécessiter de refonte du code applicatif.