# Projet 13 — Assister les utilisateurs de bout en bout et contribuer à l'amélioration du service rendu

> **Projet capstone** de la formation **Technicien Informatique** (OpenClassrooms — RNCP niveau 5), avril 2026.
> Mission solo de **3 jours en autonomie complète** chez **Cacao Fragrance** (entreprise fictive).

## Contexte de mission

Cacao Fragrance — PME du secteur agroalimentaire — fait face à un **pic d'activité** du support. Le responsable IT **Yvan Bekman** confie une mission solo de 3 jours pendant laquelle je dois :

- Prendre en charge **l'intégralité du flux entrant** de tickets
- Tenir la qualité de service (priorisation, communication utilisateur, traçabilité GLPI)
- **Escalader proprement** ce qui dépasse mon périmètre (N3, hiérarchie, prestataires)
- Produire un **rapport d'activité** post-mission avec analyse + statistiques + proposition d'amélioration

## 📊 Résultats chiffrés sur 3 jours

### Volume

**23 tickets** pris en charge — tous tracés dans GLPI.

### Répartition par type

| Type | Nombre | % |
|---|---|---|
| 🟠 **Incident** | 15 | **65 %** |
| 🟢 **Demande** | 7 | 30 % |
| 🟣 **Problème** | 1 | 5 % |
| **Total** | **23** | **100 %** |

### Statuts en fin de mission

| Statut | Nombre | % |
|---|---|---|
| ✅ **Clos / Résolu** | 16 | **70 %** |
| ⏸️ En attente (prestataire / décision) | 5 | 22 % |
| 🔼 Escalade en cours (N3) | 2 | 8 % |
| **Total** | **23** | **100 %** |

> **70 % de tickets clos en autonomie sur 3 jours.** Les 30 % restants sont **légitimement bloqués** (intervention prestataire, décision hiérarchique, traitement N3) — aucun ticket abandonné.

### Escalades effectuées

| Type | Destinataire | Cas |
|---|---|---|
| 🔺 Fonctionnelle interne (N3) | **Mickael Doriani** | 3 |
| 🔺 Hiérarchique (N+1) | **Yvan Bekman** | 3 |
| 🔺 Externe (prestataires) | FAI sumixorp / ClimService / SuperPrint | 3 |
| **Total** | | **9** |

**Critères d'escalade respectés** : aucune escalade par manque de compétence sur des cas simples. Les escalades N3 ont porté sur des sujets nécessitant des **droits administrateurs élevés** (réinitialisation MFA, administration Veeam, configuration VPN). Les hiérarchiques ont concerné des **décisions de politique ou de budget**.

## 🎫 Détail des tickets traités

### Incidents résolus en autonomie

| ID | Titre | Priorité | Demandeur | Résolution |
|---|---|---|---|---|
| **10** | Remplacement urgent du poste utilisateur | Haute | Ismael Massart | ✅ Résolu |
| **22** | **Absence connexion réseau – PC Marc Lazric après déménagement** | Haute | Marc Lazric | ✅ **Résolu** (voir ci-dessous) |
| **21** | Safari ne répond plus – Forcer la fermeture | Très basse | Chad Branford | ✅ Résolu |
| **20** | Lenteur extrême au démarrage | Moyenne | Linda Ontario | ✅ Résolu |
| **14** | Tentative de phishing – mail malveillant reçu par Carole Larcher | Moyenne | Carole Larcher | ✅ Résolu |
| **13** | Site vitrine – Images non affichées après mise à jour | Très haute | Yvan Bekman | ✅ Résolu |
| **12** | Analyse fournisseur cloud pour duplication des sauvegardes Veeam | Très basse | Mickael Doriani | ✅ Résolu |

### Demandes traitées

| ID | Titre | Priorité | Demandeur | Statut |
|---|---|---|---|---|
| **17** | Réception et inventaire nouveaux matériels – BL n°987654321 | Très basse | Yvan Bekman | ✅ Résolu |
| **15** | Aide utilisation Google Forms | Très basse | Josiane Vermeille | ✅ Résolu |
| 16 | Expiration de licence – Logiciel gestion RH (29 jours restants) | Moyenne | Adriana Manvusa | ⏸️ En attente budget |
| 26 | Demande config iPhone perso + accès messagerie pro | Moyenne | Nikola Van Velde | ⏸️ En attente décision DG |

### Tickets escaladés

