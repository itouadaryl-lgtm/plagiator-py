# Phase 1 — Étude atomique du site de l'Institut des Techniques Avancées (ita.ga)

> **Objet du document.** Étudier page par page le site public de l'ITA afin d'en extraire l'identité, l'offre de formation, la terminologie et le système visuel réels, puis d'en déduire les décisions de conception de la plateforme **ITA Integrity** (détection de similarité sur les travaux académiques).
>
> **Règle d'honnêteté appliquée à ce document.** Chaque affirmation ci-dessous provient d'une page effectivement consultée le **1er décembre 2026** (contenu HTML et feuilles de style téléchargés). Rien n'est complété par supposition : les informations manquantes sont signalées comme telles, et les textes réglementaires (CAMES, ministère, normes) ne sont **pas** cités faute de source officielle vérifiée. Conformément à la règle 4 du cahier des charges, aucune règle interne de l'ITA n'est inventée.

---

## 1. Méthode, périmètre et limites

### 1.1 Ce qui a été parcouru

| Bloc | Pages |
| --- | --- |
| Accueil | `/` |
| À propos | `/chiffres`, `/but`, `/fondateur`, `/directeur`, `/listeLaboratoire`, `/faq` |
| Filières industrielles (7) | `/filiereIngenieur`, `/filiereEISI`, `/filiereElectrotechnique`, `/filiereMaintenanceIndustrielle`, `/filiereReseauxTelecommunications`, `/filiereGenieCivil`, `/filiereQualite` |
| Filières tertiaires (6) | `/filiereCCA`, `/filiereGRH`, `/filiereMarketing`, `/filiereBanque`, `/filiereInformatiqueGestion`, `/filiereLogistiqueTransport` |
| Sciences juridiques (2) | `/filiereDroitAffaires`, `/filiereDroitCollectivites` |
| Liste des filières | `/listeFiliere` |
| Admission | `/dossiersLicence`, `/dossiersMaster`, `/tarifsLicence`, `/tarifsMaster`, `/tarifsCycleIngenieur`, `/preInscription` |
| Actualités | `/information` + les 3 articles listés (`detailInformation…LassiRes=10`, `=9`, `=8`) |
| Contact | `/contact` |
| Technique | `robots.txt`, `css/styles.css`, `css/custom.css`, logos `img/logos/logo-inner.png` et `img/logos/footer-light-logo.png` |

### 1.2 Ce qui a été délibérément évité

- **Aucune tentative d'accès** aux zones authentifiées. `/preInscription` n'expose qu'un formulaire public de connexion (« Connexion à votre espace privé ») : il a été observé, pas franchi.
- Aucun formulaire n'a été soumis (ni préinscription, ni contact).
- Aucun scraping massif : une requête par page listée.

### 1.3 Limites techniques constatées

- **`robots.txt` renvoie une page « Page introuvable »** (pas de fichier `robots.txt`). Il n'existe donc aucune consigne d'indexation publiée ; nous n'en avons pas déduit d'autorisation implicite au-delà des pages listées par le cahier des charges.
- La balise racine est `<html lang="en">` alors que tout le contenu est en français (défaut d'accessibilité et de référencement, voir §9.4).
- Le site charge des **compteurs animés** (jQuery `counterup`) : toute capture d'écran ou extraction effectuée pendant l'animation affiche des valeurs intermédiaires fausses. Les chiffres retenus ici sont ceux du **HTML statique**, pas ceux d'une capture. Ce piège a été rencontré en pratique lors de l'étude (voir §3.2).

---

## 2. Identité de l'établissement

### 2.1 Dénomination et positionnement

| Élément | Valeur relevée | Source |
| --- | --- | --- |
| Nom affiché | **Institut des Techniques Avancées** (ITA) | toutes pages, logo + `<title>` |
| Nature | Établissement supérieur privé | `/chiffres` |
| Date de création affichée | **13 décembre 1989** | `/chiffres`, `/directeur` |
| Revendication | « le premier Établissement Supérieur Privé créé au Gabon » | `/chiffres`, `/directeur` |
| Slogan | « Former, c'est notre métier » (pied de page : « Former, c'est notre métier! ») | pied de page de toutes les pages |
| Implantation | Libreville, centre-ville, entre le Ministère de l'Intérieur et l'Office National de l'Emploi, avant l'Avenue de Cointet | `/contact` |
| Contact | `administration@institutita.com` — 062 78 66 00 / 074 39 45 48 | `/contact` |
| Horaires d'ouverture | Lundi–Vendredi 08h00–21h00 ; Samedi 08h00–13h00 | `/chiffres` |
| Note publique Google | 4,1 / 5 (22 avis) — carte intégrée | `/contact` |
| Conception du site | mention « Développé par TOUTSOFT » | pied de page |

### 2.2 Gouvernance affichée

- **Fondateur** : Lassissi ADEBO, désigné au passé (« Feu Lassissi ADEBO ») sur `/directeur`, et présent au présent sur `/but` et `/fondateur`. **Incohérence temporelle à ne pas reproduire** : la plateforme citera le fondateur sans formule temporelle ambiguë, ou reprendra la formule du Directeur Général (« père fondateur Feu Lassissi ADEBO »).
- **Directeur Général** : **Abdel Nasser MABOUAKI ADEBO** (orthographié « Abdel MABOUAKI ADEBO » en sous-titre de la même page — deux graphies coexistent).

