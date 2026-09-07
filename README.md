Voici une proposition de **Procès-Verbal (PV) de test du Plan de Continuité d'Activité (PCA)** rédigée de manière structurée, formelle et professionnelle.

---

# PROCÈS-VERBAL DE TEST DU PLAN DE CONTINUITÉ D'ACTIVITÉ (PCA)

**Applications concernées :** ODS & SYRTA

**Environnements :** Site Principal (Production) & Site de Repli (Standby / Réplication)

**Objectif :** Validation du basculement sur le site de repli (failover PCA) et du retour à la normale (fallback).

---

## 1. PHASE DE DÉCLENCHEMENT DU PCA

Cette phase prépare l'environnement au basculement et simule l'interruption de service sur le site principal.

### Étape 1.1 : Notification des équipes Métier

* **Action :** Envoi d'un e-mail d'information aux utilisateurs et responsables métiers pour annoncer le début de l'opération de test PCA.
* **Preuve / Traçabilité :** *(Insérer la capture d'écran du mail de notification)*

### Étape 1.2 : Prise de Snapshots de sécurité

* **Action :** Réalisation de snapshots des serveurs applicatifs et de bases de données sur le **Site Principal** et le **Site de Repli**.
* **Objectif :** Conserver un point de restauration de sécurité en cas d'imprévu lors des manipulations.

### Étape 1.3 : Interruption des services applicatifs (Site Principal)

* **Action :** Arrêt des instances Tomcat (*Tomcat Down*) sur les serveurs d'application du site principal afin de stopper tout flux entrant et simuler l'indisponibilité du site principal.

---

## 2. PHASE DE RECOVERY (BASCULEMENT SUR LE SITE DE REPLI)

### 2.1 Basculement de l’application ODS

#### A. Basculement de la Base de Données (Serveur Standby 610)

Exécution des commandes Oracle Data Guard pour passer la BDD en mode **Snapshot Standby** (base ouverte en lecture/écriture pour le test tout en préservant le lien de réplication) :

1. `ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;`
* **Explication :** Interrompt le processus de restauration continue des journaux de réplication (*Redo Logs*).


2. `ALTER DATABASE CONVERT TO SNAPSHOT STANDBY;`
* **Explication :** Convertit la base standby physique en base "Snapshot Standby", permettant l'ouverture en écriture temporaire sans altérer la réplication sous-jacente.


3. `ALTER DATABASE OPEN;`
* **Explication :** Ouvre la base de données pour permettre la connexion de l'application.



#### B. Démarrage des Services Applicatifs (Serveur Standby 609)

* **Action :** Démarrage du service Web / Apache sur le serveur applicatif 609.
* **Résultat constaté :** Connexion réussie et application opérationnelle sur le site de repli.
* **Preuve :** *(Insérer la capture d'écran de l'interface ODS accessible)*

---

### 2.2 Basculement de l’application SYRTA

#### A. Basculement des Bases de Données (Serveurs Standby 510 & 509)

Exécution des mêmes commandes sur les serveurs de base de données 510 et 509 :

1. `ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;`
* **Explication :** Arrêt de l'application continue des journaux de réplication.


2. `ALTER DATABASE CONVERT TO SNAPSHOT STANDBY;`
* **Explication :** Conversion des bases en mode Snapshot Standby pour autoriser la lecture/écriture.


3. `ALTER DATABASE OPEN;`
* **Explication :** Ouverture effective des bases de données.



#### B. Démarrage des Services Applicatifs (Serveur Standby 509)

* **Action :** Démarrage des services Apache sur le serveur 509.
* **Résultat constaté :** Connexion réussie et application SYRTA fonctionnelle.
* **Preuve :** *(Insérer la capture d'écran de l'interface SYRTA via le site de repli / Data Guard)*

---

## 3. PHASE DE RETOUR À LA NORMALE (FALLBACK / RETOUR EN ARRIÈRE)

L'objectif de cette phase est de remettre le site principal en production et de replacer les bases du site de repli en mode *Physical Standby*.

### Étape 3.1 : Arrêt des services sur le Site de Repli

* **Action :** Arrêt (*Shutdown*) des services Apache sur les serveurs de réplication **509** et **609**.

### Étape 3.2 : Reconversion des bases de données en Physical Standby

Exécution de la séquence de commandes suivante sur les serveurs **509, 510 et 610** pour annuler les modifications apportées pendant le test et relancer la réplication :

1. `SHUTDOWN IMMEDIATE; STARTUP MOUNT; ALTER DATABASE CONVERT TO PHYSICAL STANDBY;`
* **Explication :** Redémarrage en mode `MOUNT` et conversion de la base pour la remettre en mode *Physical Standby* (annulation automatique des modifications de test grâce aux *Flashback Logs*).


2. `SHUTDOWN IMMEDIATE;`
* **Explication :** Arrêt propre de l'instance.


3. `ALTER DATABASE NOMOUNT;` puis `ALTER DATABASE MOUNT STANDBY DATABASE;`
* **Explication :** Démarrage de l'instance et montage de la base de données en mode Standby.


4. `ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;`
* **Explication :** Relance du processus de réplication continue en arrière-plan.



### Étape 3.3 : Redémarrage de la Production (Site Principal)

* **Action :** Démarrage des services Tomcat pour les applications **SYRTA** et **ODS** sur le site principal.
* **Résultat :** Les applications sont à nouveau opérationnelles sur les serveurs principaux.

---

## 4. SYNTHÈSE ET RECOMMANDATIONS (RÉCAPITULATIF)

### 4.1 Bilan de l'opération

* **Statut du Test :** **SUCCÈS**
* **Gain Opérationnel Majeur :**
Grâce à l'utilisation de la fonctionnalité **Snapshot Standby** sous Oracle Data Guard, la procédure de retour arrière s'est effectuée de manière fluide et automatique au niveau de la base de données.
**Contrairement aux exercices précédents**, il n'a **pas été nécessaire d'effectuer une restauration à partir des snapshots d'infrastructure**. Cela permet d'éliminer la dépendance vis-à-vis des équipes d'Infrastructure Système/Stockage pour le retour en arrière, réduisant considérablement la durée d'indisponibilité globale et simplifiant le processus.

### 4.2 Points d'attention et Recommandations

1. **Réplication des Correctifs de Sécurité & Upgrades :**
Les traitements de vulnérabilités, les mises à niveau des composants applicatifs (Tomcat, montées de version BDD, etc.) effectués sur le site principal doivent être systématiquement et manuellement répercutés sur les serveurs du site de repli.
2. **Rapports Jasper Reports :**
Les modèles de rapports Jasper modifiés ou ajoutés en production doivent impérativement faire l'objet d'une procédure de synchronisation manuelle vers les serveurs de réplication afin de garantir la continuité d'édition documentaire en cas de sinistre réel.
