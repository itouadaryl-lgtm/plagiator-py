# Phase 2 — Politique de seuils et de décision

## ITA Integrity — Référentiel de similarité, de signaux et de procédure

> **Statut du document.** Proposition de conception rédigée le **1er décembre 2026** pour l'Institut des Techniques Avancées (ITA). Elle n'est **pas** une politique officielle de l'ITA, **pas** un avis juridique et **pas** une norme internationale. Elle doit être validée par le comité de l'ITA avant toute application.
>
> **Règle d'honnêteté.** Chaque affirmation est rattachée à une source consultée le 1er décembre 2026. Les seuils proposés sont étiquetés `[PROPOSITION ITA INTEGRITY]` et ne sont jamais présentés comme des normes. Les seules règles présentées comme contraignantes sont la règle CAMES des 20 % et les obligations légales gabonaises, citées avec leur portée exacte. Aucune règle interne de l'ITA n'est inventée : le site public de l'établissement ne publie ni règlement des études, ni charte d'intégrité, ni politique de plagiat (phase 1, §9.1).

---

## Fiche signalétique

| Champ | Valeur |
| --- | --- |
| Document | `docs/politique-seuils.md` |
| Version | `1.0.0-proposition` |
| Statut | Proposition à valider par le comité de l'ITA |
| Date de rédaction | 1er décembre 2026 |
| Périmètre | Travaux académiques de l'ITA : 3 domaines, 15 filières, 4 diplômes |
| Sources | 25 sources primaires et institutionnelles, consultées le 1er décembre 2026 |
| Remplace | Aucun document antérieur : l'ITA ne publie pas de politique de plagiat |
| Documents liés | `docs/00-etude-ita.md` (phase 1) |
| Prochaine étape | Phase 3 — architecture, modèle de données, API, design system |

### Comment lire ce document

Cinq étiquettes sont utilisées dans tout le document :

| Étiquette | Signification |
| --- | --- |
| `[NORME VÉRIFIÉE]` | Règle officielle, source primaire, portée explicitée. |
| `[PRATIQUE OBSERVÉE]` | Seuil publié par un établissement ou un éditeur ; non universel. |
| `[PROPOSITION ITA INTEGRITY]` | Choix de conception à valider par le comité ; jamais présenté comme une norme. |
| `[LIMITE TECHNIQUE]` | Constat documenté sur les outils de rapprochement textuel. |
| `[DÉCISION VERROUILLÉE]` | Décision de phase 1 ou de phase 2, non négociable sans nouvelle délibération. |

---

## Sommaire

0. Résumé exécutif
1. Méthode, périmètre et vocabulaire
2. Ce que disent les autorités
3. Pourquoi un pourcentage unique est trompeur
4. Le cadre CAMES : la seule règle chiffrée vérifiée
5. Le modèle ITA Integrity : multi-signaux, pas un score unique
6. Procédure de décision
7. Cas particuliers et règles d'interprétation
8. Cadre juridique et éthique gabonais
9. Qualité, biais et amélioration continue
10. Modèle de configuration et pont vers la phase 3
11. Décisions verrouillées à l'issue de la phase 2
12. Questions à trancher par le comité de l'ITA
13. Compte rendu de phase
Annexe A — Registre des sources
Annexe B — Checklist de revue
Annexe C — Glossaire

---

## 0. Résumé exécutif

Dix constats structurent ce document.

1. **Il n'existe pas de pourcentage universel de plagiat.** COPE refuse explicitement de fixer un pourcentage de référence ; ORI ne poursuit pas les phrases méthodologiques communes ; ENAI rappelle qu'un score élevé peut correspondre à un travail original et qu'un score nul peut cacher un plagiat ; Turnitin écrit qu'il « ne vérifie pas le plagiat » ; Crossref calcule un simple rapport mots correspondants / mots totaux. `[NORME VÉRIFIÉE]`
2. **Le pourcentage global est un signal de tri, pas une décision.** Un mémoire à 32 % peut ne contenir aucun plagiat ; un document à 8 % peut contenir un paragraphe copié non cité. La nature, la concentration, la longueur et l'attribution des correspondances comptent davantage que le chiffre. `[NORME VÉRIFIÉE]`
3. **Le CAMES fixe une règle réelle, mais circonscrite.** Dans le guide GEE-CC 2024-2028, un taux de plagiat ou de similitude **≥ 20 %** dans une production scientifique rend un dossier de candidature irrecevable. Cette règle vise les **dossiers CCI des enseignants-chercheurs**, pas les travaux des étudiants de l'ITA. `[NORME VÉRIFIÉE]`
4. **Le CAMES se déclare non associé aux évaluateurs privés.** Une note de 2022 précise que le CAMES « n'est associé ni de près ni de loin à aucun évaluateur privé de détection de plagiat ». Le certificat doit être établi par l'institution ou une structure agréée. ITA Integrity est un outil, pas une autorité. `[NORME VÉRIFIÉE]`
5. **La grille de l'ITA est une proposition.** Les seuils étudiants proposés (10 % / 25 % pour le taux net, 3 % / 10 % pour la similitude non attribuée, 3 % / 5 % pour la concentration, 50 / 100 mots pour le plus long passage) sont des **déclencheurs de revue**, pas des seuils de plagiat. Ils sont versionnés, configurables et explicitement étiquetés « proposition à valider ». `[PROPOSITION ITA INTEGRITY]`
6. **La décision appartient à un humain.** La loi gabonaise n° 001/2011 interdit qu'une décision produisant des effets juridiques soit prise sur le seul fondement d'un traitement automatisé. Une sanction académique peut produire de tels effets : elle exige une revue humaine, une audition et une motivation. `[NORME VÉRIFIÉE]`
7. **Les citations et la bibliographie ne sont pas du plagiat.** Elles sont exclues du score **uniquement si elles sont correctement attribuées** ; une citation sans guillemets ni référence reste une similitude non attribuée. `[PROPOSITION ITA INTEGRITY]`
8. **L'IA est un indicateur séparé, pas un score de plagiat.** Turnitin reconnaît que son détecteur peut se tromper, ne surface pas les scores inférieurs à 20 % et déconseille d'en faire la seule base d'une sanction ; l'Université de Waterloo a désactivé la détection IA en septembre 2025. ITA Integrity ne produit pas de « pourcentage de plagiat IA ». `[NORME VÉRIFIÉE]` + `[LIMITE TECHNIQUE]`
9. **Le local-first est un avantage juridique.** La loi 001/2011 encadre la confidentialité, la sécurité, la conservation et les décisions automatisées. Héberger les documents à l'ITA réduit les transferts transfrontaliers et facilite la conformité, à condition de déclarer le traitement à la CNPDCP. `[NORME VÉRIFIÉE]`
10. **La procédure compte autant que le score.** Triage → lecture humaine → audition de l'étudiant → avis du comité → décision motivée → voie de recours. Chaque étape produit une trace auditable. `[DÉCISION VERROUILLÉE]`

---

## 1. Méthode, périmètre et vocabulaire

### 1.1 Question posée

La phase 1 a établi l'identité, l'offre de formation et le système visuel de l'ITA. La phase 2 répond à une question différente :

> **À partir de quels signaux, selon quelles règles et selon quelle procédure ITA Integrity peut-il signaler un risque de plagiat sans se substituer au jugement académique ?**

Cette question comporte trois sous-questions :