### 2.3 Énoncé de mission (reformulé depuis `/but`)

L'ITA se donne pour but de mettre à disposition de la jeunesse et des salariés d'entreprises un ensemble de savoir-faire « commercial, technique, professionnel et managérial », de former des profils « prêts à être opérationnels sur le marché concurrentiel de l'emploi et de l'initiative », et d'accompagner chaque étudiant dans son projet personnel, avec « le sens des initiatives, la prise de responsabilités, la créativité et l'acquisition de valeurs citoyennes ».

**Ce que la plateforme en retient** : le vocabulaire de la **professionnalisation** et de l'**employabilité** est central à l'ITA. Les libellés de l'application (profils d'analyse, recommandations pédagogiques) doivent parler de « mise en conformité avant soutenance », « insertion professionnelle », « exigences du monde professionnel », et non d'un vocabulaire purement disciplinaire.

### 2.4 Partenaires affichés (12 logos sur l'accueil)

UBA, IGIP, M6, Samba, Sobraga, Tanit, Airtel, ANBG, Bacoref, BGFI, CF, GIEBBI.

- **ANBG** est le seul partenaire explicitement qualifié ailleurs sur le site : la FAQ indique que l'ITA « est partenaire de l'ANBG et chaque année notre établissement accueille des boursiers de l'État ». Les autres logos ne sont **pas** légendés : la plateforme ne doit leur attribuer aucune fonction (pas de « partenaire technologique », etc.).
- Aucune page ne publie de convention, de charte ou de règlement d'établissement.

### 2.5 Prix et reconnaissances (affichés sur `/chiffres`)

Quatre cartouches, tous illustrés par **la même image** (`img/content/award-01.jpg`) : « PARIS 2012 GOLD CIENCO 4 », « CAMES 2018 », « Award 2022 », « Award 2023 ».

> **Décision.** L'application ne reprend **aucune** de ces distinctions comme argument, et ne les qualifie pas (ni « accréditation », ni « certification »). Le site les présente sans explication ; nous ne pouvons pas vérifier leur nature. Si l'ITA souhaite les afficher dans l'interface, elles seront reprises mot pour mot depuis cette page, avec la mention « tel qu'affiché sur ita.ga ».

---

## 3. Chiffres clés

### 3.1 Valeurs retenues (HTML statique de `/chiffres`)

| Indicateur | Valeur affichée |
| --- | --- |
| Diplômés | **5 000 +** |
| Laboratoires | **10** |
| Places disponibles | **1 200** |
| Livres (bibliothèque) | **3 000 +** |
| Intervenants | **200 +** |
| Années d'existence | **33 +** |

### 3.2 Incohérences relevées (à ne pas propager)

1. **Compteurs animés** : une extraction ou une capture pendant l'animation renvoie des valeurs intermédiaires (observé : 687, 1, 165, 412, 27, 4 pour les cibles 5 000 / 10 / 1 200 / 3 000 / 200 / 33). Les chiffres « officiels » ne sont lisibles que dans le HTML.
2. **Accueil vs « Qui sommes-nous »** : l'accueil affiche « 5+ salles de cours », « 62+ étudiants », « 187+ livres », « 12+ intervenants » — valeurs visiblement issues du gabarit du site et contredisant `/chiffres` (1 200 places, 3 000+ livres, 200+ intervenants).
3. **Laboratoires** : `/chiffres` annonce 10 laboratoires, `/listeLaboratoire` en liste **8** (Informatique, Essais/Mesures, Électrotechnique, Pneumatique, Mécanique, Génie Civil, Électronique, Télécommunications).
4. **Ancienneté** : « 33 + » années pour un établissement créé en 1989 renvoie à 2022 ; l'indicateur n'a pas été mis à jour.
5. **Corps pédagogique** : « plus de 60 % de professionnels » (`/chiffres`) ; l'accueil parle de « 12+ intervenants » quand `/chiffres` en annonce 200+.

> **Décision produit.** ITA Integrity n'affiche **aucun** de ces chiffres. Ce sont des données de communication de l'établissement, non des données de la plateforme ; les figer dans l'interface créerait une source de vérité concurrente et fausse. Les seuls compteurs affichés par l'application seront **calculés en direct** depuis sa base (documents déposés, analyses en cours, décisions rendues).

---

## 4. Offre de formation

### 4.1 Architecture de l'offre

Trois domaines, **15 filières**, annoncés comme « 07 filières » industrielles, « 06 filières » tertiaires, « 02 filières » en sciences juridiques.

**Domaine industriel (7)**

1. Filières d'ingénieur (cycle ingénieur)
2. Électronique Informatique des Systèmes Industriels (EISI)
3. Électrotechnique
4. Maintenance Industrielle
5. Réseaux Télécommunications
6. Génie Civil
7. Qualité, Hygiène, Sécurité et Environnement (QHSE)

**Domaine tertiaire (6)**

8. Comptabilité-Contrôle-Audit (CCA)
9. Gestion des Ressources Humaines (GRH)
10. Marketing et communication
11. Banque-Finance-Assurance
12. Informatique de Gestion
13. Logistique-Transport-Douane

**Sciences juridiques (2)**

