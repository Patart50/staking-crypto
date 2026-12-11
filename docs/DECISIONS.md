# Journal des décisions — staking-crypto

Chaque décision est numérotée et ne se réécrit pas : on en ajoute une nouvelle qui remplace l'ancienne. Statut : ✅ actée · ⚠️ à valider · 🔁 remplacée. Dans les échanges entre projets, préfixer : « staking D-003 ».

## D-001 ✅ Nom, dépôt, licence, simulateur et non suivi
`staking-crypto`, dépôt `Patart50/staking-crypto`, AGPL-3.0 (le fichier GPL-3.0 proposé par GitHub a été remplacé). Nom choisi le 16 nov. 2026 : « staking » est le mot employé tel quel par le public français ; `rendement-crypto`, plus large (lending, farming), a été écarté pour la clarté.
L'outil est un **simulateur** : il projette un rendement à partir de paramètres saisis. Le « suivi du staking en navigateur » envisagé dans le programme (positions et rewards réellement reçus) reste hors périmètre v1.0 ; il pourra devenir une évolution de ce dépôt plutôt qu'un outil de plus.

## D-002 ✅ APR ou APY : conversion explicite, jamais APY ÷ n
L'utilisateur choisit le type du taux saisi. Le moteur travaille toujours sur un **APR nominal** :
- APR saisi : utilisé tel quel ; taux par période = APR ÷ k.
- APY saisi : converti en APR avec la convention d'une capitalisation **quotidienne**, la plus courante dans l'affichage des plateformes : APR = 365 × ((1 + APY)^(1/365) − 1). Taux par période = APR ÷ k. Conséquence voulue : compounder moins souvent que chaque jour donne un peu moins que l'APY affiché.
Diviser un APY par k comptait deux fois les intérêts composés : c'est exclu. L'APR équivalent est affiché sous le champ. Validé par Arnaud le 16 nov. 2026.

## D-003 ✅ Commission sur les rewards, gas fixe par opération
- La **commission** (validateur, plateforme) est un pourcentage prélevé sur chaque reward brut : reward net = reward brut × (1 − c). Elle ne touche pas le capital.
- Les **frais par compound** (gas d'un claim et d'un restake) sont un montant fixe déduit à chaque compound.
- Les **frais d'entrée et de sortie** sont des montants fixes payés une fois (stake au départ ; unstake et dernier claim à la fin).
- Année = 365 jours, mois = 1/12 année. Fréquences : quotidien k = 365, hebdomadaire k = 52, mensuel k = 12, personnalisé k ∈ [1, 365].
- Entre deux compounds, les rewards s'accumulent linéairement sur le capital du moment ; ceux de la dernière fraction de période sont comptés dans le solde final, sans compound.
Validé par Arnaud le 16 nov. 2026.

