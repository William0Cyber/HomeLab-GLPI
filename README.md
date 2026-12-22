# Homelab : helpdesk et inventaire GLPI sur Debian

Deuxième projet de mon homelab. J'ai ajouté au [réseau de la PME du projet 1](https://github.com/William0Cyber/HomeLab-Reseau-PME) un serveur Linux qui héberge **GLPI**, l'outil de tickets et d'inventaire très utilisé dans les PME et les collectivités en France. Les employés s'y connectent avec leur compte Active Directory, ouvrent des tickets, et chaque PC remonte tout seul sa fiche dans l'inventaire.

**Compétences mises en œuvre :** Debian · ligne de commande Linux · SSH · Apache · MariaDB · PHP · GLPI · LDAP / Active Directory · GPO · pfSense · tcpdump · diagnostic réseau

---

## Sommaire

1. [Architecture](#architecture)
2. [Environnement](#environnement)
3. [Étape 1 : serveur Debian](#étape-1--serveur-debian)
4. [Étape 2 : pile LAMP et base de données](#étape-2--pile-lamp-et-base-de-données)
5. [Étape 3 : installation et sécurisation de GLPI](#étape-3--installation-et-sécurisation-de-glpi)
6. [Étape 4 : GLPI branché sur l'Active Directory](#étape-4--glpi-branché-sur-lactive-directory)
7. [Étape 5 : cycle de vie d'un ticket](#étape-5--cycle-de-vie-dun-ticket)
8. [Étape 6 : accès depuis les VLAN](#étape-6--accès-depuis-les-vlan)
9. [Étape 7 : inventaire automatique](#étape-7--inventaire-automatique)
10. [Problèmes rencontrés et résolution](#problèmes-rencontrés-et-résolution)
11. [Sécurité](#sécurité)
12. [Ce que j'ai appris](#ce-que-jai-appris)
13. [Pistes d'amélioration](#pistes-damélioration)

---

## Architecture

```
                        pfSense (10.0.0.1)
              ┌──────────────┬───┴───────────┬──────────────┐
              │              │               │              │
          LAN natif      VLAN 10          VLAN 20        VLAN 99
        10.0.0.0/24      COMPTA             RH           INVITES
              │       10.0.10.0/24    10.0.20.0/24    10.0.99.0/24
              │              │
   ┌──────────┴─────────┐    └── poste de Julie (10.0.10.100)
   │                    │         navigateur + agent GLPI
 SRV-AD01           srv-glpi01
 10.0.0.10          10.0.0.20
 AD, DNS            Debian 13, Apache, MariaDB, PHP, GLPI
```

**Les flux :**
- Le poste de Julie ouvre GLPI sur **10.0.0.20, port 80**. C'est la seule chose que la compta a le droit d'atteindre sur ce serveur.
- GLPI vérifie l'identifiant et le mot de passe auprès de l'**Active Directory** (10.0.0.10, LDAP, port 389), avec un compte de service dédié.
- L'**agent GLPI**, installé sur le poste, envoie l'inventaire du PC à GLPI par le même port 80.

---

## Environnement

- **Hyperviseur :** Hyper-V sur Windows 11 Pro
- **Serveur :** Debian 13 (amd64), srv-glpi01, sans interface graphique, 2 vCPU, 2 Go de RAM, 30 Go de disque
- **Applications :** Apache 2, MariaDB, PHP 8.4, GLPI 12.0.3, GLPI Agent 1.22
- **Réseau existant (projet 1) :** pfSense, Active Directory pme.local sur Windows Server 2025, VLAN COMPTA, RH et INVITES

---

## Étape 1 : serveur Debian

- VM génération 2. Le démarrage sécurisé est **conservé**, avec le modèle « Autorité de certification UEFI Microsoft » : le modèle Windows par défaut empêche Linux de démarrer.
- Installation **sans bureau**, avec seulement le serveur SSH et les utilitaires standard. Un serveur sans interface graphique est plus léger et expose moins de choses.
- **Compte root désactivé** (mot de passe root laissé vide à l'installation) : l'administration passe par un utilisateur `sysadmin` et `sudo`. J'ai évité `admin`, le premier nom testé par les attaques par force brute.
- **Adresse IP fixe** dans `/etc/network/interfaces`, carte `eth0` en `static` : `10.0.0.20/24`, passerelle `10.0.0.1`. Un serveur ne doit jamais changer d'adresse.
- Le DNS reste le serveur AD (10.0.0.10), vérifié dans `/etc/resolv.conf`.
- Administration à distance en **SSH** depuis un poste Windows (`ssh sysadmin@10.0.0.20`), comme on le fait en entreprise.

![ip a et ping](images/01-ip-fixe-ping.png)

---

## Étape 2 : pile LAMP et base de données

**Ce qui est installé :** `apache2`, `mariadb-server` et PHP avec les extensions dont GLPI a besoin (`php-mysql`, `php-ldap`, `php-gd`, `php-intl`, `php-xml`, `php-mbstring`, `php-zip`, `php-bcmath`, `php-curl`).

Pour m'y retrouver, je l'ai vu comme un restaurant : **Apache** est le serveur en salle, qui reçoit la demande du navigateur et rapporte la page. **PHP** est le cuisinier, qui prépare la page. **MariaDB** est la réserve, où sont rangés les tickets, les PC et les utilisateurs.

**Sécurisation de MariaDB :** `mariadb-secure-installation` supprime les utilisateurs anonymes, interdit la connexion root à distance et supprime la base de test.

**Base dédiée à GLPI :**

```sql
CREATE DATABASE glpi;
CREATE USER 'glpi'@'localhost' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';
FLUSH PRIVILEGES;
```

Le compte `glpi` ne peut se connecter que depuis le serveur lui-même, et n'a de droits que sur sa base. Si GLPI était compromis, l'attaquant n'aurait accès qu'à cette base.

![Page Apache par défaut](images/02-apache-ok.png)

---

## Étape 3 : installation et sécurisation de GLPI

- Téléchargement de l'archive officielle depuis les releases GitHub du projet, puis extraction dans `/var/www/glpi`.
- `chown -R www-data:www-data /var/www/glpi` : le dossier appartient au compte d'Apache, qui doit pouvoir y écrire (pièces jointes, cache).
- Site Apache dédié (`/etc/apache2/sites-available/glpi.conf`) qui pointe vers **`/var/www/glpi/public`** seulement. Depuis GLPI 11, seul ce sous-dossier est exposé au web : le code et la configuration restent invisibles depuis le navigateur.
- `a2enmod rewrite`, `a2ensite glpi`, `a2dissite 000-default`, puis redémarrage d'Apache.
- Installation par l'assistant web, connexion à la base existante `glpi`.

**Juste après l'installation :**
- suppression de `install/install.php`, sinon n'importe qui pourrait relancer l'installation par-dessus ;
- mot de passe du super-admin changé ;
- comptes par défaut `tech`, `normal` et `post-only` **désactivés**, car leurs mots de passe par défaut sont publics.

![Comptes par défaut désactivés](images/03-glpi-securise.png)

---

## Étape 4 : GLPI branché sur l'Active Directory

Le but : que les employés se connectent à GLPI avec leur compte du domaine, sans compte en plus à créer.

- **Compte de service `svc-glpi`** dans l'AD, rangé dans une UO dédiée. Il n'est dans aucun groupe : un simple utilisateur du domaine suffit pour lire l'annuaire. On n'utilise jamais le compte Administrateur pour une application.
- Annuaire LDAP dans GLPI : serveur `10.0.0.10`, port `389`, base `DC=pme,DC=local`, champ de l'identifiant `samaccountname`.

![Test LDAP réussi](images/04-test-ldap.png)

**Résultat :** Julie se connecte avec `j.martin` et son mot de passe du domaine. GLPI crée sa fiche tout seul et lui donne le profil **Self-Service** : elle peut demander de l'aide et suivre ses tickets, sans accès à l'administration ni au parc.

> ⚠️ **Limite assumée :** pour que le test passe, j'ai dû assouplir la signature LDAP exigée par Windows Server 2025 (voir les problèmes rencontrés). C'est un compromis de labo, pas une configuration de production.

---

## Étape 5 : cycle de vie d'un ticket

1. **Julie** signale un incident : « Imprimante de la compta en panne », urgence haute.
2. **Le technicien** s'attribue le ticket (statut « En cours »), puis ajoute un suivi pour la prévenir.
3. Il ajoute la **solution** : le ticket passe en « Résolu ».

Chaque échange est tracé dans le fil du ticket : qui a fait quoi, et quand.

![Ticket de Julie](images/05-ticket-julie.png)
![Ticket résolu](images/06-ticket-resolu.png)

---

## Étape 6 : accès depuis les VLAN

Les règles du projet 1 n'autorisaient la compta et les RH qu'à joindre le serveur AD. **GLPI était donc bloqué depuis les services.** J'ai ajouté une règle en haut des onglets COMPTA et RH :

| Action | Protocole | Source | Destination | Port | Rôle |
|---|---|---|---|---|---|
| Pass | TCP | COMPTA subnets (puis RH subnets) | 10.0.0.20 | 80 (HTTP) | Accès à la page web de GLPI |

Seul le port 80 est ouvert : le SSH et la base de données du serveur restent inaccessibles depuis les services. La règle est placée **au-dessus** du blocage des réseaux privés, sinon elle ne serait jamais lue.

![Règles COMPTA](images/07-regle-compta-glpi.png)
![Règles RH](images/08-regle-rh-glpi.png)

**Test depuis le VLAN COMPTA :** Julie ouvre GLPI depuis 10.0.10.100, et le ping vers les RH échoue toujours. La règle ouvre exactement ce qu'il faut, et rien de plus.

![Test depuis le VLAN COMPTA](images/10-test-vlan-glpi.png)

---

## Étape 7 : inventaire automatique

- Inventaire activé dans GLPI (Administration > Inventaire).
- **GLPI Agent** installé sur le poste, avec `http://10.0.0.20/` comme cible.
- Inventaire forcé depuis la page locale de l'agent (`http://127.0.0.1:62354`).

**Résultat :** le PC apparaît tout seul dans le parc, avec son processeur, sa mémoire, son disque, sa carte réseau et son BIOS. L'adresse de contact, 10.0.10.100, montre que l'inventaire est parti du VLAN COMPTA, par la règle du port 80.

![Agent et inventaire](images/11-agent-inventaire.png)
![Composants remontés](images/12-inventaire-composants.png)

---

## Problèmes rencontrés et résolution

### 1. Le client du VLAN n'obtenait pas d'adresse

Après avoir passé le poste dans le VLAN 10, `ipconfig /renew` échouait : « impossible de contacter votre serveur DHCP ».

J'ai vérifié chaque maillon :
1. Sur l'hôte, `Get-VMNetworkAdapterVlan` : pfSense en trunk (0, 10, 20, 99) et le poste en accès sur le VLAN 10. Rien d'anormal.
2. Dans pfSense, l'interface COMPTA et le service DHCP fonctionnaient.
3. J'ai capturé le trafic sur pfSense avec `tcpdump -ni hn1.10 port 67`. **La demande DHCP arrivait bien, mais elle venait de 10.0.0.100**, l'ancienne adresse du poste sur le LAN.

![tcpdump sur pfSense](images/09-tcpdump-dhcp.png)

**Cause :** `ipconfig /renew` ne demande pas une nouvelle adresse, il demande à **garder** l'ancienne. Le DHCP de la compta ne distribue que du 10.0.10.x, donc il ignorait la demande.

**Correction :** `ipconfig /release`, puis `ipconfig /renew`. Le poste repart de zéro et reçoit 10.0.10.100.

**Leçon :** tcpdump m'a permis de couper le problème en deux. La demande arrivait, donc le trunk et le VLAN marchaient : le problème venait de la question posée par le poste, pas du chemin.

### 2. Julie ne pouvait pas se connecter, alors que le test LDAP était vert

Le test de l'annuaire passait, mais la connexion de `j.martin` échouait. Le **champ de l'identifiant** était resté sur `uid`, la valeur par défaut, prévue pour les annuaires Linux. L'Active Directory range le nom de connexion dans `samaccountname`. Une fois corrigé, Julie s'est connectée.

**Leçon :** un test LDAP vert prouve seulement que GLPI arrive à parler à l'annuaire. Le vrai test, c'est la connexion d'un utilisateur.

### 3. Windows Server 2025 refusait la connexion LDAP

Le test échouait à l'étape du bind, avec « Strong(er) authentication required ». Par défaut, Windows Server 2025 exige que les échanges LDAP soient signés. Pour le labo, j'ai assoupli deux réglages dans la GPO « Default Domain Controllers Policy ».

C'est un **affaiblissement de la sécurité du contrôleur de domaine**. En entreprise, je ferais l'inverse : garder la signature et passer en **LDAPS** (port 636), avec un certificat.

### 4. Le serveur ne trouvait pas les dépôts Debian à l'installation

« Bad archive mirror ». Le serveur AD était éteint, et c'est lui qui sert de DNS au réseau. Debian avait la route vers internet, mais personne pour traduire `deb.debian.org` en adresse IP.

### Plus rapidement

- L'IP fixe ne s'appliquait pas (`eth0` restait DOWN) : il manquait le mot-clé `address` devant l'adresse dans `/etc/network/interfaces`. `ifup eth0` affichait « option with empty value ».
- Le copier-coller vers la console Hyper-V tapait des caractères faux, à cause de la disposition du clavier. Passer en SSH a réglé le problème.
- `wget` n'était pas compilé avec le support HTTPS : téléchargement fait avec `curl -LO`.

---

## Sécurité

- Aucun mot de passe dans ce dépôt ni sur les captures. Les mots de passe du labo sont dans un gestionnaire de mots de passe.
- Root désactivé sur Debian, administration par `sudo` et SSH.
- Base MariaDB sécurisée, compte dédié limité à la base `glpi` et à `localhost`.
- Fichier d'installation supprimé, comptes GLPI par défaut désactivés, mot de passe du super-admin changé.
- Compte de service dédié pour l'AD, sans aucun droit d'administration.
- Côté pare-feu, seul le port 80 du serveur GLPI est ouvert aux VLAN.

---

## Ce que j'ai appris

- Un serveur Linux s'administre en ligne de commande et à distance. Le SSH m'a fait gagner beaucoup de temps.
- Une application web repose sur plusieurs briques : le serveur web, le langage et la base de données. Quand ça casse, il faut savoir laquelle regarder.
- Chaque application a son propre compte, avec le strict minimum de droits : un compte pour la base, un autre pour lire l'annuaire.
- Ajouter un serveur à un réseau segmenté, c'est aussi revoir les règles du pare-feu. Sinon, personne n'y accède.
- Une capture de trafic comme `tcpdump` permet de savoir où un problème se situe, au lieu de deviner.

---

## Pistes d'amélioration

- **Passer GLPI en HTTPS**, avec un certificat. Aujourd'hui, les identifiants circulent en clair sur le réseau.
- **Passer en LDAPS** et remettre la signature LDAP exigée par Windows Server 2025.
- Activer l'**authentification des agents** d'inventaire, laissée désactivée pour le labo.
- Mettre le serveur à l'**heure de Paris** : GLPI affiche encore les heures en UTC, avec une heure de retard.
- Déployer l'agent GLPI sur tous les postes **par GPO**, au lieu de l'installer à la main.
- Mettre en place des **sauvegardes** de la base GLPI (prévu dans le projet 3).
