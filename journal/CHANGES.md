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

- **j19 (28/12)** — **Nouveau scénario 6 « flux acheteur 24 h », seul actif** (retest, absorption et cassure coupés ; l'ancien journal j18 est sauvegardé dans `ofj-log-old3`, statistiques remises à zéro).

  Règle : à chaque clôture 15 min, on calcule le delta des 96 dernières bougies (achats agressifs − ventes agressives) divisé par leur volume. Si ce rapport est **au moins 2 écarts-types au-dessus de sa moyenne des 30 derniers jours** et que le prix est **au-dessus de sa moyenne des 50 derniers jours** (4 800 bougies), achat. Stop 10 bougies moyennes, cible 15, sinon sortie au marché au bout de 24 h. Achat seulement. En direct, le journal relit à chaque clôture les 6 000 dernières bougies Binance Futures (`/fapi/v1/klines`, champ volume acheteur) ; le résultat net compte les frais (0,06 %/côté) **et le financement de nuit Capital.com** (≈ 0,06 % par jour sur un achat de BTC, au prorata).

  Comment il a été trouvé : nouvel historique **klines 15 min Binance Futures depuis le 01/01/2020** (245 000 bougies BTC, avec volume acheteur = delta exact, en cache IndexedDB `ofj-btc` sous `kl|BTCUSDT|15m`, idem ETH, SOL, BNB, XRP) et **métriques 5 min 2022–2026** (open interest, ratios long/short, ratio taker ; `mt|BTCUSDT`). Balayage de 14 mesures (rendements, delta 1 h/4 h/24 h, OI, ratios, volume) × 3 horizons : **une seule mesure a un effet du même signe toutes les années, le delta 24 h fort** (décile haut). Le reste, dont tout ce qui touche à l'open interest (purges de liquidations, OI + prix) et aux ratios long/short, n'a aucun effet stable.

  Résultats BTCUSDT, net de frais et d'une nuit de financement, pour 0,01 BTC (rejeu sur klines, entrée à l'ouverture suivante, stop compté en premier si stop et cible dans la même bougie) :

  | Année | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
  |---|---|---|---|---|---|---|---|
  | Trades | 18 | 16 | 9 | 30 | 30 | 25 | 26 |
  | Réussite | 44 % | 63 % | 56 % | 57 % | 47 % | 72 % | 50 % |
  | Net | +25 $ | +76 $ | +11 $ | +62 $ | +66 $ | +92 $ | +92 $ |

  Total **154 trades, 55 % de réussite, +423 $** (≈ +0,7 % par trade en moyenne, t ≈ 3). 12 semestres positifs sur 14.
  - Réglé sur 2020–2023, vérifié sur 2024–2026 jamais vus : tous les voisins (seuil 1,5/2/2,5, moyenne 30/50/75 jours, durée 12/24/48 h) sont positifs sur 2024, 2025 et 2026 dès le seuil 2.
  - Fenêtre du z-score 15/30/60 jours : positif 7 années sur 7 pour le delta 24 h (12 h et 48 h moins stables). Stops 4/6/10 bougies, cibles 8/15/sans : tous positifs chaque année. Frais doublés, entrée retardée d'1 ou 4 bougies : encore positifs chaque année.
  - Sans le filtre de moyenne 50 jours : 2026 −12 points de base par trade. Achat au hasard au-dessus de la moyenne 50 jours (même durée) : ≈ 0, donc l'avantage vient bien du flux.
  - Le miroir à la vente (delta très vendeur sous la moyenne) est faible et irrégulier : non retenu.
  - **ETHUSDT avec la même règle, sans réglage** : positif 7 années sur 7 (+97 points de base par trade). Mais les signaux ETH qui ne coïncident pas avec un signal BTC ne gagnent rien : c'est le même phénomène, pas une deuxième preuve indépendante. **SOL, BNB et XRP : mitigé ou perdant.** La règle ne vaut que pour BTC (et ETH quand BTC signale).
  - Moteur tick par tick (backtest.html, option `s6`, amorce 50 jours tirée des klines en cache) sur 15/09–25/10/2026 : mêmes 8 trades que le rejeu sur klines, −19 $ contre −25 $ (période perdante des deux côtés, attendue : 2 semestres sur 14 le sont).

  Limites : signal rare (≈ 2 par mois en moyenne, **aucun tant que le prix est sous sa moyenne 50 jours**, ce qui est le cas le 28/12 : BTC ≈ 48 600, moyenne ≈ 55 450, écart du flux 0,85) ; réussite proche de 55 %, pas plus ; l'avantage moyen a baissé depuis 2023 en points de base mais reste positif.

