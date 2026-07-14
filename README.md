# Wazuh-SIEM-Active-Response
Security log supervision, threat detection, and automated active response using Wazuh SIEM. Includes full project documentation


# 🛡️ Supervision des Journaux de Sécurité & Réponse Active avec Wazuh

Ce projet présente la mise en place d'une solution de supervision de sécurité (SIEM) et de détection d'intrusions en temps réel en utilisant la solution open-source **Wazuh**. L'objectif principal est de centraliser la collecte de logs, d'analyser les événements de sécurité et de configurer des mécanismes de **Réponse Active** (Active Response) pour bloquer automatiquement les menaces.

---

## 📋 Table des Matières
- [Architecture du Projet](#-architecture-du-projet)
- [Fonctionnalités Clés](#-fonctionnalités-clés)
- [Scénarios de Sécurité Validés](#-scénarios-de-sécurité-validés)
- [Rapport de Projet (PDF)](#-rapport-de-projet-pdf)

---

## 🏗️ Architecture du Projet

Le déploiement technique repose sur l'architecture suivante :
* **Serveur SIEM :** Wazuh Manager (déployé pour centraliser et analyser les logs collectés).
* **Agents Monitorés :** Déploiement d'agents Wazuh sur différentes machines cibles pour collecter les logs d'activité et exécuter les scripts de remédiation en local.
* **Console d'Administration :** Interface Web Wazuh pour la visualisation des alertes en temps réel et la gestion des politiques de sécurité.

---

## 🚀 Fonctionnalités Clés

- **Centralisation des Logs :** Collecte et analyse en temps réel des journaux d'événements système et réseau.
- **Corrélation d'Événements :** Utilisation des règles natives de Wazuh pour identifier les comportements suspects (attaques par force brute, scans de ports, etc.).
- **Active Response (Réponse Active) :** Configuration de déclencheurs automatiques pour bloquer instantanément les adresses IP malveillantes (via des règles de pare-feu automatiques sur l'agent) dès qu'un seuil d'alerte critique est franchi.
- **Supervision de l'Intégrité des Fichiers (FIM) :** Détection en temps réel de toute modification suspecte sur les fichiers sensibles du système.

---

## 🎯 Scénarios de Sécurité Validés

Dans le cadre de ce projet, nous avons simulé et bloqué plusieurs attaques réalistes :
1. **Attaque par Force Brute (SSH) :** Détection de tentatives de connexion répétées sur un agent, déclenchant le blocage automatique de l'IP de l'attaquant via la réponse active.
2. **Scan de ports :** Identification des activités de reconnaissance réseau et isolation temporaire de la source.
3. **Altération de fichiers critiques :** Alerte immédiate lors de la modification non autorisée de fichiers système surveillés.

---

## 📄 Rapport de Projet (PDF)

Pour obtenir tous les détails de l'implémentation technique, les fichiers de configuration réels et les captures d'écran des tests d'attaque, vous pouvez consulter notre rapport de projet complet :

👉 **[Télécharger le Rapport PDF du Projet](.\Documents\Wazuh_git.pdf)**

### 🛠️ Technologies Utilisées
* **SIEM :** Wazuh (Manager & Agents)
* **Systèmes d'exploitation :** Linux (Debian/Ubuntu, Rocky Linux), Windows Server
* **Sécurité :** SSH, Pare-feu (iptables / UFW), Analyseurs de paquets
