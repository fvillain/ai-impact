# IA & Climat — Impact environnemental de l'IA

## Compilation de 39 sources — Août 2026

Structure de la page HTML (v2) :
- **Aujourd'hui** : plateau 2010-2018, rupture, consommation actuelle, coût des modèles, entraînement vs inférence, eau, transparence
- **Demain** : projections IEA, explosion des usages, infrastructures (dont Fouju)
- **Conséquences** : budget carbone, effet rebond, hardware/déchets, pollution/santé
- **Le débat** : promesses (projetées, non mesurées), IA spécialisée vs généraliste

Les données France sont diluées dans chaque section (pas de section isolée).

---

# PARTIE 0 : HISTORIQUE DES DATACENTERS (AVANT L'ÈRE IA)

## 0.1 Consommation électrique mondiale — historique

| Année | Consommation | Part de l'électricité mondiale | Source |
|-------|-------------|-------------------------------|--------|
| 2010 | **~193 TWh** | ~1 % | Masanet et al. (Science, 2020) |
| 2014 | **~194 TWh** | ~1 % | IEA, Digitalisation & Energy (2017) |
| 2015–2018 | **~200 TWh** (plateau) | ~1 % | Masanet et al. / IEA (2019) |
| 2018 | **~200 TWh** | ~1 % | IEA (2019) |
| 2022 | **240–340 TWh** | ~1,2 % | IEA (2025) |
| 2023 | **300–380 TWh** | ~1,3 % | IEA (2025) |

**Fait marquant :** entre 2010 et 2018, la consommation est restée **quasi-stable** (~193–205 TWh) malgré un **triplement du trafic internet** et un **doublement des workloads**. Ce découplage remarquable s'explique par :
- La migration massive vers le cloud et les datacenters **hyperscale** (beaucoup plus efficaces).
- L'amélioration du **PUE** (Power Usage Effectiveness).
- Les progrès d'efficacité des **serveurs, stockage et réseaux**.

Ce plateau s'est terminé vers **2019–2020** avec l'accélération de l'IA et l'explosion de la demande en compute.

**Sources :**
- Masanet et al., *Recalibrating global data center energy-use estimates* (Science, 2020)
- IEA, *Digitalisation and Energy* (2017)
- IEA, *Data Centres and Energy: From Global Headlines to Local Headaches* (2019)
- David Mytton, *How Much Energy Do Data Centers Use?* (2022) — https://davidmytton.blog/how-much-energy-do-data-centers-use/

## 0.2 Consommation aux États-Unis — historique

| Année | Consommation | Part de l'élec. nationale | Source |
|-------|-------------|---------------------------|--------|
| 2014–2016 | **~60 TWh** (stable) | — | Shehabi et al. (LBNL, 2024) |
| 2017 | — | — | Serveurs IA : **2 TWh** |
| 2018 | **76 TWh** | — | Shehabi et al. (LBNL, 2024) |
| 2023 | **176 TWh** | **4,4 %** | Shehabi et al. (LBNL, 2024) |
| 2028 (proj.) | **325–580 TWh** | 6,7–12 % | LBNL |

- Les serveurs IA sont passés de **2 TWh** (2017) à **40 TWh** (2023), soit une multiplication par **20 en 6 ans**.
- En 2014, les datacenters d'entreprise (enterprise) représentaient **>60 %** de l'énergie serveur aux USA ; les hyperscale+colo **<40 %**.
- En 2023, les hyperscale+colo représentent **74 %** de l'énergie serveur ; enterprise est tombé à **~10 %**.

**Source :** Shehabi et al., LBNL (Lawrence Berkeley National Lab), 2024 — cité dans David Mytton (2022) et Bon Pote / Roussilhe (2025)

## 0.3 Nombre de datacenters et datacenters hyperscale

### Datacenters hyperscale dans le monde

| Année | Nombre | Source |
|-------|--------|--------|
| 2015 | **259** | IEA (2019) |
| 2019 | ~500 (estimé) | Synergy Research Group |
| 2021 | **628** | IEA (2019, projection confirmée) |
| 2024 | **1 136** | Wikipedia / Synergy Research Group |

- Le nombre de datacenters hyperscale a **doublé en 5 ans** (2019–2024) et la **capacité totale a triplé** sur la même période.
- En 2024, on compte aussi **4 799 centres de colocation** dans 127 pays.
- Les USA hébergeaient **5 381 datacenters** en mars 2024 (**40 % du marché mondial**).
- En 2025, ~1/3 des datacenters US sont concentrés en Virginie (643), Texas (395) et Californie (319).

### Part du trafic des hyperscale

| Année | Part du trafic total des datacenters |
|-------|--------------------------------------|
| 2015 | **34 %** |
| 2021 | **55 %** |

### Répartition géographique des hyperscale (~2018)

| Région | Part |
|--------|------|
| Amérique du Nord | **46 %** |
| Asie-Pacifique | **30 %** (croissance la plus rapide) |
| Europe de l'Ouest | **19 %** |

**Sources :**
- IEA, *Data Centres and Energy* (2019) — https://www.iea.org/commentaries/data-centres-and-energy-from-global-headlines-to-local-headaches
- Synergy Research Group (2024)
- Wikipedia, *Data center* — https://en.wikipedia.org/wiki/Data_center

## 0.4 Serveurs — parc installé et efficacité

| Année | Parc installé mondial | Source |
|-------|----------------------|--------|
| 2014 | **14 millions** | David Mytton (2022) |
| 2020 | **21 millions** | David Mytton (2022) |
| 2022 | 6,5 millions expédiés/an | David Mytton (2022) |
| 2028 (proj.) | 7,7 millions expédiés/an | David Mytton (2022) |

### Puissance par serveur
- Serveur mono-socket : **118 W** (moyenne 2007–2022).
- Serveur bi-socket : **365 W** (moyenne 2007–2022), révisé à **600 W** en 2023.
- Serveur SPEC moyen (2023–2024) : **~750 W**.
- GPU H100 Nvidia (2024) : **~700 W**.

### Efficacité à l'idle
- 2014 : idle à **51 %** de la puissance max.
- 2023 : idle amélioré à **36 %** de la puissance max.

**Source :** David Mytton, *How Much Energy Do Data Centers Use?* (2022) — https://davidmytton.blog/how-much-energy-do-data-centers-use/

## 0.5 PUE (Power Usage Effectiveness) — historique

