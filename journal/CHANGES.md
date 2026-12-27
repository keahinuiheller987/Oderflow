# Journal des scénarios — historique des réglages

Chaque changement de règle remet les statistiques à zéro (l'ancien journal est sauvegardé dans le navigateur).

- **j12 (24/12)** — Stop sous la zone avec marge d'une demi-bougie moyenne, rattrapage automatique quand le flux se fige.
- **j13 (25/12)** — L'état (bougies, zones, tests en cours) survit à un rechargement.
- **j15 (25/12)** — Stop : marge d'une bougie moyenne ; filtre frais : la cible nette doit couvrir 70 % de la perte nette ; un trade par bougie et par sens. Raison : sur 8 trades suivis, la direction était bonne mais le stop sautait de peu.
- **j16 (26/12)** — Une seule position à la fois (la nuit du 25 au 26, 4 achats empilés sur la même idée).
- **j17 (26/12)** — Page `backtest.html` : rejoue l'historique réel des trades Binance Futures (data.binance.vision) dans le moteur du journal, plusieurs réglages en parallèle, sans toucher au vrai journal.
- **j18 (26/12)** — Seul le **retest** est pris, et seulement **contre la pente du CVD** des 6 dernières bougies (le prix revient vers la zone pendant un repli). Cassure et rebond sur absorption désactivés.

  Backtest 15 min, frais 0,06 % par côté, net pour 0,01 BTC (semaines du 4–10, 11–17 et 18–24 déc., ~16 millions de trades Binance par semaine) :

  | Réglage | 4–10 déc. | 11–17 déc. | 18–24 déc. |
  |---|---|---|---|
  | Règles j16 (3 scénarios) | −60 $ | −51 $ | −9 $ |
  | Contre CVD, 3 scénarios | −37 $ | −0,5 $ | +8 $ |
  | Sans cassure, contre CVD | −40 $ | +4 $ | +16 $ |
  | **Retest seul, contre CVD** | **+4 $** (34 trades) | **+29 $** (41) | **−6 $** (46) |

  La cassure perd chaque semaine ; l'absorption perd 2 semaines sur 3 ; les trades dans le sens du CVD perdent chaque semaine. L'avantage restant est faible (~+0,2 $ par trade en 0,01 BTC) : à confirmer en direct et sur plus d'historique.

- **Backtest (27/12)** — `backtest.html` garde en cache (IndexedDB `ofj-btc`, jamais la base du journal) chaque journée téléchargée, regroupée par seconde, sens et niveau de 1 $ (≈ 4 fois moins de paquets, résultats quasi identiques : semaine du 28/11 au 04/12, 43 trades et −4,4 $ contre 43 trades et −5,3 $ en brut). Nouveaux paramètres : `start=AAAA-MM-JJ` (dates fixes), `tag` (résultats séparés par onglet : `ofj-bt-<tag>` et trades détaillés dans IndexedDB `res|<tag>`), `cfgk` (réglages lus dans `localStorage['ofj-btcfg-<nom>']`), `sym`. Options moteur réservées au backtest : `sess`, `dsMode`, `be`/`beOff`, `exp`, `rrMax`, `tgtCap`, `s4` (divergence CVD + absorption), unités `30m` et `1h`. Le journal en direct n'est pas modifié (VER reste j18).

  **Bilan j18 sur 10 semaines (17/10 → 25/12, 0,01 BTC, frais 0,06 %/côté)** : ~394 trades, ~43 % de réussite, **−177 $** au total. Semaines : 17/10 −27 · 24/10 −15 · 31/10 −44 · 07/11 −50 · 14/11 +16 · 21/11 −50 · 28/11 −4 · 05/12 −24 · 12/12 +26 · 19/12 −4. Sur 14/11→25/12 le brut est légèrement positif (+122 $) mais les frais (162 $) l'effacent ; en octobre le brut est nul et la dérive après l'entrée est contre le trade (marché en tendance). **L'avantage de j18 ne tient pas** ; en direct : 1 gagnant sur 6 (27/12).

  Idées testées, aucune ne tient sur les semaines jamais vues :
  - stop ramené à l'entrée à mi-cible : réussite divisée par deux, pire chaque semaine ;
  - tendance 4 h dans le sens du trade : perd chaque semaine ; à contre-tendance 4 h : mieux 3 semaines sur 6, pas fiable ;
  - filtre de range (minRange 3) : sans effet ; stop 1,5 bougie / filtre 1,0 : mitigés ;
  - cible maximale (rrMax 1,5, réglée sur 12–25/12) : perd sur 14/11–11/12 (−65 $ contre −63 $) ;
  - « contre la tendance 4 h + séances US/nuit » (positif 6 semaines sur 6 sur 14/11–25/12, +112 $ sur 86 trades en tri a posteriori) : **échoue sur les 4 semaines d'octobre–novembre jamais vues** (−42 $ sur 56 trades) ;
  - unités 30 min et 1 h (j18 et 3 scénarios) : toutes perdantes sur 10 semaines ;
  - scénario 4 (divergence CVD + absorption) : 4 signaux en 2 semaines, trop rare tel quel ;
  - ETHUSDT (12–25/12) : j18 et variantes légèrement perdants aussi ;
  - retest sans filtre CVD : le sens du CVD qui marche s'inverse selon la période (octobre : « avec » −4 $, « contre » −97 $ ; 28/11–25/12 : « avec » −74 $, « contre » +17 $) ;
  - **amplitude de la tendance 16 h entre 4 et 8 bougies moyennes** (`tMin`/`tMax`, repérée a posteriori sur 17/10–25/12) : en vrai moteur 17/10–25/12 −2 $ (161 trades) ; 22/08–16/10 −29 $ (101 trades, 3 blocs de 2 semaines sur 4 positifs) ; **27/06–21/08 −124 $ (107 trades, 4 blocs sur 4 négatifs)**. Rejeté.

  **Bilan j18 sur 26 semaines (27/06 → 25/12)** : ~960 trades, ~38 % de réussite, environ **−655 $ pour 0,01 BTC** (−0,7 $ par trade). Été (27/06–21/08) −285 $, 22/08–16/10 −193 $, 17/10–25/12 −177 $. Aucune variante testée n'est gagnante sur la plupart des périodes : **rien n'a été mis en direct** (le journal reste en j18, qui sert désormais de mesure, pas de stratégie validée).

- **Recherche élargie (27/12, suite)** — export de toutes les bougies 15 min (option `bars`, IndexedDB `bars|<tag>`) avec delta, CVD, déséquilibres empilés, absorptions et position du POC, puis test rapide de ~14 familles de signaux × 6 sorties (entrée à l'ouverture suivante, stop/cible en bougies moyennes, sortie au temps). Les signaux du moteur actuel (S1, S2, S3, S4, dans le sens du CVD ou contre) n'ont aucune dérive qui dépasse les frais, à 4, 16 ou 48 bougies.

  **Une piste ressort : S5 « cassure 24 h confirmée par le CVD »** — le prix casse le plus haut (plus bas) des 96 dernières bougies **et** le CVD fait lui aussi un nouveau plus haut (plus bas) sur 96 bougies ; stop 3 bougies moyennes, cible 6, sortie au bout de 24 h. Sur 27/06–25/12, rejeu sur bougies : 160 trades, 47 %, +246 $ pour 0,01 BTC, positif les 6 mois, à l'achat comme à la vente, encore positif avec des frais doublés. La cassure du prix **sans** la condition CVD fait −2 $ à +72 $ : la confirmation par le flux d'ordres apporte l'avantage. Voisins (12 à 24 h, stop 2,5 à 3,5, cible 5 à 7) : 16 sur 18 positifs.
  Avec le vrai moteur (tick par tick, bougie moyenne sur 14 bougies) sur la même période : 24 h 3/6 +35 $ (201 trades, 38 %) · 24 h 3/7 +144 $ (190) · 12 h 3/6 +92 $ (299) · 16 h 3/6 +97 $ (262) · 24 h 3,5/6 +66 $ · 24 h 2,5/6 −87 $. Octobre perd dans toutes les variantes. **En cours de vérification sur janvier–juin 2026 (jamais vu).**

## Pistes en cours (mis à jour le 27/12, 10h heure de Tahiti)

- **Données** : 182 journées BTCUSDT (27/06 → 25/12) et 14 journées ETHUSDT (12–25/12) sont en cache dans le navigateur (IndexedDB `ofj-btc`) : un rejeu de 2 semaines prend 2 à 5 minutes, sans téléchargement. Réglages enregistrés : `localStorage['ofj-btcfg-B'…'H']`.
- **Constat** : le retest des zones (HVN, POC nu, déséquilibres) ne prédit pas la suite du prix sur 15 min. Le brut est proche de zéro (positif en novembre–décembre, négatif l'été et en octobre) et les frais (≈ 0,65 $ par trade pour 0,01 BTC) le rendent perdant. Les filtres de contexte trouvés a posteriori ne tiennent pas sur les périodes jamais vues.
- **À tester ensuite** (chaque idée : réglée sur 17/10–25/12, vérifiée sur 27/06–16/10) :
  1. entrée à cours limité sur la zone (au lieu de la clôture de confirmation) : meilleur prix, moins de frais de spread ;
  2. sortie au temps (fermer après N bougies) au lieu d'une cible de zone, vu que la dérive après l'entrée est faible ;
  3. scénarios de continuation (suivi de tendance) en marché directionnel, puisque le sens qui marche s'inverse selon le régime ; mesurer le régime sur 1 à 3 jours (rendement / somme des amplitudes) ;
  4. scénario 4 assoupli (`s4ab:false` ou `s4z:false`) pour avoir assez de signaux ;
  5. unités plus longues avec cibles plus grandes (4 h) pour diluer les frais ;
  6. vérifier en direct : le journal j18 continue de compter, comparer chaque semaine au backtest de la même semaine (écart moteur direct / rejeu).
