# KADEA TELCO --- Analyse des incidents réseau, des clients et de la rétention

**Auteur : Mr Dimci Langa --- Data Analyst**\
**Outils principaux :** Microsoft Excel, Power Query, API de géocodage
inversé, tableaux croisés dynamiques et Power BI.

------------------------------------------------------------------------

## 1. Présentation du projet

Ce projet consiste à transformer plusieurs sources de données télécom
hétérogènes en un dispositif d'analyse permettant de rapprocher :

-   les incidents et indisponibilités du réseau ;
-   le registre des antennes et de la maintenance ;
-   les informations géographiques des équipements ;
-   les réclamations et les caractéristiques des clients ;
-   les remises commerciales et leur impact sur les revenus.

L'objectif est de fournir aux directions Générale, Technique et
Commerciale une lecture commune de la qualité du réseau, de l'expérience
client et de l'exposition financière par région.

Le classeur Excel livré contient des tables de travail, des requêtes
Power Query, des formules de rapprochement et des tableaux croisés
dynamiques. Les résultats sont ensuite exploités dans un rapport Power
BI interactif.

## 2. Sources et organisation des données

Les fichiers sources ont été regroupés par grandes familles métier :

  -----------------------------------------------------------------------
  Famille                             Contenu / rôle
  ----------------------------------- -----------------------------------
  Logs réseau                         Historique des incidents, dates,
                                      antennes concernées, durées et
                                      statuts de résolution.

  Maintenance / équipements           Registre des antennes,
                                      identifiants, technologies,
                                      équipementiers et informations
                                      géographiques.

  Clients / churn                     Identifiants clients, région,
                                      ancienneté, forfait, plaintes et
                                      facturation mensuelle.

  Référentiels géographiques          Correspondances antenne,
                                      territoire, région et identifiants
                                      géographiques.
  -----------------------------------------------------------------------

Les noms exacts des colonnes peuvent varier selon les fichiers sources.
Une étape de normalisation est donc nécessaire avant les rapprochements.

## 3. Méthodologie de travail --- de bout en bout

### Étape 1 --- Inventaire et compréhension

-   Recenser les fichiers et les répartir par domaine métier.
-   Identifier la granularité de chaque source : une ligne par incident,
    client, antenne ou territoire.
-   Repérer les clés de rapprochement : `ID_ANTENNE`, `ID_ANTENNE_FULL`,
    `ID_CLIENT`, `REGION_ID` et les identifiants territoriaux.
-   Contrôler les types de données, les doublons, les valeurs manquantes
    et les formats de dates.

### Étape 2 --- Importation et consolidation avec Power Query

Les fichiers sont importés dans Power Query, notamment à partir de
dossiers lorsque plusieurs fichiers appartiennent à une même famille.

Les transformations comprennent notamment :

-   combinaison des fichiers d'une même catégorie ;
-   harmonisation des noms de colonnes ;
-   définition des types de données ;
-   suppression ou traitement des lignes vides et des colonnes inutiles
    ;
-   normalisation des identifiants ;
-   traitement des erreurs et des valeurs manquantes ;
-   réorganisation des colonnes pour faciliter l'analyse.

Cette approche évite de traiter manuellement chaque fichier et rend le
processus reproductible lors d'une actualisation.

### Étape 3 --- Enrichissement géographique par API (reverse geocoding)

Le classeur contient une fonction Power Query nommée `GetProvince` ainsi
que des requêtes de préparation associées. Le processus d'enrichissement
géographique utilise les coordonnées GPS pour interroger un service de
géocodage inversé (reverse geocoding).

Principe :

1.  récupérer les coordonnées latitude et longitude associées à une
    antenne ;
2.  transmettre ces coordonnées au service API de géocodage inversé ;
3.  récupérer les informations de localisation retournées par le service
    ;
4.  extraire ou normaliser les informations administratives utiles ;
5.  rattacher le résultat à la table des antennes ou au référentiel
    géographique.

Cet enrichissement permet de compléter la lecture géographique des
équipements et de faciliter les analyses par région et territoire.

**À vérifier avant toute actualisation :** le service API peut imposer
une clé d'accès, des quotas, des limites de fréquence ou des conditions
d'utilisation. La clé API ne doit pas être publiée dans le dépôt GitHub
ni intégrée en clair dans un document partagé. Utiliser les
paramètres/identifiants prévus par Power Query ou un mécanisme de
configuration sécurisé.

### Étape 4 --- Réconciliation des incidents avec le registre de maintenance

Les logs réseau sont rapprochés du registre de maintenance à partir de
l'identifiant de l'antenne (`ID_ANTENNE`).

L'enrichissement permet de rattacher aux incidents les attributs
disponibles dans le registre, notamment :