1. **Quelles règles externes existent réellement ?** (CAMES, droit gabonais, normes d'édition, pratiques universitaires.)
2. **Quels signaux sont techniquement fiables, et avec quelles limites ?** (similarité, citations, code, figures, IA.)
3. **Quelle procédure garantit l'équité, la traçabilité et le droit de réponse ?**

### 1.2 Sources consultées

Le registre complet figure en annexe A. Les sources se répartissent en six familles :

| Famille | Sources principales | Ce qu'elles établissent |
| --- | --- | --- |
| Organismes d'éthique | COPE, ORI, ENAI | Absence de seuil universel ; primat de la nature et du degré ; revue humaine. |
| Éditeurs et outils | Crossref/iThenticate, Turnitin, Compilatio | Formule du score ; filtres ; faux positifs ; limites des détecteurs. |
| Universités | Waterloo, Paris 1, Strasbourg, Elizade, Khon Kaen | Pratiques locales variables ; seuils conditionnels et multi-critères. |
| Régional | CAMES (GEE-CC 2024-2028, note 2022, pays membres) | Règle des 20 % pour les dossiers CCI ; certificat ; non-endossement des outils privés. |
| Droit gabonais | Loi 001/2011, loi 1/87, OAPI | Données personnelles ; décision humaine ; droit d'auteur ; dépôt des œuvres. |
| Recherche | Habibzadeh 2023 (J Korean Med Sci) | Cas réel de 32 % sans plagiat ; absence de seuil unique. |

### 1.3 Ce que ce document n'est pas

- **Pas une politique officielle de l'ITA.** Le comité doit adopter, modifier ou rejeter chaque proposition.
- **Pas un avis juridique.** Les articles cités sont vérifiés, mais leur application au cas précis de l'ITA doit être confirmée par un juriste et, le cas échéant, par la CNPDCP.
- **Pas une norme internationale.** Les seuils d'autres établissements sont des pratiques locales, pas des standards.
- **Pas un substitut au jugement académique.** Aucun score, seul, ne caractérise un plagiat.

### 1.4 Vocabulaire de travail

| Terme | Définition opérationnelle |
| --- | --- |
| **Similitude** | Ensemble des passages d'un document qui ressemblent à des passages d'autres documents indexés. Une similitude peut être légitime (citation, texte officiel, formule courante). |
| **Plagiat** | Appropriation d'idées, de mots, de données ou d'œuvres sans attribution appropriée, avec l'effet de tromper le lecteur sur la contribution de l'auteur. |
| **Rapprochement textuel** | Opération technique qui produit un rapport de similitudes ; ne détecte pas le plagiat. |
| **Similitude non attribuée (SNA)** | Similitude qui n'est ni placée entre guillemets ni accompagnée d'une référence identifiable. C'est le signal central de risque. |
| **Taux net (TSN)** | Part du texte qui reste similaire après exclusion de la bibliographie, de la table des matières, des passages correctement cités et du texte de gabarit. |
| **Concentration sur une source (CSS)** | Part du texte similaire provenant de la source la plus représentée. |
| **Plus long passage continu (LPC)** | Nombre de mots du plus long bloc contigu de texte similaire. |
| **Auto-plagiat / recyclage** | Réutilisation de son propre texte antérieur sans transparence ni référence. |
| **Collusion** | Travail produit avec d'autres alors que le travail individuel était exigé, ou soumission du travail d'un tiers. |
| **Commande de travaux / ghostwriting** | Production d'un travail par un tiers, rémunéré ou non, présenté comme sien. |
| **Indice IA** | Indicateur statistique de probabilité de génération par IA ; distinct de la similitude, non fiable à lui seul. |
| **Faux positif** | Document signalé à tort comme problématique. |
| **Faux négatif** | Plagiat non détecté par l'outil. |

---

## 2. Ce que disent les autorités

### 2.1 COPE : aucun pourcentage de référence

Le Committee on Publication Ethics (COPE) a publié le 20 août 2024 une position intitulée *Determining acceptable levels of plagiarism/duplication*. Sa phrase centrale est sans ambiguïté :

> « COPE does not recommend using a specific percentage of duplication or overlap as a benchmark for conducting an investigation. Instead, the editor should look at the nature and degree of duplication. » — COPE, 2024.

COPE ajoute que :

- une duplication **dispersée en courtes phrases** peut être moins préoccupante qu'une duplication **concentrée dans plusieurs paragraphes ou sections** ;
- l'usage limité de phrases identiques décrivant une **méthodologie courante** peut ne pas justifier d'enquête ;
- le **type d'article** et les **normes disciplinaires** doivent être pris en compte ;
- une thèse déposée dans un dépôt institutionnel peut être réutilisée selon la politique de la revue ;
- la **propriété intellectuelle** de la thèse doit être clarifiée (étudiant, équipe, institution).

**Conséquence pour ITA Integrity.** Le produit ne peut pas afficher un « seuil de plagiat » unique. Il doit afficher des **signaux** et une **grille de revue**, avec la nature et le degré comme premiers critères.

### 2.2 ORI : la copie substantielle non attribuée

L'Office of Research Integrity (ORI) américain définit le plagiat comme :

> « the theft or misappropriation of intellectual property and the substantial unattributed textual copying of another's work. »

ORI précise que la copie doit être **substantielle** et **non attribuée**, et qu'elle doit **induire le lecteur en erreur** sur la contribution de l'auteur. Il ajoute :

> « ORI generally does not pursue the limited use of identical, or nearly-identical phrases which describe a commonly-used methodology or previous research because ORI does not consider such use as substantially misleading to the reader or of great significance. »

**Conséquence.** Les formules méthodologiques courantes, les définitions standard et les enchaînements techniques ne doivent pas déclencher à eux seuls une procédure. Le produit doit distinguer la **similarité de fond** de la **similarité de forme**.

### 2.3 ENAI : le rapprochement textuel n'est pas un détecteur de plagiat

Les *General Guidelines for Academic Integrity* du European Network for Academic Integrity (ENAI, version 1.1, septembre 2019) consacrent une section entière au « text-matching software ». Les constats sont directs :

> « “Text-matching software” is sometimes mistakenly called “plagiarism detection software” or a “plagiarism checker”. […] calling them “plagiarism detectors” misleads academia by suggesting that software can detect plagiarism itself, which is not true. »

> « It is essential to note that not all similarities that are highlighted by text-matching software are due to plagiarism. Similarity reports should be carefully examined by humans. »

> « There might be fully plagiarized documents with a very low similarity score […] as well as cases not constituting plagiarism with very high similarity score. »

> « It is not possible to merely depend on the capabilities of text-matching software in cases of heavily disguised plagiarism such as paraphrased, translated or idea plagiarism. »

ENAI signale deux problèmes majeurs :

1. **Un score élevé peut être injuste** : des phrases courantes de quatre ou cinq mots peuvent être signalées ; sans le contexte, l'accusation est injustifiée.
2. **Un score nul peut être trompeur** : sources absentes du corpus, PDF mal converti, texte masqué par des homoglyphes, plagiat soigneusement déguisé.

ENAI recommande aussi :

- de privilégier la **prévention** sur la détection et la sanction ;
- d'utiliser **plusieurs outils** lorsque la langue n'est pas l'anglais ;
- d'informer les étudiants lorsque leurs travaux sont déposés dans un dépôt consulté par un outil ;
- de vérifier les **droits d'auteur** et les conditions de dépôt.

**Conséquence.** ITA Integrity doit afficher un avertissement permanent : « similarité ≠ plagiat », et ne jamais présenter un score comme une conclusion. Le produit doit aussi couvrir le français et l'anglais, et signaler les limites de la détection translingue.

### 2.4 Crossref / iThenticate : une division, pas un jugement

La documentation Crossref Similarity Check explique :

> « The system takes the number of matching words found within the document and divides it by the document's total word count to produce the Similarity Score percentage. »

> « If you apply exclusion options to the document, the system removes all matches for the exclusion option logic and recalculates the Similarity Score percentage. »

Autrement dit :

- le score dépend du **corpus** indexé ;
- il dépend des **filtres** appliqués (bibliographie, citations, petits matches) ;
- il **change** si l'on modifie les filtres ;
- il n'est **pas comparable** d'un outil à l'autre.

**Conséquence.** Le produit doit afficher le **périmètre exact** de l'analyse : corpus, filtres, langue, version de l'algorithme, date. Un score sans ces métadonnées est ininterprétable.

### 2.5 Turnitin : « nous ne vérifions pas le plagiat »

Le guide officiel de Turnitin est explicite :

> « Turnitin does not check for plagiarism in writing. We do check all submissions against our database. If any text in a submission is similar to one of our sources, these matches are highlighted for you to review. »

> « The similarity score is simply the percentage of text in a submission that matches other sources. »

Turnitin précise que :

- même les citations entre guillemets et les références apparaissent comme des correspondances ;
- un devoir peut avoir 20 % parce qu'un passage a été copié, ou 22 % parce que des citations sont correctement référencées ;
- un devoir peut avoir 53 % à cause d'une bibliographie extensive et de citations nombreuses ;
- un score de 100 % peut correspondre à un dépôt antérieur du même étudiant, et doit être filtré.

**Conséquence.** Le produit doit permettre d'exclure les dépôts antérieurs du même étudiant, la bibliographie et les citations correctement attribuées, tout en conservant la trace de ce qui a été exclu.

### 2.6 Les universités : des pratiques locales, souvent conditionnelles

Les établissements publiés ne convergent pas vers un chiffre unique. Le tableau ci-dessous montre la variété réelle des règles ; il relève de la `[PRATIQUE OBSERVÉE]`, pas d'une norme universelle.

| Établissement | Document visé | Règle publiée | Source |
| --- | --- | --- | --- |
| **CAMES** (19 pays, Gabon depuis 1968) | Dossiers CCI des enseignants-chercheurs | Taux de plagiat ou de similitude **≥ 20 %** → dossier irrecevable | GEE-CC 2024-2028, p. 17 ; CAMES, *Pays membres* |
| **Université Paris 1 Panthéon-Sorbonne** | Travaux étudiants (Compilatio) | Jusqu'à **14 %**, le pourcentage est considéré comme correct et correspondant à des citations | Fiche EPI, v1.2, 5 nov. 2025, p. 5 |
| **Université de Strasbourg** | Travaux étudiants (Compilatio) | **< 10 %** vert ; **10–24 %** orange ; **> 25 %** rouge ; seuils par défaut modifiables | Documentation Compilatio, *Analyse et résultats* |
| **Elizade University** (Nigeria) | Mémoires et thèses de troisième cycle | Source unique **≤ 3 %** ; score global **≤ 20 %** ; IA **≤ 20 %** ; plagiat manifeste interdit quel que soit le score | *Plagiarism and AI Policy* |
| **Khon Kaen University** (Thaïlande) | Thèses et mémoires | Doctorat **≤ 20 %** ; master **≤ 30 %** ; références et travaux antérieurs du même étudiant exclus ; au-delà de **5 %**, révision possible | Annonce n° 173/2025, 20 août 2025 |
| **University of Waterloo** (Canada) | Travaux étudiants | « Aucun pourcentage ni couleur ne peut établir qu'un plagiat a eu lieu » ; détection IA désactivée en septembre 2025 | *Turnitin and iThenticate* |

Ce tableau ne dit pas « choisissez 20 % ». Il dit trois choses :

1. **Les seuils varient** de 3 % (source unique) à 30 % (master), selon le niveau, le type de document et la politique locale.
2. **Les règles sérieuses sont multi-critères** : source unique, score global, exclusions, niveau d'études, nature du document.
3. **Les établissements qui publient un chiffre l'assortissent presque toujours d'une clause humaine** : « sauf plagiat manifeste », « révision possible », « aucun pourcentage ne peut établir… ».

### 2.7 La recherche : 32 % sans plagiat

Farrokh Habibzadeh (2023, *Journal of Korean Medical Science*) documente un manuscrit rejeté par une revue pour **32 % de similarité iThenticate**, alors qu'aucun plagiat n'était présent : les correspondances provenaient du titre, des mots-clés, de la méthodologie et de la légende d'une figure. Il rappelle que :

> « A high text similarity score does not always imply plagiarism; a low score, on the other hand, does not guarantee absence of plagiarism. There is no cut-off for text similarity to imply text plagiarism. »

Il observe que certaines revues utilisent des seuils de **10–15 %**, d'autres tolèrent jusqu'à **25 %**, et que le rejet automatique sur le seul score est une pratique contestable.

**Conséquence.** Le produit doit être conçu pour **expliquer** les correspondances, pas pour rejeter. Un score élevé doit ouvrir un dossier de revue, pas produire une décision.

### 2.8 La détection IA : un indicateur à part, non fiable seul

Turnitin documente lui-même les limites de son détecteur :

> « Our AI writing detection model may not always be accurate (it may misidentify human-written, AI-generated, and AI-paraphrased text), so it should not be used as the sole basis for adverse actions against a student. »

> « Our testing has found that there is a higher incidence of false positives when the percentage is between 0 and 19. […] no score or highlights are attributed for AI detection scores above 0% and below the 20% threshold. »

L'Université de Waterloo a désactivé la détection IA de Turnitin en septembre 2025. COPE, de son côté, ne demande pas un score : elle exige la **transparence** sur l'usage des outils d'IA et rappelle que l'auteur reste responsable du contenu.

**Conséquence.** ITA Integrity sépare :

- le **risque de similitude** (corpus de documents) ;
- l'**usage déclaré de l'IA** (champ de déclaration, politique de l'ITA) ;
- l'**indice IA**, éventuellement affiché comme signal indicatif, avec un avertissement explicite et sans effet automatique.

### 2.9 Ce que la convergence signifie pour l'ITA

Cinq principes découlent de la revue :

1. **Aucun seuil universel.** Le produit ne doit pas en inventer un.
2. **La nature et le degré priment.** Un long passage copié non cité est plus grave que 20 % de citations correctes.
3. **Le score dépend du corpus et des filtres.** Il doit être documenté.
4. **Le plagiat déguisé, traduit ou commandé échappe aux outils.** Le produit doit le dire.
5. **La décision est humaine, motivée et contestable.** C'est une exigence éthique et, au Gabon, une exigence légale.

---

## 3. Pourquoi un pourcentage unique est trompeur

### 3.1 La formule

Un rapport de similitude est généralement calculé ainsi :

```text
taux = (mots du document trouvés dans le corpus) / (mots totaux du document) × 100
```

Cette formule ignore :

- **qui** a écrit le passage (l'étudiant, un auteur cité, un site, un générateur) ;
- **pourquoi** il est similaire (citation, formule, méthode, plagiat) ;
- **où** il se trouve (introduction, méthodologie, résultats, conclusion) ;
- **comment** il est attribué (guillemets, référence, note de bas de page) ;
- **ce qui n'est pas dans le corpus** (sources payantes, documents non indexés, langues peu couvertes).

### 3.2 Six scénarios réels ou documentés

| Scénario | Score | Réalité | Ce que le score ne dit pas |
| --- | --- | --- | --- |
| **A. Le paragraphe copié** | 8 % | Un paragraphe de 120 mots copié d'un site, sans citation, représente presque tout le score. | Le score est « faible », mais le risque est réel. |
| **B. Les citations correctes** | 22 % | Des citations entre guillemets, correctement référencées, et une bibliographie fournie. | Le score est « moyen », mais il n'y a pas de plagiat. |
| **C. Les citations et la bibliographie** | 53 % | Un mémoire avec de nombreuses citations et une bibliographie extensive (exemple Turnitin). | Le score est « très élevé », mais l'essentiel est attribué. |
| **D. Le plagiat déguisé** | 0–3 % | Un texte paraphrase, traduit ou généré, sans correspondance exacte. | Le score est « nul », mais le risque peut être élevé. |
| **E. Le faux positif méthodologique** | 32 % | Titre, mots-clés, méthode et légende de figure similaires à un article antérieur. | Le score est « très élevé », mais aucun plagiat. |
| **F. Le devoir déposé deux fois** | 100 % | L'étudiant a déposé un brouillon, puis la version finale. | Le score est « maximal », mais il s'agit du même auteur. |

Les scénarios B à F sont directement documentés par Turnitin, ENAI ou Habibzadeh ; le scénario A est une illustration pédagogique construite sur un cas courant. Aucun n'est présenté comme une donnée réelle de l'ITA.

### 3.3 Les quatre dimensions qui comptent

Plutôt qu'un chiffre, le produit doit qualifier chaque correspondance selon quatre dimensions :

1. **Nature** : verbatim, quasi-verbatim, paraphrase, traduction, code, figure, tableau, texte officiel.
2. **Degré** : nombre de mots, nombre de passages, part du document, concentration sur une source.
3. **Localisation** : introduction, méthodologie, résultats, discussion, conclusion, annexes.
4. **Attribution** : guillemets, référence, note, bibliographie, mention de source, licence.

Une correspondance de 300 mots non attribuée dans la discussion n'a pas le même sens qu'une citation de 300 mots correctement référencée dans une revue de littérature.

### 3.4 Conséquences pour le produit

- **Ne pas afficher un « score de plagiat » unique.** Afficher un **taux de similitude** et des **signaux**.
- **Toujours afficher les sources et les passages.** Un chiffre sans preuve est inutilisable.
- **Toujours afficher les exclusions.** L'utilisateur doit savoir ce qui a été retiré du calcul.
- **Toujours afficher la version de l'algorithme et du corpus.** Un score sans version n'est pas auditable.
- **Toujours rappeler la limite.** « Similarité ≠ plagiat ; la décision appartient à un humain. »

---

## 4. Le cadre CAMES : la seule règle chiffrée vérifiée

### 4.1 Le Gabon dans l'espace CAMES

Le Conseil Africain et Malgache pour l'Enseignement Supérieur (CAMES) compte 19 pays membres. Le Gabon est membre depuis 1968. `[NORME VÉRIFIÉE]`

Cette appartenance importe pour deux raisons :

- les enseignants-chercheurs gabonais peuvent soumettre des dossiers aux Comités consultatifs interafricains (CCI) ;
- les règles du CAMES s'appliquent à ces dossiers, y compris la règle des 20 %.

### 4.2 La règle des 20 %

Le *Guide d'évaluation des enseignants-chercheurs et chercheurs (GEE-CC) dans le cadre des Comités consultatifs interafricains, édition 2024-2028*, publié par le CAMES, dispose (p. 17) :

> « Tout travail encadré ou co-encadré, dirigé ou codirigé, soumis pour une inscription sur les différentes listes d'aptitude du CAMES devra être préalablement soumis à une analyse de plagiat, en s'appuyant sur quelques plateformes reconnues de détection de plagiat (compilatio.net, e-plagiat.online, etc.). »

> « Ainsi, l'irrecevabilité d'un dossier de candidature sera prononcée, quel que soit le grade, s'il est constaté un taux de plagiat ou de similitude ≥ 20 % dans une des productions scientifiques présentées. Il appartient à chaque Candidat de donner la preuve de non-plagiat des mémoires et thèses contenus dans son dossier. Dans tous les cas, les Certificats d'analyse de chaque document devront être joints au dossier et contresignés par le Chef d'établissement […] qui en endosse la responsabilité. »

Le guide exige également (p. 12) :

> « Certificat de non-plagiat établi par l'Institution ou une structure agréée par le CAMES : le Certificat d'analyse du plagiat permet aux experts de travailler sur des documents scientifiques fiables (mémoires et thèses de doctorat). Chaque Certificat doit être visé par le Chef de Département ou de division pour en attester l'authenticité. »

### 4.3 Portée exacte

| Question | Réponse vérifiée |
| --- | --- |
| **Qui est visé ?** | Les candidats aux listes d'aptitude du CAMES (enseignants-chercheurs, chercheurs). |
| **Quels documents ?** | Les productions scientifiques présentées dans le dossier, notamment les mémoires et thèses encadrés ou codirigés. |
| **Quel seuil ?** | Taux de plagiat ou de similitude **≥ 20 %** dans **une** des productions. |
| **Quelle conséquence ?** | **Irrecevabilité** du dossier de candidature, quel que soit le grade. |
| **Quelle preuve ?** | Certificat d'analyse joint au dossier, visé par l'autorité compétente. |
| **Quel outil ?** | Le guide cite des plateformes « reconnues » à titre d'exemples ; il n'impose pas un outil unique. |
| **Quel effet sur les étudiants de l'ITA ?** | **Aucun effet direct.** La règle ne fixe pas le seuil des travaux étudiants. |

### 4.4 La précision de 2022 : le CAMES se déclare non associé aux évaluateurs privés

Le 11 octobre 2022, le Secrétaire Général par intérim du CAMES a adressé une note aux responsables des institutions d'enseignement supérieur. Elle rappelle la règle des 20 % et ajoute :

> « Le CAMES n'est associé ni de près ni de loin à aucun évaluateur privé de détection de plagiat. »

Cette précision est essentielle pour le produit :

- ITA Integrity **ne peut pas** se présenter comme « agréé CAMES » sans décision explicite du CAMES ;
- le certificat doit être **établi par l'ITA** ou par une structure agréée ;
- l'outil fournit une **analyse**, pas une **certification** ;
- la signature et la responsabilité restent institutionnelles.

> **Nuance à documenter.** Le guide 2024-2028 cite des exemples de plateformes, tandis que la note de 2022 précise que le CAMES n'est associé à aucun évaluateur privé. Les deux textes ne sont pas contradictoires : citer un outil n'est pas l'endosser. La formulation exacte du certificat et l'autorité signataire (chef de département, chef d'établissement) doivent être confirmées auprès du secrétariat du CAMES avant toute utilisation.

### 4.5 Implémentation dans ITA Integrity

Le profil **« CAMES — dossier CCI »** est un profil distinct, verrouillé et non modifiable sans validation du comité :

| Élément | Règle |
| --- | --- |
| Score utilisé | Taux de similitude brut, avec la méthode et les filtres documentés. |
| Seuil | `≥ 20 %` → alerte « irrecevabilité potentielle ». |
| Effet | **Aucune décision automatique.** Le produit produit un **rapport** et un **certificat** à signer. |
| Exclusions | Documentées : bibliographie, citations, textes officiels, travaux antérieurs du même auteur. |
| Double analyse | Recommandée si le score est proche de 20 % ou si le document est en français. |
| Signature | Emplacement réservé à l'autorité compétente ; le produit ne signe pas. |
| Mention | « Analyse technique — ne constitue pas une décision du CAMES. » |

Ce profil ne s'applique **jamais** par défaut aux travaux des étudiants. Il est sélectionné explicitement par l'administrateur, pour un dossier CAMES.

---

## 5. Le modèle ITA Integrity : multi-signaux, pas un score unique

### 5.1 Principes de conception

1. **Explicabilité** : chaque signal doit être relié à des passages, des sources et des règles compréhensibles.
2. **Décision humaine dans la boucle** : aucun signal ne produit seul une sanction.
3. **Proportionnalité** : plus le niveau de revue est élevé, plus les garanties procédurales sont fortes.
4. **Sensibilité à la discipline** : droit, ingénierie, gestion et informatique n'ont pas les mêmes normes de citation.
5. **Versionnement** : seuils, algorithmes et politiques sont datés et auditables.
6. **Prudence** : en cas de doute, le produit signale « à examiner », jamais « plagiat ».

### 5.2 Les sept signaux

| Code | Signal | Définition | Pourquoi | Limite |
| --- | --- | --- | --- | --- |
| **S1** | Taux brut (TSB) | Toutes les correspondances / mots totaux, avant exclusions. | Comparabilité avec les rapports du marché ; transparence. | Gonflé par les citations et la bibliographie. |
| **S2** | Taux net (TSN) | Correspondances après exclusion de la bibliographie, de la table des matières, du gabarit et des citations correctement attribuées. | Mesure plus juste du texte non expliqué. | Dépend de la qualité de détection des citations. |
| **S3** | Similitude non attribuée (SNA) | Correspondances ni entre guillemets ni accompagnées d'une référence identifiable. | Signal central du risque de plagiat. | Une citation mal détectée peut être comptée à tort. |
| **S4** | Concentration sur une source (CSS) | Part du texte similaire provenant de la source la plus représentée. | Un bloc massif venu d'une seule source est plus préoccupant que des miettes dispersées. | Une source légitime (texte officiel) peut dominer. |
| **S5** | Plus long passage continu (LPC) | Nombre de mots du plus long bloc contigu. | Distingue la citation courte de la copie d'un paragraphe. | Les reformulations découpées échappent au signal. |
| **S6** | Nature et attribution (NAT) | Classification : verbatim, quasi-verbatim, paraphrase, traduction, code, figure, texte officiel ; présence de guillemets, de référence, de style. | Permet une lecture qualitative. | Classification automatique imparfaite ; validation humaine requise. |
| **S7** | Contexte (CTX) | Auto-plagiat, collusion, dépôt antérieur, métadonnées, déclaration IA, historique de l'étudiant. | Les outils seuls ne voient ni la commande de travaux ni la collusion. | Signaux faibles ; jamais suffisants seuls. |

### 5.3 Pourquoi pas un score composite pondéré

Une tentation fréquente est de calculer :

```text
risque = 0,4 × TSN + 0,3 × SNA + 0,2 × CSS + 0,1 × LPC
```

Nous refusons cette approche, pour quatre raisons :

1. **Les poids sont arbitraires.** Aucune source ne fonde 0,4 ou 0,3.
2. **Les signaux ne sont pas interchangeables.** 20 % de citations correctes et 20 % de copie non citée ne s'additionnent pas.
3. **Le score composite masque les cas graves.** Un document avec 5 % de copie non citée peut être plus problématique qu'un document avec 30 % de citations.
4. **Il est difficile à contester.** L'étudiant ne peut pas discuter un chiffre agrégé ; il peut discuter des passages, des sources et des règles.

Le produit affiche donc **sept signaux lisibles** et une **règle de revue**, pas une note unique.

### 5.4 Les quatre niveaux de revue

| Niveau | Nom | Déclenchement | Qui agit | Effet |
| --- | --- | --- | --- | --- |
| **N0** | Veille | Tous les signaux sous les seuils de veille. | Étudiant et encadreur (accès au rapport). | Aucune action ; le rapport reste disponible. |
| **N1** | Revue ciblée | Au moins un signal en zone ambre. | Encadreur. | Lecture des passages, corrections possibles, accompagnement pédagogique. |
| **N2** | Revue approfondie | Au moins un signal en zone rouge, ou deux signaux ambres. | Encadreur + administrateur intégrité. | Audition de l'étudiant, rapport motivé, saisine éventuelle du comité. |
| **N3** | Saisine du comité | Indice bloquant confirmé, ou récidive, ou refus de coopérer. | Comité de validation. | Décision motivée, sanctions éventuelles, voie de recours. |

### 5.5 La grille proposée pour les travaux étudiants

> **Avertissement.** Les valeurs ci-dessous sont une **proposition de conception**. Elles ne sont ni une norme de l'ITA, ni une norme internationale, ni un seuil de plagiat. Elles déclenchent une **revue humaine**. Le comité peut les modifier ; le produit doit les versionner.

#### 5.5.1 Documents textuels de 1 500 mots ou plus

| Signal | Zone verte (veille) | Zone ambre (revue ciblée) | Zone rouge (revue approfondie) |
| --- | --- | --- | --- |
| **TSN** (taux net) | `< 10 %` | `10 – 24,9 %` | `≥ 25 %` |
| **SNA** (similitude non attribuée) | `< 3 %` | `3 – 9,9 %` | `≥ 10 %` |
| **CSS** (concentration sur une source) | `< 3 %` | `3 – 4,9 %` | `≥ 5 %` |
| **LPC** (plus long passage continu) | `< 50 mots` | `50 – 99 mots` | `≥ 100 mots` |

**Lecture de la grille :**

- Un document peut être en zone verte sur le TSN mais en zone rouge sur la SNA : c'est la SNA qui compte.
- Un document peut être en zone rouge sur le TSN mais en zone verte sur la SNA : la revue vérifiera s'il s'agit de citations correctes.
- Les seuils de 10 % et 25 % s'inspirent des valeurs par défaut de l'Université de Strasbourg (10/25, modifiables) et des seuils de revues observés par Habibzadeh (10–25 %).
- Les seuils de 3 % et 5 % pour la source unique s'inspirent de la règle d'Elizade (3 %) et du seuil de révision de Khon Kaen (> 5 %).
- Les seuils de 50 et 100 mots sont des heuristiques : 50 mots correspondent à deux ou trois phrases, 100 mots à un paragraphe substantiel.

#### 5.5.2 Documents courts (moins de 1 500 mots)

Les pourcentages sont instables sur les documents courts. Le produit utilise des **valeurs absolues** :

| Signal | Zone verte | Zone ambre | Zone rouge |
| --- | --- | --- | --- |
| **SNA** | `< 50 mots` | `50 – 149 mots` | `≥ 150 mots` |
| **LPC** | `< 25 mots` | `25 – 49 mots` | `≥ 50 mots` |

Le produit n'affiche pas de pourcentage principal pour ces documents ; il affiche les passages et les mots concernés.

#### 5.5.3 Code source

| Signal | Zone verte | Zone ambre | Zone rouge |
| --- | --- | --- | --- |
| Similarité de code (tokens/AST) | `< 15 %` | `15 – 29 %` | `≥ 30 %` |
| Plus longue fonction identique | `< 20 tokens` | `20 – 49 tokens` | `≥ 50 tokens` |
| Licence | Licence compatible ou code original | Licence à vérifier | Licence incompatible ou code copié sans attribution |

Le produit exclut :

- les bibliothèques et frameworks standard ;
- le code généré automatiquement ;
- le code de gabarit déclaré par l'enseignant ;
- les fichiers de configuration sans originalité attendue.

Il signale :

- les identifiants renommés ;
- les commentaires identiques ;
- les structures de contrôle identiques ;
- les dépendances copiées sans licence.

#### 5.5.4 Figures, tableaux et formules

| Élément | Traitement |
| --- | --- |
| **Figures** | Comparaison perceptuelle (empreinte) ; signalement des figures identiques ou quasi identiques ; vérification de la source et de la légende. |
| **Tableaux** | Comparaison structurelle ; signalement des tableaux copiés ; vérification de la source. |
| **Formules** | Exclusion du score textuel ; vérification de la formulation et de la source ; pas de signalement automatique. |

Ces éléments ne comptent pas dans le TSN. Ils font l'objet d'un **rapport séparé**.

#### 5.5.5 Textes officiels et sources juridiques

| Situation | Traitement |
| --- | --- |
| Article de loi cité avec référence | Exclu de la SNA ; vérification de la référence et du style. |
| Article de loi reproduit sans référence | Compté en SNA ; signalement. |
| Doctrine paraphrasée sans référence | Compté en SNA ; signalement. |
| Texte officiel reproduit intégralement | Vérification du droit de reproduction et de la référence ; pas de conclusion automatique. |

### 5.6 Les profils documentaires

Le produit ne traite pas de la même manière un rapport de stage, un mémoire d'ingénieur et un projet de code. Huit profils sont proposés.

| Profil | Documents | Règles spécifiques |
| --- | --- | --- |
| **P1 — DTS / BTS** | Rapports de stage, projets de fin d'études courtes. | Mode formateur par défaut ; seuils de revue plus tolérants ; accompagnement à la citation. |
| **P2 — Licence professionnelle** | Mémoires, rapports, études de cas. | Grille standard ; vérification de la bibliographie. |
| **P3 — Master professionnel** | Mémoires de master, rapports de mission. | Grille standard renforcée ; SNA et LPC prioritaires. |
| **P4 — Mémoire d'ingénieur / PFE** | Mémoires, rapports techniques, soutenances. | Figures, formules et code en analyse séparée ; exigence de traçabilité des sources techniques. |
| **P5 — Rapport de stage** | Rapports de stage, rapports d'entreprise. | Tolérance pour le gabarit d'entreprise déclaré ; confidentialité ; tuteur en entreprise. |
| **P6 — Projet informatique / PTI** | Code, documentation, note de synthèse. | Profil code + documentation ; licences ; code de gabarit. |
| **P7 — Droit et gestion** | Mémoires, dissertations, commentaires d'arrêt, études de cas. | Textes officiels et jurisprudence ; style ISO 690 ou APA 7 ; vérification des références fantômes. |
| **P8 — Article / communication** | Articles, communications, actes. | Standards de l'éditeur ; profil CAMES si dossier CCI ; double analyse recommandée. |

### 5.7 Les déclencheurs bloquants

Certains faits, **une fois confirmés par un humain**, dépassent la grille et imposent le niveau N3 :

1. **Passage verbatim non cité de 200 mots ou plus** (ou plusieurs passages totalisant 300 mots).
2. **Copie de code protégé** sans licence ni attribution.
3. **Collusion confirmée** : travail individuel produit à plusieurs, ou copie d'un camarade.
4. **Références fabriquées** : sources inexistantes, pages fausses, citations inventées.
5. **Commande de travaux / ghostwriting** : preuve documentaire ou aveu.
6. **Récidive** : deuxième cas confirmé dans le même cursus.
7. **Refus de coopérer** : refus de fournir les sources, de répondre à la convocation ou de justifier un passage.

Ces déclencheurs ne sont **jamais** activés par le seul score. Ils exigent une preuve et une procédure.

### 5.8 Calibration de la grille

La grille est une proposition. Pour la valider, l'ITA doit :

1. constituer un **jeu de calibration** de 100 à 200 documents anonymisés, représentatifs des 15 filières ;
2. faire relire chaque document par **deux enseignants** indépendants ;
3. comparer les décisions humaines aux niveaux proposés ;
4. mesurer les **faux positifs** et les **faux négatifs** ;
5. ajuster les seuils par profil ;
6. approuver la version 1.0 par le comité ;
7. réviser chaque année.

---

## 6. Procédure de décision

### 6.1 Les rôles

| Rôle | Responsabilités | Ne peut pas |
| --- | --- | --- |
| **Étudiant** | Dépose son travail, déclare ses sources, répond aux demandes, exerce son droit de recours. | Être juge de son propre cas. |
| **Encadreur** | Lit le rapport, vérifie les passages, accompagne la correction, propose un niveau. | Décider seul d'une sanction disciplinaire. |
| **Tuteur en entreprise** | Fournit le contexte professionnel, vérifie les parties confidentielles. | Accéder aux données des autres étudiants. |
| **Administrateur intégrité** | Gère la file de revue, vérifie la procédure, prépare le dossier du comité. | Se substituer au comité. |
| **Comité de validation** | Examine les cas N2 (si saisine) et N3, entend l'étudiant, rend un avis motivé. | Statuer sans audition ni preuve. |
| **Direction** | Signe les décisions, garantit les moyens, rend compte. | Ignorer l'avis du comité sans motivation écrite. |
| **Correspondant données personnelles (DPO)** | Vérifie la conformité, tient le registre, gère les droits d'accès. | Participer à la décision académique. |

### 6.2 Les huit étapes

| Étape | Action | Sortie | Délai indicatif (paramétrable) |
| --- | --- | --- | --- |
| **1. Dépôt** | L'étudiant dépose le document, signe la déclaration d'originalité et consent au traitement. | Document + déclaration + accusé de dépôt. | J0 |
| **2. Analyse** | Le moteur produit les sept signaux, les passages et les sources. | Rapport d'analyse versionné. | Quelques minutes à quelques heures. |
| **3. Triage** | Le produit applique la grille et attribue N0, N1, N2 ou N3. | Niveau de revue + motifs. | Automatique. |
| **4. Lecture humaine** | L'encadreur lit les passages, vérifie les citations, corrige les faux positifs. | Fiche de revue signée. | 5 jours ouvrables (proposition). |
| **5. Audition** | Pour N2/N3, l'étudiant est convoqué, informé des faits et invité à répondre. | Procès-verbal d'audition. | 5 jours ouvrables (proposition). |
| **6. Avis du comité** | Le comité examine le dossier, les preuves et la réponse de l'étudiant. | Avis motivé. | 10 jours ouvrables (proposition). |
| **7. Décision** | La direction signe la décision, la notifie et l'inscrit au dossier. | Décision motivée + notification. | 5 jours ouvrables (proposition). |
| **8. Recours** | L'étudiant peut contester devant l'instance prévue par le règlement de l'ITA. | Décision finale ou révision. | 15 jours ouvrables (proposition). |

Les délais sont des **propositions** ; ils doivent être alignés sur le règlement des études de l'ITA, qui n'est pas public.

### 6.3 Les droits de l'étudiant

1. **Droit à l'information** : connaître la politique, les signaux utilisés et les conséquences possibles.
2. **Droit d'accès** : consulter son rapport, les passages signalés et les sources.
3. **Droit d'explication** : obtenir une explication compréhensible de chaque signal.
4. **Droit de réponse** : présenter ses observations, ses brouillons, ses sources.
5. **Droit à l'assistance** : être accompagné par un représentant étudiant ou un enseignant.
6. **Droit au recours** : contester la décision devant l'instance compétente.
7. **Droit à la confidentialité** : les données ne sont accessibles qu'aux personnes habilitées.
8. **Droit à la rectification** : corriger une erreur factuelle dans le dossier.

### 6.4 Séparation des fonctions et conflits d'intérêts

- La personne qui **instruit** le dossier ne doit pas être celle qui **décide**.
- L'encadreur qui a un lien personnel ou professionnel avec l'étudiant doit se récuser.
- Un membre du comité ne peut pas siéger si l'étudiant est dans sa filière directe, sauf nécessité et déclaration.
- Les décisions et les récusations sont consignées dans le dossier.

### 6.5 L'échelle de décision proposée

> **Avertissement.** Les sanctions elles-mêmes relèvent du règlement intérieur de l'ITA, qui n'est pas public. L'échelle ci-dessous est une **gradation de réponse** proposée, pas une liste de sanctions officielles.

| Niveau | Réponse possible | Objectif |
| --- | --- | --- |
| **N0** | Aucune action ; rapport disponible. | Prévention et transparence. |
| **N1** | Accompagnement pédagogique : atelier de citation, correction, resoumission. | Apprentissage. |
| **N2** | Mesure corrective : révision obligatoire, note suspendue, mention au dossier selon le règlement. | Responsabilisation. |
| **N3** | Mesure disciplinaire : décision du comité, proportionnée à la gravité et au contexte. | Sanction et dissuasion. |

### 6.6 Le statut « autorisé à soutenir »

La phase 1 a montré que la soutenance est un **jalon administratif distinct** (« soutenance non incluse » dans les tarifs). Le produit doit donc séparer :

- **Décision d'intégrité** : conforme, à revoir, non conforme.
- **Autorisation de soutenir** : décision administrative de la direction, fondée sur l'ensemble du dossier, pas seulement sur le score.

Un rapport d'intégrité « conforme » ne vaut pas autorisation de soutenir ; un rapport « non conforme » ne vaut pas interdiction automatique. Les deux états sont affichés séparément.

### 6.7 Les modèles de documents

Le produit doit générer, à partir des données réelles :

1. **Accusé de dépôt** : date, document, version, hash, déclaration signée.
2. **Rapport d'analyse** : signaux, passages, sources, exclusions, version de l'algorithme.
3. **Fiche de revue** : observations de l'encadreur, décisions par passage, signature.
4. **Convocation à l'audition** : faits, date, droits, possibilité de se faire accompagner.
5. **Procès-verbal d'audition** : déclarations de l'étudiant, questions, réponses.
6. **Avis du comité** : motivation, décision proposée, votes.
7. **Décision motivée** : faits, règles appliquées, réponse de l'étudiant, sanction, voie de recours.
8. **Projet de certificat CAMES** (profil dédié) : score, méthode, exclusions, date, emplacement de signature.

Aucun de ces documents ne doit être pré-rempli avec des données fictives. Les modèles contiennent des champs vides et des instructions.

### 6.8 La traçabilité

Chaque action produit un **événement d'audit** :

- qui a déposé, consulté, modifié, décidé ;
- quand ;
- sur quel document, quelle version, quel passage ;
- avec quel motif.

Les événements sont horodatés, immuables et conservés selon la politique de rétention. Ils permettent de reconstituer un dossier en cas de contestation.

---

## 7. Cas particuliers et règles d'interprétation

### 7.1 Citations, guillemets et bibliographie

- Une citation **entre guillemets** et **référencée** est une pratique légitime ; elle est exclue de la SNA.
- Une citation **sans guillemets** mais **référencée** est une paraphrase ; elle peut être acceptable si la reformulation est réelle, sinon elle est signalée comme « paraphrase proche ».
- Une citation **sans guillemets ni référence** est une SNA.
- La bibliographie est exclue du score, mais sa **qualité** est vérifiée : références complètes, cohérence avec les citations, absence de références fantômes.
- Le style de citation est vérifié selon le profil : APA 7, ISO 690, IEEE (voir phase 1, §8).

### 7.2 Textes officiels et sources juridiques

- Un article de loi, un décret ou une jurisprudence **cité avec référence** est légitime.
- La reproduction **sans référence** est signalée.
- La reproduction **intégrale** d'un texte officiel peut soulever des questions de droit d'auteur ; le produit ne tranche pas, il signale.
- Les commentaires et la doctrine doivent être originaux ; une paraphrase de doctrine sans référence est signalée.

### 7.3 Connaissances communes et terminologie de spécialité

- Les définitions standard, les formules courantes et les enchaînements méthodologiques ne sont pas du plagiat.
- Le produit utilise une **liste de formules de gabarit** par discipline, validée par les enseignants.
- Les correspondances de moins de **8 mots** ne sont pas signalées comme passages, mais elles peuvent contribuer au taux brut.
- Les correspondances de **8 à 49 mots** sont affichées comme « correspondances courtes » ; elles ne déclenchent pas seules une revue.

### 7.4 Figures, tableaux et formules

- Les figures et tableaux sont analysés séparément ; une figure identique sans source est signalée.
- Les formules sont exclues du score textuel ; leur formulation et leur source sont vérifiées.
- Les captures d'écran, schémas et organigrammes sont traités comme des figures.

### 7.5 Code source

- La similarité de code est calculée sur les **tokens** et, si possible, sur l'**AST**, pas sur les caractères bruts.
- Les identifiants renommés, les commentaires modifiés et les reformatages ne doivent pas masquer une copie.
- Le code de bibliothèque, le code généré et le code de gabarit déclaré sont exclus.
- Les licences sont détectées et vérifiées.
- Une fonction copiée sans attribution est un déclencheur bloquant après confirmation humaine.

### 7.6 Auto-plagiat et recyclage de texte

- Le produit distingue :
  - **brouillons antérieurs du même étudiant** : exclus du rapport final (comme le recommande Turnitin) ;
  - **travaux antérieurs publiés ou déposés** : signalés comme auto-plagiat s'ils sont réutilisés sans référence ;
  - **réutilisation légitime** : thèse reprise dans un article, avec citation et transparence (COPE, 2024).
- La décision tient compte de la **transparence** : une réutilisation déclarée et citée n'est pas un plagiat.

### 7.7 Collusion et travail de groupe

- Le produit compare les travaux **de la même cohorte**, dans le cadre autorisé par la politique de dépôt, et signale les similarités entre étudiants.
- Une similarité entre deux travaux peut être :
  - une **collusion** (travail individuel produit à plusieurs) ;
  - un **partage de sources** légitime ;
  - un **gabarit commun** fourni par l'enseignant.
- L'audition et la déclaration de travail de groupe permettent de distinguer les cas.
- La collusion confirmée est un déclencheur bloquant.

### 7.8 Commande de travaux, ghostwriting et paper mills

- Les outils de similarité **ne détectent pas** un travail commandé ou généré : le score peut être faible.
- Le produit ne prétend pas détecter la commande de travaux. Il peut afficher des **signaux contextuels** (métadonnées, incohérences de style, historique) comme « à examiner », jamais comme preuve.
- La procédure prévoit une **audition** et, pour les travaux à fort enjeu, une **soutenance orale**.
- COPE documente l'ampleur des paper mills ; la réponse est institutionnelle, pas seulement technique.

### 7.9 Plagiat par traduction

- Un texte traduit d'une autre langue peut ne présenter aucune correspondance exacte.
- Les outils translingues sont limités ; ENAI recommande plusieurs outils.
- Le produit signale les documents traduits comme « couverture linguistique partielle » et recommande une vérification humaine.
- Un score nul sur un document traduit n'est pas une preuve d'originalité.

### 7.10 Contenus générés par IA

- Le produit ne produit pas de « score de plagiat IA ».
- Il propose :
  - un **champ de déclaration** d'usage de l'IA (outil, usage, ampleur) ;
  - un **indice IA** séparé, indicatif, avec un avertissement ;
  - une **politique d'usage** à valider par l'ITA (autorisé, conditionnel, interdit selon les travaux).
- L'indice IA ne peut jamais fonder seul une sanction (Turnitin, Waterloo, COPE).
- L'absence de déclaration peut être un manquement à l'intégrité, indépendamment du score.

### 7.11 OCR et documents scannés

- Les documents scannés sont océrisés ; la confiance OCR est mesurée.
- Les passages à faible confiance sont **exclus du score** et signalés pour vérification humaine.
- Une erreur OCR ne peut jamais fonder une accusation.
- Le produit affiche la qualité de conversion et recommande un meilleur scan si nécessaire.

### 7.12 Sources payantes, non indexées et score nul

- Le corpus ne couvre pas tout : livres payants, revues fermées, archives locales, documents non numérisés.
- Un score nul n'est pas une preuve d'originalité (ENAI).
- Le produit affiche la **couverture du corpus** et les limites.
- Une revue humaine peut être déclenchée par d'autres signaux (incohérence de style, sources non citées, absence de bibliographie).

### 7.13 Documents très courts

- En dessous de 1 500 mots, le pourcentage est instable.
- Le produit utilise des valeurs absolues (mots, passages) et n'affiche pas de pourcentage principal.
- En dessous de 300 mots, le produit affiche un avertissement : « analyse non significative ».

### 7.14 Dépôts multiples et versions

- Le produit conserve un **historique des versions**.
- Les brouillons antérieurs du même étudiant sont exclus du rapport final.
- Une version finale déposée après une version corrigée ne doit pas être comparée à la version corrigée comme à une source externe.
- Le hash du document et la date de dépôt sont enregistrés.

### 7.15 Dépôt institutionnel et travaux antérieurs

- Si l'ITA dépose les travaux dans un dépôt institutionnel, les étudiants doivent être informés et consentir.
- Une thèse antérieure peut être une source légitime pour un article, avec citation.
- Le produit doit permettre d'exclure le dépôt institutionnel du corpus de comparaison, ou de le traiter comme source légitime avec citation.

### 7.16 Documents en langues étrangères

- Le produit couvre au minimum le **français** et l'**anglais**.
- Les autres langues sont signalées comme « couverture partielle ».
- Une analyse dans une langue non couverte ne doit pas produire de conclusion.
- Les noms propres, les citations en langue étrangère et les titres d'œuvres sont traités avec prudence.

---

## 8. Cadre juridique et éthique gabonais

> **Avertissement.** Cette section cite des textes vérifiés, mais ne constitue pas un avis juridique. L'application au cas de l'ITA doit être validée par un juriste et, le cas échéant, par la CNPDCP.

### 8.1 La loi n° 001/2011 sur les données personnelles

La loi n° 001/2011 du 25 septembre 2011 relative à la protection des données à caractère personnel encadre le traitement des données des étudiants, des enseignants et des tiers.

#### 8.1.1 Principes applicables

| Article | Contenu | Conséquence pour ITA Integrity |
| --- | --- | --- |
| **Art. 45** | Données collectées de manière loyale et licite ; finalités déterminées, explicites, légitimes ; données adéquates, pertinentes, non excessives ; exactes ; conservées pour une durée limitée. | Minimisation : ne collecter que ce qui est nécessaire à l'analyse ; durée de conservation définie ; droit à la rectification. |
| **Art. 46** | Traitement fondé sur le consentement ou une autre base légale (obligation légale, mission de service public, contrat, intérêt légitime). | L'ITA doit documenter sa base légale ; en pratique, le consentement seul est fragile dans une relation hiérarchique, une autre base doit être examinée. |
| **Art. 50** | « Aucune autre décision produisant des effets juridiques à l'égard d'une personne ne peut être prise sur le seul fondement d'un traitement automatisé de données destiné à définir le profil de l'intéressé ou à évaluer certains aspects de sa personnalité. » | **Aucune sanction automatique.** La décision doit être humaine, motivée et précédée d'une possibilité de présenter des observations. |
| **Art. 51** | Les traitements automatisés font l'objet d'une déclaration auprès de la CNPDCP, sauf exceptions. | Déclarer la plateforme et ses traitements. |
| **Art. 54, 4°** | Autorisation préalable pour les traitements automatisés susceptibles d'exclure des personnes du bénéfice d'un droit, d'une prestation ou d'un contrat en l'absence de disposition législative ou réglementaire. | **Point à vérifier** : une sanction académique peut produire cet effet ; l'ITA doit consulter la CNPDCP. |
| **Art. 64** | Confidentialité du traitement ; engagement écrit des personnes ; secret professionnel. | Accès restreint, engagements signés, confidentialité des dossiers. |
| **Art. 66** | Mesures de sécurité : contrôle d'accès, traçabilité, sauvegardes, protection contre la modification et la destruction. | Journal d'audit, chiffrement, sauvegardes, contrôle des accès. |
| **Art. 68** | Conservation limitée à la durée nécessaire ; au-delà, conservation pour des fins historiques, statistiques ou de recherche, dans les conditions légales. | Politique de rétention documentée ; purge automatique. |

#### 8.1.2 Ce que cela impose au produit

1. **Registre des traitements** : finalité, base légale, catégories de données, destinataires, durée.
2. **Déclaration CNPDCP** : à effectuer avant la mise en service.
3. **Analyse d'impact** : si le traitement est susceptible d'exclure un étudiant d'un droit, vérifier la nécessité d'une autorisation préalable.
4. **Droits des personnes** : accès, rectification, opposition dans les limites légales.
5. **Sécurité** : chiffrement au repos et en transit, contrôle d'accès par rôle, journalisation, sauvegardes.
6. **Sous-traitants** : contrats conformes à l'article 65 ; pas de transfert non encadré.
7. **Durée de conservation** : définir par type de document (rapport, décision, recours) et purger.
8. **Information des étudiants** : politique claire, accessible, en français.

### 8.2 Le droit d'auteur

Le Gabon protège les œuvres de l'esprit par la **loi n° 1/87 du 29 juillet 1987** instituant la protection du droit d'auteur et des droits voisins. Le Gabon est membre de l'**OAPI** (Organisation africaine de la propriété intellectuelle), dont l'Accord de Bangui harmonise la propriété intellectuelle dans les États membres.

#### 8.2.1 Les travaux des étudiants sont des œuvres protégées

- Un mémoire, un rapport ou un code source est une œuvre protégée.
- L'étudiant conserve ses **droits moraux** (paternité, intégrité) et, selon les cas, ses **droits patrimoniaux**.
- L'ITA ne peut pas librement reproduire, diffuser ou déposer l'œuvre sans base légale ou autorisation.
- Le dépôt dans un dépôt institutionnel, la comparaison avec d'autres travaux et la conservation doivent être **annoncés** et **encadrés** (licence, consentement, règlement).

#### 8.2.2 Recommandations ENAI

ENAI recommande aux établissements :

- d'informer explicitement les étudiants sur la **propriété intellectuelle** de leurs travaux ;
- de préciser si les travaux seront **collectés et stockés** dans un dépôt consulté par un outil de rapprochement ;
- de prévoir une **alternative** pour les étudiants qui refusent le dépôt ;
- de clarifier les droits avant tout dépôt.

#### 8.2.3 Conséquences pour le produit

- Afficher une **licence de dépôt** claire au moment du dépôt.
- Permettre à l'étudiant de **refuser** le dépôt dans le corpus permanent, avec une alternative (analyse à la volée, suppression après analyse).
- Conserver la **preuve du consentement** ou de la base légale.
- Ne pas réutiliser les travaux à d'autres fins sans autorisation.

### 8.3 Transferts transfrontaliers et local-first

- La loi 001/2011 comporte des dispositions sur les transferts de données hors du Gabon ; les modalités précises doivent être vérifiées.
- L'architecture **local-first** (serveurs à l'ITA, stockage local, pas de cloud étranger par défaut) réduit les risques.
- Si un service externe est utilisé (API de similarité, OCR, IA), vérifier :
  - la localisation des données ;
  - les clauses contractuelles ;
  - la durée de conservation ;
  - l'absence de réutilisation pour l'entraînement ;
  - l'information des étudiants.

### 8.4 Présomption d'innocence et proportionnalité

- Un signal n'est pas une preuve.
- La charge de la preuve du manquement doit peser sur l'institution, pas sur l'étudiant.
- La sanction doit être **proportionnée** à la gravité, au caractère intentionnel, au contexte et aux conséquences.
- Les sanctions collectives doivent être écartées.
- Les différences de langue, de culture académique, de handicap ou de qualité de scan ne doivent pas produire de discrimination.

### 8.5 Transparence et information

L'ITA doit publier :

- la présente politique (après validation) ;
- les signaux utilisés et leur signification ;
- les niveaux de revue et les conséquences ;
- la procédure de recours ;
- les modalités de dépôt et de conservation ;
- le nom et les coordonnées du DPO.

Les étudiants doivent pouvoir consulter leur rapport et comprendre chaque signal.

### 8.6 Points à faire valider

1. Base légale du traitement (art. 46).
2. Nécessité d'une autorisation CNPDCP (art. 54, 4°).
3. Durées de conservation par catégorie.
4. Modalités de transfert si un service externe est utilisé.
5. Licence de dépôt et droits d'auteur des travaux.
6. Articulation avec le règlement des études et le règlement disciplinaire de l'ITA.

---

## 9. Qualité, biais et amélioration continue

### 9.1 Indicateurs

| Indicateur | Définition | Cible initiale |
| --- | --- | --- |
| **Taux de faux positifs** | Signalements N2/N3 infirmés après revue / total N2/N3. | `< 10 %` après calibration. |
| **Taux de faux négatifs** | Plagiats confirmés non signalés / échantillon audité. | À mesurer, pas de cible initiale. |
| **Taux d'appel** | Recours / décisions. | À mesurer. |
| **Taux d'annulation** | Décisions annulées en recours / recours. | `< 15 %`. |
| **Délai médian de revue** | Jours entre dépôt et décision. | À définir avec l'ITA. |
| **Concordance inter-évaluateurs** | Kappa de Cohen entre deux enseignants. | `> 0,7`. |
| **Couverture linguistique** | Part des documents dans une langue couverte. | `> 95 %` (français + anglais). |
| **Satisfaction étudiante** | Enquête annuelle anonyme. | À mesurer. |

### 9.2 Jeu de calibration

- 100 à 200 documents anonymisés.
- Représentatifs des 15 filières et des 4 diplômes.
- Deux lecteurs indépendants par document.
- Arbitrage par un troisième lecteur en cas de désaccord.
- Mise à jour annuelle avec de nouveaux cas.

### 9.3 Biais à surveiller

| Biais | Risque | Mesure |
| --- | --- | --- |
| **Linguistique** | Corpus dominé par l'anglais ; sous-détection du français. | Corpus français, tests dédiés, double outil. |
| **Disciplinaire** | Les textes juridiques et techniques produisent plus de correspondances légitimes. | Profils par filière, listes de gabarit. |
| **OCR** | Les scans dégradés produisent des erreurs. | Seuil de confiance, exclusion, revue humaine. |
| **Culturel** | Styles de citation différents selon les parcours. | Formation, guides, tolérance pédagogique. |
| **Handicap** | Les aménagements peuvent modifier la forme du travail. | Prise en compte du contexte, pas de score automatique. |
| **Établissement** | Les travaux issus de filières différentes ne sont pas comparables. | Profils et seuils distincts. |

### 9.4 Audit par échantillonnage

- **100 %** des dossiers N2 et N3 sont revus par l'administrateur intégrité.
- **5 %** des dossiers N0 sont tirés au sort chaque trimestre et relus par un enseignant.
- Les écarts sont analysés et documentés.
- Les résultats alimentent la calibration.

### 9.5 Versionnement

- La politique porte un numéro de version sémantique (`1.0.0`).
- Les seuils, les profils et les listes de gabarit sont versionnés séparément.
- Chaque analyse enregistre :
  - la version de la politique ;
  - la version de l'algorithme ;
  - la version du corpus ;
  - la date et l'heure ;
  - les filtres appliqués.
- Un changement de seuil nécessite une validation du comité et une date d'effet.

### 9.6 Rapport annuel d'intégrité

L'ITA publie chaque année un rapport agrégé et anonymisé :

- nombre de documents analysés ;
- répartition des niveaux de revue ;
- nombre de cas confirmés ;
- nombre de recours et issues ;
- délais moyens ;
- limites rencontrées ;
- évolutions de la politique.

Aucune donnée personnelle n'y figure.

---

## 10. Modèle de configuration et pont vers la phase 3

### 10.1 Objet de politique (illustration)

> **Avertissement.** Ce JSON est une **illustration de structure**, pas une configuration active. Les valeurs sont celles de la proposition.

```json
{
  "policy_id": "ita-integrity",
  "version": "1.0.0-proposal",
  "status": "proposal_pending_committee",
  "effective_from": null,
  "scope": {
    "institution": "Institut des Techniques Avancées",
    "academic_year": "2026-2027",
    "domains": ["industriel", "tertiaire", "sciences-juridiques"],
    "filiere_count": 15
  },
  "signals": {
    "tsb": { "label": "Taux brut de similitude", "unit": "percent" },
    "tsn": { "label": "Taux net de similitude", "unit": "percent" },
    "sna": { "label": "Similitude non attribuée", "unit": "percent" },
    "css": { "label": "Concentration sur une source", "unit": "percent" },
    "lpc": { "label": "Plus long passage continu", "unit": "words" },
    "nat": { "label": "Nature et attribution", "unit": "category" },
    "ctx": { "label": "Contexte", "unit": "flags" }
  },
  "bands": {
    "text_long": {
      "tsn": { "green_max": 10, "amber_max": 25 },
      "sna": { "green_max": 3, "amber_max": 10 },
      "css": { "green_max": 3, "amber_max": 5 },
      "lpc": { "green_max": 50, "amber_max": 100 }
    },
    "text_short": {
      "sna_words": { "green_max": 50, "amber_max": 150 },
      "lpc_words": { "green_max": 25, "amber_max": 50 }
    },
    "code": {
      "similarity": { "green_max": 15, "amber_max": 30 },
      "function_tokens": { "green_max": 20, "amber_max": 50 }
    }
  },
  "profiles": {
    "P1_DTS_BTS": { "mode": "formative", "grid": "text_long" },
    "P2_LICENCE": { "mode": "standard", "grid": "text_long" },
    "P3_MASTER": { "mode": "reinforced", "grid": "text_long" },
    "P4_INGENIEUR_PFE": { "mode": "reinforced", "grid": "text_long", "figures": true, "code": true },
    "P5_RAPPORT_STAGE": { "mode": "standard", "grid": "text_long", "company_template": true },
    "P6_PROJET_CODE": { "mode": "code", "grid": "code" },
    "P7_DROIT_GESTION": { "mode": "standard", "grid": "text_long", "legal_texts": true },
    "P8_ARTICLE_CAMES": { "mode": "cames", "grid": "cames_profile" }
  },
  "cames_profile": {
    "threshold_percent": 20,
    "decision": "irrecevabilite_potentielle",
    "automatic_decision": false,
    "certificate_required": true,
    "signature_required": true
  },
  "hard_triggers": [
    "verbatim_200_words_uncited",
    "copied_code_license_violation",
    "confirmed_collusion",
    "fabricated_references",
    "ghostwriting_evidence",
    "recidivism",
    "refusal_to_cooperate"
  ],
  "procedure": {
    "levels": ["N0", "N1", "N2", "N3"],
    "hearing_required_from": "N2",
    "committee_required_from": "N3",
    "appeal_days": 15
  },
  "retention": {
    "analysis_report_years": 5,
    "decision_years": 10,
    "audit_log_years": 10,
    "anonymous_statistics": "permanent"
  },
  "legal": {
    "data_protection_law": "Loi n°001/2011",
    "copyright_law": "Loi n°1/87",
    "cnpdcp_declaration": "required",
    "human_decision_required": true
  }
}
```

Dans cet exemple, les bornes `*_max` sont exclusives : `green_max: 10` signifie « strictement inférieur à 10 % ».

### 10.2 Entités pressenties pour la phase 3

| Entité | Rôle |
| --- | --- |
| `Policy` | Politique cadre (institution, version, statut). |
| `PolicyVersion` | Version datée des seuils, profils et règles. |
| `DocumentProfile` | Profil documentaire (P1–P8) et règles associées. |
| `Analysis` | Analyse d'un document : date, algorithme, corpus, filtres. |
| `SignalValue` | Valeur d'un signal pour une analyse (TSN, SNA, CSS, LPC, etc.). |
| `Match` | Passage similaire : source, offsets, longueur, nature, attribution. |
| `Source` | Source indexée : URL, titre, auteur, date, type. |
| `Review` | Fiche de revue humaine : lecteur, observations, niveau proposé. |
| `Decision` | Décision motivée : niveau, mesure, signataire, date. |
| `Appeal` | Recours : motif, date, instance, issue. |
| `Certificate` | Certificat CAMES ou attestation interne. |
| `AuditEvent` | Événement d'audit immuable. |

### 10.3 Règles de conception pour la phase 3

1. **Aucune décision sans `Review` et `Decision` humaines.**
2. **Chaque `Match` est cliquable** et renvoie au passage et à la source.
3. **Chaque `Analysis` est reproductible** : mêmes entrées, mêmes filtres, même version → même résultat.
4. **Chaque `PolicyVersion` est immuable** ; une modification crée une nouvelle version.
5. **Chaque `Decision` est signée** et liée à une `PolicyVersion`.
6. **Chaque `AuditEvent` est append-only.**
7. **Les données personnelles sont minimisées** et purgées selon la politique de rétention.

---

## 11. Décisions verrouillées à l'issue de la phase 2

1. **Aucun seuil universel de plagiat.** Le produit affiche des signaux et une grille de revue, jamais un « score de plagiat » unique. `[DÉCISION VERROUILLÉE]`
2. **La règle CAMES des 20 % est implémentée comme un profil distinct**, réservé aux dossiers CCI, avec certificat et signature institutionnelle. Elle ne s'applique pas par défaut aux travaux étudiants. `[NORME VÉRIFIÉE]`
3. **La grille étudiante est une proposition versionnée**, étiquetée « à valider par le comité », jamais présentée comme une norme de l'ITA. `[PROPOSITION ITA INTEGRITY]`
4. **La décision est humaine.** Aucune sanction automatique ; audition et motivation dès le niveau N2 ; recours. `[NORME VÉRIFIÉE]` + `[DÉCISION VERROUILLÉE]`
5. **Les signaux prioritaires sont la SNA, la CSS et le LPC.** Le taux global est un signal de tri, pas une conclusion. `[DÉCISION VERROUILLÉE]`
6. **Les citations et la bibliographie ne sont exclues que si elles sont correctement attribuées.** Une citation non attribuée reste une SNA. `[PROPOSITION ITA INTEGRITY]`
7. **L'IA est traitée séparément.** Pas de « score de plagiat IA » ; déclaration, indice indicatif, jamais de sanction automatique. `[NORME VÉRIFIÉE]` + `[LIMITE TECHNIQUE]`
8. **Le local-first et la conformité à la loi 001/2011 sont des exigences de conception**, pas des options. `[NORME VÉRIFIÉE]`
9. **La procédure est traçable de bout en bout** : dépôt, analyse, revue, audition, décision, recours, audit. `[DÉCISION VERROUILLÉE]`
10. **La formation et la prévention priment sur la sanction.** Mode formateur, rapports accessibles, ateliers de citation. `[DÉCISION VERROUILLÉE]`
11. **Aucune règle interne de l'ITA n'est inventée.** Les sanctions et les délais renvoient au règlement de l'établissement, à annexer. `[DÉCISION VERROUILLÉE]`
12. **Chaque analyse est datée, versionnée et reproductible.** `[DÉCISION VERROUILLÉE]`

---

## 12. Questions à trancher par le comité de l'ITA

| # | Question | Options | Recommandation |
| --- | --- | --- | --- |
| 1 | La grille proposée (10/25, 3/10, 3/5, 50/100) est-elle adoptée ? | Adopter / ajuster / rejeter | Adopter à titre expérimental pour 2026-2027, avec calibration. |
| 2 | Quels travaux sont à fort enjeu ? | Mémoires, PFE, master, tous | Mémoires d'ingénieur, master et PFE en priorité. |
| 3 | Qui siège au comité de validation ? | Enseignants, direction, étudiants, externe | Enseignants de plusieurs filières + direction + représentant étudiant. |
| 4 | Quels délais pour l'audition et le recours ? | 5/10/15 jours | 5 jours pour l'audition, 15 jours pour le recours. |
| 5 | Quelles sanctions existent dans le règlement ? | Annexe à fournir | Annexer le règlement et aligner l'échelle. |
| 6 | Le dépôt dans un corpus permanent est-il obligatoire ? | Oui / non / opt-in | Opt-in avec alternative ; information claire. |
| 7 | Quels styles de citation par filière ? | APA 7, ISO 690, IEEE | APA 7 par défaut ; IEEE pour l'ingénierie et l'informatique ; ISO 690 pour le droit. |
| 8 | Quelle politique d'usage de l'IA ? | Interdit / conditionnel / libre | Conditionnel avec déclaration ; pas de détection automatique. |
| 9 | Quelles langues couvrir ? | Français, anglais, autres | Français + anglais en priorité ; signaler les autres. |
| 10 | Qui est le DPO et le contact CNPDCP ? | À désigner | Désigner avant la mise en service. |
| 11 | Quel budget pour l'infrastructure locale ? | À définir | Inclure stockage, OCR, sauvegardes, audit. |
| 12 | Un rapport annuel est-il publié ? | Oui / non | Oui, agrégé et anonymisé. |

---

## 13. Compte rendu de phase

| Élément | État |
| --- | --- |
| Sources consultées | **25 sources** primaires et institutionnelles, consultées le 1er décembre 2026 |
| Règles vérifiées | CAMES 20 % (dossiers CCI) ; loi 001/2011 ; loi 1/87 |
| Pratiques universitaires documentées | Waterloo, Paris 1, Strasbourg, Elizade, Khon Kaen |
| Seuils proposés | **Proposition** : 10/25 (TSN), 3/10 (SNA), 3/5 (CSS), 50/100 (LPC) |
| Décisions verrouillées | 12 |
| Questions ouvertes | 12 |
| Code écrit | **Aucun** (phase 2 documentaire) |
| Livrable | `docs/politique-seuils.md` (ce document) |

**Prochaine étape (phase 3)** : architecture technique, modèle de données détaillé, schéma d'API, design system et maquettes. La phase 3 devra reprendre les entités du §10.2 et les décisions du §11 comme contraintes d'entrée.

---

## Annexe A — Registre des sources

Toutes les sources ont été consultées le **1er décembre 2026**. Les citations sont des extraits ; se référer au document original pour le contexte complet.

### A.1 Organismes d'éthique et normes

| # | Source | Date | URL | Ce qu'elle établit |
| --- | --- | --- | --- | --- |
| S01 | COPE, *Determining acceptable levels of plagiarism/duplication* | 20 août 2024 | https://publicationethics.org/guidance/cope-position/determining-acceptable-levels-plagiarismduplication | Pas de pourcentage de référence ; nature et degré ; discipline et type d'article. |
| S02 | COPE, *Handling text recycling (also known as self-plagiarism)* | 20 août 2024 | https://publicationethics.org/guidance/cope-position/handling-text-recycling-also-known-self-plagiarism | Recyclage au cas par cas ; transparence ; citation de l'œuvre antérieure. |
| S03 | COPE, *Plagiarism in a submitted manuscript* (flowchart) | 2006, rév. 2024 | https://publicationethics.org/guidance/flowchart/plagiarism-submitted-manuscript | Preuves, contact de l'auteur, information de l'institution. |
| S04 | ORI, *ORI Policy on Plagiarism* | 1994 | https://ori.hhs.gov/ori-policy-plagiarism | Copie substantielle non attribuée ; méthodologie commune exclue. |
| S05 | ENAI, *General Guidelines for Academic Integrity*, v1.1 | sept. 2019 | https://academicintegrity.eu/wp/wp-content/uploads/2022/04/Guidelines_amended_version_1.1_09_2019.pdf | Rapprochement textuel ≠ détection de plagiat ; scores élevés/faibles trompeurs ; plagiat déguisé. |
| S06 | ICMJE, *Recommendations* | 2026 | https://www.icmje.org/icmje-recommendations.pdf | Exigence d'originalité et d'absence de plagiat, y compris pour les contenus IA. |
| S07 | COPE, *Authorship and AI tools* | 2023 | https://publicationethics.org/guidance/cope-position/authorship-and-ai-tools | L'IA ne peut pas être auteur ; transparence sur l'usage. |

### A.2 Éditeurs et outils

| # | Source | Date | URL | Ce qu'elle établit |
| --- | --- | --- | --- | --- |
| S08 | Crossref, *Understanding your Similarity Report* | 2026 | https://www.crossref.org/documentation/similarity-check/similarity-report-understand/ | Score = mots correspondants / mots totaux ; filtres et recalcul. |
| S09 | Turnitin, *Understanding the similarity score* | 2026 | https://guides.turnitin.com/hc/en-us/articles/23435833938701-Understanding-the-similarity-score | Turnitin ne vérifie pas le plagiat ; citations et références comptent ; exemples 20 % vs 22 %. |
| S10 | Turnitin, *Using the AI Writing Report* | 2026 | https://guides.turnitin.com/hc/en-us/articles/22774058814093-Using-the-AI-Writing-Report | Détection IA imparfaite ; < 20 % non surface ; pas de sanction seule. |
| S11 | Compilatio, *Quel taux de plagiat est autorisé ?* | 2026 | https://support.compilatio.net/hc/fr/articles/39783516915217-Quel-taux-de-plagiat-est-autoris%C3%A9 | Pas de règle universelle ; chaque établissement fixe son seuil ; Paris 1 à 14 %. |
| S12 | Université de Strasbourg, *Analyse et résultats* (Compilatio) | 2026 | https://documentation.unistra.fr/DNUM/Pedagogie/Plagiat/co/resultatsAnalyse.html | Seuils par défaut 10/25, modifiables. |

### A.3 Universités et pratiques

| # | Source | Date | URL | Ce qu'elle établit |
| --- | --- | --- | --- | --- |
| S13 | University of Waterloo, *Turnitin and iThenticate* | 2026 | https://uwaterloo.ca/academic-integrity/integrity-instructors-tas-and-staff/turnitin-and-ithenticate | Aucun pourcentage/couleur ne peut établir un plagiat ; détection IA désactivée en sept. 2025. |
| S14 | Université Paris 1 Panthéon-Sorbonne, *Fiche aide EPI*, v1.2 | 5 nov. 2025 | https://cours.univ-paris1.fr/pluginfile.php/1087446/mod_resource/content/6/aide-epi-compilatio.pdf | Jusqu'à 14 %, le score est considéré comme correct (citations). |
| S15 | Elizade University, *Plagiarism and AI Policy* | 2026 | https://www.elizadeuniversity.edu.ng/Home/PlagiarismPolicy | Source unique ≤ 3 % ; global ≤ 20 % ; IA ≤ 20 % ; plagiat manifeste interdit. |
| S16 | Khon Kaen University, *Graduate School Announcement No. 173/2025* | 20 août 2025 | https://app.gs.kku.ac.th/images/img/admissions/English%20website/2025/Announcement/173_2025%20Thesis%20and%20Independent%20Study%20Format%2C%20Edition%203.pdf | Doctorat ≤ 20 % ; master ≤ 30 % ; références exclues ; révision au-delà de 5 %. |
| S17 | Habibzadeh F., *The Acceptable Text Similarity Level in Manuscripts Submitted to Scientific Journals*, J Korean Med Sci 38(31):e240 | 2023 | https://doi.org/10.3346/jkms.2023.38.e240 | 32 % sans plagiat ; pas de seuil unique ; seuils de revues 10–25 %. |

### A.4 CAMES

| # | Source | Date | URL | Ce qu'elle établit |
| --- | --- | --- | --- | --- |
| S18 | CAMES, *Guide d'évaluation des enseignants-chercheurs et chercheurs (GEE-CC) 2024-2028* | 2023 | https://www.lecames.org/wp-content/uploads/2023/11/Guide_Evaluation-EE-CAMES-version-16septembre-2023.pdf | ≥ 20 % → irrecevabilité ; certificat ; visa. |
| S19 | CAMES, *Agrément des plateformes de détection de plagiat* | 11 oct. 2022 | https://www.lecames.org/agrement-des-plateformes-de-detection-de-plagiat/ | Le CAMES n'est associé à aucun évaluateur privé. |
| S20 | CAMES, *Pays membres* | 2026 | https://www.lecames.org/pays-membres/ | Gabon membre depuis 1968 ; 19 pays. |

### A.5 Droit gabonais et propriété intellectuelle

| # | Source | Date | URL | Ce qu'elle établit |
| --- | --- | --- | --- | --- |
| S21 | Loi n° 001/2011 relative à la protection des données à caractère personnel | 25 sept. 2011 | https://www.afapdp.org/wp-content/uploads/2018/05/Gabon-Loi-relative-a-la-protection-des-donnees-personnelles-du-4-mai-2011.pdf | Art. 45, 46, 50, 51, 54, 64, 66, 68. |
| S22 | Loi n° 1/87 du 29 juillet 1987 instituant la protection du droit d'auteur et des droits voisins | 29 juil. 1987 | https://www.wipo.int/wipolex/fr/legislation/details/15520 | Protection des œuvres ; droits moraux et patrimoniaux. |
| S23 | UNESCO, *Loi n°1/87* (fiche) | 2020 | https://www.unesco.org/creativity/en/policy-monitoring-platform/loi-ndeg1/87-du-29-juillet-1987-instituant-la-protection-du-droit-dauteur-et-des-droits-voisins | Contexte d'application de la loi. |
| S24 | OAPI, *États membres — Gabon* | 2026 | https://oapi.int/presentation/etats-membres/gabon/ | Gabon membre de l'OAPI ; Accord de Bangui. |
| S25 | OAPI, *Droit d'auteur* | 2026 | https://oapi.int/propriete-litteraire-et-artistique/droit-dauteur/ | Protection des œuvres, y compris les programmes d'ordinateur ; Annexe VII de l'Accord de Bangui. |

> **Note sur S21.** Le fichier hébergé par l'AFAPDP porte un nom de fichier mentionnant « 4 mai 2011 » ; le texte promulgué est la loi n° 001/2011 du 25 septembre 2011, publiée au Journal officiel n° 74 du 24 au 31 octobre 2011.

---

## Annexe B — Checklist de revue

À utiliser par l'encadreur ou le membre du comité avant toute conclusion.

- [ ] **1. Vérifier le document** : version, date, nombre de mots, qualité OCR.
- [ ] **2. Lire le rapport** : TSN, SNA, CSS, LPC, sources, exclusions.
- [ ] **3. Lire les passages** : les dix correspondances les plus longues, puis les plus concentrées.
- [ ] **4. Distinguer** : citation, paraphrase, copie, texte officiel, code, figure.
- [ ] **5. Vérifier les attributions** : guillemets, références, bibliographie, style.
- [ ] **6. Vérifier les sources** : existence, accessibilité, date, pertinence.
- [ ] **7. Vérifier les cas particuliers** : droit, code, figures, auto-plagiat, collusion, IA.
- [ ] **8. Vérifier le contexte** : niveau, filière, consignes, travail de groupe, aménagements.
- [ ] **9. Entendre l'étudiant** : faits, explications, brouillons, sources.
- [ ] **10. Qualifier** : N0, N1, N2 ou N3 ; motiver chaque passage.
- [ ] **11. Décider** : mesure proportionnée, signataire, date, voie de recours.
- [ ] **12. Archiver** : rapport, fiche de revue, audition, décision, audit.

---

## Annexe C — Glossaire

| Terme | Définition |
| --- | --- |
| **Analyse** | Exécution du rapprochement textuel sur un document, avec une version d'algorithme et un corpus donnés. |
| **Attribution** | Mention explicite de la source d'un emprunt (guillemets, référence, note, bibliographie). |
| **Auto-plagiat** | Réutilisation de son propre travail antérieur sans transparence ni référence. |
| **Citation** | Reproduction d'un passage d'autrui, entre guillemets ou en bloc, avec référence. |
| **Collusion** | Coopération non autorisée entre étudiants pour un travail individuel. |
| **Corpus** | Ensemble des documents indexés utilisés pour la comparaison. |
| **CSS** | Concentration sur une source : part du texte similaire provenant de la source la plus représentée. |
| **Faux négatif** | Plagiat non détecté. |
| **Faux positif** | Signalement à tort. |
| **Ghostwriting** | Rédaction d'un travail par un tiers, présenté comme sien. |
| **Indice IA** | Estimation statistique de génération par IA ; distinct de la similitude. |
| **LPC** | Plus long passage continu : nombre de mots du plus long bloc similaire. |
| **Paraphrase** | Reformulation d'une idée ou d'un texte, avec ou sans référence. |
| **Plagiat** | Appropriation non attribuée d'idées, de mots, de données ou d'œuvres. |
| **Rapprochement textuel** | Opération technique de comparaison ; ne détecte pas le plagiat. |
| **Similitude** | Ressemblance entre passages ; peut être légitime ou non. |
| **SNA** | Similitude non attribuée : passage similaire sans guillemets ni référence. |
| **TSB** | Taux brut de similitude, avant exclusions. |
| **TSN** | Taux net de similitude, après exclusions. |

---

> **Fin du document.** Phase 2 — version `1.0.0-proposition`, 1er décembre 2026. À valider par le comité de l'ITA avant toute application.