| ID | Titre | Type d'escalade | Destinataire |
|---|---|---|---|
| **24** | Échec répété sauvegarde Veeam B&R (SRV-RADIUS / SRV-VPN) | N3 | Mickael Doriani (admin Veeam) |
| **19** | Smartphone pro fissuré – MFA inaccessible / Réinit demandée | N3 | Mickael Doriani (admin MFA) |
| **18** | Panne liaison WAN principale – FAI sumixorp / VPN inaccessible | N3 + Prestataire | Mickael Doriani + FAI |
| **23** | Alerte E458 – Climatisation N°1 salle serveurs en défaut | Prestataire | **ClimService** |
| **25** | Imprimante IMP-COMPTABILITE – Bourrage papier répété (3e incident) | Prestataire | **SuperPrint** |

### Tickets en attente prestataires / décisions

Voir tickets 16, 25, 26 ci-dessus + 18, 23, 24.

## 🔧 Cas vedette — Ticket #22 (Marc Lazric)

> **Le ticket qui a inspiré la piste d'amélioration finale.**

### Le problème

Marc Lazric (service Fabrication) signale qu'il **n'a plus accès au réseau** depuis qu'il a été déplacé au Bureau B. Son PC ne reçoit ni adresse IP ni connexion réseau.

**Indice clé** : les collègues de la même salle (Isabela sur Fa0/18, imprimante sur Fa0/20) **fonctionnent normalement**.

### Démarche de diagnostic

Au lieu de plonger directement dans le poste de Marc, je suis allé voir **l'infrastructure réseau** : si tout marche autour mais que **lui** ne reçoit rien, le problème est probablement sur **son port** côté switch.

1. **SSH sur SW-PROD-01** avec mes identifiants admin
2. Analyse du fichier `SW-PROD-01_running-config.txt` :

```
Fa0/18 (Isabela)   → VLAN 10, pas de shutdown → ✅ OK
Fa0/19 (Marc)      → VLAN 50, shutdown        → ❌ Port administrativement désactivé
Fa0/20 (Imprimante)→ VLAN 50, pas de shutdown → ✅ OK
```

### Cause racine

