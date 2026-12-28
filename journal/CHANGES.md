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
  Avec le vrai moteur (tick par tick, bougie moyenne sur 14 bougies) sur la même période : 24 h 3/6 +35 $ (201 trades, 38 %) · 24 h 3/7 +144 $ (190) · 12 h 3/6 +92 $ (299) · 16 h 3/6 +97 $ (262) · 24 h 3,5/6 +66 $ · 24 h 2,5/6 −87 $. Octobre perd dans toutes les variantes.
  **Vérification sur 2026 jamais vu (rejeu sur bougies, règle figée 24 h, 3/6, sortie à 24 h)** : 15/02–31/03 **−58 $** (42 trades, 38 %) ; 01/04–26/06 **−75 $** (79 trades, 35 %, avril et mai négatifs). Voisins 12–16 h : de −75 $ à +27 $. La cassure sans CVD fait +26 $ et +33 $ sur ces périodes : la confirmation CVD n'apporte plus rien. Filtre de volatilité (bougie moyenne ≥ 1,5 × sa moyenne sur 30 jours) : +209 $ sur juillet–décembre mais −1 $ sur mai–juin. **S5 est rejeté** ; le code reste dans le moteur, inactif (`s5`), pour de futurs tests.

## Pistes en cours (mis à jour le 27/12, 12h20 heure de Tahiti)

- **Bilan du 27/12** : aucune stratégie testée n'est gagnante sur la plupart des périodes. j18 perd sur 26 semaines (−655 $ pour 0,01 BTC). S5 (cassure 24 h + CVD), la seule piste positive les 6 mois de juillet à décembre, perd sur février–juin 2026. Le journal en direct reste en j18 (8 trades le 27/12, 2 gagnants, −11,5 $), comme mesure.
- **Données en cache** (IndexedDB `ofj-btc`, rejeu très rapide) : BTCUSDT jour par jour de mi-février au 25/12/2026 ; bougies 15 min avec order flow : `bars|BAR` (27/06–25/12), `bars|BAR2` (15/02–31/03), `bars|BAR3` (01/04–15/05), `bars|BAR4` (16/05–26/06), et `bars|BAR1` (01/01–14/02) si son téléchargement s'est terminé. Méthode efficace : tester d'abord sur ces bougies (quelques secondes), puis seulement avec le vrai moteur.
- **Familles déjà écartées** (pas de dérive au-delà des frais) : retest de zone (avec ou contre CVD), cassure de zone, absorption, divergence CVD, déséquilibres empilés, POC, tendance du CVD sur 24 h ; 30 min et 1 h ; filtres séance, tendance 4 h/16 h, range, volatilité.
- **Testé aussi le 27/12, rejeté** :
  - impulsion de delta > 3 × la moyenne, bougie dans le même sens, tenue 24 h : +218 $ sur juillet–décembre, mais +5 $ sur 15/02–31/03 et −98 $ sur avril–juin ; très sensible à la durée (12 h : −520 $) ;
  - cassures de 2, 3 et 5 jours, avec ou sans CVD, sorties 4/8, 6/12 ou au temps (3 jours) : aucune variante positive sur les trois périodes (souvent moins de 30 trades par période).
- **À tester ensuite** :
  1. un autre marché (ETHUSDT, SOLUSDT) avec les mêmes bougies d'order flow, pour voir si une famille marche ailleurs ;
  2. des signaux qui ne viennent pas seulement des bougies : déséquilibre du carnet ou liquidations (non disponibles dans data.binance.vision aggTrades ; à chercher : bookTicker, metrics/openInterest dans data.binance.vision) ;
  3. réduire le coût : les frais de 0,12 % aller-retour mangent tout avantage de moins de ~65 $ par BTC ; vérifier le vrai coût sur Capital.com (spread selon l'heure) ;
  4. le journal en direct reste en j18 tant qu'aucune règle ne gagne sur la plupart des périodes.

## Suivi quotidien

- **28/12 (18h57 heure de Tahiti, 27/12)** — Le journal tourne (état sauvegardé il y a moins d'une minute, prix 48 336). Depuis j18 : **10 trades, tous en retest, 2 gagnants (20 %), −19,8 $ net de frais pour 0,01 BTC** (−13,8 $ brut, ~5,9 $ de frais). 8 trades sur 10 sont des ventes. Rejeu sur les chemins suivis : stop ×1 / ×1,5 / ×2 et cible ×0,5 / ×1 / ×1,5 ; tout est négatif, le moins mauvais est cible ×0,5 avec stop ×1,5 (6 gagnants, −3,1 $). Moins de 20 trades et j18 déjà perdant en backtest : **aucun changement**.