-   région et identifiant régional ;
-   technologie (3G, 4G ou 5G) ;
-   équipementier ;
-   coordonnées GPS ;
-   autres attributs descriptifs de l'antenne.

Dans la feuille Excel, une formule de type `RECHERCHEX` est également
visible pour récupérer l'équipementier à partir de l'identifiant
antenne, avec une valeur de remplacement lorsque l'antenne n'est pas
répertoriée.

Les correspondances non trouvées doivent rester identifiables et faire
l'objet d'un contrôle plutôt que d'être supprimées silencieusement.

### Étape 5 --- Préparation des tables d'analyse

Les requêtes et tables préparées dans le classeur comprennent notamment
des objets de travail liés aux logs, aux clients, aux antennes et aux
référentiels géographiques. On retrouve entre autres des requêtes telles
que :

-   `Logs Reseau` et `Logs_M_ANTENE_MOD` ;
-   `Maintenance Reseaux` ;
-   `Client Churn` et `Client_Churn_MOD` ;
-   `Logs+Maintennce` ;
-   `ANTENNE_TABLE_` ;
-   `REGION_TABLE` et `TERRITOIRE_TABLE` ;
-   `Date_TABLE` et `Hour_TABLE` ;
-   `GetProvince`.

Certaines requêtes sont des requêtes intermédiaires ou auxiliaires.
Elles servent à préparer, transformer ou alimenter les tables finales et
ne sont pas nécessairement destinées à être chargées dans une feuille
visible.

### Étape 6 --- Calculs métier et analyse Excel

Le classeur Excel comprend des feuilles de données et des tableaux
croisés dynamiques, notamment :

-   **Client Churn** : analyse des clients, de leur ancienneté, du
    forfait, des plaintes, de la durée de panne et des remises ;
-   **Logs Reseau** : analyse des incidents et des attributs récupérés
    depuis le registre ;
-   **TDC_PanneTechnique** : synthèse des volumes et durées d'incidents
    par région et technologie ;
-   **TDC_TECHNIQUE** : vues complémentaires par région, statut et
    nombre de clients ;
-   **List_Antenne_Région** : référentiel enrichi des antennes, régions,
    coordonnées GPS, technologies et équipementiers ;
-   **REGION_TABLE** : référentiel régional.

Les tableaux croisés dynamiques permettent notamment d'étudier le nombre
d'incidents, les durées cumulées d'indisponibilité, les répartitions par
technologie et les volumes de clients ou de réclamations.

La matrice de remise est calculée à partir des règles métier du projet.
Les résultats financiers sont obtenus en appliquant le taux de remise à
la facture mensuelle du client. Les règles et leur ordre de priorité
doivent être validés sur des cas de test avant toute diffusion.

### Étape 7 --- Modèle et tableaux de bord Power BI

Les données préparées sont utilisées pour construire un rapport Power BI
organisé autour de trois axes :

1.  **Customer Analysis** : réclamations, ancienneté, forfaits et
    profils clients.
2.  **Cost Analysis** : facturation mensuelle, remises accordées, revenu
    après remises et comparaison régionale.
3.  **Antenna Analysis** : parc d'antennes, antennes actives, incidents,
    statuts de résolution, équipementiers et carte géographique.

Les segments et filtres permettent d'explorer les résultats par région,
forfait, statut et autres dimensions disponibles dans le modèle.

La carte s'appuie sur les coordonnées géographiques enrichies afin de
visualiser la répartition des antennes sur le territoire.

## 4. Comment lire le classeur Excel

  -----------------------------------------------------------------------
  Feuille                             Rôle
  ----------------------------------- -----------------------------------
  `Client Churn`                      Base client enrichie avec les
                                      données de panne, les plaintes, la
                                      remise et son montant.

  `Logs Reseau`                       Base des incidents réseau enrichie
                                      avec les attributs du registre de
                                      maintenance.

  `TDC_PanneTechnique`                Tableau croisé dynamique des
                                      incidents et des durées par région
                                      et technologie.

  `TDC_TECHNIQUE`                     Synthèses techniques
                                      complémentaires et comparaisons
                                      régionales.

  `List_Antenne_Région`               Liste des antennes avec région,
                                      coordonnées GPS, technologie et
                                      équipementier.

  `REGION_TABLE`                      Référentiel des régions.
  -----------------------------------------------------------------------

Les feuilles peuvent contenir des données chargées par Power Query, des
tables de référence ou des tableaux croisés dynamiques. Pour comprendre
le flux, il est conseillé de commencer par les feuilles de restitution,
puis de remonter vers les requêtes Power Query qui les alimentent.

## 5. Sécurité : ouvrir et examiner les requêtes Power Query

**Oui, il est possible d'ouvrir le classeur et d'examiner les requêtes
Power Query sans lancer volontairement une actualisation.** L'ouverture
de l'éditeur Power Query pour consulter les étapes et le code M n'est
pas la même opération que l'exécution d'une actualisation des sources.