## D-004 ✅ Fréquence de compound optimale
Avec un frais fixe par compound, le solde final n'augmente pas avec la fréquence : il passe par un maximum, puis baisse. L'outil calcule, pour chaque k entier de 1 à 365, le solde final, retient le meilleur (k*), et le compare à la fréquence choisie et à « sans compound ». C'est la fonction qui distingue l'outil. Il affiche aussi le **point mort** : le capital sous lequel un compound coûte plus qu'il ne rapporte à la fréquence choisie. Recherche exhaustive sur k, chaque solde calculé par la **forme fermée** de la récurrence M_{i+1} = M_i(1 + q) − g, avec q = APR(1 − c)/k : M_n = (M₀ − g/q)(1 + q)^n + g/q. Une puissance par k, donc 365 calculs quelle que soit la durée (une simulation période par période coûterait plus de 3 millions de pas sur 50 ans). La simulation pas à pas reste utilisée pour l'échéancier et le graphique ; un test vérifie que les deux donnent le même solde. En cas d'égalité, la fréquence la plus faible l'emporte (moins d'opérations). Validé par Arnaud le 16 nov. 2026.

## D-005 🔁 (remplacée par D-014 et D-015) Unité du scénario : jeton ou euro, cours constant facultatif
Le calcul ne dépend pas de l'unité. L'utilisateur choisit l'unité affichée : un jeton (symbole libre, ex. « ETH ») ou l'euro. Tous les montants du scénario (montant staké, frais fixes) sont dans cette unité ; c'est à l'utilisateur de convertir un gas payé dans un autre jeton (aide sous le champ). En unité jeton, un **cours facultatif** en € permet d'afficher les équivalents en euros ; il est **constant** sur toute la durée (limite D-012). Pas d'appel à Binance en v1.0 : envisagé ensuite via `commun-crypto/binance`, en opt-in comme renfort D-013.

## D-006 ⚠️ APY effectif net, tous frais compris
APY effectif = (solde final ÷ montant staké)^(1/T) − 1, où le solde final est net de la commission, des frais de compound, d'entrée et de sortie. C'est le taux annuel réellement obtenu, comparable d'une colonne à l'autre et à l'APY affiché par la plateforme. Pour une durée de moins d'un an, il est annualisé et l'écran le précise (les frais fixes pèsent alors lourd).

## D-007 ⚠️ Scénarios enregistrés sur l'appareil
Les scénarios nommés sont gardés dans le localStorage (via `commun-crypto/storage`, préfixe `staking-crypto:`), avec repli en mémoire et avertissement si le stockage est bloqué. Le formulaire en cours est aussi gardé à chaque saisie. Comparaison de deux scénarios enregistrés côte à côte. Pas de compte, pas de synchronisation.

## D-008 ⚠️ Export CSV et partage en opt-in
CSV au format du programme (séparateur « ; », virgule décimale, BOM, comme dca D-015) : un fichier de comparaison (paramètres, puis une colonne par scénario) et un fichier d'échéancier (période, date relative, capital, reward net, frais, solde). Texte copiable. Lien de partage avec les paramètres dans le fragment `#partage?…`, jamais envoyé au serveur, proposé en opt-in, lu et retiré de la barre d'adresse comme renfort D-014.

## D-009 🔁 (remplacée par D-015) Aucun appel réseau en v1.0
Tout est saisi à la main ; aucune requête externe, à l'ouverture comme à l'usage (vérifié à chaque PR). Les seules ressources sont celles du site, mises en cache par le service worker.

## D-010 ⚠️ Arrondis
Calculs exacts en décimal (decimal.js, précision 50), jamais en `number`. Affichage : montants en jeton à 8 décimales au plus (zéros finaux retirés), montants en euros au centime, taux à 2 décimales. Aucun arrondi intermédiaire dans la simulation période par période.

## D-011 ⚠️ Aucun calcul d'impôt
L'outil ne calcule aucun impôt et ne qualifie pas fiscalement les rewards de staking. La page « À propos et limites » le dit, sans affirmer de règle fiscale, et renvoie à un professionnel ; le calcul des plus-values à la cession relève de pmpa-crypto.

## D-012 ⚠️ Limites affichées, sans enrobage
La page « À propos et limites » et une note sous les résultats rappellent que : le taux est supposé constant (il varie dans la réalité) ; le prix du jeton n'est pas modélisé (un rendement de 5 % en jetons peut être une perte en euros) ; une partie des rewards vient souvent de l'**inflation** du jeton, qui dilue les non-stakers mais n'enrichit pas d'autant les stakers (rendement réel non calculé) ; slashing, période de déblocage et risque de contrepartie (plateforme, smart contract) ne sont pas simulés.

## D-013 ⚠️ Code commun via le paquet commun-crypto
Dépendance git épinglée sur le dernier tag de `commun-crypto` (v1.2.0 au 16 nov. 2026) : `money`, `format`, `parse` (saisie des nombres de renfort D-012), `storage`, `support`, thème, `Support.svelte`, `ThemeToggle.svelte`, plugin de service worker. Aucun fichier copié depuis pmpa-crypto. Le composant de graphique (`XYChart.svelte` de renfort-crypto) est repris par copie avec son origine en tête de fichier, ou déplacé dans commun-crypto si un troisième outil en a besoin.

## D-014 ✅ Devise : dollar (USDC) par défaut, ou euro ; calcul en jetons
Demande d'Arnaud (16 nov. 2026) : on achète le plus souvent en dollars. Remplace l'unité « jeton ou euro » de D-005. Même modèle que renfort D-019 : **une devise par scénario**, `USD` (par défaut) ou `EUR` ; le dollar est l'**USDC**, assimilé au dollar.
- La simulation se fait **en jetons** : les rewards sont versés en jetons, et le rendement en jetons ne dépend pas du prix.
- Le montant staké se saisit en jetons ou dans la devise (bascule) ; les **frais fixes** (compound, entrée, sortie) se saisissent dans la devise, parce qu'un gas se pense en dollars ; la commission reste en %.
- Conversion au **cours** du jeton dans la devise, constant sur toute la durée (limite D-012) ; le cours est obligatoire dès qu'un montant est en devise ou qu'un frais fixe est non nul. Jeton USDC en dollars : cours 1.
- Résultats en jetons et dans la devise ; avec un taux EUR/USDC, équivalent dans l'autre devise.
- Changement de devise comme renfort D-019 : avec un taux, cours et frais convertis ; sans taux, l'outil demande (récupérer le taux, garder les montants, annuler). Jamais de conversion silencieuse. CSV et lien de partage portent la devise (`d=usd` / `d=eur`).

## D-015 ✅ Cours du jour et taux EUR/USDC sur Binance, en opt-in
Remplace D-009 et le « pas d'appel à Binance » de D-005. Comme renfort D-013 et D-019 : une seule requête `/api/v3/ticker/price` **sans paramètre** (liste publique de tous les cours) ; l'outil cherche le jeton dans la réponse, Binance ne voit que l'adresse IP. Consentement explicite et mémorisé avant le premier appel ; « Saisir à la main » referme l'encart sans rien envoyer ; autorisation retirable d'un clic. Aucune requête à l'ouverture de la page (vérifié à chaque PR). Chemin du cours en dollars : XUSDC ; sinon XUSDT ÷ USDCUSDT ; sinon prix en euros × EURUSDC. En euros : chemin de `priceEur` (commun D-006). Cours arrondi comme pmpa D-030, chemin affiché sous le champ, effacé si l'utilisateur modifie le cours ou le jeton. Jeton absent de Binance : l'outil le dit et demande le cours.

## D-016 ⚠️ Code de devise déplacé dans commun-crypto
`src/lib/core/currency.ts` de renfort-crypto (renfort D-019) devait rejoindre commun-crypto dès qu'un second outil aurait besoin du dollar : c'est le cas. Avant J1 : PR dans commun-crypto (`currency` et ses tests, version mineure **v1.3.0**, tag par Arnaud) ; staking-crypto épingle ce tag. renfort-crypto passera sur le paquet dans une PR séparée, sans changement de comportement.

## D-017 ⚠️ Pas de compound à la toute fin
Précise D-003 et D-004. Un compound a lieu à la fin de chaque période complète, **sauf** si elle s'achève pile à la fin de la durée : à ce moment on réclame et on retire, ce que couvrent les frais de sortie ; payer un compound de plus serait un frais sans effet. Sur 1 an à 12 compounds par an, il y a donc 11 compounds ; à 1 par an, aucun, et le résultat est exactement celui du « sans compound ». Sans frais, le modèle redonne toujours la formule d'école M(1 + APR/k)^(kT) (testé). Conséquence sur l'exemple de référence (1 ETH, APR 4 %, commission 10 %, 0,0002 ETH par compound, 1 an) : la meilleure fréquence (2 par an, un seul compound) donne 1,0361204 ETH, à peine plus que 1,036 sans compound ; le quotidien donne 0,96252783 ETH.

## D-018 ✅ Dépendance commun-crypto épinglée sur un commit, le temps du tag v1.3.0
J1 a besoin de `commun-crypto/currency` (D-016), en PR #5 de commun-crypto. En attendant le tag, `package.json` épingle le commit de la branche (`0f51ff6`) ; il passe sur `#v1.3.0` dès le tag posé, avant la fusion de J1 si possible, sinon dans la PR J2. Même contenu, aucun changement de code.

## D-019 ⚠️ Interface J2 : synthèse franche, deux graphiques, scénarios sans comparaison croisée
- **Synthèse** (`summary`, testée) : une phrase selon le meilleur des trois choix (sans compound, choix de l'utilisateur, meilleure fréquence). Elle dit « Ne compoundez pas » quand ne rien faire l'emporte, chiffre la perte d'un choix déficitaire, et qualifie de **gain marginal** un gain inférieur à 0,1 % du montant staké sur toute la durée. Annoncée aux lecteurs d'écran (`aria-live`).
- **Colonnes** : la colonne « Meilleure fréquence » est masquée quand elle coïncide avec le choix ; le meilleur choix porte un badge. À égalité, ne rien faire, puis le choix de l'utilisateur, l'emportent (comme `compare`).
- **Graphiques** (`LinesChart.svelte`, adapté de renfort `XYChart`, plusieurs séries) : solde dans le temps (sans compound en pointillé, choix, meilleure fréquence, montant staké en référence) ; solde final selon le nombre de compounds par an (1 à 365), optimum et choix marqués, « sans compound » en référence. Axe des soldes resserré sur les données. Lecture au clavier (flèches, Début, Fin).
- **Scénarios enregistrés** (D-007) : enregistrer sous un nom (un nom déjà pris remplace l'ancien), charger, supprimer ; 30 au plus. La comparaison de deux scénarios enregistrés côte à côte est **reportée après la v1.0** : la comparaison sans / avec compound couvre l'essentiel, et charger un scénario suffit à le revoir.
- **Formulaire** : unité du montant (jeton ou devise), type de taux, unité de durée et fréquence en listes déroulantes ; devise en groupe radio, comme renfort. Cours fixé à 1 pour l'USDC en dollars (D-014), champ désactivé.

## D-020 ✅ commun-crypto épinglé sur le commit de fusion de la v1.3.0
Remplace le commit de branche de D-018 : `938d1cb`, fusion de la PR #5 de commun-crypto, contenu de la v1.3.0. Passage sur `#v1.3.0` dès le tag posé par Arnaud (même contenu).

## D-021 ⚠️ Date de début et évolution réelle du cours
Demande d'Arnaud (17 nov. 2026) : un staking commencé dans le passé, et un scénario rechargé plus tard, doivent montrer l'évolution du cours du jeton. Précise D-001 : l'outil reste un simulateur (rewards estimés au taux saisi, pas les rewards réels), mais il suit désormais la valeur dans le temps.
- **Date de début** (calendrier natif, facultative ; vide = aujourd'hui), entre le 14 juillet 2017 (premières bougies de Binance) et aujourd'hui. Gardée dans le scénario, le CSV (colonne Date de l'échéancier) et le lien de partage (`sd`).
- **Historique des cours** : bougies d'un jour de Binance (clôture UTC), requêtes et pagination reprises de dca-crypto (`BinanceDaily`, commit 50ce806), code dans `src/lib/prices/history.ts` (les bougies journalières restent propres à chaque outil, commun D-003). Envoyé : noms de paires et dates seulement. Même consentement que le cours du jour (D-015) ; une fois donné, l'historique se charge seul quand la date de début est passée, y compris au rechargement d'un scénario. Gardé en mémoire seulement.
- **Chemins** : en dollars XUSDC, sinon XUSDT ÷ USDCUSDT, sinon XUSDT ; en euros XEUR, sinon XUSDT ÷ EURUSDT. USDC en dollars : 1. Un jour sans bougie reprend le dernier cours ; avant la première cotation, pas de cours (signalé).
- **Valeur dans le temps** (`src/lib/core/valuation.ts`, testé) : solde de la stratégie choisie (`balanceAt`, forme fermée) × cours ; cours de clôture jusqu'à hier, puis cours actuel (saisi, sinon dernière clôture) **constant** : aucune prédiction. Graphique « Valeur en $ dans le temps » : staking et mêmes jetons sans staking, repère « Aujourd'hui ».
- **À ce jour** : solde estimé, valeur avec et sans staking, résultat depuis le début décomposé en **effet des rewards** ((solde − montant) × cours) et **effet du cours** (montant × (cours − cours de départ)) ; la somme est vérifiée par test. Durée écoulée : situation à la fin.
- **Limite assumée** : les frais en devise sont convertis au cours actuel, pas au cours du jour où ils ont été payés.

## D-022 ✅ Champ « Cours » en pleine largeur
Validée par Arnaud (17 nov. 2026). Demande d'Arnaud (17 nov. 2026) : le champ était trop étroit à côté du bouton « Cours du jour ». Il occupe désormais toute la ligne ; « Jeton staké » et « Date de début » partagent la ligne au-dessus. Libellé « Cours actuel » quand la date de début est passée.

## D-023 ⚠️ Heure de début et cours à la date de début
Demande d'Arnaud (17 nov. 2026) : quand on change la date de début, l'outil doit trouver le cours à cette date ; il faut aussi l'heure. D-022 validée le même jour.
- **Heure de début** (HH:MM, heure de Paris, facultative ; vide = 00:00), à côté du calendrier ; date et heure ne peuvent pas être dans le futur. Gardée dans le scénario et le lien de partage (`sh`).
- **Cours au début** (champ, dans la devise) : cherché sur Binance à chaque changement de date, d'heure ou de jeton, et remplacé ; modifiable à la main ; bouton « Cours à cette date ». Bougie d'une minute contenant l'instant (`commun-crypto/klines`, commun D-010 ; pas de bougie à moins d'une heure : « saisissez-le à la main »). Même consentement que les autres appels (D-015) : la première fois, l'encart s'ouvre au changement de date. Envoyé : noms de paires et instant. Lien de partage : `sp`. Converti avec les autres cours lors d'un changement de devise.
- **Chemins** : comme D-021 (dollars XUSDC, puis XUSDT ÷ USDCUSDT, puis XUSDT ; euros XEUR, puis XUSDT ÷ EURUSDT ; USDC en dollars : 1).
- **Usage** : un montant saisi en devise pour un staking passé est converti en jetons **au cours du début** (et non plus au cours actuel) ; le cours au début est alors requis. Il remplace aussi la clôture journalière du premier jour pour la valeur de départ et l'effet du cours (D-021).

## D-024 ✅ commun-crypto par tag `v1.3.1`
Remplace l'épinglage sur le commit `938d1cb` (D-020), fait en attendant le tag `v1.3.0`. `v1.3.1` = `v1.3.0` + le QR code de don Bitcoin en adresse seule (commun D-012), corrigé après le signalement d'Arnaud du 11 déc. 2026 (QR lu par son wallet, puis refusé). Mêmes modules `currency` et `klines`, mêmes tests.
