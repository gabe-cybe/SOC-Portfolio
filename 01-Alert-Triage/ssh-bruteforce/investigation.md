# Triage : Brute force SSH (lab Wazuh)

| Champ | Valeur |
|---|---|
| Date / heure de l'alerte | 11 oct. 2026, 05:50:35 (heure VM) — 02:50:35 à l'affichage du tableau de bord |
| Source (SIEM / règle) | Wazuh — règle 5712 |
| Sévérité initiale | Niveau 10 (élevé) |
| Analyste | Gabin NANA |

## 1. Contexte de l'alerte

Wazuh a déclenché la règle **5712** — *« sshd: brute force trying to get access to the system. Non existent user. »* — sur l'agent **soc-wazuh**. Cette règle corrélée se déclenche lorsqu'un grand nombre de tentatives d'authentification SSH échouées sur des comptes inexistants est observé dans un court laps de temps, signature classique d'une attaque par force brute ou d'une énumération de comptes.

## 2. Collecte des preuves

Fenêtre d'analyse : **11 oct. 2026, 02:00 → 03:00** (heure du tableau de bord).

| Question | Réponse | Preuve (log / requête) |
|---|---|---|
| Qui ? Quel compte ? | Comptes **inexistants** (`baduser1`, `baduser5`, … `baduser30`) | `rule.id: 5710` |
| Quel hôte ? | `soc-wazuh` (192.168.56.10) | `agent.name` |
| Quelle IP source ? D'où ? | **192.168.56.1** (poste d'administration du lab, réseau privé) | `data.srcip` |
| Quand ? Fenêtre de temps ? | 11 oct. 2026, ~05:50 (heure VM), sur quelques secondes | `timestamp`, `full_log` |
| Combien de tentatives / événements ? | **119 événements** règle 5710 sur la fenêtre | `rule.id: 5710` → 119 résultats |
| Succès ? | **Aucune authentification réussie** | `rule.id: 5715` → 0 résultat |
| Activité antérieure de cette IP / ce compte ? | IP = poste d'admin légitime du lab (activité attendue) | contexte lab |
| Événements liés ? | 119 × règle 5710 (utilisateur inexistant) → 1 × règle 5712 (brute force corrélé) | Threat Hunting |
| IP / domaine / hash connu comme malveillant ? | Non — IP privée interne (RFC 1918), non enrichissable sur les sources publiques | — |

**Log brut représentatif :**
```
Oct 11 05:50:35 soc-wazuh sshd[137647]: Connection reset by invalid user baduser5 192.168.56.1 port 20579 [preauth]
```

> **Note de fuseau horaire :** le tableau de bord affiche l'heure en 02:50 tandis que le log système est en 05:50. Écart à garder en tête pour toute reconstitution de chronologie.

## 3. Analyse

Le motif observé — un grand nombre de tentatives d'authentification sur des **noms d'utilisateur inexistants**, depuis une **même IP source**, en **quelques secondes** — correspond sans ambiguïté à une attaque par force brute / énumération de comptes SSH. Wazuh a correctement corrélé les événements unitaires (règle 5710) en une alerte de force brute (règle 5712, niveau 10).

Point déterminant : **aucune connexion n'a abouti** (règle 5715 à 0). L'attaque a donc été **tentée mais a échoué** : aucun compte n'a été compromis.

Contexte du lab : l'IP source `192.168.56.1` est le poste d'administration (l'activité a été générée volontairement pour l'exercice). En environnement réel, cette IP ferait l'objet d'une vérification de légitimité avant toute action de blocage.

## 4. Décision

- [x] **Vrai positif**
- [ ] Faux positif
- [ ] Bénin

**Justification :** l'activité correspond réellement à une attaque par force brute SSH (vrai positif), détectée correctement par la règle. Toutefois, elle n'a entraîné **aucune compromission** (zéro authentification réussie).

## 5. MITRE ATT&CK

| Tactique | Technique | ID | Preuve |
|---|---|---|---|
| Credential Access (TA0006) | Brute Force | **T1110** | 119 tentatives échouées depuis une même IP |
| Credential Access | Brute Force : Password Guessing | T1110.001 | Tentatives répétées sur comptes inexistants |

## 6. Impact

- **Impact réel : nul.** Aucun compte compromis, aucun accès obtenu.
- **Impact potentiel (si l'attaque avait réussi) :** accès non autorisé au serveur, puis compromission de compte et mouvement latéral. Une attaque soutenue pourrait aussi dégrader la disponibilité du service SSH (effet secondaire de type déni de service).

## 7. Sévérité / priorité finales

- **Sévérité :** moyenne. L'alerte brute est de niveau 10, mais l'absence de compromission réduit la gravité effective.
- **Priorité :** basse à moyenne — surveillance, pas d'urgence immédiate puisque l'attaque a échoué et que la source est interne/connue.
- **Escalade L2 :** non. Cas concluant et sans compromission ; documenté et clos au niveau L1. (Escalade requise si une authentification réussie était détectée depuis cette IP.)

## 8. Actions recommandées

1. **Vérifier la légitimité de l'IP source** avant toute action (ici, poste d'admin du lab).
2. **Verrouillage automatique** après N échecs : déployer *fail2ban* pour bannir temporairement les IP fautives.
3. **Durcir SSH :** désactiver l'authentification par mot de passe au profit des clés, interdire la connexion directe `root`.
4. **Bloquer l'IP** au pare-feu si elle est confirmée comme externe/malveillante.
5. **MFA** sur les accès distants (mesure applicative complémentaire).
6. **Détection :** conserver / ajuster la règle 5712 ; envisager une alerte spécifique en cas de succès (5715) suivant une rafale d'échecs depuis la même IP.

## Captures

**Alerte de force brute (règle 5712) dépliée :**
![Alerte 5712 brute force dans Wazuh](screenshots/01-alerte-5712.png)

**Vue tableau de l'alerte dans Threat Hunting :**
![Alerte 5712 — vue tableau](screenshots/01-alerte-5712-tableau.png)

**Volume des tentatives (règle 5710) — la rafale d'événements :**
![Tentatives 5710](screenshots/01-alerte-5710.png)