Cependant, il ne faut pas affirmer que toute actualisation est sans
risque : certaines requêtes peuvent appeler un service externe via une
API, utiliser des identifiants enregistrés ou accéder à des fichiers et
dossiers locaux.

### Procédure prudente recommandée

1.  Faire une copie du classeur avant toute manipulation.
2.  Ouvrir Excel sans cliquer sur **Actualiser tout**.
3.  Si Excel affiche une demande d'actualisation des liens ou des
    connexions, choisir de ne pas actualiser pour la première
    inspection.
4.  Ouvrir **Données → Requêtes et connexions**.
5.  Faire un clic droit sur une requête, puis choisir **Modifier** pour
    consulter les étapes dans l'éditeur Power Query.
6.  Examiner la barre de formule et, si nécessaire, **Accueil → Éditeur
    avancé** pour lire le code M.
7.  Ne pas sélectionner **Actualiser l'aperçu**, **Actualiser** ou
    **Actualiser tout** tant que les sources, les URL, les paramètres et
    les identifiants n'ont pas été vérifiés.
8.  Vérifier les autorisations dans **Fichier → Options et paramètres →
    Paramètres des sources de données**.
9.  Ne jamais publier une clé API, un jeton ou un mot de passe dans
    GitHub, dans le README ou dans une capture d'écran.
10. Pour tester une actualisation, travailler sur une copie et commencer
    par une seule requête maîtrisée.

### Ce que l'ouverture permet de faire

-   lire les étapes de transformation ;
-   examiner les noms des sources et les dépendances entre requêtes ;
-   consulter le code M ;
-   comprendre les colonnes ajoutées, supprimées ou renommées ;
-   identifier les appels API sans nécessairement les relancer.

### Ce qui peut déclencher une activité externe

-   actualiser une requête utilisant `Web.Contents` ou une autre source
    distante ;
-   actualiser toutes les connexions du classeur ;
-   actualiser un aperçu qui réexécute une requête ;
-   actualiser une requête dépendante d'une autre requête qui appelle
    une API.

**Précaution importante :** le classeur contient des connexions Power
Query et une fonction `GetProvince`. Avant de lancer une actualisation
générale, il faut vérifier le code M complet, les URL, les paramètres et
les règles d'authentification. Le présent README décrit le processus
visible et les éléments identifiés dans le classeur ; il ne constitue
pas un audit de sécurité exhaustif de chaque requête.

## 6. Contrôles qualité et limites à garder en tête

-   Contrôler les identifiants d'antennes non retrouvés dans le
    registre.
-   Vérifier les coordonnées GPS et les résultats retournés par le
    reverse geocoding.
-   Surveiller les incidents classés « Région non répertoriée ».
-   Distinguer les incidents résolus, en cours et non résolus.
-   Vérifier que les mesures Power BI distinguent correctement le nombre
    d'incidents et les heures d'indisponibilité.
-   Pour comparer les équipementiers, rapporter les incidents au parc
    d'antennes correspondant ; un volume brut ne suffit pas à mesurer la
    fiabilité.
-   Contrôler les totaux de facturation, les remises et les revenus
    après remise entre Excel et Power BI.

Une anomalie ou une valeur manquante ne doit pas être masquée : elle
doit être documentée et suivie.

## 7. Résultats et livrables

Le travail aboutit aux éléments suivants :

-   un classeur Excel consolidé, avec les bases enrichies, les requêtes
    Power Query et les tableaux croisés dynamiques ;
-   un rapport Power BI avec les vues clients, coûts et antennes ;
-   une analyse des régions les plus touchées par les incidents ;
-   une lecture croisée entre incidents, réclamations, facturation et
    remises ;
-   des recommandations à destination des Directions Générale, Technique
    et Commerciale.

## 8. Reproductibilité et bonnes pratiques

Pour reprendre le projet sur un autre poste :

1.  récupérer le dépôt et les fichiers sources autorisés ;
2.  conserver une arborescence stable pour les dossiers de données ;
3.  vérifier les chemins des sources dans Power Query ;
4.  configurer les éventuels paramètres et identifiants API de manière
    sécurisée ;
5.  inspecter les requêtes avant toute actualisation ;
6.  actualiser progressivement les requêtes de préparation ;
7.  contrôler les résultats dans Excel et les TCD ;
8.  ouvrir le rapport Power BI et vérifier les totaux et les filtres.

Les fichiers de données confidentiels, les identifiants et les clés API
doivent être exclus du dépôt public ou protégés selon les règles de
l'organisation.

------------------------------------------------------------------------

**Restitution par : Mr Dimci Langa --- Data Analyst**\
**Projet : Kadea Telco --- Analyse réseau, clients et rétention**