14. Droit des Affaires et Fiscalité
15. Droit des Collectivités Territoriales

### 4.2 Diplômes délivrés

| Diplôme | Niveau affiché | Précisions relevées |
| --- | --- | --- |
| DTS / BTS | Bac +2 | DTS accessible **sans baccalauréat** pour les candidats de niveau Terminal, sous conditions (FAQ, `/dossiersLicence`). Le sigle « DST » apparaît aussi sur plusieurs pages de filières — coquille récurrente pour DTS. |
| Licence professionnelle | Bac +3 | Cursus LMD, mentions professionnelles |
| Master professionnel | Bac +5 | Master 1 et Master 2 ; cours du soir pour L3, M1, M2 |
| Ingénieur | Bac +5 | **2 années de classes préparatoires intégrées** puis spécialisation dès la 3ᵉ année |

### 4.3 Modèle pédagogique affiché

Répartition annoncée sur `/chiffres` :

- Cours théoriques : **40 %**
- Cours pratiques : **30 %**
- Travaux dirigés et travaux pratiques : **20 %**
- Travaux de recherche : **10 %**

Compléments issus de la FAQ :

- Année découpée en **deux semestres d'environ 18 semaines**.
- Organisation en **unités d'enseignement** (LMD) : valider une UE donne tous ses crédits ; sinon seuls les crédits des matières ≥ 10/20 sont acquis ; **périodes de rattrapage** prévues.
- Cours du soir pour L3 / M1 / M2, de **17h00 à 22h00** au plus tard.
- Intégration possible à **tout niveau** après étude de dossier et équivalences ; commission statuant sur la demande.
- Passage possible entre filières sous conditions (date limite annuelle ; rattrapage des matières non communes).

### 4.4 Contenu par filière (extrait fidèle)

| Filière | Axes de la description | Débouchés cités (échantillon) | Entreprises citées |
| --- | --- | --- | --- |
| Ingénieur | Polyvalence, adaptation à l'innovation, accent sur le management ; 2 ans de prépa intégrée puis spécialisation | Automaticien, chef de chantier, chef de projet, électromécanicien, électrotechnicien, informaticien industriel | Aéronautique, automobile, construction mécanique, électricité/électronique, transports, environnement, énergétique, agroalimentaire, BTP |
| EISI | Mathématiques, électronique, manipulations ; « schéma et technologie » ; conception d'ensembles électroniques | *(liste non renseignée sur le site — voir §9.2)* | *(idem)* |
| Électrotechnique | Machines électriques, mesures et essais, schémas d'automatisme, production/transport/distribution de l'énergie, électronique de puissance | Automaticien, électrotechnicien, informaticien industriel… | Idem domaine industriel |
| Maintenance Industrielle | Méthodes de maintenance, analyse fonctionnelle et mécanique, automatisme, génie électrique, GMAO | Chef d'atelier, responsable des stocks, responsable GMAO, animateur qualité / HSE | Idem domaine industriel |
| Réseaux Télécommunications | Conception, installation, gestion, maintenance, commercialisation des réseaux et télécoms | Administrateur systèmes et réseaux, architecte réseau, technicien télécoms, chef de projet | ESN, banques/assurances, télécoms, grande distribution |
| Génie Civil | Bâtiment et travaux publics : ouvrages, mécanique des fluides et hydraulique, géotechnique, topographie, dessin | Chef de chantier, conducteur de travaux TCE, chargé d'affaires | Bâtiment, transports, énergie, chimie |
| QHSE | Management des démarches qualité, sécurité, protection de l'environnement | Responsable qualité / sécurité / environnement / RSE / conformité, animateur HSE, contrôleur qualité | Santé, environnement, énergie, services publics, fabrication et technologies |
| CCA | Économie et droit, finance, comptabilité et contrôle de gestion, pratique de l'outil informatique | Contrôleur de gestion, trésorier, comptable, directeur financier, auditeur financier, gestionnaire de paie | Administration publique, banque, PME/PMI |
| GRH | Trois domaines : gestion du personnel, relations collectives, administration des lois et programmes sociaux | Responsable RH, responsable paie et affaires sociales, consultant RH | PME/PMI, cabinets d'expertise, structures de santé |
| Marketing et communication | Culture générale, techniques du marketing, études de cas concrets | Animateur de vente, assistant/attaché commercial, chef de département en grande distribution | Entreprises avec service client, force de vente, marketing digital |
| Banque-Finance-Assurance | Polyvalence des opérations client, potentiel évolutif vers l'encadrement | Analyste de crédit, analyste financier, chargé de clientèle banque, conseiller financier, courtier | Administration publique, banque, PME/PMI |
| Informatique de Gestion | Systèmes d'exploitation, client-serveur, développement d'applications, génie logiciel ; **PTI (Pratique des Techniques Informatiques)** et **note de synthèse** | Analyste programmeur, développeur, administrateur systèmes/BDD, testeur, développeur web | ESN, banques/assurances, télécoms, grande distribution |
| Logistique-Transport-Douane | Transport de passagers et marchandises (route, rail, eau, air), manutention, entreposage | Responsable de ligne, d'affrètement, des expéditions, de dépôt, de quai, gestionnaire de flotte | Transporteurs terrestres/maritimes/aériens/multimodaux, commissionnaires |
| Droit des Affaires et Fiscalité | Droit des sociétés, droit fiscal, droit comptable, droit des contrats, anglais juridique ; études de cas réels | *(liste du site incohérente — voir §9.2)* | Hôpitaux, mairie, PME/PMI, administration, tribunaux |
| Droit des Collectivités Territoriales | Décentralisation, intercommunalité, professionnalisation des métiers territoriaux ; 4 options annoncées (finances et marchés publics, urbanisme et affaires foncières, RH et communication, administration générale) | Gestionnaire de marchés publics, contrôleur de gestion, chargé d'urbanisme, responsable RH, chargé de recrutement | Hôpitaux, mairie, PME/PMI, administration, tribunaux |