Le port `Fa0/19` avait été **désactivé manuellement** (probablement lors d'un recâblage précédent) et **n'a jamais été réactivé** lors du déménagement.

### Résolution (en Cisco IOS)

```cisco
enable
configure terminal
interface FastEthernet0/19
no shutdown
end
write memory
```

**Résultat** : port FastEthernet0/19 revenu à l'état `UP/UP`. Marc Lazric obtient une adresse IP sur VLAN 50 et dispose de nouveau d'un accès réseau complet. Ticket clôturé après confirmation utilisateur.

**Temps total** : ~1h (entre 19:21 et 19:22 sur les logs).

## 💡 Piste d'amélioration proposée

L'incident de Marc Lazric **aurait pu être évité** avec une procédure formalisée. Je propose la création dans la base de connaissances GLPI d'une **checklist "Déménagement de poste"** à destination des techniciens N1/N2 :

| # | Action |
|---|---|
| 1 | Vérifier et **activer le port switch** de destination |
| 2 | Vérifier le **VLAN associé** (changement de service = changement de VLAN potentiel) |
| 3 | Vérifier les **droits Active Directory** et les **lecteurs réseau mappés** |
| 4 | Mettre à jour la **fiche d'inventaire dans GLPI** (nouvelle localisation matériel) |
| 5 | **Test de connectivité validé** avec l'utilisateur avant clôture du ticket |

**Bénéfice attendu** : réduction des incidents post-déménagement, gain d'efficacité, traçabilité améliorée du parc.

## 📚 Analyse d'un ticket traité par un collègue

Le rapport d'activité comprend également une **analyse d'un ticket traité par un autre technicien**, dans une démarche d'**amélioration continue** :

**Ticket #2 — Casque du standard qui dysfonctionne (Claire Lambot / Adel Nouri)**

| Bonnes pratiques constatées ✅ | Axes d'amélioration suggérés ⚠️ |
|---|---|
| Ticket tracé dès la réception du signalement | Source de la demande non renseignée |
| Cycle de vie respecté (Nouveau → En cours → En attente → Résolu) | Aucun suivi intermédiaire documenté (quand commande passée ? quel fournisseur ?) |
| Priorité Moyenne cohérente (impact individuel) | Absence de catégorie → statistiques par type de panne moins exploitables |
| Solution documentée + validée par l'utilisatrice | |

→ Démontre la capacité à **auditer une pratique avec bienveillance** sans tomber dans la critique gratuite.

## 📖 Analyse d'un document de la KB

**Document analysé** : *Affiche Sensibilisation - Bonnes pratiques de sécurité informatique*

| Forces du document | Pistes d'amélioration |
|---|---|
| Langage accessible (pas de jargon) | Ajouter des **exemples visuels** d'emails de phishing types |
| Format affiche imprimable | Préciser le **canal de signalement prioritaire** (GLPI vs téléphone) |
| Contenu actionnable (chaque conseil → comportement concret) | Prévoir une **version interactive** (quiz) pour renforcer la mémorisation |
| Couverture large des risques quotidiens | |

> Pertinence confirmée par le terrain : pendant la mission, le **ticket #14** (Carole Larcher) était une tentative de phishing réelle.

## 🛡️ Bonnes pratiques de sécurité — Sensibilisation utilisateurs

Le projet inclut également la **rédaction d'un document de sensibilisation utilisateur** sur les bonnes pratiques de sécurité informatique, ainsi qu'un **document d'explication de l'outil** GLPI à destination des utilisateurs finaux.

📄 [Bonnes pratiques de sécurité informatique (sensibilisation)](docs/05-bonnes-pratiques-securite.pdf)
📄 [Explication de l'outil GLPI pour les utilisateurs](docs/06-explication-outil.pdf)
📄 [Exemple de prise en charge de ticket](docs/08-prise-en-charge-ticket.pdf)
📄 [Exemple d'escalade documentée](docs/09-escalade.pdf)
📄 [Exemple d'incident traité de bout en bout](docs/10-incident-traite.pdf)

## 🏆 Le livrable phare — Rapport d'activité du support (5 pages)

📄 **[Rapport d'activité des 3 jours de mission solo](docs/07-rapport-activite-3jours.pdf)** *(à lire en priorité)*

Structure du rapport :

1. **Partie 1** — Analyse d'un ticket traité par un collègue (Casque Claire Lambot)
2. **Partie 2** — Analyse d'un document de la base de connaissances
3. **Partie 3** — Statistiques de traitement (volume, répartition, statuts, escalades)
4. **Piste d'amélioration** — Checklist "Déménagement de poste"

## Compétences démontrées

✅ **Prendre en charge un flux complet de tickets** en autonomie sur plusieurs jours
✅ **Prioriser** efficacement entre incidents critiques, demandes, problèmes
✅ **Diagnostiquer** un problème réseau jusqu'à la couche infrastructure (SSH switch Cisco)
✅ **Configurer du Cisco IOS** en production (interface, no shutdown, write memory)
✅ **Escalader proprement** vers N3, hiérarchie ou prestataires externes selon le bon critère
✅ **Communiquer efficacement** avec des utilisateurs aux niveaux techniques variés
✅ **Produire des statistiques** d'activité chiffrées et un rapport pro
✅ **Auditer une pratique** (ticket d'un collègue, document de la KB)
✅ **Proposer une amélioration concrète** issue de l'analyse du terrain
✅ **Tracer chaque action** dans GLPI pour assurer la continuité du service

## Stack utilisée

| Domaine | Outil |
|---|---|
| **Ticketing / ITSM** | GLPI |
| **Inventaire / CMDB** | GLPI Asset Management |
| **Base de connaissances** | GLPI KB |
| **Switching** | Cisco IOS (SSH) |
| **Bureautique** | Google Workspace |
| **Sauvegarde** | Veeam B&R |
| **Comm** | Email + Téléphone + ticketing |

## Livrables

- 📄 **[Rapport d'activité des 3 jours (5 pages)](docs/07-rapport-activite-3jours.pdf)** ⭐
- 📄 [Sensibilisation — Bonnes pratiques de sécurité](docs/05-bonnes-pratiques-securite.pdf)
- 📄 [Explication de l'outil GLPI pour les utilisateurs](docs/06-explication-outil.pdf)
- 📄 [Exemple de prise en charge de ticket](docs/08-prise-en-charge-ticket.pdf)
- 📄 [Exemple d'escalade documentée](docs/09-escalade.pdf)
- 📄 [Exemple d'incident traité de bout en bout](docs/10-incident-traite.pdf)

## Liens

- [← Retour au portfolio](https://github.com/PortetWilfried)
- [Projet 12 — ITIL avec GLPI](https://github.com/PortetWilfried/ti-p12-itil-glpi) — fondations ITIL
- [Projet 11 — MCO/MCS](https://github.com/PortetWilfried/ti-p11-mco-mcs) — administration récurrente
- [Projet 9 — Sécurité réseau avancée](https://github.com/PortetWilfried/ti-p09-perf-securite-reseau) — où j'ai appris le Cisco IOS

---

> **🎓 Ce projet conclut la formation Technicien Informatique (RNCP niveau 5).**
> Les 13 projets démontrent l'ensemble des compétences validées par la certification professionnelle **RNCP40357** (4 blocs de compétences couverts).
