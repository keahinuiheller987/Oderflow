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
  - scénario 4 (divergence CVD + absorption) : 4 signaux en 2 semaines, trop rare tel quel.

## Pistes en cours (mis à jour le 26/12, 16h20 heure de Tahiti)

- **Voisins de j18** (cfg : j18 ; kAtr 0,7 ; kAtr 1,5 ; kRR 1,0 ; kRR 0,5), net pour 0,01 BTC :
  - semaine du 27/11 au 03/12 (from=21) : j18 −5 $ (43 trades) · stop 0,7 −31 $ · stop 1,5 +5 $ · filtre 1,0 +21 $ (34 trades) · filtre 0,5 −11 $.
  - semaines from=0, 7 et 14 : lancées mais interrompues (ordinateur éteint) → **à relancer**.
  - Premières indications : un stop serré coûte cher ; stop plus large et filtre plus strict à confirmer sur les autres semaines.
- **Nouveaux filtres ajoutés au moteur, pas encore testés** :
  - `htf` (nombre de bougies, par ex. 16 = 4 h) + `htfMode` 'avec' | 'contre' : tendance de fond ;
  - `minRange` (par ex. 3) : pas de trade si l'amplitude des 16 dernières bougies est inférieure à minRange × bougie moyenne (marché en range).
- **Idée vue dans une vidéo (26/12)** : divergence prix / CVD (le prix fait un plus haut, le CVD baisse) + grosse absorption sur une zone d'offre ou de demande → entrée contre le mouvement, stop au-delà de l'absorption, cible sur la zone opposée. À coder comme nouveau scénario (S4) en mode backtest et à tester sur plusieurs semaines.
- **Idées suivantes** : sorties partielles ou stop remonté au point d'entrée ; filtre de séance ; tester d'autres paires (ETHUSDT) ; plus d'historique (plusieurs mois) pour confirmer l'avantage du retest contre le CVD.