**Points saillants pour la détection :**

- Deux filières produisent explicitement des **documents à code source** : Informatique de Gestion (PTI, note de synthèse, applications client-serveur) et EISI (électronique/automatisme). Le moteur « code source » du cahier des charges est donc **indispensable**, pas optionnel.
- Les filières industrielles produisent des rapports avec **formules, schémas, tableaux de mesures** : la détection d'images/figures sans source et l'exclusion des formules doivent être actives par défaut sur ces profils.
- Les filières tertiaires et juridiques produisent des textes **normatifs et réglementaires** (droit fiscal, droit des sociétés, marchés publics) : le profil doit prévoir l'exclusion des textes de loi reproduits **avec** référence, et la vérification de la conformité de style (APA, ISO 690).
- Le cycle ingénieur impose un **mémoire/projet de fin d'études Bac+5** ; la nature « Mémoire d'ingénieur / projet de fin d'études » du §5.1 du cahier des charges est donc un cas réel, pas théorique.

---

## 5. Admission et tarifs (valeurs réelles, en francs CFA)

### 5.1 Dossiers requis

**Licence 1 / BTS / DTS** — 3 photos d'identité ; photocopie légalisée du baccalauréat ; acte de naissance légalisé ; relevé de notes du baccalauréat légalisé ; bulletins de notes légalisés de Terminale. *(Le baccalauréat n'est pas obligatoire pour le DTS seul.)*

**Licence 2 / BTS / DTS** — mêmes pièces + relevé de notes de la première année pour les étudiants venant d'un autre établissement.

