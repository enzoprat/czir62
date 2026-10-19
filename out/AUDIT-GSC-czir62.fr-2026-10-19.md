# Audit Search Console — czir62.fr
**19 octobre 2026** · propriété Domaine `sc-domain:czir62.fr` · 36 jours de données
*Run n°4 — ouvre par le diff avec le 11 octobre*

---

## 1. Le diff

| Métrique | 11/10 | 19/10 | |
|---|---|---|---|
| Clics (28 j) | 56 | **55** | −1 |
| Impressions (28 j) | 1 354 | **1 712** | **+26 %** |
| Position moyenne | 28,2 | **26,6** | −1,6 |
| « couvreur bethune » | 28,3 | **26,2** | −2,1 |
| Requêtes distinctes | 85 | **93** | +9 % |
| Impressions étrangères | 25,3 % | **17,2 %** | −8 pts |
| Pages indexées | 33 / 33 | 33 / 34 | −1 *(nouvelle page)* |

### La signature du mois

**Impressions +26 %, clics stables, position qui s'améliore.** Le CTR passe donc de 4,1 % à 3,2 %, et ce n'est pas une dégradation : c'est mécanique.

La répartition des impressions par tranche de position l'explique entièrement :

| Position | Impressions | Part | Clics |
|---|---|---|---|
| 1 – 10 | 131 | 13 % | — |
| 11 – 20 | 110 | 11 % | — |
| **21 – 50** | **524** | **53 %** | 2 |
| 51 – 200 | 229 | 23 % | — |

Plus de la moitié des impressions sont en position 21-50 — la zone morte. Le site y est **visible sans être cliquable** : page 3 à 5, personne n'y descend. Il y est arrivé en montant, pas en descendant.

Autrement dit : le site a franchi le seuil de visibilité, pas encore celui du clic. Le prochain palier est la position 20.

---

## 2. Fiabilité

| | |
|---|---|
| Période | 11 septembre → 16 octobre 2026 (**36 jours**) |
| Fenêtre 28 j | 18/09 → 16/10 — **29 jours réels sur 29** |
| Fenêtre précédente | 21/08 → 18/09 — **8 jours réels sur 29** |
| Part anonymisée — clics | **96,4 %** |
| `seuil_impressions` | **30** → 5 requêtes |
| `seuil_clics` | **3** → 4 pages |

⚠️ **La comparaison période sur période reste invalide.** La fenêtre précédente ne contient que 8 jours réels contre 29 : la propriété n'existait pas avant le 11 septembre. Comparer 55 clics à 12 n'aurait aucun sens — ce serait comparer un mois à une semaine. Première comparaison honnête : **10 novembre**.

