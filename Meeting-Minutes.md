# 2023-02-27 - KickOff - FishMap

## Participants

- Swann, dev, ThinkR
- Cervan, Co-leaddev, ThinkR
- Sébastien, Resp. de Production, Leaddev, ThinkR
- Mathieu, Chercheur Ifremer
- Marie- Pierre Etienne - MCF Institut Agro
- Baptiste Alglave, postdoc Seattle
- Juliette, CDD Ifremer

## Présentation du fonctionnement de ThinkR

- Slides kickoff_fr.Rmd
	- Tour du GitLab
	- Première issue à valider avec le client

- Wiki: https://github.com/balglave/FishMap/wiki
- [ ] case à cocher 

- Section de validation pour les sections complètes, pour les utilisateurs
- Formation N2: https://thinkr.fr/formation-au-logiciel-r/creation-de-packages-r/

## Rappel du contexte - client


- Aménagement de l'espace marin: compromis entre les différentes activités en mer. Besoin de connaissance de la distribution des espèces dans l'espace et le temps.
- Données scientifiques rare et hors-saison
- Données de déclaration des pêcheurs: logbook
    - Croisé avec les données VMS
    - Plusieurs flotilles (fleets) dans les data VMS = Plusieurs sous-groupes de navires
- Modèle: Prise en compte de la différence de résolution spatiale et temporelle des données
- Optimisation des paramètres du modèle par des méthodes de différenciation automatique par le package TMB
    - Peut-être des problèmes d'installation du package {TMB} ?
        - Documenter l'info dans le README
        - Peut-être des problèmes dans l'intégration continue selon les OS
            - Compilateur C++ (Rtools + lien entre TMB et Rtools)
            - https://github.com/kaskr/adcomp/wiki
            - installation : https://github.com/kaskr/adcomp/wiki/Download
    - Peut-être des problèmes pour inclure {TMB} dans un package R
        - Peut-être besoin de {TMBTools}: 
            - https://github.com/kaskr/TMB_contrib_R
            - https://github.com/mlysy/TMBtools
- Production de cartes en sortie du modèle
- Perspectives: potentiellement utiliser le package sur des données qui ne sont pas de la pêcherie

### Structure du code

- "main.R": script principal qui appelle les autres codes
    - samp_process: On peut le changer ou pas. 0 par défaut car plus rapide. Doit être == 1 pour créer la carte eta
    - l_131: Fit_model = valeurs par défaut
    - l_155 fait par tmb
    - l_170: TMB::compile compile le cpp si il n'est pas déjà détecté

- report$S_p : les data qui vont servir pour réaliser les cartes
- eta: distribution de l'effort de pêche
- En sortie: 
    - Des cartes : des fonctions pour faire des cartes
    - Des sorties de modèles: report et SD

- Dans le code, il y a plusieurs blocs définir, mais il ne faut pas hésiter à modifier si cela parait pertinent

## Vérification qu'on a tout ce qu'il faut

- Jeu de données : 
    - anonymisé (position des bateaux modifiées)
    - 3-4 mois 2018 (oct-dec), golfe de Gascogne
    - jeu de donnée très réduit comparé au cas d
    - 'usage réel
    - study_domain.Rdata : domaine spatial utilisé pour créer le mesh irrégulier
- Les data, les reprex pour les tests unitaires, les accès, ...

## Critères de succès de la mission - client

- Le package peut être utilisé par des gens qui ne mettent pas le nez dans les stats
- La seule contrainte, c'est que les utilisateurs mettent leurs données sous le format spécifié par le package => "data-raw/Solea_solea"
    - On est content si ça marche pour une autre espèce dans le Golfe de Gascogne
- Si le package réussi à reproduire les sorties actuelles, avec les données actuelles, en faisant appel à `library(FishMap)`, on est content
    - Package installé depuis GitHub sur Linux et Windows
    - Pas de vocation à le mettre sur le CRAN, mais le plus possible prêt
- Baptiste et Juliette puissent reprendre le développement après la livraison (on ne fait pas une formation déguisé - doc + tests équivalent N2 ThinkR)
- ThinkR n'a pas a changer d'aire géographique, mais le package prend en compte que plus tard, on pourra tester d'autres zones géographiques
- A long terme, une fonction haut-niveau qui se présente comme : `Y ~ cov1 + cov2`
    - Aujourd'hui, la matrice de covariable se fait dans un autre projet
    - exemple : https://www.tidymodels.org/start/models/

## Extra questions

- Which language for written communication ?
    - Package: tout en anglais + Commit
    - Repository en anglais : Issue + Wiki + CR
- Who do I assign to validation ?
    - Baptiste, Juliette
- Who do I assign to blocked issues ?
    - Baptiste, Juliette
- Who are the authors ?
    - Juliette : ORCID :
    - Baptiste : ORCID : 0000-0001-6263-1447
- Who's the cph ?  => Un ticket à ouvrir
    - Financeurs dans le fichier DESCRIPTION
    - Financeurs dans le Readme
- Which License ? Under which name ? 
    - **MIT**
- Un compte dev pour Cervan sur GitHub
    -  OK
- Code coverage : codecov
    - Sûrement OK: https://app.codecov.io/github/balglave/FishMap/commits
        - En attente de vraies fonctions
- Data: 
    - Il existe des codes pour passer de la données brutes, vers les formats de données du package
- Reprise du dev du package: 
    - Baptiste, Juliette
- Quels sont les fichiers de sorties ?
    - Le code actuel est fonctionnel chez Baptiste et Juliette

## Rappel de l'agenda

- Rappeler les dates de la mission et s'assurer avec le client que c'est ok, qu'il sera disponible tous les jours de la mission parce qu'on va le solliciter beaucoup.
- Définir des réunions de livraisons intermédiaires
- Proposer une réunion en milieu de projet

## Par quoi on commence ?

- Définir avec le client le titre des deux premiers tickets que l'on va traiter lors de notre prochain créneau
    - Fichier data intermédiaires avec le scripts + data existant, pour utiliser comme base de test
    - Chaque fichier sourcé en premier pour tester + documenter


# 2023-02-17 - Set up project

- Set up project overview
- Set up Wikis

