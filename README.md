# Le minage Bitcoin : modele economique et strategies (avec simulation de rentabilite)

## Introduction
Le minage est une activite economique: un mineur investit dans du materiel (CAPEX), paie des couts fixes (surtout electricite), puis espere recuperer son investissement grace aux revenus en BTC.

Dans cet expose, on se met a la place d'un mineur pour repondre a la question:
**"Est-ce rentable de miner aujourd'hui?"**

Nous utilisons un modele simple mais chiffre avec des donnees reelles.

## 1) Comment se forme le revenu d'un mineur ?
Le revenu depend de la part de hashrate possedee par le mineur:

`Part de hashrate = Hashrate_mineur / Hashrate_reseau`

Le BTC gagne par jour est:

`BTC/jour = Part de hashrate x (Subventions blocs/jour + Frais on-chain/jour)`

Puis:

`CA/jour (USD) = BTC/jour x Prix_BTC`

## 2) Comment se forme le cout ?
Le cout principal est l'electricite:

`Cout elec/jour = Puissance(kW) x 24 x Prix_kWh`

Rentabilite journaliere:

`Profit/jour = CA/jour - Cout elec/jour - autres couts (maintenance, local, cooling, assurance, pannes...)`

Retour sur investissement:

`ROI (jours) = CAPEX / Profit_jour` (si `Profit_jour > 0`)

## 3) Cas pratique reel (donnees datees du 16-17 mars 2026)
Hypotheses reseau:
- Prix BTC: **74 859,5 USD** (17 mars 2026)
- Hashrate reseau: **901 260 644 TH/s** (16 mars 2026)
- Frais on-chain: **2,54 BTC/jour** (16 mars 2026)
- Subvention blocs: **450 BTC/jour** (3,125 BTC x ~144 blocs/jour)
- Total recompenses: **452,54 BTC/jour**

Hypotheses materiel (machine type):
- ASIC: classe **Antminer S21** (ordre de grandeur: 200 TH/s, ~3,5 kW)
- CAPEX exemple: **4 000 USD** (machine seule, hors logistique)

Calcul:
- Part de hashrate = `200 / 901 260 644 = 2,22e-7`
- BTC/jour = `2,22e-7 x 452,54 = 0,0001004 BTC/jour`
- CA/jour = `0,0001004 x 74 859,5 = 7,52 USD/jour`

Electricite:
- Conso/jour = `3,5 x 24 = 84 kWh`
- **Seuil de rentabilite elec** (sans autres couts) = `7,52 / 84 = 0,0895 USD/kWh`

Interpretation:
- Si le kWh est **< 0,0895 USD**, le mineur peut etre positif (avant autres couts).
- Si le kWh est **> 0,0895 USD**, il est deja negatif avec la seule electricite.

## 4) Logique de decision d'un mineur
Un mineur doit arbitrer 5 blocs de risque:
- **Hardware**: prix d'achat, obsolescence, pannes, rendement energetique (J/TH).
- **Electricite**: prix du kWh, stabilite du contrat, interruptions reseau.
- **Marche BTC**: volatilite du prix, fees variables, cycles.
- **Reseau Bitcoin**: hausse de difficulte/hashrate global = moins de BTC par machine.
- **Geopolitique/reglementaire**: fiscalite, legalite, securite de l'approvisionnement energie.

## 5) Deux cas concrets: un rentable et un non rentable
On garde exactement les memes donnees reseau et la meme machine (200 TH/s, 3,5 kW, CA brut ~7,52 USD/jour), et on ne change que le prix de l'electricite.

### Cas 1 - Rentable (electricite tres competitive)
Ici, on imagine un mineur industriel avec un contrat energie stable et peu cher. Son avantage principal n'est pas seulement la machine, c'est surtout le prix du kWh.