Le PUE mesure l'efficacité énergétique d'un datacenter (1,0 = parfait ; plus c'est haut, plus il y a de pertes en refroidissement/infrastructure).

| Année | PUE moyen (industrie) | Source |
|-------|----------------------|--------|
| 2018 | **1,58** | Uptime Institute |
| 2019 | **1,67** | Uptime Institute |
| 2023 | **~1,5** | Uptime Institute |
| Meilleur : Google US | **1,08** | Google |
| Record (immersion) | **1,01** | Wikipedia |

- Le PUE moyen de l'industrie s'est amélioré de **~2,0** (début 2010s) à **~1,5** (2023), mais les progrès **stagnent** ces dernières années.
- Moyen-Orient / Afrique / Amérique latine : **~1,7**.
- Les installations hyperscale tirent les meilleurs PUE.

**Sources :**
- Uptime Institute, Annual PUE Survey
- Wikipedia, *Data center*

## 0.6 Consommation individuelle des GAFAM (~2018, avant l'ère IA)

| Entreprise | Consommation (2018) | Renouvelables |
|------------|-------------------|---------------|
| Google | **10 TWh** | 100 % (matched) |
| Facebook/Meta | **3,2 TWh** | 75 % |
| Apple | **1,3 TWh** | 100 % (matched) |

**Source :** IEA, *Data Centres and Energy* (2019)

## 0.7 Stockage — évolution de la puissance

| Technologie | 2006 | 2015 | 2020 | 2025 (est.) |
|------------|------|------|------|-------------|
| HDD | 14 W/disque | 8,6 W | 7 W | 6,4 W |
| SSD | — | 6 W | 6 W | 11 W |

- La capacité par watt des HDD a augmenté de **3–4×** entre 2010 et 2020.
- Les SSD consomment plus de watts par unité en 2025 qu'en 2015, mais stockent **beaucoup plus** par disque.

**Source :** David Mytton (2022)

## 0.8 Fiabilité des estimations

Une revue de **258 estimations** issues de **46 publications** (2007–2021) n'a identifié que **deux groupes de modélisation crédibles** pour la consommation mondiale : **Masanet** et **Hintemann/Borderstep**. Seulement **31 %** des sources provenaient de publications peer-reviewed (Mytton & Ashtine, 2022).

## 0.9 Pourquoi le plateau ne se reproduira pas

L'industrie tech invoque souvent le plateau 2010-2018 pour rassurer : « on a découplé croissance et consommation une fois, on le refera ». Ce raisonnement est séduisant mais les conditions qui l'ont rendu possible ont été consommées.

### Les trois moteurs du plateau — et pourquoi ils sont épuisés

1. **Migration enterprise → hyperscale** : gain structurel one-shot. En 2014, enterprise >60 % de l'énergie serveur ; en 2023, hyperscale+colo = 74 %. La migration est faite — on ne peut pas migrer une deuxième fois.
2. **PUE de ~2,0 → ~1,5** : les progrès stagnent. Google est à 1,08, le minimum théorique est 1,0. Il n'y a plus de ×2 à aller chercher.
3. **Loi de Moore** : elle ralentit. Les gains d'efficacité par transistor ne compensent plus la croissance de la demande en compute (4-5× par an).

### Ce qui a changé fondamentalement

- Les workloads IA sont **d'un ordre de grandeur différent** des workloads web/cloud de 2010. Un GPU H100 = 700 W ; un serveur classique 2010 = ~100 W.
- Le plateau s'est terminé **précisément à cause de l'IA**. La nature de la demande a changé.
- **Effet rebond** (paradoxe de Jevons) : les gains d'efficacité (requête moins chère, inférence ÷10/an) rendent possibles plus d'usages (agents ×60, vidéo, recherche IA), ce qui *augmente* la consommation totale au lieu de la réduire. Effet rebond direct (plus de requêtes), indirect (réinvestissement des économies) et structurel (usages qui n'existaient pas avant). C'est exactement ce qui s'est passé.
- La croissance actuelle (**+17 %/an**) est 4× plus rapide que la croissance totale de l'électricité mondiale. Le découplage a été **rattrapé puis inversé**.

> Dire « on a découplé avant, on découplera encore » est un sophisme : les conditions structurelles (migration hyperscale, PUE, Moore) sont des gains one-shot, largement consommés. Les performances passées ne présagent pas des performances futures — surtout quand la nature de la charge a fondamentalement changé.

---

# PARTIE 1 : IMPACT ENVIRONNEMENTAL DES DATACENTERS (ÈRE IA, 2024+)

## 1.1 Consommation électrique mondiale

| Année | Consommation | Part de l'électricité mondiale | Source |
|-------|-------------|-------------------------------|--------|
| 2024 | **415 TWh** | ~1,5 % | IEA, Energy and AI (2025) |
| 2025 | **485 TWh** | ~1,7 % | IEA, Key Questions on Energy and AI (2026) |
| 2030 (proj.) | **~945 TWh** | ~3 % | IEA, Base Case |
| 2035 (proj.) | **~1 200 TWh** | ~3,5 % | IEA, Base Case |
| 2035 (scénario haut) | **~1 700 TWh** | ~4,4 % | IEA, Lift-Off Case |
| 2035 (scénario bas) | **~700 TWh** | <2 % | IEA, Headwinds Case |

- La croissance a été de **~12 %/an depuis 2017**, soit **4 fois plus rapide** que la croissance totale de la demande électrique mondiale.
- En 2025, la croissance a atteint **17 %** sur l'année.
- 945 TWh en 2030 ≈ la consommation totale actuelle du **Japon**.

**Source :** IEA, *Energy and AI* (avril 2025) et *Key Questions on Energy and AI* (avril 2026)
- https://www.iea.org/reports/energy-and-ai/executive-summary
- https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai
- https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary

## 1.2 Répartition géographique

| Région | Part mondiale (2024) | Croissance projetée 2024–2030 |
|--------|---------------------|-------------------------------|
| États-Unis | **45 %** | +240 TWh (+130 %) |
| Chine | **25 %** | +175 TWh (+170 %) |
| Europe | **15 %** | +45 TWh (+70 %) |
| Japon | — | +15 TWh (+80 %) |

- États-Unis + Chine = **~80 % de la croissance mondiale** d'ici 2030.
- Consommation par habitant aux USA : **~540 kWh** (2024) → **>1 200 kWh** en 2030 (~10 % de la consommation d'un ménage américain).
- Afrique : **<1 kWh** par habitant (2024), **<2 kWh** en 2030.
- Les pays en développement (hors Chine) hébergent **50 % des internautes**, mais **<10 % des capacités** de datacenters.

**Source :** IEA, *Energy and AI* (2025)

## 1.3 Répartition de la consommation interne

| Composant | Part de l'électricité |
|-----------|----------------------|
| Serveurs | ~60 % |
| Refroidissement | 7–30 % (hyperscale vs. entreprise) |
| Stockage | ~5 % |
| Réseau | jusqu'à 5 % |

**Source :** IEA, *Energy and AI* (2025)

## 1.4 Émissions de gaz à effet de serre

| Année | Émissions | Part des émissions du secteur énergétique |
|-------|-----------|------------------------------------------|
| 2024 | **180 Mt CO₂** | <1,5 % |
| 2035 (Base Case) | **~300 Mt CO₂** | ~2 % |
| 2035 (Lift-Off) | **jusqu'à 500 Mt CO₂** | — |

- Les émissions des datacenters pourraient **doubler** d'ici 2035 selon les projections de l'IEA.
- Le mix énergétique pour répondre à la demande inclura : **>450 TWh de renouvelables**, **~175 TWh de gaz naturel**, et **~175 TWh de nucléaire** supplémentaires d'ici 2035.

**Source :** IEA, *Energy and AI* (2025) et *Key Questions on Energy and AI* (2026)

## 1.4b Comparaison avec d'autres secteurs

### Électricité (TWh/an)

| Secteur / Pays | TWh/an | Source |
|----------------|--------|--------|
| Bitcoin | **155** | CCAF (2025) |
| Espagne | **276** | Ember (2025) |
| Royaume-Uni | **321** | Ember (2025) |
| France | **477** | Ember (2025) |
| **Datacenters 2025** | **485** | IEA (2025) |
| Allemagne | **520** | Ember (2025) |
| Corée du Sud | **625** | Ember (2025) |
| Aluminium (mondial) | **~950** | International Aluminium Institute (est. ~70 Mt × 14 MWh/t) |
| **Datacenters 2030 (proj.)** | **945** | IEA (2025) |
| Japon | **1 030** | Ember (2025) |
| Industrie (mondial) | **~12 700** | IEA (2024), ~42 % de l'électricité mondiale |
| **Total mondial** | **~30 000** | IEA / Ember (2024) |

**Faits marquants :**
- En 2025, les datacenters consomment déjà **plus que la France** (485 vs 477 TWh) — soit **1,6 %** de l'électricité mondiale.
- En 2030, ils rivaliseraient avec le **Japon** (5ᵉ consommateur mondial) et l'**aluminium** (une des industries les plus énergivores).
- Rapporté au total mondial (30 000 TWh), les datacenters passeraient de ~1,6 % à ~3,2 % en 5 ans.

### Émissions CO₂ par secteur (Mt CO₂/an, ~37 400 Mt total fossil)

| Secteur | Mt CO₂/an | Part | Notes | Source |
|---------|-----------|------|-------|--------|
| Prod. électricité (hors DC) | **~10 220** | 27,3 % | ~70 % du poste élec+chaleur IEA | IEA (2024) ; Ember (2024) |
| Industrie | **~9 350** | 25,0 % | Incl. extraction minière | IEA (2024) / UNEP (2022) |
| Transport | **~8 000** | 21,4 % | Route, aviation (~918 Mt), maritime (~1 050 Mt) | IEA (2024) |
| Chaleur | **~4 200** | 11,2 % | Chauffage urbain, cogénération | IEA (2024) |
| Bâtiments | **~3 250** | 8,7 % | Chauffage direct, incl. construction | IEA (2024) |
| Autres | **~1 630** | 4,4 % | Non spécifié | IEA (2024) |
| Agriculture | **~570** | 1,5 % | Incl. pêche | IEA (2024) |
| **Datacenters** | **180** | **0,5 %** | | IEA (2025) |
| **Total** | **~37 400** | **100 %** | | IEA (2024) |

### Trajectoire des datacenters vs grands émetteurs

| Secteur | Mt CO₂/an | Source |
|---------|-----------|--------|
| **Datacenters 2024** | **180** | IEA (2025) |
| **Datacenters 2035 base** | **~300** | IEA (2025) |
| **Datacenters 2035 haut** | **~500** | IEA (2025) |
| Aviation | **918** | ATAG / IEA |
| Maritime | **1 050** | IMO (4th GHG Study, 2020) |
| Ciment | **1 420** | Chatham House (2018) |
| Acier | **2 280** | World Steel Association |

**Faits marquants :**
- Aujourd'hui les datacenters émettent ~1/5 de l'aviation et **0,5 %** du total mondial.
- À 500 Mt en 2035, ils atteindraient **la moitié de l'aviation** et s'approcheraient du maritime, soit ~1,3 % du total.
- L'industrie (incl. extraction) totalise ~9 350 Mt — les datacenters en représentent 1,9 % aujourd'hui, potentiellement 5,3 % en 2035.
- Ces comparaisons sont indicatives : les émissions des datacenters dépendent fortement du mix électrique local (×17,6 entre la Pologne et la France), alors que l'aviation et le ciment produisent du CO₂ directement par combustion/chimie.

**Sources :** IEA (2024, 2025) ; Ember Global Electricity Review (2024) ; ATAG ; IMO (2020) ; Chatham House (2018) ; World Steel Association ; UNEP Emissions Gap Report (2022)

## 1.5 Consommation d'eau

- L'entraînement de GPT-3 dans les datacenters de Microsoft aux USA a **évaporé directement 700 000 litres d'eau douce**.
- Projection pour 2027 : la demande en IA nécessitera **4,2 à 6,6 milliards de m³** de prélèvement d'eau, soit plus que le prélèvement annuel combiné de **4 à 6 Danemark**, ou environ la moitié du Royaume-Uni.
- Microsoft a rapporté avoir reconstitué **plus de 14,2 millions de m³** d'eau en FY2025, dépassant ses prélèvements totaux.
- Le datacenter Microsoft de Phoenix a réduit son efficacité d'utilisation de l'eau (WUE) de **23 % en glissement annuel**.

**Sources :**
- Li et al., *Making AI Less "Thirsty"* (arXiv:2304.03271, 2023) — https://arxiv.org/abs/2304.03271
- Microsoft Sustainability Report 2025 — https://www.microsoft.com/en-us/corporate-responsibility/sustainability/report

## 1.6 Infrastructure et tensions sur les réseaux

- **~20 %** des projets de datacenters planifiés risquent des retards à cause de tensions sur le réseau électrique.
- Les délais de raccordement au réseau ont **doublé en 3 ans**.
- La construction de nouvelles lignes de transmission prend **4 à 8 ans** dans les économies avancées.
- **50 %** des datacenters américains en développement sont concentrés dans des clusters existants déjà denses.
- Densité de puissance par rack : augmentation de **11× entre 2020 et 2025**, avec une projection de **4× supplémentaire d'ici 2027**.
- Un seul rack en 2027 : demande de pointe égale à **65 ménages**, chaleur équivalente à **30 chaudières à gaz**.

**Source :** IEA, *Key Questions on Energy and AI* (2026)

## 1.7 Investissements

- Investissement mondial dans les datacenters en 2024 : **~500 milliards de dollars** (presque doublé depuis 2022).
- Capex des 5 plus grandes entreprises tech en 2025 : **>400 milliards de dollars**, en hausse attendue de **~75 %** en 2026.
- Ce montant dépasse désormais l'**investissement mondial dans la production de pétrole et gaz**.

**Source :** IEA, *Key Questions on Energy and AI* (2026)

## 1.8 Déchets électroniques et matériaux

- Microsoft : **92 %** du matériel cloud décommissionné réutilisé ou recyclé (FY2025).
- **3,2 millions de composants** réutilisés en 2024.
- La Chine contrôle **~99 %** de l'approvisionnement mondial en gallium raffiné.
- D'ici 2030, la demande en gallium des datacenters pourrait dépasser **10 %** de l'offre totale actuelle.

**Sources :**
- Microsoft Sustainability Report 2025
- IEA, *Energy and AI* (2025)

---

# PARTIE 2 : IMPACT ENVIRONNEMENTAL DE L'IA (ENTRAÎNEMENT ET USAGE)

## 2.1 Coût énergétique de l'entraînement des modèles

### Modèles NLP classiques (2019)

| Modèle | Énergie (kWh) | CO₂ (lbs) | Coût cloud (USD) |
|--------|---------------|-----------|-------------------|
| Transformer (base) | 27 | 26 | 41–140 $ |
| Transformer (big) | 35 | 34 | 50–160 $ |
| ELMo | 507 | 488 | 433–1 472 $ |
| BERT (base) | 1 507 | 1 438 | ~3 751 $ |
| NAS (recherche d'architecture) | **656 347** | **626 155** | — |

- L'entraînement d'un BERT ≈ les émissions d'un **vol transatlantique New York–San Francisco**.
- La recherche d'architecture neuronale (NAS) ≈ **5 fois les émissions d'une voiture sur toute sa durée de vie** (126 000 lbs CO₂).

**Source :** Strubell, Ganesh & McCallum, *Energy and Policy Considerations for Deep Learning in NLP* (ACL 2019, arXiv:1906.02243) — https://arxiv.org/abs/1906.02243

### Grands modèles de langage (LLM) — tableau étendu avec modèles récents

| Modèle | Année | Paramètres | Coût d'entraînement | Énergie | CO₂ | Infrastructure |
|--------|-------|-----------|-------------------|---------|-----|----------------|
| BLOOM | 2022 | 176B | — | 433 MWh | ~25–50,5 tCO₂eq | ~1M h GPU |
| GPT-3 | 2020 | 175B | — | 1,3 GWh | 552 tCO₂eq | — |
| Llama 3.1 8B | 2024 | 8B | — | ~400 MWh | 420 tCO₂eq | 1,46M h GPU |
| Llama 3.1 70B | 2024 | 70B | — | ~1,9 GWh | 2 040 tCO₂eq | 7M h GPU |
| Llama 3.1 405B | 2024 | 405B | — | ~8,6 GWh | 8 930 tCO₂eq | 30,8M h GPU |
| **GPT-4** | **2023** | **~1T (MoE, estimé)** | **>100 M$** (Altman) | **~42 GWh** | **~25 000 tCO₂eq** (estimé, UNU-INWEH) | ~25 000 GPUs, 3 mois |
| **GPT-5** | **2025** | Non divulgué | Non divulgué | — | **~42 000 tCO₂eq** (projection, UNU-INWEH) | — |
| **Mistral Large 2** | **2025** | Non divulgué | — | — | **20 400 tCO₂eq** (ACV 18 mois, Resilio & Hubblo) | — |
| **DeepSeek-V3** | **2024** | **671B (37B actifs)** | **~5,6 M$** | — | — | 2 048 H800, 2,8M h GPU |
| **Gemini Ultra** | **2023** | Non divulgué | — | **~35 MW** de capacité | — | ~5×10²⁵ FLOP |
| **Llama 4 Behemoth** | **2025** | **~2T (288B actifs)** | Non divulgué | — | — | 32 000 GPUs, FP8 |

### Tendance des coûts d'entraînement

- Les coûts d'entraînement croissent de **×2,4/an** depuis 2016 (Epoch AI, 2024, IC 90 % : 2,0–2,9×).
- Répartition typique du coût total : **47–67 % hardware**, **29–49 % R&D/personnel**, **2–6 % énergie**.
- Les runs les plus coûteux devraient dépasser **1 milliard de dollars d'ici 2027**.
- Le contraste DeepSeek-V3 (~5,6 M$) vs GPT-4 (~100 M$+) montre que l'architecture (MoE sparse avec 37B params actifs sur 671B) peut réduire les coûts de **~20×** — mais avec des GPU H800 chinois moins chers et un contexte géopolitique particulier.

### Coûts d'inférence (usage)

- **80 à 90 %** de la consommation électrique des datacenters IA = inférence, pas entraînement (AWS, UNU-INWEH).
- Le coût d'inférence est divisé par **~10 chaque année** pour des performances équivalentes (a16z).
- ChatGPT : **2,5 milliards de prompts/jour** en 2025 (OpenAI via TechCrunch, juillet 2025).
- À partir de **~100 millions d'utilisations**, le coût cumulé de l'inférence dépasse celui de l'entraînement (Luccioni, Hugging Face).
- Une IA agentique consomme jusqu'à **×60** un service génératif simple (UNU-INWEH, 2026).

### Coût par requête — données comparatives

| Usage | Énergie | CO₂ | Eau | Source |
|-------|---------|-----|-----|--------|
| Requête texte (médiane Gemini) | **0,24 Wh** | — | — | Google (2025) |
| Requête texte (fourchette) | **0,24–4 Wh** | — | — | Luccioni/AIE |
| 400 tokens Mistral Large 2 | — | **1,14 gCO₂eq** | **45 mL** | Mistral AI (2025) |
| Génération d'image | **2,9 Wh** | — | **29 mL** | AIE/Google |
| Vidéo 6 sec | **115–415 Wh** | — | — | AIE |
| 1 000 requêtes (min→max) | **0,06–3 426 Wh** | — | — | Wittebolle (2025) |
| Requête avec raisonnement (CoT) | **×2** (jusqu'à ×10 sur code) | — | — | PEReN (2026) |

### Données France colocation (2024)

- Datacenters de colocation français : **2,7 TWh**, **178 000 tCO₂eq** (+12 %/+23 % vs 2023), **6,5 M m³** d'eau (Arcep 2026).

### Hardware — face cachée

- Durée de vie réelle d'un GPU sous charge IA : **1 à 2 ans** (vs 5–7 ans annoncés).
- **9 → 61 millions** d'équivalents GPU en service, 2025 → 2030 (×6,7).
- La puissance nécessaire à l'entraînement des modèles frontière **double chaque année**.
- **~90 GW** de centrales à gaz en développement aux USA pour les datacenters (sur 252 GW de nouveaux projets gaz, Global Energy Monitor 2026).
- Demande mondiale en métaux du numérique : **+179 %** entre 2020 et 2050 (ADEME 2024).
- Décès liés aux particules fines de l'IA : **5 → 34/jour**, 2025 → 2030 (modélisation ACV, Falk/Corrêa/Luccioni 2025).

### Part de l'IA dans le budget carbone

- Part de l'IA dans le budget GES soutenable de l'UE : **10 %** en 2025 → **62 %** en 2030 (Green IT 2025).
- Intensité carbone : la même requête émet **×17,6** plus de CO₂ en Pologne (581 gCO₂/kWh) qu'en France (33 gCO₂/kWh).
- Irlande : les datacenters consomment **22 %** de l'électricité nationale en 2024, ~30 % projetés d'ici 2028.

### Mesure personnelle

- **821,8 kgCO₂eq** pour 6 mois de sessions de code avec Claude (inférence seule) → ~1,6 tCO₂eq/an, soit **~18 %** de l'empreinte carbone annuelle d'un Français (claude-carbon, TokenClimate).

**Sources :**
- Luccioni et al., *Estimating the Carbon Footprint of BLOOM* (arXiv:2211.02001, 2022)
- Patterson et al., *Carbon Emissions and Large Neural Networks* (arXiv:2104.10350, 2021)
- Epoch AI, *How Much Does It Cost to Train Frontier AI Models?* (arXiv:2405.21015, 2024)
- DeepSeek-V3 Technical Report (arXiv:2412.19437, 2024)
- UNU-INWEH, *The Environmental Footprint of Data Centers and AI* (2026)
- Mistral AI, ACV Mistral Large 2 (Resilio & Hubblo, 2025)
- Google, données énergie par requête Gemini (2025)
- PEReN, mesures coût du raisonnement (2026)
- Green IT, part IA dans budget carbone UE (2025)
- Gaëtan Wittebolle, *Cheatsheet IA & Climat* (2025) — https://gaetanwittebolle.com/cheatsheet-ia-climat
- Meta, *Llama 4* (2025)

## 2.2 Transparence environnementale : bons et mauvais élèves

### L'opacité généralisée

Selon Luccioni et al. (mai 2025), sur les 20 modèles de langage les plus utilisés (données OpenRouter) :

| Catégorie | Part des usages |
|-----------|----------------|
| Modèles **sans aucune transparence** environnementale | **84 %** |
| Modèles ouverts permettant des mesures tierces (sans publication officielle) | **14 %** |
| Modèles avec données environnementales publiées | **2 %** |

> *« Cela me sidère qu'on puisse acheter une voiture et connaître sa consommation au 100 km, mais qu'on utilise tous ces outils sans avoir la moindre mesure. »* — Sasha Luccioni, Hugging Face

### Les bons élèves

| Acteur | Ce qu'ils publient |
|--------|--------------------|
| **Meta / Llama** | Seul acteur parmi les 20 modèles les plus utilisés à publier directement des données environnementales (Llama 3.3 70B). Publie heures GPU et émissions déclarées, permettant des estimations tierces. |
| **BLOOM / BigScience** | Modèle de référence en transparence : 433 MWh, 30 tCO₂eq documentés et audités (Luccioni et al., 2022). |
| **Hugging Face** | Héberge des modèles open-weights mesurables via des outils comme CodeCarbon. Recherche active sur la transparence (Luccioni). |
| **DeepSeek** | Publie coût (5,6 M$), GPU-hours (2,8M), architecture détaillée dans leur rapport technique. |
| **Mistral AI** | ACV complète de Mistral Large 2 réalisée par Resilio & Hubblo : 20 400 tCO₂eq sur 18 mois. Publie aussi le coût par requête (1,14 gCO₂eq + 45 mL pour 400 tokens). |

### Les opaques

| Acteur | Situation |
|--------|-----------|
| **OpenAI** (GPT-4, GPT-5) | Aucune donnée vérifiable publiée. Sam Altman a avancé 0,34 Wh/requête (juin 2025) sans audit externe ni définition de périmètre. |
| **Google** (Gemini) | Opacité quasi-totale sur les modèles. Premières données partielles sur le coût d'une requête « médiane » publiées été 2025, jugées « intentionnellement sélectives ». |
| **Anthropic** (Claude) | Aucune donnée publiée sur les paramètres, le compute, l'énergie, le coût ou l'empreinte carbone d'aucune version de Claude (3, 3.5, 4, Opus). |
| **Microsoft** (via OpenAI) | Ne publie pas les données d'entraînement des modèles qu'il co-finance. |
| **xAI** (Grok) | Opacité totale. |

### Pourquoi cette opacité ?

Trois raisons identifiées (Bon Pote, 2025) :
1. **Compétitivité** : les détails d'entraînement sont des secrets industriels.
2. **Sécurité** : localisation des datacenters, infrastructure.
3. **Réputation** : masquer des impacts croissants devenus embarrassants.

Cette opacité s'est **dégradée depuis 2022** avec l'intensification de la concurrence post-ChatGPT. Le Stanford Foundation Model Transparency Index montre une légère amélioration moyenne (+19 points, score moyen 58/100 en mai 2024), mais les données environnementales restent le parent pauvre.

**Sources :**
- Luccioni et al., étude transparence environnementale (mai 2025) — cité dans Bon Pote
- Stanford CRFM, *Foundation Model Transparency Index* (mai 2024) — https://crfm.stanford.edu/fmti/May-2024/index.html
- Bon Pote / Welgryn & Alves Da Costa (2025) — https://bonpote.com/intelligence-artificielle-le-vrai-cout-environnemental-de-la-course-a-lia/

## 2.3 Entraînement vs inférence : où est le vrai coût ?

L'entraînement fait les gros titres, mais c'est l'inférence — l'usage quotidien par des centaines de millions d'utilisateurs — qui pèse le plus lourd dans le bilan carbone total d'un modèle.

### Le calcul sur ChatGPT — tous modèles confondus

**Entraînement cumulé connu :**
- GPT-3 : 552 tCO₂eq (mesuré, Patterson 2021)
- GPT-4 : ~25 000 tCO₂eq (estimé, UNU-INWEH 2026)
- GPT-5 : ~42 000 tCO₂eq (projeté, UNU-INWEH 2026)
- **Total minimum : ~67 500 tCO₂eq** — exclut GPT-3.5, GPT-4 Turbo, GPT-4o, GPT-4o mini, o1, o3 (non divulgués)

**Inférence :**
- ~10 000 tCO₂eq/mois, tous modèles confondus (Vert le média, 2024)
- 2,5 milliards de prompts/jour (OpenAI via TechCrunch, juillet 2025)

| Période | Entraînement cumulé connu | Inférence cumulée (~10 000 t/mois) |
|---------|--------------------------|-------------------------------------|
| Entraînement seul | **~67 500 tCO₂eq** | 0 |
| Après 3 mois | ~67 500 t | 30 000 t |
| Après 7 mois | ~67 500 t | **70 000 t** (bascule) |
| Après 12 mois | ~67 500 t | 120 000 t → ratio **×1,8** |

### Pourquoi c'est important

- Même en cumulant tous les entraînements connus (~67 500 t), l'inférence les dépasse en **~7 mois**.
- **80 à 90 %** de la consommation IA totale = inférence (AWS, UNU-INWEH).
- Réduire le **coût par requête** (modèles efficaces, hardware optimisé, localisation bas-carbone) a plus d'impact que réduire le coût d'entraînement.
- Mais chaque **nouvel usage** (agents IA ×60, recherche IA, génération vidéo) multiplie l'inférence — et donc le vrai bilan carbone.
- Seuil de bascule par modèle (Luccioni) : à partir de **~100 millions d'utilisations**, l'inférence dépasse l'entraînement de ce modèle.

**Sources :**
- Patterson et al. (2021) ; Vert le média (2024) ; Luccioni / Hugging Face ; UNU-INWEH (2026)

## 2.4 Facteurs de variation de l'empreinte carbone

Selon Patterson et al. (Google, 2021), le choix combiné de :
- **Architecture du modèle** (dense vs. sparse)
- **Localisation du datacenter** (mix énergétique)
- **Type de processeur** (accélérateurs ML vs. hardware standard)

peut réduire l'empreinte carbone d'un facteur **100 à 1 000×**.

Détails :
- Les réseaux **sparse** consomment **<1/10** de l'énergie d'un réseau dense de taille comparable.
- Les datacenters cloud sont **1,4 à 2× plus efficaces** que les datacenters classiques.
- Les accélérateurs ML sont **2 à 5× plus efficaces** que le hardware standard.
- La fraction d'énergie décarbonée varie de **5× à 10×** selon la localisation, même au sein d'un même pays.

**Source :** Patterson et al. (arXiv:2104.10350, 2021) — https://arxiv.org/abs/2104.10350

## 2.5 Croissance exponentielle du compute d'entraînement

| Métrique | Valeur |
|----------|--------|
| Croissance du compute (modèles notables, 2010–2024) | **4,1×/an** |
| Croissance du compute (modèles frontière, 2010–2024) | **5,3×/an** |
| Croissance du compute (LLM notables, 2017–2024) | **9,5×/an** |
| GPT-3 (mai 2020) | ~3×10²³ FLOP |
| GPT-4 (mars 2023) | ~2×10²⁵ FLOP |
| Gemini Ultra (déc. 2023) | ~5×10²⁵ FLOP |

- Environ **deux tiers des améliorations de performance** des modèles de langage sur la dernière décennie sont attribués au passage à l'échelle du compute.
- Un ralentissement de la croissance du compute frontière a été observé vers **~2018**.

**Source :** Epoch AI, *Training Compute of Frontier AI Models Grows by 4.5x Per Year* (2024) — https://epoch.ai/blog/training-compute-of-frontier-ai-models-grows-by-4-5x-per-year

## 2.6 Énergie par requête : IA vs. recherche classique

- L'efficacité des requêtes IA s'améliore **d'au moins un ordre de grandeur par an**.
- Une requête IA textuelle simple consomme **moins d'électricité que faire tourner une TV** sur la même durée.
- Si toutes les recherches internet utilisaient des requêtes IA textuelles simples : **<4 TWh/an** (<1 % de la consommation actuelle des datacenters).
- Mais les tâches vidéo, raisonnement, et agents IA consomment **des centaines ou milliers de fois plus** d'énergie qu'une requête textuelle simple.

**Source :** IEA, *Key Questions on Energy and AI* (2026)

## 2.7 Inférence vs. entraînement : le coût de la généralité

- Les architectures **génératives et multi-usage** (type GPT, Claude) sont **des ordres de grandeur plus coûteuses** que les systèmes spécialisés à tâche unique, même à nombre de paramètres égal.
- C'est la première comparaison systématique des coûts d'inférence entre catégories de systèmes ML.
- Les auteurs recommandent de peser plus explicitement l'utilité des systèmes généraux face à leur **surcoût environnemental**.

**Source :** Luccioni et al., *Power Hungry Processing: Watts Driving the Cost of AI Deployment?* (ACM FAccT 2024, arXiv:2311.16863) — https://arxiv.org/abs/2311.16863

## 2.8 Consommation d'eau de l'IA

- Entraînement de GPT-3 : **700 000 litres** d'eau douce évaporée.
- Projection 2027 : la demande IA nécessitera **4,2 à 6,6 milliards de m³** de prélèvement d'eau (≈ 4 à 6 fois le Danemark).
- L'empreinte eau de l'IA varie fortement selon le **lieu et le moment** de l'exécution (diversité spatio-temporelle).

**Source :** Li et al., *Making AI Less "Thirsty"* (arXiv:2304.03271, 2023) — https://arxiv.org/abs/2304.03271

## 2.9 Potentiel de l'IA pour réduire les émissions

L'IEA note que l'IA peut aussi contribuer à **réduire** les émissions :

| Application | Impact estimé |
|-------------|---------------|
| Optimisation industrielle | Économies d'énergie supérieures à la consommation totale du **Mexique** |
| Transport (adoption large) | Économies équivalentes à **120 millions de voitures** |
| Bâtiments | **~300 TWh** d'économies (~consommation Australie + Nouvelle-Zélande) |
| Détection de pannes réseau | Réduction des pannes de **30–50 %** |
| Global (cas documentés) | **>13 EJ** d'économies d'ici 2035 (~3 % de la consommation finale mondiale d'énergie) |
| Réduction globale des émissions | Équivalent à **~5 % des émissions liées à l'énergie** en 2035 |

**Source :** IEA, *Energy and AI* (2025) et *Key Questions on Energy and AI* (2026)

**Attention :** ces chiffres sont des **potentiels théoriques maximaux** (projetés), pas des résultats mesurés. L'effet rebond n'est pas pris en compte.

## 2.10 IA spécialisée vs IA généraliste : le vrai clivage

Le problème n'est pas « l'IA » en bloc. C'est la **course aux modèles généraux massifs** déployés à des milliards d'utilisateurs.

### IA spécialisée : des résultats concrets et mesurés

| Cas | Résultat | Type de modèle |
|-----|----------|----------------|
| **AlphaFold** (DeepMind, 2020) | Prédiction de 200 millions de structures protéiques, accélération ×45 000 | Modèle spécialisé, tâche unique |
| **Modèles climatiques IA** | Simulations accélérées de plusieurs ordres de grandeur | Modèles spécialisés, scope réduit |
| **Drug discovery** | Criblage moléculaire réduit de plusieurs années à quelques semaines | IA spécialisée, données ciblées |

Ces IA sont **chirurgicales** : un modèle, une tâche, un coût énergétique maîtrisé. Comme le montre Luccioni (FAccT 2024), les architectures spécialisées sont **des ordres de grandeur moins coûteuses** que les modèles généraux.

### IA généraliste : l'effet rebond annule les gains

- Les promesses d'économies (bâtiments, transport, industrie) reposent sur le déploiement de **LLMs massifs généralistes** (GPT, Gemini, Claude) à des milliards d'utilisateurs.
- Ces modèles sont **des ordres de grandeur plus énergivores** que les IA spécialisées — pour des gains qui restent projetés et non mesurés.
- **L'effet rebond** : le coût d'inférence ÷10/an rend possibles des usages nouveaux (agents ×60, vidéo, recherche IA) qui annulent les gains d'efficacité unitaire.
- Même le cas DeepMind (refroidissement datacenters -40 %) optimise des infrastructures qui **n'existeraient pas sans la course à l'IA généraliste**.

**Sources :**
- Luccioni et al., *Power Hungry Processing* (FAccT 2024)
- DeepMind, AlphaFold (2020)
- IEA, *Energy and AI* (2025)

---

# PARTIE 3 : ENGAGEMENTS DES GRANDES ENTREPRISES TECH

## Microsoft (FY2025)
- **100 %** de la consommation électrique annuelle couverte par des énergies renouvelables.
- Reconstitution de **>14,2 millions de m³** d'eau (dépassant les prélèvements totaux).
- **92 %** du matériel décommissionné réutilisé ou recyclé.
- Achat de **18 millions de tonnes** de crédits carbone (afforestation/reforestation).
- **5,08 millions de tonnes** de retrait permanent de carbone (partenariat Stockholm Exergi).
- Relance de la centrale nucléaire Crane Clean Energy Center pour de l'électricité décarbonée 24/7.

**Source :** Microsoft Sustainability Report 2025 — https://www.microsoft.com/en-us/corporate-responsibility/sustainability/report

## Google (2023–2024)
- Le rapport environnemental 2024 de Google couvre l'année fiscale 2023. Les chiffres précis nécessitent l'accès au PDF complet.
- Google a constaté que ses émissions liées aux datacenters ont **augmenté de 48 % entre 2019 et 2023**, en grande partie à cause de l'IA (rapporté dans la presse en 2024).

**Source :** Google 2024 Environmental Report — https://sustainability.google/reports/google-2024-environmental-report/

---

# PARTIE 4 : SOURCES FRANÇAISES

## 4.1 ADEME / ARCEP — Empreinte environnementale du numérique en France

### Émissions de GES
- Le numérique représente **3 à 4 %** des émissions mondiales de GES.
- En France : **~4 % de l'empreinte carbone nationale** en 2022.
- Périmètre initial ADEME/ARCEP (2022) : **17,2 Mt CO₂eq**.
- Périmètre élargi incluant les datacenters étrangers hébergeant des usages français (janvier 2025) : **29,5 Mt CO₂eq** → **4,4 % de l'empreinte nationale**.

### Projections sans action corrective (étude ADEME-ARCEP)
- L'empreinte carbone du numérique pourrait **tripler entre 2020 et 2050**.
- La consommation d'énergie pourrait **doubler** sur la même période.

### Consommation électrique
- Consommation électrique du numérique en France : **51,5 TWh** → **11 % de la consommation nationale**.
- Hausse de la consommation des datacenters français : **+38 % en 3 ans** (données mai 2026).
- Selon l'ADEME (rapport janv. 2026) : consommation des datacenters français **multipliée par 3,7 d'ici 2035**.
- Cette trajectoire jugée **« incompatible avec l'Accord de Paris »** par l'ADEME.

**Sources :**
- ARCEP, *Empreinte environnementale du numérique* — https://www.arcep.fr/la-regulation/grands-dossiers-thematiques-transverses/lempreinte-environnementale-du-numerique.html
- ADEME / ARCEP, étude prospective numérique 2020–2050

## 4.2 Bon Pote — « Intelligence artificielle : le vrai coût environnemental de la course à l'IA »

*Par Lou Welgryn et Théo Alves Da Costa (Data for Good)*

### Entraînement des modèles — Tableau détaillé

| Modèle | Paramètres | Heures GPU | Consommation | CO₂ |
|--------|-----------|-----------|--------------|-----|
| BLOOM (2022) | 176B | ~1M h | 433 MWh | 30 tCO₂eq |
| Llama 3.1 8B | 8B | 1,46M h | ~400 MWh | 420 tCO₂eq |
| Llama 3.1 70B | 70B | 7M h | ~1,9 GWh | 2 040 tCO₂eq |
| Llama 3.1 405B | 405B | 30,8M h | ~8,6 GWh | 8 930 tCO₂eq |
| GPT-3 (2020) | 175B | — | 1,3 GWh | 552 tCO₂eq |
| GPT-4 (2023) | ~280B | — | ~42 GWh | — |

- Llama 3.1 total : **39 millions d'heures GPU** = 4 500 années de calcul continu.
- GPT-4 : **3 mois** de calcul sur **25 000 GPUs**.
- La puissance requise pour entraîner **double tous les 6 mois** depuis 2012 (Epoch AI).
- Carbone4 : réévaluation des émissions de Llama de **9 000 → 19 000 tCO₂eq** avec un périmètre complet.

### Consommation par type de requête
- Génération de texte : **25×** plus énergivore que classifier un texte.
- Génération d'image : **60×** plus énergivore que générer du texte (~1 à 3 Wh).
- Vidéo 6 sec / 8 fps : **~115 Wh** ≈ recharge de deux ordinateurs portables (AIE).
- **~80 %** de la consommation électrique des datacenters = **inférence** (AWS).
- Seuil : à partir de **~100 millions d'utilisations**, l'inférence dépasse l'entraînement (Luccioni, Hugging Face).

### Modèles de raisonnement (chain-of-thought)
- DeepSeek-R1 : **+87 %** d'énergie vs modèles classiques (MIT Technology Review).
- Modèles CoT : jusqu'à **97× plus énergivores**, génèrent **4,4× plus de mots** en moyenne, **46×** dans les extrêmes.

### Matériel
- GPU H100 Nvidia : **~700 W** (comme un micro-ondes).
- Nvidia : **3,7 millions de GPU** expédiés en 2024 (+1M vs 2023), **>80 % de parts de marché**.

### Eau
- AIE : doublement prévu → **1 200 milliards de litres** consommés en 2030.
- Virginie : consommation eau des datacenters **+60 %** entre 2019 et 2023 (Financial Times).
- Microsoft 2023 : **42 %** de son eau en zones de stress hydrique ; consommation **+34 %** vs année précédente.
- Google : **>⅔** de sa consommation = eau potable.

### Émissions des géants tech
- Google : émissions **×2** depuis 2019.
- Microsoft : **+30 %** depuis 2023 ; **50 % au-dessus** de son objectif affiché.
- Microsoft (méthode « location based » vs « market based ») : **+8 Mt CO₂** cachées, soit **+50 %** de plus que déclaré (Financial Times).

### Nouvelles capacités fossiles
- Global Energy Monitor : **44 GW** de nouveaux projets gaz pour datacenters (dont **37 GW** aux US).
- ExxonMobil : centrale gaz de **1,5 GW** exclusivement pour les datacenters (déc. 2024).
- 3 centrales à charbon (Mississippi + Géorgie) : **8,2 GW** prolongées pour les datacenters.

### Déchets électroniques
- Déchets électroniques actuels : **60 millions de tonnes/an**, seulement **22 %** correctement recyclés.
- IA générative : jusqu'à **+5 millions de tonnes** de déchets supplémentaires d'ici 2030 (Nature Computational Science).

### Pollution locale et santé
- Générateurs diesel en Virginie (10 % capacité) : **14 000 cas d'asthme** supplémentaires/an (UC Riverside & Caltech).
- Projections 2030 IA aux US : **600 000 cas d'asthme** et **1 300 morts prématurées/an** ; coût sanitaire **20 milliards $**.
- Bruit intérieur datacenter : **96 dB(A)** (niveau tronçonneuse).

### Transparence
- **84 %** des usages LLM = modèles sans aucune transparence environnementale (Luccioni et al., mai 2025).
- **90 %** des modèles avancés développés par le privé en 2024 (Stanford HAI).

**Source :** https://bonpote.com/intelligence-artificielle-le-vrai-cout-environnemental-de-la-course-a-lia/

## 4.3 Bon Pote — « IA génératives, 5G, satellites… quelle est la vraie empreinte environnementale du numérique ? »

*Par Gauthier Roussilhe*

### Émissions mondiales du numérique — divergence des estimations

| Source | Année de référence | Émissions | % mondial |
|--------|-------------------|-----------|-----------|
| Freitag et al. | 2020 | 1–2,2 GtCO₂eq (médiane 1,54 Gt) | 1,8–3,9 % |
| Malmodin et al. | 2020 | 764 MtCO₂eq | ~1,4 % |
| Green IT | ~2025 | 1 692–1 962 MtCO₂eq | 3,4 % |

### Centres de données — consommation électrique

| Source | 2020 | 2023 | 2024 | 2030 (proj.) |
|--------|------|------|------|-------------|
| Masanet et al. | 205 TWh | — | — | — |
| IEA (2025a) | — | 300–380 TWh | — | 600–800 TWh |
| IEA (2025b) | — | — | 415 TWh | 945 TWh |

- Datacenters dédiés IA en 2023 : **30–50 TWh** ; projection 2030 : **200–400 TWh**.
- Part dans la consommation mondiale 2023 : **0,1–0,18 %**.

### États-Unis (LBNL, 2025)
- 2018 : 76 TWh → 2023 : **176 TWh** = **4,4 % de la consommation nationale**.
- 2028 : **325–580 TWh** = 6,7–12 % de la consommation nationale.
- Émissions GES 2023 : **61 MtCO₂eq**.
- Eau directe 2020 : 66 M m³ → 2028 : **150–275 M m³**.
- Eau indirecte (liée à l'électricité) 2023 : **800 M m³**.

### France (RTE, 2023)
- 2020 : 10 TWh → 2030 : **15–20 TWh** → 2035 : **23–28 TWh** (~4 % consommation nationale).
- Projections **à réviser à la hausse** : 35 sites identifiés, dont 15 à plus de 750 MW voire 1 GW.

### Semi-conducteurs

| Indicateur | 2015 | 2023 | Évolution |
|-----------|------|------|-----------|
| Consommation énergie (80 % industrie) | 58,3 TWh | 131,3 TWh | **+125 %** |
| Émissions GES | 49,6 MtCO₂eq | 145,2 MtCO₂eq | **+193 %** |

### Objets connectés (IoT)
- Trajectoire fabrication : **22 à 562 MtCO₂eq/an** selon scénario (40–125 milliards d'objets).

**Source :** https://bonpote.com/ia-generatives-5g-satellites-quelle-est-la-vraie-empreinte-environnementale-du-numerique/

## 4.4 Vert le média — « L'IA va-t-elle donner le coup de grâce au climat ? »

- Entraînement de ChatGPT-3 : **5,4 millions de litres** d'eau douce.
- Chaque conversation ChatGPT : **~50 cl** d'eau.
- ChatGPT-3 en fonctionnement : **~10 000 tCO₂eq/mois**.
- ChatGPT-3 entraînement : **552 tCO₂eq** (≈ émissions annuelles de **55 Français**).
- OpenAI : **100 millions d'utilisateurs** hebdomadaires.
- Accord Exxon-Microsoft (Bassin permien) : **+50 000 barils/jour** → **+20 000 tCO₂/jour**.

**Source :** https://vert.eco/climat/lintelligence-artificielle-va-t-elle-donner-le-coup-de-grace-au-climat/ (janvier 2024)

## 4.5 Vert le média — « Face au dérèglement climatique, l'IA n'est pas une solution »

- Campus IA de Fouju (Seine-et-Marne) : **1,4 GW** prévu (≈ 2/3 de tous les datacenters français actuels).
- Objectif France : **28 GW** de puissance installée = moitié du parc nucléaire français.
- Étude Université de Cambridge (mars 2026) : un datacenter peut générer **+9 °C** dans sa zone (îlots de chaleur).
- L'ADEME constate **« très peu de réductions d'émissions permises par le numérique »**.
- Experts cités : **Lou Welgryn** et **Théo Alves Da Costa** (livre *IA : le grand enfumage*, Payot, mai 2026).

**Source :** https://vert.eco/chaleurs-actuelles/intelligence-artificielle/face-au-dereglement-climatique-lia-nest-pas-une-solution-qui-resoudra-quoi-que-ce-soit/ (mai 2026)

## 4.6 Vert le média — Le campus IA de Fouju (Seine-et-Marne)

- **90 hectares** (≈125 terrains de foot), **11 datacenters** de 20 m de hauteur.
- Puissance : **1,4 GW** (≈ 1 réacteur nucléaire type Civaux).
- Consommation = **12× celle de la communauté de communes** actuelle.
- **613 groupes électrogènes** (majoritairement au fioul).
- **514,3 tonnes de fluides frigorigènes** ; fuite estimée 3 %/an → **15 tonnes de PFAS/an** dans l'atmosphère.
- Bilan carbone : **766 000 tCO₂eq/an** (2× les émissions de la communauté de communes).
- Investissement : **50 milliards d'euros**.
- Refroidissement : dry cooling (zéro prélèvement en nappe).

**Source :** https://vert.eco/energie/on-ne-soccupe-pas-de-la-population-en-seine-et-marne-le-futur-plus-grand-datacenter-deurope-electrise-les-associations/ (mai 2026)

## 4.7 The Shift Project — Sobriété numérique

- Croissance énergétique des systèmes numériques : **+9 % par an** (jugée « insoutenable »).
- Rapports de référence : *Lean ICT* (2018) et *Impact de la vidéo en ligne* (2019).

**Source :** https://theshiftproject.org/article/deployer-la-sobriete-numerique-rapport-shift/ (octobre 2020)

## 4.8 Autres sources françaises mentionnées dans les articles

| Source | Contribution | Référence |
|--------|-------------|-----------|
| **Carbone4** | Réévaluation émissions Llama (9 000 → 19 000 tCO₂eq) | Cité dans BonPote |
| **RTE** | Bilan prévisionnel 2023–2035 : datacenters FR 10→23-28 TWh | Cité dans BonPote (Roussilhe) |
| **LBNL** (Lawrence Berkeley National Lab) | Datacenters US : 176 TWh en 2023, projection 325–580 TWh en 2028 | Cité dans BonPote (Roussilhe) |
| **Gauthier Roussilhe** | Chercheur, métaux et histoire environnementale des GPU | BonPote |
| **Sasha Luccioni** (Hugging Face) | Études Power Hungry Processing, transparence environnementale | BonPote, articles académiques |
| **Kate Crawford** | *Contre-Atlas de l'IA* — triple extraction | Citée dans BonPote |
| **Interface** (think-tank allemand) | Données RSE semi-conducteurs agrégées | Cité dans BonPote (Roussilhe) |
| **Malmodin et al.** | Émissions mondiales du numérique : 764 MtCO₂eq en 2020 | Cité dans BonPote (Roussilhe) |

---

# PARTIE 5 : TABLEAU RÉCAPITULATIF DE TOUTES LES SOURCES

## Sources internationales

| # | Auteurs / Organisation | Titre | Année | Type | URL |
|---|----------------------|-------|-------|------|-----|
| 1 | IEA | Energy and AI | 2025 | Rapport institutionnel | https://www.iea.org/reports/energy-and-ai |
| 2 | IEA | Key Questions on Energy and AI | 2026 | Rapport institutionnel | https://www.iea.org/reports/key-questions-on-energy-and-ai |
| 3 | IEA | Digitalisation and Energy | 2017 | Rapport institutionnel | https://www.iea.org/reports/digitalisation-and-energy |
| 4 | IEA | Data Centres and Energy (commentary) | 2019 | Rapport institutionnel | https://www.iea.org/commentaries/data-centres-and-energy-from-global-headlines-to-local-headaches |
| 5 | Strubell, Ganesh & McCallum | Energy and Policy Considerations for Deep Learning in NLP | 2019 | Article académique (ACL) | https://arxiv.org/abs/1906.02243 |
| 6 | Masanet et al. | Recalibrating global data center energy-use estimates | 2020 | Article académique (Science) | https://www.science.org/doi/10.1126/science.aba3758 |
| 7 | Patterson et al. (Google) | Carbon Emissions and Large Neural Networks | 2021 | Article académique | https://arxiv.org/abs/2104.10350 |
| 8 | Luccioni et al. | Estimating the Carbon Footprint of BLOOM | 2022 | Article académique | https://arxiv.org/abs/2211.02001 |
| 9 | Luccioni et al. | Power Hungry Processing: Watts Driving the Cost of AI Deployment? | 2024 | Article académique (FAccT) | https://arxiv.org/abs/2311.16863 |
| 10 | Li et al. | Making AI Less "Thirsty" | 2023 | Article académique | https://arxiv.org/abs/2304.03271 |
| 11 | Epoch AI | Training Compute of Frontier AI Models Grows by 4.5x Per Year | 2024 | Blog / recherche | https://epoch.ai/blog/training-compute-of-frontier-ai-models-grows-by-4-5x-per-year |
| 12 | Epoch AI | How Much Does It Cost to Train Frontier AI Models? | 2024 | Article académique | https://arxiv.org/abs/2405.21015 |
| 13 | DeepSeek | DeepSeek-V3 Technical Report | 2024 | Rapport technique | https://arxiv.org/abs/2412.19437 |
| 14 | Meta | Llama 4 announcement | 2025 | Blog d'entreprise | https://ai.meta.com/blog/llama-4-multimodal-intelligence/ |
| 15 | Microsoft | Sustainability Report 2025 | 2025 | Rapport d'entreprise | https://www.microsoft.com/en-us/corporate-responsibility/sustainability/report |
| 16 | Google | Environmental Report 2024 | 2024 | Rapport d'entreprise | https://sustainability.google/reports/google-2024-environmental-report/ |
| 17 | Shehabi et al. (LBNL) | US Data Center Energy Usage Report | 2024 | Rapport institutionnel | https://datacenters.lbl.gov/ |
| 18 | David Mytton | How Much Energy Do Data Centers Use? | 2022 | Blog / revue de littérature | https://davidmytton.blog/how-much-energy-do-data-centers-use/ |
| 19 | Synergy Research Group | Hyperscale Data Center Count | 2024 | Rapport d'industrie | synergyrg.com |
| 20 | Stanford CRFM | Foundation Model Transparency Index | 2024 | Rapport académique | https://crfm.stanford.edu/fmti/May-2024/index.html |
| 21 | Luccioni et al. | Étude transparence environnementale des LLM | 2025 | Article académique | (cité dans Bon Pote) |
| 22 | Wikipedia | Data center / GPT-4 | — | Encyclopédie | https://en.wikipedia.org/wiki/Data_center |
| 23 | UNU-INWEH | The Environmental Footprint of Data Centers and AI | 2026 | Rapport institutionnel (ONU) | — |
| 24 | Mistral AI / Resilio & Hubblo | ACV Mistral Large 2 | 2025 | Analyse cycle de vie | — |
| 25 | Google | Données énergie par requête Gemini | 2025 | Rapport d'entreprise | — |
| 26 | PEReN | Mesures coût du raisonnement | 2026 | Rapport institutionnel | — |
| 27 | Green IT | Part IA dans budget carbone UE | 2025 | Rapport | — |
| 28 | Falk, Corrêa, Luccioni et al. | Modélisation ACV particules fines IA | 2025 | Article académique | — |
| 29 | Gaëtan Wittebolle | Cheatsheet IA & Climat | 2025 | Synthèse | https://gaetanwittebolle.com/cheatsheet-ia-climat |

## Sources françaises

| # | Auteurs / Organisation | Titre | Année | Type | URL |
|---|----------------------|-------|-------|------|-----|
| 30 | ARCEP / ADEME | Empreinte environnementale du numérique | 2022–2025 | Rapport institutionnel | https://www.arcep.fr/la-regulation/grands-dossiers-thematiques-transverses/lempreinte-environnementale-du-numerique.html |
| 31 | Lou Welgryn, Théo Alves Da Costa (Bon Pote) | Intelligence artificielle : le vrai coût environnemental | 2025 | Article de vulgarisation | https://bonpote.com/intelligence-artificielle-le-vrai-cout-environnemental-de-la-course-a-lia/ |
| 32 | Gauthier Roussilhe (Bon Pote) | IA génératives, 5G, satellites… la vraie empreinte du numérique | 2025 | Article de vulgarisation | https://bonpote.com/ia-generatives-5g-satellites-quelle-est-la-vraie-empreinte-environnementale-du-numerique/ |
| 33 | Vert le média | L'IA va-t-elle donner le coup de grâce au climat ? | 2024 | Article journalistique | https://vert.eco/climat/lintelligence-artificielle-va-t-elle-donner-le-coup-de-grace-au-climat/ |
| 34 | Vert le média | L'IA n'est pas une solution qui résoudra quoi que ce soit | 2026 | Article journalistique | https://vert.eco/chaleurs-actuelles/intelligence-artificielle/face-au-dereglement-climatique-lia-nest-pas-une-solution-qui-resoudra-quoi-que-ce-soit/ |
| 35 | Vert le média | Le futur plus grand datacenter d'Europe (Fouju) | 2026 | Article journalistique | https://vert.eco/energie/on-ne-soccupe-pas-de-la-population-en-seine-et-marne-le-futur-plus-grand-datacenter-deurope-electrise-les-associations/ |
| 36 | The Shift Project | Déployer la sobriété numérique | 2020 | Rapport | https://theshiftproject.org/article/deployer-la-sobriete-numerique-rapport-shift/ |
| 37 | RTE | Bilan prévisionnel 2023–2035 | 2023 | Rapport institutionnel | (cité dans Bon Pote / Roussilhe) |
| 38 | Carbone4 | Réévaluation émissions Llama | — | Analyse | (cité dans Bon Pote) |
| 39 | Lou Welgryn, Théo Alves Da Costa | *IA : le grand enfumage* (livre) | 2026 | Livre (Payot) | — |

---

# PARTIE 6 : CHIFFRES CLÉS À RETENIR

### Datacenters — Monde
1. **415 TWh** en 2024, **485 TWh** en 2025, projection **~945 TWh** en 2030 — les datacenters doubleront leur consommation en 6 ans (IEA).
2. Les serveurs accélérés (IA) représentent **~50 %** de la croissance nette.
3. Émissions actuelles : **180 Mt CO₂** ; projection 2035 : **300–500 Mt CO₂**.
4. Investissements 2024 : **~500 milliards $**, dépassant le pétrole et gaz.

### Datacenters — France
5. Consommation : **10 TWh** (2020) → **23–28 TWh** en 2035 (~4 % consommation nationale) — **à revoir à la hausse** (RTE).
6. Empreinte numérique France : **29,5 Mt CO₂eq** (4,4 % national) en incluant les datacenters étrangers (ADEME/ARCEP 2025).
7. Campus Fouju : **1,4 GW**, **766 000 tCO₂eq/an**, **50 milliards €**.

### IA — Entraînement
8. GPT-3 : **552 tCO₂eq** (≈ 55 Français/an) + **5,4 millions de litres d'eau**.
9. Llama 3.1 405B : **8 930 tCO₂eq**, **8,6 GWh**, **30,8 millions d'heures GPU**.
10. GPT-4 : **~42 GWh** d'entraînement.
11. Le compute d'entraînement croît de **4–5× par an**.

### IA — Usage (inférence)
12. **~80 %** de la consommation IA = inférence (pas entraînement).
13. Modèles de raisonnement (CoT) : jusqu'à **97× plus énergivores** que les modèles classiques.
14. Génération d'image : **60× plus énergivore** que la génération de texte.
15. **84 %** des usages LLM = modèles sans transparence environnementale.

### Eau
16. Projection 2027 : **4,2–6,6 milliards de m³** (≈ 4–6× le Danemark).
17. Projection 2030 : **1 200 milliards de litres** consommés (AIE).

### Pollution et santé
18. Projections 2030 US : **600 000 cas d'asthme** et **1 300 morts prématurées/an** liés aux générateurs diesel des datacenters.
19. Déchets électroniques : **+5 millions de tonnes** supplémentaires d'ici 2030 à cause de l'IA.

### Potentiel positif
20. L'IA pourrait économiser **>13 EJ d'énergie** d'ici 2035 (~3 % consommation finale mondiale) et réduire les émissions de **~5 %** du secteur énergétique.
