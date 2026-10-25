# Audit Search Console — czir62.fr
**25 octobre 2026** · propriété Domaine `sc-domain:czir62.fr` · 42 jours de données
*Run n°5 — ouvre par le diff, et corrige une lecture du run précédent*

---

## 1. Le diff

| Métrique | 19/10 | 25/10 | |
|---|---|---|---|
| Clics (28 j) | 55 | **40** | **−27 %** |
| Impressions (28 j) | 1 712 | 1 760 | +3 % |
| Position moyenne | 26,6 | **30,3** | **+3,7** |
| CTR | 3,21 % | **2,27 %** | −0,94 pt |
| Requêtes distinctes | 93 | **102** | +10 % |
| Impressions apex http | 264 | **61** | −77 % |
| Impressions hors France | 17,2 % | **25,0 %** | +7,8 pts |

### Une part de cette baisse est un artefact de mesure

L'apex en HTTP perd **203 impressions** dans la fenêtre glissante. Elles étaient en **position 5,0** — c'était l'URL servie dans le pack local, le meilleur contributeur du site à la moyenne pondérée. Son retrait dégrade mécaniquement la position moyenne sans qu'aucun classement n'ait bougé.

Le même effet pèse sur les clics : l'apex passe de 7 à 2, soit un tiers de la baisse totale.

**Cet effet s'épuise de lui-même** : il reste 61 impressions à sortir, l'artefact sera clos sous une semaine.

### Mais une part est réelle, et je l'ai mal lue au run précédent

La série hebdomadaire **France seule**, qui élimine à la fois l'apex et le trafic automatisé :

| Semaine | Impressions | Clics | Position | CTR |
|---|---|---|---|---|
| 14/09 | 216 | **18** | 23,7 | **8,33 %** |
| 21/09 | 276 | 12 | 19,2 | 4,35 % |
| 28/09 | 357 | 14 | 23,2 | 3,92 % |
| 05/10 | 395 | 9 | 20,7 | 2,28 % |
| 12/10 | 351 | **7** | 24,1 | 1,99 % |