- **j20 (29/12)** — Correctif du scénario 6, **mêmes règles, statistiques conservées** (pas de remise à zéro : aucun trade j19 encore). (1) En direct, la bougie moyenne qui fixe le stop (10) et la cible (15) est maintenant prise sur les 14 dernières klines Binance, et non plus sur les bougies que le journal a reconstruites : après un redémarrage (le 29/12 vers 7 h à Tahiti), il n'en avait que 3. (2) Si Binance refuse la requête ou n'a pas encore publié la bougie, le journal réessaie jusqu'à 6 fois (20 s, 40 s, 60 s…) au lieu d'abandonner jusqu'à la clôture suivante. Le 29/12, la première clôture après le redémarrage n'avait pas été calculée ; la suivante l'a été (écart du flux −0,3, prix sous la moyenne 50 jours). Le backtest n'est pas modifié.

## Pistes en cours (mis à jour le 29/12, 8h heure de Tahiti)

- **En direct : j19 = scénario 6 seul.** Le journal ne prendra rien tant que BTC reste sous sa moyenne 50 jours : c'est normal, pas une panne (la ligne au-dessus des cartes affiche l'écart du flux et la position du prix par rapport à la moyenne). Le suivi doit compter les sorties à 24 h (« expiré » pour S6) comme gagnantes ou perdantes selon le net.
- **Données en cache** (IndexedDB `ofj-btc` du navigateur de l'ordi) : `kl|BTCUSDT|15m`, `kl|ETHUSDT|15m`, `kl|SOLUSDT|15m`, `kl|BNBUSDT|15m`, `kl|XRPUSDT|15m` (2020 → 27/12/2026, lignes [début, o, h, l, c, volume, volume acheteur, nb trades]) ; `mt|BTCUSDT` (métriques 5 min 2022–2026) ; aggTrades BTC mi-février → 25/12/2026. Les klines suffisent pour tout signal basé sur le delta par bougie : tester d'abord là (quelques secondes sur 7 ans), le moteur seulement ensuite.
- **Testé le 28/12, rejeté** : S5 sur 7 ans (perd 6 années sur 7) ; purge de liquidations (OI −1 à −4 % en 1 h–4 h avec forte baisse → achat, ou forte hausse → vente) ; z-scores des ratios long/short (comptes, positions, global) et du ratio taker ; variation d'OI ; delta 1 h et 4 h ; vente sur flux vendeur 24 h.
- **Testé aussi le 28/12 sur S6 (klines 2020–2026, financement compris)** :
  - sorties : 24 h fixes (réglage retenu) 154 trades, 54 %, +65 points de base par trade, positif chaque année ; 48 h : +73 pb mais 51 % et 2022 négatif ; sortie quand le flux retombe sous 0 ou −1 écart-type (max 48–72 h) : +81 à +90 pb mais réussite 46–53 % et une année faible : **on garde 24 h** (meilleure réussite, chaque année positive) ;
  - filtres de contexte sur les trades S6 (OI 24 h en hausse/baisse, hausse de prix 24 h forte/faible, ratios long/short, séance US) : aucun ne relève la réussite chaque année ; « OI en baisse » (rachats de vendeurs) 61 % sur 54 trades mais 50 % en 2026 : à revoir avec plus de trades ;
  - vente miroir (flux vendeur 24 h ≥ 2 écarts-types, prix sous la moyenne 50 ou 75 jours, financement de nuit encaissé) : 6 années sur 7 positives à 24–48 h, mais réussite 47–50 %, 2023 négatif, et seuil 2,5 pire que 2 (pas de progression régulière) : trop fragile, non retenue ;
  - **financement Binance (fundingRate, 2020–2026, en cache `fr|BTCUSDT`)** : achat quand la moyenne 3 jours du financement est négative, sortie à 1 ou 3 jours, avec ou sans filtre de tendance : positif 2020–2024 mais **perdant en 2025 et/ou 2026 dans toutes les variantes**. Rejeté.
- **Testé le 29/12 (klines BTC 2020–2026, financement Capital.com compris, rejeu S6 retrouvé : 154 trades, 54 %, +433 $)** — aucun signal pour les marchés sous leur moyenne 50 jours ne tient :
  - achat sur capitulation (flux vendeur 24 h ≤ −2 écarts-types) sous la moyenne : −325 $ à −516 $, perdant 6 à 7 années sur 7 ; au-dessus de la moyenne : ≈ 0 ;
  - vente quand le flux est acheteur sous la moyenne (rebond qui échoue) : −222 $ à +75 $, 4 à 5 années négatives ;
  - S6 sous la moyenne 50 jours mais au-dessus d'une moyenne 5, 10 ou 20 jours, ou seuil 2,5–3 : tous négatifs, 2026 le pire (−72 à −125 $) ;
  - vente miroir revue (moyenne 30/50/75 jours, seuil 1,5/2/2,5) : 46–50 % de réussite et **le résultat baisse quand le seuil monte** : c'est un effet de tendance, pas de flux. Toujours rejetée ;
  - divergence flux/prix (écart du flux − écart du rendement 24 h ≥ 2 à 3) : 57–69 % de réussite et positif 2020–2025, mais **2026 perd dans presque toutes les variantes** et sous la moyenne 50 jours rien ne reste : même phénomène que S6, pas un signal pour la baisse ;
  - fenêtres de flux 12 h, 3 jours, 7 jours : seul « flux acheteur + prix au-dessus de la moyenne » est régulier (12 h : 295 trades, 51 %, +32 pb, 6 années sur 7 ; 3 jours : 72 trades, 63 %, +163 pb, 5 sur 7), ce qui confirme S6 sans le dépasser ;
  - taille moyenne des trades sur 24 h (volume ÷ nombre de trades, z-score 30 jours) : sous la moyenne 50 jours, aucun réglage régulier. En filtre de S6, « taille ≥ 1 écart-type » donne 56 trades, 61 %, +89 pb, positif 7 années sur 7, **mais** « taille < 0 » fait mieux que « taille ≥ 0 » : pas de progression régulière, non retenu (à revoir s'il se confirme) ;
  - taille de position selon la force de S6 : pas de lien régulier entre l'écart du flux (2 → 3+) et le gain ; on garde une taille fixe.
- **Coûts Capital.com vérifiés (29/12, page BTC/USD)** : spread 50 $ (≈ 0,10 % aller-retour à 48 000 $, donc 0,05–0,06 %/côté comme supposé), financement de nuit −0,0616 % par jour à l'achat, +0,0137 % à la vente.
- **À tester ensuite** :
  1. compléter S6 : réexaminer les filtres « OI en baisse » et « taille moyenne des trades ≥ 1 » quand il y aura plus de recul ;
  2. un deuxième signal pour les marchés sous leur moyenne 50 jours (le journal est à l'arrêt en tendance baissière) : par exemple flux vendeur 24 h + prix sous la moyenne en vente, déjà faible ; chercher autre chose (financement Binance extrême, `fundingRate` mensuel dans data.binance.vision) ;
  3. ~~spread Capital.com~~ (fait le 29/12) ; reste à voir s'il s'élargit la nuit ou le week-end ;
  4. confirmer en direct : il faudra des mois pour avoir 30 trades S6 ; juger sur le backtest d'abord, le direct ensuite.

## Suivi quotidien

- **28/12 (18h57 heure de Tahiti, 27/12)** — Le journal tourne (état sauvegardé il y a moins d'une minute, prix 48 336). Depuis j18 : **10 trades, tous en retest, 2 gagnants (20 %), −19,8 $ net de frais pour 0,01 BTC** (−13,8 $ brut, ~5,9 $ de frais). 8 trades sur 10 sont des ventes. Rejeu sur les chemins suivis : stop ×1 / ×1,5 / ×2 et cible ×0,5 / ×1 / ×1,5 ; tout est négatif, le moins mauvais est cible ×0,5 avec stop ×1,5 (6 gagnants, −3,1 $). Moins de 20 trades et j18 déjà perdant en backtest : **aucun changement**.