**Non mesurable :** tendance 90 j, pages en perte, requêtes gagnées/perdues, courbe de CTR, saisonnalité.
**Non mesuré :** volet IA générative (pas d'API).

---

## 3. Actions

| # | Action | Preuve | Effort |
|---|---|---|---|
| 1 | Demander l'indexation de `/ravalement-facade/` | « Détectée, actuellement non indexée », **aucun `lastCrawlTime`** après 7 jours. Même état que `/ossature-bois/`, que la demande manuelle avait fait explorer le jour même | S |
| 2 | Ne rien restructurer, encore | Fenêtre de comparaison à 8 jours sur 29 | — |
| 3 | Surveiller « couvreur » | 35 impressions en **position 7,0** — première requête du site à la fois au-dessus du seuil et en page 1 | — |

Trois actions. Une seule demande un geste.

---

## 4. Détail par analyse

### 3.1 Tendance
Régression 90 j toujours impossible. La décomposition par tranche de position figure en tête de rapport : la hausse d'impressions est une montée dans la zone 21-50, pas un élargissement vers des requêtes hors sujet. Les impressions étrangères, elles, **reculent** en part — 25,3 % à 17,2 %.

### 3.2 Quick wins — le premier apparaît

| Requête | Impressions | Position |
|---|---|---|
| **couvreur** | **35** | **7,0** |

Première requête de l'histoire du site à franchir les deux seuils simultanément : au-dessus de 30 impressions **et** en position 4-15. C'est une requête sans ville, donc localisée par Google sur la position du chercheur — ce qui en fait un signal local, pas national.

Le calcul `impressions × (ctr_cible − ctr_actuel)` reste impossible : il exige une courbe de CTR, elle-même impossible avec 96,4 % de clics anonymisés.

Quatre autres sont en position 1-10 mais sous le seuil de volume : `couverture batiment` (25 imp, pos 7,1), `pose de velux bethune` (17, pos 8,8), `charpentier béthune` (7, pos 8,0), `czir` (6, pos 6,3).

### 3.3 Courbe de CTR — non mesurable
96,4 % des clics anonymisés.

### 3.4 Cannibalisation — le terme de tête passe en critique

| Requête | Impressions | Part dominante | Sévérité |
|---|---|---|---|
| couvreur bethune | 362 | **0,51** | **critique** |
| couvreur béthune | 41 | 0,63 | à surveiller |

Sur « couvreur bethune », trois URLs se partagent la requête : l'accueil (51 %, position 18,7), `/contact/` (15 %, position 28,7) et `/entreprise/` (8 %, position 75,8).

**Fait nouveau : `/couvreur-bethune/` ne figure plus dans les trois premières.** La page ville dédiée a disparu du haut de sa propre requête cible, au profit de la page contact.

Le motif observé aux runs 2 et 3 se confirme donc, et s'aggrave. **Décision inchangée : ne rien toucher avant le 10 novembre.** Sans fenêtre de comparaison valide, on ne distingue pas une préférence durable de Google d'un classement qui bouge encore — et il bouge : l'accueil est passé de 20,5 à 18,7 sur cette requête en huit jours.

### 3.5 / 3.6 — non mesurables
Fenêtre précédente à 8 jours sur 29.

### 3.7 Intentions — inchangé sur quatre runs

| Intention | Requêtes | Impressions | Part |
|---|---|---|---|
| Locale | 48 | 845 | **84,7 %** |
| Non classée | 43 | 146 | 14,6 % |
| Marque | 1 | 6 | **0,6 %** |

Quatrième run consécutif sous 1 % de marque. À noter quand même : `czir` apparaît pour la première fois comme requête, en position 6,3. C'est le premier signe que le nom commence à circuler.

### 3.8 Pages sans impression

| Page | État |
|---|---|
| `/ravalement-facade/` | Détectée, **jamais crawlée** |

Une page sur 34, et c'est la plus récente — mise en ligne le 12 octobre. Les 33 autres sont servies.

### 3.9 Mobile / desktop

Brut : desktop 65,9 %, mobile 33,6 %. Mais la mesure croisée appareil × pays du run précédent reste valable : **la France est à 51 % de mobile**, l'étranger à 2 %. Le déficit apparent vient toujours du trafic automatisé, dont la part recule.

### 3.10 Géographie — amélioration mesurée

| | Impressions | Clics | CTR | Mobile |
|---|---|---|---|---|
| France | 1 418 | 52 | 3,7 % | 51 % |
| Étranger | 294 | 3 | 1,0 % | **2 %** |

**17,2 % hors France**, contre 25,3 % au run précédent — désormais sous le seuil de 25 % du skill. Le trafic automatisé n'a pas disparu, il est dilué par la croissance du trafic réel.

### 3.11 Saisonnalité — non mesurable
36 jours contre 13 mois requis.

### 3.12 Apparences enrichies
0 ligne, conforme à la décision de ne pas baliser les avis.

### Phase 4 — Indexation

| | 11/10 | 19/10 |
|---|---|---|
| Indexées | 33 / 35 | **33 / 36** |
| Écarts canonique déclarée / retenue | 0 | **0** |
| Bloquées robots.txt | 0 | 0 |

Le dénominateur monte de 35 à 36 avec la nouvelle page. Les deux autres non-PASS restent les variantes de redirection de l'accueil, comportement attendu.

---

## 5. Annexe

Méthodes inchangées. Un ajout ce run :

- **Décomposition par tranche de position** (3.1) : impressions et clics agrégés sur les bandes 1-10, 11-20, 21-50, 51-200. C'est elle qui distingue une baisse de CTR due à une dégradation d'une baisse due à une montée dans une zone sans clic.

**CSV** : `out/inspection.csv` · **données** : `data/` · **historique** : `.gsc/history.sqlite`