*(la semaine du 19/10 est incomplète — 4 jours dont 3 non finalisés — et n'est pas retenue)*

Trois constats que ce tableau impose :

1. **Les clics baissent depuis six semaines** — 18, puis 12, 14, 9, 7. Ce n'est pas du bruit, c'est une pente.
2. **La position France n'a jamais progressé** : 23,7 → 19,2 → 23,2 → 20,7 → 24,1. C'est une oscillation autour de 22, pas une montée.
3. Les impressions ont crû jusqu'au 5 octobre puis plafonné.

**Correction du run n°4.** J'écrivais alors que « le site monte » et que la baisse de CTR était mécanique, due à une montée dans la bande 21-50. L'amélioration de position que je constatais venait en partie de l'apex encore présent dans la fenêtre. Sur la France seule, la position n'a pas progressé. La lecture était fausse.

### L'explication la plus probable de la pente

La semaine du 14/09 affiche **18 clics à 8,33 % de CTR**. C'est la semaine de la mise en ligne, celle où le lien a circulé sur WhatsApp. Un CTR de 8 % à la position 24 n'est pas un comportement de recherche froide : ce sont des gens qui cherchaient *ce* site.

Ce qui reste depuis est du trafic de recherche réel, à environ **1 clic par jour** — ce qui correspond à un domaine de six semaines en position 25 sur son terme de tête.

Autrement dit : il n'y a probablement pas de perte, mais la disparition d'un effet de lancement qui ne se reproduira pas. **Cette hypothèse n'est pas démontrable** avec 90 % de clics anonymisés — elle est cohérente avec les données, rien de plus.

---

## 2. Fiabilité

| | |
|---|---|
| Période | 11 septembre → 22 octobre 2026 (**42 jours**) |
| Fenêtre 28 j | 24/09 → 22/10 — 29 jours réels sur 29 |
| Fenêtre précédente | 27/08 → 24/09 — **14 jours réels sur 29** |
| Part anonymisée — clics | **90,0 %** *(96,4 % au run précédent)* |
| `seuil_impressions` | **30** → 6 requêtes |

⚠️ La comparaison période sur période **reste invalide** : 14 jours réels contre 29. C'est pourquoi la série hebdomadaire France ci-dessus remplace l'analyse 3.5 — elle compare des semaines complètes entre elles, pas une fenêtre pleine à une fenêtre partielle.

**Non mesurable :** régression 90 j, pages en perte au sens du skill, requêtes gagnées/perdues, courbe de CTR, saisonnalité.
**Non mesuré :** volet IA générative.

---

## 3. Actions

| # | Action | Preuve | Effort |
|---|---|---|---|
| 1 | **Ne pas réagir à la baisse de ce run** | Un tiers vient de l'apex qui sort de la fenêtre ; le reste est cohérent avec la fin d'un effet de lancement | — |
| 2 | Redemander l'indexation de `/ravalement-facade/` | État passé de « Détectée » à « Google ne reconnaît pas cette URL ». Page vérifiée côté site : 200, au sitemap, 5 liens internes, canonical correcte, aucune balise robots | S |
| 3 | Attendre le 10 novembre | Première fenêtre de comparaison valide. Deux semaines. | — |

---

## 4. Détail par analyse

### 3.1 Tendance
Traitée en tête de rapport. La signature du skill la plus proche est « impressions stables, position en baisse », mais la décomposition montre que la position se dégrade par retrait du meilleur contributeur, pas par perte de classement.

### 3.2 Quick wins — deux désormais

| Requête | Impressions | Position |
|---|---|---|
| couverture batiment | 30 | **6,3** |
| couvreur | 31 | **7,6** |

Deux contre une au run précédent. Le calcul `impressions × (ctr_cible − ctr_actuel)` reste impossible : 90 % des clics sont anonymisés, la courbe de CTR ne peut pas se construire.

### 3.3 Courbe de CTR — non mesurable
90 % des clics anonymisés.

### 3.4 Cannibalisation
`couvreur bethune` : 431 impressions, position 27,2. Le motif accueil-contre-pages-dédiées est inchangé depuis trois runs. **Toujours aucune restructuration** tant que la fenêtre de comparaison n'est pas valide.

### 3.5 Pages en perte — remplacée
`page_28_prev` ne couvre que 14 jours réels : tout écart y est un artefact de durée. La série hebdomadaire France de la section 1 remplit ce rôle correctement.

### 3.6 Requêtes gagnées / perdues — non mesurable
Même cause.

### 3.7 Intentions
Stable. Part de marque toujours sous 1 %, part locale au-dessus de 80 %. Cinquième run consécutif.

### 3.8 Pages sans impression
`/ravalement-facade/` — la seule, et elle n'est pas encore connue de Google.

### 3.9 Mobile / desktop
Inchangé, et la conclusion du run n°3 tient : le déficit apparent vient du trafic automatisé, à 98 % desktop.

### 3.10 Géographie — ça repart à la hausse
**25,0 % hors France**, contre 17,2 % au run précédent. Retour au niveau du run n°3. Ces impressions gonflent le dénominateur du CTR sans aucun clic : elles expliquent une partie de la chute du CTR global, et c'est la raison pour laquelle toute l'analyse de tendance de ce rapport est faite **France seule**.

### 3.11 Saisonnalité — non mesurable
42 jours contre 13 mois.

### 3.12 Apparences enrichies
0 ligne.

### Phase 4 — Indexation

| | 19/10 | 25/10 |
|---|---|---|
| Indexées | 33 / 36 | **33 / 35** |
| Écarts canonique | 0 | **0** |

`/ravalement-facade/` régresse de « Détectée, actuellement non indexée » à « Google ne reconnaît pas cette URL ». Contrôles côté site, tous passés : HTTP 200, présente au sitemap, 5 liens internes depuis l'accueil, canonical auto-référente, aucune balise robots. **Il n'y a rien à corriger sur le site** — l'état est du côté de Google.

---

## 5. Annexe

Deux ajouts méthodologiques dans ce run :

- **Neutralisation de l'apex** : la position pondérée est recalculée en excluant `http://czir62.fr/`, dont les impressions historiques en position 5 sortent progressivement de la fenêtre glissante et dégradent la moyenne sans perte de classement.
- **Série hebdomadaire France seule** : filtre `country = fra`, agrégation par semaine ISO, semaines incomplètes écartées. Elle remplace l'analyse 3.5 tant que la fenêtre de comparaison du skill n'est pas valide, et c'est la seule série de ce rapport où une tendance peut être lue.

**CSV** : `out/inspection.csv` · **données** : `data/` · **historique** : `.gsc/history.sqlite`
