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
