# Détection & investigation : suppression d'un groupe de ressources Azure (Microsoft Sentinel)

> Exercice combiné **detection engineering + triage** dans un tenant Azure personnel.
> J'ai d'abord **construit** la règle de détection (KQL + mapping d'entités + MITRE), puis **investigué** l'incident qu'elle a généré, de bout en bout.

| Champ | Valeur |
|---|---|
| ID incident | 2 |
| Date de détection | 5 déc. 2026, 21:33:32 (first activity) — incident créé à 21:42:34 |
| Plateforme | Microsoft Sentinel (portail Defender unifié, `security.microsoft.com`) |
| Workspace | `new-soc-lab` (Log Analytics) |
| Source / règle | Règle planifiée *Resource Group Deletion* (créée par mes soins) |
| Sévérité | Moyenne (Medium) |
| Statut | Clos — vrai positif, action légitime (auto-test autorisé du lab) |
| Analyste | Gabin NANA |

---

## 1. Objectif de l'exercice

Suite à un retour d'entretien pointant un manque d'expérience sur l'environnement **Microsoft 365 / Microsoft**, j'ai monté un lab dans un tenant Azure (compte gratuit) pour acquérir une expérience concrète et démontrable sur **Microsoft Sentinel** :

- écrire une **règle de détection en KQL** ;
- la rendre exploitable par un analyste (**mapping d'entités**, **MITRE ATT&CK**) ;
- **investiguer** l'incident généré comme un analyste SOC L1.

La menace choisie — la **suppression d'un groupe de ressources** — est un cas réaliste de la tactique **Impact** : un attaquant (ou un initié) qui détruit de l'infrastructure.

---

## 2. Ingénierie de la détection (ce que j'ai construit)

### 2.1 Pipeline de télémétrie

Les actions de gestion Azure sont journalisées dans le journal d'activité (**Azure Activity Log**). Je l'ai exporté vers le workspace `new-soc-lab` via un **diagnostic setting**, ce qui alimente la table `AzureActivity` interrogeable en KQL.

### 2.2 Requête de détection (KQL)

```kql
AzureActivity
| where OperationNameValue has "RESOURCEGROUPS/DELETE"
| where ActivityStatusValue == "Success"
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, OperationNameValue
```

- `AzureActivity` — table source des actions de gestion Azure.
- `has "RESOURCEGROUPS/DELETE"` — ne garde que les suppressions de groupes de ressources (`has` = recherche de terme, optimisée).
- `ActivityStatusValue == "Success"` — uniquement les suppressions **réussies**.
- `project` — conserve les colonnes utiles à l'investigation **et** au mapping d'entités.

### 2.3 Paramètres de la règle planifiée

| Paramètre | Valeur | Pourquoi |
|---|---|---|
| Fréquence d'exécution | toutes les 5 min | détection quasi temps réel |
| Période de recherche (lookup) | 1 heure | marge confortable vs latence d'ingestion |
| Seuil | > 0 résultat | toute suppression réussie est notable |
| Création d'incident | activée | pour obtenir un incident à investiguer |
| Sévérité | Medium | action destructrice mais à contextualiser |

### 2.4 Mapping d'entités (le point qui change tout)

Sans mapping d'entités, l'incident se déclenche mais reste « muet » (graphe vide). J'ai mappé :

| Entité | Identifiant | Colonne source |
|---|---|---|
| **Account** | FullName | `Caller` |
| **IP** | Address | `CallerIpAddress` |

Résultat : l'incident affiche un **graphe d'attaque** reliant le compte à l'IP d'origine.

### 2.5 MITRE ATT&CK

| Tactique | Technique | ID |
|---|---|---|
| Impact (TA0040) | Data Destruction | **T1485** |

---

## 3. Collecte des preuves (investigation)

Déclenchement volontaire : création puis suppression d'un groupe de ressources cobaye.

| Question | Réponse | Preuve |
|---|---|---|
| Qui ? | Compte `gab•••@gmail.com` | entité **Account** / `Caller` |
| D'où ? | IP publique `47.54.•••.•••` | entité **IP** / `CallerIpAddress` |
| Quoi ? | Suppression de groupe de ressources, **réussie** | `OperationNameValue = RESOURCEGROUPS/DELETE`, `ActivityStatusValue = Success` |
| Quand ? | 5 déc. 2026, 21:33:32 | *First activity* de l'incident |
| Combien ? | 1 opération | 1 alerte / 1 incident |
| Source de détection | Scheduled detection — Microsoft Sentinel | panneau de l'alerte |

> **Note analyste :** l'IP d'origine est une **IP publique**, pas une IP interne. En environnement réel, je l'aurais enrichie (VirusTotal / AbuseIPDB) et confrontée à la liste des IP d'administration attendues. Ici, c'est ma propre connexion : légitime.

---

## 4. Analyse

L'alerte correspond réellement à l'activité ciblée : une suppression de groupe de ressources **réussie**, correctement corrélée en incident avec le bon compte et la bonne IP. La détection a fonctionné de bout en bout :

**action Azure → `AzureActivity` → ingestion workspace → règle KQL → alerte → incident enrichi.**

---

## 5. Décision

- [x] **Vrai positif** (bénin dans le contexte)
- [ ] Faux positif

**Justification :** l'événement détecté est bien une suppression de groupe de ressources (la règle fait ce qu'on attend). Dans ce contexte de lab, l'action a été réalisée par moi-même à des fins de test → **légitime, aucune compromission**. En production, le même incident exigerait de vérifier la **légitimité du compte** et le caractère **autorisé** de la suppression (change ticket ?) avant de conclure.

---

## 6. Impact

- **Impact réel :** nul (lab, action autorisée, ressource cobaye vide).
- **Impact potentiel (en réel) :** destruction d'infrastructure → perte de disponibilité de services, voire perte de données si le groupe contenait des ressources de production. Classé **Impact / Data Destruction (T1485)**.

---

## 7. Actions recommandées

1. **Verrouiller les ressources critiques** avec des *Azure resource locks* (CanNotDelete) pour empêcher les suppressions accidentelles ou malveillantes.
2. **Principe du moindre privilège** : limiter qui peut supprimer des groupes de ressources (rôles RBAC).
3. **Alerte sur IP inattendue** : enrichir la règle pour surélever la sévérité si le `Caller` agit depuis une IP hors de la plage d'administration connue.
4. **Exiger un ticket de changement** : corréler toute suppression avec un changement approuvé (réduction des faux positifs légitimes).
5. **Conserver / affiner la règle** et surveiller sa santé (`SentinelHealth`).

---

## 8. Leçons apprises

1. **Configuré ≠ ingéré.** Un diagnostic setting peut sembler bien configuré sans que la donnée n'arrive. On **vérifie toujours** avec une requête (`search *`, ou la table ciblée) avant de compter dessus. *(J'ai perdu du temps sur une exportation qui ne s'était jamais réellement activée — recréée, la donnée est arrivée en minutes.)*
2. **Un filtre par défaut peut masquer des incidents.** Un incident existait bien mais un filtre de la vue *Incidents* le cachait. Toujours vérifier plage de temps + filtres avant de conclure « RAS ».
3. **Le mapping d'entités fait la différence.** Sans lui, l'incident est muet (graphe vide) ; avec lui, l'analyste obtient immédiatement un graphe exploitable (compte ↔ IP).
4. **Alerte ≠ incident.** L'alerte est le signal brut ; l'incident est le conteneur d'investigation. Il faut activer la création d'incident **et** le mapping pour un flux complet.

---

## 9. Captures

> Données personnelles (e-mail, IP) **partiellement masquées** : préfixe conservé pour la corrélation entre captures, reste anonymisé.

**Graphe d'attaque de l'incident (compte ↔ IP) :**
![Graphe d'attaque](screenshots/01-incident-graph.png)

**Règle Analytics — requête KQL, MITRE (Impact · T1485) et exécution toutes les 5 min :**
![Règle Analytics](screenshots/02-analytics-rule.png)

**Résultat de la requête dans Advanced Hunting (4 suppressions détectées) :**
![Advanced Hunting](screenshots/03-advanced-hunting.png)