**Licence 3 / Master 1 / Master 2** — demande adressée au Directeur des affaires pédagogiques précisant l'option ; 3 photos ; photocopies légalisées des diplômes ; relevé de notes ; acte de naissance légalisé ; attestation d'emploi pour les professionnels ; CV. *(Master 2 : + relevé de notes de la première année de Master pour les étudiants venant d'un autre établissement.)*

> Remarque : les pages de filières indiquent « une demande manuscrite adressée au **Directeur Général** », alors que `/dossiersLicence` et `/dossiersMaster` indiquent « au **Directeur des affaires pédagogiques** ». Divergence du site, non tranchée ici ; la plateforme n'a pas à la reprendre.

### 5.2 Tarifs annuels affichés

| Cycle | Total annuel | Détail |
| --- | --- | --- |
| Licence 1 / BTS / DTS | **1 260 000** | Inscription 150 000 · Tenue 100 000 · Mutuelle 10 000 · Scolarité 1 000 000 |
| Licence 2 / BTS / DTS | **1 164 000** | Inscription 150 000 · Mutuelle 10 000 · Scolarité 1 004 000 · passage BTS/DTS et soutenance non inclus |
| Licence 3 | **1 650 000** | Inscription 280 000 · Scolarité 1 370 000 · soutenance non incluse |
| Master 1 | **1 750 000** | Inscription 250 000 · Scolarité 1 500 000 |
| Master 2 | **1 950 000** | Inscription 350 000 · Scolarité 1 600 000 · soutenance non incluse |
| Cycle ingénieur — classes préparatoires | **1 600 000** | Inscription 300 000 · Tenue 100 000 · Mutuelle 10 000 · Scolarité 1 190 000 |
| Cycle ingénieur — à partir de la 3ᵉ année | **1 800 000** | Inscription 400 000 · Mutuelle 10 000 · Scolarité 1 390 000 · soutenance non incluse |

Modalités (FAQ) : frais annuels couvrant scolarité et inscription ; **toute année commencée est due en intégralité** ; frais annexes variables (mutuelle, tenue, **encadrement de mémoire ou soutenance**) ; scolarité échelonnable sur **8 mois au plus** ; paiement en espèces, chèque ou virement ; aucune caution pour les boursiers de l'État.

> **Décision.** ITA Integrity ne facture rien et n'affiche aucun tarif. En revanche, la mention « frais de soutenance non inclus » confirme que **la soutenance est un jalon administratif distinct** : la plateforme doit modéliser un état « autorisé à soutenir » séparé de la décision d'intégrité, sans jamais le confondre.

### 5.3 Calendrier (article du 24/07/2026)

Année académique **2026-2027** — démarrage des enseignements :

| Niveau | Date |
| --- | --- |
| Licences 1 et 2 | 19 octobre 2026 |
| Année préparatoire 1 (cycle ingénieur) | 26 octobre 2026 |
| Année préparatoire 2 (cycle ingénieur) | 19 octobre 2026 |
| Licences 3 et Masters 2 | 02 novembre 2026 |
| Masters 1 | **04 janvier 2026** *(date incohérente sur le site : janvier 2026 est antérieur à la rentrée 2026-2027)* |

Inscriptions et réinscriptions 2026-2027 : à partir du **01/08/2026**.

> **Décision.** L'application utilise l'**année académique** comme axe de classement (`2026-2027`) et une date de session libre, jamais ces dates en dur. Les incohérences de calendrier du site ne sont pas recopiées.

---

## 6. Terminologie maison (lexique imposé à l'interface)

| Terme ITA | Sens | Usage dans ITA Integrity |
| --- | --- | --- |
| **Filière** | Programme de formation (ex. « Comptabilité-Contrôle-Audit ») | Libellé du champ de dépôt, des filtres et des statistiques. Jamais « département » ni « spécialité » comme terme principal. |
| **Domaine** | Regroupement : industriel, tertiaire, sciences juridiques | Axe de filtre de premier niveau |
| **Cycle ingénieur** | Cursus Bac+5 en 5 ans, dont 2 ans de prépa intégrée | Valeur de niveau, pas de filière |
| **Année académique** | Ex. « 2026-2027 » | Format `AAAA-AAAA`, obligatoire |
| **Année préparatoire 1 / 2** | Deux premières années du cycle ingénieur | Niveaux proposés dans le sélecteur |
| **Encadreur** | Enseignant qui suit le mémoire (« encadreur académique » dans le cahier des charges) | Rôle + champ du formulaire de dépôt |
| **Tuteur en entreprise** | Professionnel de l'organisme d'accueil | Champ du formulaire (rapports de stage) |
| **Soutenance** | Épreuve orale finale, jalon administratif | État distinct de la décision d'intégrité |
| **Comité de validation** | Instance qui confirme/atténue/aggrave la décision proposée | Rôle applicatif |
| **Note de synthèse / PTI** | Livrables de la filière Informatique de Gestion | Natures de document |
| **DTS / BTS** | Diplômes Bac+2 | Valeurs de niveau ; l'application écrit **DTS** (jamais « DST ») |
| **U.E. / crédits / rattrapage** | Vocabulaire LMD de l'établissement | Utilisé dans les libellés pédagogiques, pas dans les calculs d'intégrité |

**Ton éditorial observé** : institutionnel, respectueux, orienté vers l'étudiant et la famille ; vouvoiement ; phrases complètes ; aucune familiarité ; usage fréquent de « excellence », « rigueur », « insertion professionnelle », « épanouissement ».

---

## 7. Système visuel observé (design system)

### 7.1 Couleurs réellement présentes dans `css/styles.css`

| Rôle | Code | Occurrences / usage observé |
| --- | --- | --- |
| **Vert d'eau (couleur de marque)** | `#2FBFA7` | 70 occurrences — boutons `.butn`, liens, bordures, titres accentués, puces |
| **Vert clair (accent secondaire)** | `#90EE90` | 95 occurrences — chiffres, sous-titres, survols |
| **Bleu nuit (surfaces sombres)** | `#273044` | pied de page, dégradés d'overlay |
| **Encre** | `#232323` | texte courant |
| **Rouge / rose (appels à l'action)** | `#FF497C`, `#F5543F`, `#FC4557` | accents ; le bouton « Préinscription » de l'en-tête est un rouge franc (relevé ≈ `#E13F4C` à l'écran) |
| **Vert du logo** | `#036204` (aplat dominant du fichier `logo-inner.png`, PNG 281×202) | marque seule |
| Neutres | `#FFFFFF`, `#FAFAFA`, `#F7F7F7`, `#EDEDED`, `#E4E4E4`, `#DBDBDB` | fonds, séparateurs |
| Divers gabarit | `#00BAEE`, `#8089FF`, `#FFB606`, `#FF6D34` | résidus du thème acheté, non utilisés comme identité |

`css/custom.css` est **vide (0 octet)** : la personnalisation passe entièrement par `styles.css`.

### 7.2 Typographie et formes

- **Une seule famille déclarée** : `'Montserrat', sans-serif`. Graisses utilisées dans le balisage : `font-weight-500`, `font-weight-700`, `font-weight-800`.
- Boutons `.butn` : fond `#2FBFA7`, texte blanc, **majuscules**, `font-size: 15px`, `font-weight: 800`, **`border-radius: 5px`**, padding généreux (14px 25px 14px 55px) avec icône « + » animée à gauche et à droite.
- Bandeaux : photo plein cadre + **overlay sombre** (`data-overlay-dark="2"` ou `"3"`), titre en très grande taille (`display-1`, blanc, 800), sur-titre en vert clair (`h5 text-secondary`).
- Carrousel : Owl Carousel ; icônes : Font Awesome 5 et Themify.
- Ton visuel : photographies de l'établissement (façade, laboratoires, cour intérieure) plutôt qu'illustrations ; cartes blanches sur fond blanc avec icônes rondes vertes ; séparateurs verticaux gris clair entre les chiffres.

### 7.3 Ce que la plateforme reprend, et ce qu'elle ne reprend pas

**Repris (identité de l'établissement, jamais son code) :**

- Les **couleurs de marque** : `#2FBFA7` (accent principal), `#90EE90` (accent clair, avec parcimonie), `#273044` (surfaces sombres / mode sombre), `#036204` (logo uniquement), `#232323` (encre).
- **Montserrat** pour les titres, les libellés de boutons et les chiffres clés (majuscules, 700/800, léger interlettrage).
- Le **rayon de 5 px** des boutons et le vocabulaire formel de l'ITA (§6).
- Le **logo** : `img/logos/logo-inner.png` (fond clair) et `img/logos/footer-light-logo.png` (fond sombre), à récupérer auprès de l'administration et à stocker dans les assets de l'application — pas de logo générique, pas de logo redessiné.

**Non repris :**

- Le gabarit commercial (Owl Carousel, overlays photo, compteurs animés, résidus de couleurs `#00BAEE`/`#8089FF`).
- Le rouge de préinscription comme couleur d'action : dans une application d'intégrité, le rouge est **réservé aux alertes et aux correspondances critiques**. L'action principale sera en `#2FBFA7`.
- Les compteurs animés de chiffres (voir §3.2) : les indicateurs de la plateforme sont des jauges explicables, pas des animations.

### 7.4 Proposition de jetons (tokens) pour ITA Integrity

| Jeton | Valeur | Rôle |
| --- | --- | --- |
| `--ita-brand` | `#2FBFA7` | action principale, liens, jauges neutres |
| `--ita-brand-strong` | `#1E9C88` *(dérivé, contraste AA sur blanc)* | état pressé, texte sur fond clair |
| `--ita-brand-soft` | `#E7F7F4` *(dérivé)* | fonds de cartes d'information |
| `--ita-accent` | `#90EE90` | mise en avant ponctuelle (jamais du texte sur blanc : contraste insuffisant) |
| `--ita-ink` | `#232323` | texte principal |
| `--ita-ink-soft` | `#575A7B` *(présent dans la feuille de style du site)* | texte secondaire |
| `--ita-surface` | `#FFFFFF` | fond clair |
| `--ita-surface-dark` | `#273044` | fond sombre / mode sombre |
| `--ita-danger` | `#E13F4C` | gravité critique (copie littérale non citée, collusion) |
| `--ita-warning` | `#FFB606` *(présent dans la feuille de style)* | gravité modérée, à arbitrer |
| `--ita-ok` | `#2FBFA7` | légitime / conforme |
| `--radius` | `5px` | boutons, champs, cartes |
| `--font-display` | `Montserrat` 700/800 | titres, chiffres |
| `--font-ui` | `Montserrat` 500 | interface (cohérence maximale avec le site) |

> Note d'accessibilité : `#90EE90` sur blanc ne dépasse pas le rapport de contraste exigé par WCAG 2.2 AA ; il sera utilisé **en fond ou sur `#273044`**, jamais en texte sur fond clair. `#2FBFA7` sur blanc est limite pour du petit texte : le texte principal reste `#232323`, l'accent sert aux éléments non textuels ou aux grandes tailles.

---

## 8. Taxonomie disciplinaire dérivée de l'offre ITA

Cette taxonomie pilote les **profils d'analyse** (§5.4 du cahier des charges), les **exclusions par défaut** et les **styles de citation** proposés.

| Domaine | Filières | Natures de documents dominantes | Style de citation proposé par défaut | Vigilances spécifiques |
| --- | --- | --- | --- | --- |
| **Industriel** | Ingénieur, EISI, Électrotechnique, Maintenance, Réseaux Télécoms, Génie Civil, QHSE | Mémoire d'ingénieur, rapport de PFE, rapport de stage, rapport d'audit/étude technique, support de soutenance | IEEE (ingénierie), APA 7 en variante | Formules et schémas exclus du comptage textuel ; figures sans source ; code d'automatisation ; normes reproduites (à vérifier, non citées) |
| **Tertiaire — gestion/finance** | CCA, Banque-Finance-Assurance | Mémoire de Master, étude de cas, business plan, rapport professionnel | APA 7 ou ISO 690 | Textes réglementaires comptables/fiscaux reproduits avec référence (légitimes) ; données chiffrées non sourcées ; tableaux copiés |
| **Tertiaire — management** | GRH, Marketing et communication, Logistique-Transport-Douane | Mémoire de Master, rapport de stage, étude de cas | APA 7 | Rapports d'entreprise et documents internes de l'organisme d'accueil ; sites institutionnels de l'entreprise |
| **Tertiaire — informatique** | Informatique de Gestion | Projet informatique avec code source, PTI, note de synthèse, rapport de stage | IEEE | **Similarité de code** (identifiants renommés), code *boilerplate* déclaré, documentation copiée depuis des tutoriels |
| **Sciences juridiques** | Droit des Affaires et Fiscalité, Droit des Collectivités Territoriales | Mémoire, dissertation, commentaire d'arrêt, étude de cas | ISO 690 ou APA 7 (droit : note de bas de page) | Citations d'articles de loi et de jurisprudence **légitimes si référencées** ; paraphrase de doctrine ; références fantômes |

**Conséquences techniques immédiates :**

1. Le champ « filière » du formulaire de dépôt est une **liste fermée des 15 filières** ci-dessus, groupée par domaine — pas un champ libre.
2. Le classifieur de suggestion de nature (§5.3) s'appuie sur cette taxonomie : un document déposé en « Informatique de Gestion » déclenche l'analyse de code ; un document en « Génie Civil » déclenche l'analyse de figures et de formules.
3. Les **styles de citation** proposés par défaut sont une recommandation de conception, **pas** une règle de l'ITA : aucune page publique de l'établissement n'impose un style de citation. L'administrateur doit pouvoir changer le style par filière, et l'interface doit indiquer « style proposé par défaut, modifiable ».

---

## 9. Écarts, incohérences et zones non vérifiables

### 9.1 Absence de cadre d'intégrité publié (point le plus important)

Le site public de l'ITA **ne publie** :

- ni règlement des études,
- ni charte d'intégrité académique,
- ni politique de plagiat,
- ni « référentiel de validation des mémoires » en huit piliers,
- ni procédure disciplinaire,
- ni texte du CAMES ou d'un ministère.

> **Conséquence non négociable.** Le « référentiel ITA en huit piliers » cité par le cahier des charges **ne peut pas être présenté comme un document officiel existant**. La plateforme doit :
> 1. permettre à l'administrateur de **téléverser et versionner** ce référentiel (fonction prévue au §8 du cahier des charges) ;
> 2. embarquer, tant qu'aucun document n'est téléversé, une **grille de conformité par défaut explicitement étiquetée « proposition à valider par le comité de l'ITA »**, jamais « référentiel officiel » ;
> 3. ne citer **aucun** texte réglementaire externe sans source vérifiée (voir `docs/politique-seuils.md`, phase 2).

### 9.2 Contenus manifestement erronés sur le site (à ne pas recopier)

| Page | Constat |
| --- | --- |
| `/filiereEISI` | Les listes « Débouchés » et « Types d'entreprises » contiennent du contenu de gabarit anglophone sans rapport : « Basic knowledge of marketing / Basic of business / Pen and paper for taking notes / Internet connection / No digital marketing required! ». |
| `/filiereMarketing` | Deux paragraphes identiques répétés (« Pour ce programme, nous délivrons des diplômes de licence et de master professionnels… DST »). |
| `/filiereDroitAffaires` | Les débouchés listés (secrétaire de mairie, chargé de l'urbanisme, instructeur du droit des sols…) sont ceux d'une filière de **collectivités territoriales**, pas de droit des affaires et fiscalité. |
| `/filiereMaintenanceIndustrielle` | La description s'ouvre sur « … Réparer les pannes » avec des points de suspension en début de phrase (texte tronqué à la source). |
| `/filiereGRH` | Le « troisième domaine » est répété deux fois. |
| Plusieurs filières | Sigle **« DST »** au lieu de « DTS ». |
| `/tarifsMaster` | Fragment HTML visible dans le texte : « valables une année/span> ». |
| Toutes pages | `<html lang="en">`, `<title>` terminé par un guillemet parasite (`… Ecole supérieure"`). |
| En-tête | Le lien « Accueil » pointe tantôt vers `/connexion`, tantôt vers `/contact` selon la page. |

**Décision** : ces défauts sont documentés ici pour mémoire ; l'application ne s'appuie sur aucune de ces formulations. Les descriptions de filières reprises dans l'interface (fiches d'aide au dépôt) seront limitées aux éléments **cohérents et non contradictoires**, et reformulées.

### 9.3 Éléments non vérifiables

- Nature exacte des distinctions « PARIS 2012 GOLD CIENCO 4 », « CAMES 2018 », « Award 2022 », « Award 2023 ».
- Rôle des partenaires autres que l'ANBG.
- Existence, contenu et statut d'un règlement d'intégrité interne.
- Accréditations et agréments (le site affirme des formations « agréées tant sur le plan national qu'international » sur l'accueil, sans pièce justificative) — **cette affirmation ne sera pas reprise dans l'application**.
- Contenus des pages `/laboInformatique`, `/laboEssaiMesure`, etc. (non listées au cahier des charges ; seuls leurs intitulés ont été relevés via `/listeLaboratoire`).

### 9.4 Recommandations d'accessibilité à ne pas hériter

Le site souffre de plusieurs manques (langue déclarée erronée, textes alternatifs vides — `![...]` dans toutes les images, liens `href="#!"`, doublons de navigation). ITA Integrity vise WCAG 2.2 AA : langue `fr`, textes alternatifs utiles, focus visible, contrastes vérifiés, navigation clavier complète. **Aucun de ces défauts n'est repris.**

---

## 10. Tableau de synthèse « page → informations utiles → impact sur l'application »

| Page | Informations utiles extraites | Impact direct sur ITA Integrity |
| --- | --- | --- |
| `/` | Slogan, 3 domaines, promesse « Former, c'est notre métier », partenaires, actualités, chiffres (incohérents) | Écran de connexion : logo + slogan + mention « Institut des Techniques Avancées » ; pas de chiffres de communication |
| `/chiffres` | Création 13/12/1989, 3 domaines, 15 filières (07/06/02), 4 diplômes, modèle 40/30/20/10, 10 laboratoires, horaires | Liste des filières et niveaux du formulaire de dépôt ; bloc « À propos » de la page d'accueil applicative |
| `/but` | Mission, valeurs (initiative, responsabilité, créativité, citoyenneté), pédagogie à effectifs réduits | Ton des messages pédagogiques et des recommandations de correction |
| `/fondateur` | Citation de vision du fondateur (adéquation formation-emploi) | Page « À propos de la plateforme » ; citation exacte, attribuée |
| `/directeur` | Création 1989, « Feu Lassissi ADEBO », valeurs « discipline, compétence, rigueur, éthique professionnelle » | Vocabulaire de la charte d'usage de la plateforme ; appui explicite à l'« éthique professionnelle » |
| `/listeLaboratoire` | 8 laboratoires nommés (Informatique, Essais/Mesures, Électrotechnique, Pneumatique, Mécanique, Génie Civil, Électronique, Télécommunications) | Aide au choix de filière lors du dépôt ; contexte pour les rapports techniques |
| `/faq` | LMD, UE/crédits/rattrapage, semestres de 18 semaines, cours du soir 17h–22h, boursiers ANBG, intégration à tout niveau, paiement en 8 fois | Champ « niveau » et « année académique » ; messages d'aide du formulaire ; aucune donnée tarifaire |
| `/listeFiliere` | Les 15 filières et leurs 3 domaines | Source unique de la liste fermée « filière » |
| 13 pages `/filiere…` | Descriptions, débouchés, conditions d'admission par niveau | Fiches d'aide au dépôt ; **taxonomie disciplinaire** (§8) ; profils d'analyse par défaut |
| `/dossiersLicence`, `/dossiersMaster` | Pièces exigées par niveau | Non repris (l'application ne gère pas les inscriptions) ; utile pour nommer les niveaux |
| `/tarifsLicence`, `/tarifsMaster`, `/tarifsCycleIngenieur` | Montants réels, « soutenance non incluse », échelonnement 8 mois | Aucun affichage tarifaire ; confirme que la **soutenance** est un jalon distinct → état « autorisé à soutenir » séparé |
| `/preInscription` | Portail de connexion à l'espace privé (e-mail + mot de passe, mot de passe oublié, inscription) | Modèle d'ergonomie de connexion ; **aucune** réutilisation du mécanisme (authentification propre, JWT + 2FA) |
| `/information` + 3 articles | Année académique 2026-2027, dates de rentrée, inscriptions à partir du 01/08/2026 | Format `AAAA-AAAA` obligatoire ; valeurs par défaut du sélecteur d'année académique |
| `/contact` | Adresse, e-mails, téléphones, carte, formulaire | Pied de page de l'application (coordonnées réelles de l'ITA) |
| `css/styles.css` | Palette `#2FBFA7`, `#90EE90`, `#273044`, `#232323`, rouge d'action ; Montserrat ; rayon 5 px ; boutons majuscules 800 | **Design system** (§7) : jetons, typographie, formes |
| `img/logos/*.png` | Logo vert foncé `#036204`, deux variantes (fond clair / fond sombre) | Logo officiel de l'interface et des exports PDF |
| `robots.txt` | Absent (404) | Aucune contrainte d'indexation ; aucune conclusion sur les zones privées |

---

## 11. Décisions verrouillées à l'issue de la phase 1

1. **Identité** : nom « Institut des Techniques Avancées », slogan « Former, c'est notre métier », logo officiel, palette `#2FBFA7` / `#90EE90` / `#273044` / `#232323`, Montserrat, rayon 5 px. Le rouge est réservé aux alertes.
2. **Liste fermée des 15 filières** et des 4 diplômes (DTS/BTS, Licence pro, Master pro, Ingénieur), groupés en 3 domaines.
3. **Année académique** au format `AAAA-AAAA`, avec 2026-2027 comme valeur par défaut.
4. **Vocabulaire** : filière, domaine, cycle ingénieur, année préparatoire, encadreur, tuteur en entreprise, soutenance, comité de validation, DTS (jamais DST).
5. **Aucun chiffre de communication** de l'établissement n'est affiché dans l'application ; tous les compteurs sont calculés depuis la base.
6. **Aucun texte réglementaire externe** n'est cité sans vérification ; le référentiel en huit piliers est un **document à téléverser**, avec une grille par défaut explicitement étiquetée « proposition à valider par le comité ».
7. **Aucune règle interne de l'ITA** n'est inventée : les seuils et la procédure sont configurables et versionnés, et le rapport rappelle que la décision appartient à un humain.

---

## 12. Compte rendu de phase

| Élément | État |
| --- | --- |
| Pages publiques listées au cahier des charges | **Toutes parcourues** (25 pages + 3 articles + `robots.txt` + feuille de style + logos) |
| Zones privées | **Non franchies** (portail observé seulement) |
| Palette et typographie | Extraites du CSS réel, vérifiées par capture d'écran et décodage du logo |
| Chiffres clés | Extraits du HTML statique ; incohérences du site documentées |
| Textes réglementaires | **Aucun cité** (aucune source officielle disponible) |
| Livrable | `docs/00-etude-ita.md` (ce document) |

**Phase 2 livrée (1er décembre 2026)** : `docs/politique-seuils.md` — recherche de 25 sources (COPE, ENAI, ORI, Turnitin, Crossref, universités, CAMES, droit gabonais) et référentiel de seuils, de signaux et de procédure, avec réserve explicite sur l'absence de pourcentage universel.

**Prochaine étape (phase 3)** : architecture technique, modèle de données, API, design system et maquettes.