- Prix elec: **0,05 USD/kWh**
- Cout elec/jour: `84 x 0,05 = 4,20 USD/jour`
- Profit brut/jour: `7,52 - 4,20 = 3,32 USD/jour`
- ROI theorique (CAPEX 4 000 USD): `4 000 / 3,32 = 1 206 jours` (~3,3 ans)

- Ce cas est positif, mais la marge est fine: seulement **3,32 USD/jour**.
- Sur 1 mois, cela fait environ **99,6 USD** de marge brute.
- Le ROI est long (~3,3 ans), donc le mineur est expose aux changements du marche pendant longtemps.
- Si le prix BTC baisse ou si la difficulte monte, ce cas peut vite devenir limite.

En clair: **rentable sur le papier**, mais ce n'est pas de l'argent facile. Il faut tenir dans la duree et absorber les variations du marche.

### Cas 2 - Non rentable (profil particulier classique)
Ici, on prend un particulier qui achete une bonne machine mais paie l'electricite au tarif domestique.

- Prix elec: **0,20 USD/kWh**
- Cout elec/jour: `84 x 0,20 = 16,80 USD/jour`
- Profit brut/jour: `7,52 - 16,80 = -9,28 USD/jour`
- ROI: **impossible** (perte quotidienne)

- Chaque jour, le mineur perd environ **9,28 USD** avant meme de compter les autres frais.
- Sur 1 mois, cela represente environ **-278 USD**.
- Plus il mine longtemps, plus il creuse sa perte.
- Meme un BTC en hausse ne sauve pas forcement le modele si l'electricite reste trop chere.

En clair: **non rentable structurellement**. Le probleme principal ici, c'est le prix de l'electricite.

### Pourquoi ces deux cas sont utiles pour l'expose
- Ils montrent que la question n'est pas "est-ce que miner marche ?", mais "dans quelles conditions miner devient rentable ?"
- Ils permettent de montrer la logique demandee par le prof: raisonner comme un decideur (cout, risque, horizon de retour).
- Ils donnent un message simple a la classe: **la meme machine peut etre rentable ou non selon l'environnement economique**.

## 6) Exemple compare "particulier vs industriel"
Reference Eurostat:
- Prix moyen menage UE S1 2025: **28,72 EUR / 100 kWh** soit **0,2872 EUR/kWh**.

Avec 84 kWh/jour:
- Cout elec menage UE = `84 x 0,2872 = 24,12 EUR/jour`
- CA brut exemple machine = ~`7,52 USD/jour`

Meme sans ajouter maintenance/amortissement, ce profil est deja fortement negatif.
Conclusion economique: le minage "particulier domicile" est generalement difficile a rentabiliser, alors que les fermes industrielles jouent sur le prix energie, l'echelle et la gestion risque.

## 7) Conclusion
Le minage n'est pas "automatiquement rentable". C'est une decision d'investissement sous incertitude.

Les variables decisives:
- prix BTC
- difficulte/hashrate reseau
- prix de l'electricite
- efficacite du materiel
- environnement geopolitique/reglementaire

Le vrai metier du mineur est moins "faire tourner une machine" que **gerer un modele de marge avec des risques multiples**.

## Sources
- Cambridge Centre for Alternative Finance (CBECI - methode cout de production / parametres): https://ccaf.io/cbnsi/cbeci/mining_map/mining_data
- Eurostat (prix electricite menages UE, S1 2025): https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20251029-2
- Blockchain.com Charts (prix BTC, hashrate, revenus/frais mineurs): https://www.blockchain.com/explorer/charts
- API Blockchain.com utilisee pour les valeurs du 16-17 mars 2026:
  - https://api.blockchain.info/charts/market-price?timespan=7days&format=json
  - https://api.blockchain.info/charts/hash-rate?timespan=7days&format=json
  - https://api.blockchain.info/charts/transaction-fees?timespan=7days&format=json
  - https://api.blockchain.info/charts/miners-revenue?timespan=7days&format=json
- Bitmain (documentation support Antminer): https://support.bitmain.com/
