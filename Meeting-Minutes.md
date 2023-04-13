# 2023-04-13 Final FishMap delivery

## Presence

- Sebastien
- Swann
- Cervan
- Juliette
- Baptiste
- Mathieu

## What-s new since 2023-04-11 :


### Assessment: 

##### what we had to do:

The testing went well. We were able to go through with what we proposed and even a little more for the unit tests.


/The Baptiste branch did not pass the CI and therefore the check. We didn't merge it.

Let's take a few minutes to understand why :). 



### I suggest you take a look at the new features: 

- The doc has been updated
    - How to launch the "big" model with the CI
    - The organization scheme is more detailed
    - TMB and Rtools added in the README
- CRON is implemented and should run every 12th of each month
- A list of untested parameters has been created
    - Let's go to https://github.com/balglave/FishMap/issues/91
- Unit tests have been added
    - Tests for the "big" model
    - Tests for the parmeters
> We go from a percentage of
> ![](https://i.imgur.com/336ku4B.png)
> à
> ![](https://i.imgur.com/Mpssfdy.png)
>  
> and a big tested model!


- We cleaned up the excess files

- We cleaned up the repo with a package version, a news file, the branch cleanup and a tag

You can find the weekly update here: 

https://github.com/balglave/FishMap/wiki/Weekly


## Board tour

https://github.com/users/balglave/projects/1

## It's over ^^

### The future of the product 

- Juliette uses the package 
- Have other users


- No dev in near future
- LT, with user feedback and research progress, may be some dev

#### Possible changes

- add funders in the readme and in the DESCRIPTION
- add quote
    - https://github.com/statnmap/SDMSelect/
    - https://github.com/statnmap/SDMSelect/#how-to-cite
    - https://github.com/statnmap/SDMSelect/blob/master/inst/CITATION
        - https://r-pkgs.org/misc.html#sec-misc-inst-citation
        - https://ropensci.org/blog/2021/02/16/package-citation/
- For carto packages :
    - https://r-spatial.org/r/2023/04/10/evolution3.html

### Mission success criteria - customer

- The package can be used by people who don't put their nose in stats :white_check_mark: 
    - There is a documentation
    - Put links to Baptiste's papers
    - Add a "Details" section

- The only constraint is that users put their data in the format specified by the package => "data-raw/Solea_solea" :white_check_mark: 
    - We are happy if it works for another species in the Bay of Biscay
    - Scripts that prepare the data
    
- If the package succeeds in reproducing the current output, with the current data, by calling `library(FishMap)`, we are happy :white_check_mark: 
    - Package installed from GitHub on Linux and Windows
    - No vocation to put it on the CRAN, but as much as possible ready
    - The CI only for linux because we had to make a choice :negative_squared_cross_mark: 
    
- Baptiste and Juliette can take over the development after the delivery (we don't do a disguised training - doc + tests equivalent N2 ThinkR) :large_orange_diamond:  
    - No assurance that good practices are applied
    - So you have to acquire them


- ThinkR does not have to change geographical area, but the package takes into account that later, we can test other geographical areas :white_check_mark: 

- In the long run, a high-level function that looks like: `Y ~ cov1 + cov2` :negative_squared_cross_mark: 
    - Today, the covariate matrix is done in another project
    - example: https://www.tidymodels.org/start/models/

### Satisfaction


# 11-04-2023 Recettage FishMap

## Presence

- Mathieu
- Baptiste
- Juliette
- Swann
- Cervan

## What-s new since 2023-03-27 :

**ThinkR :** 

- Modification of the paths to take into account files
- Updated the doc with {testdown}

You have commit in main :fearful: :smile: :
- We can protect the branches, ok we protect the branches

## Why don't we stop now?

How did it go?

- Fine, no errors. change in paths RAS.
- R was installed incorrectly and so it can cause problems for the compile. RAS
- Basic RAS thumbnail.
- Tests pass
- Section on Rtools and TMB in the Readme
- Works on other species

What is the difference compared to before?

- 20 times: because the code is more compact

What are the areas for improvement?

- Coverage not 100% total
- Understanding of file organisation (nyc_squirel to be removed)
- Put dated files in archive
- Switch to terra

## Recettage

Acceptance: the customer has tested what we have delivered.

#### Board tour

- Only one open ticket so far: there are now unit tests

- I'm not sure if it's a good idea to do it again, but it's not.

## What's next

What would make the mission a success at this stage?

- Prioritise tasks

- How can the final delivery satisfy you?

## Agenda

A final delivery is scheduled for April 13 from 3:30 to 5pm.
- Is this still convenient for you?

Ok

### What should be done

Swann 

- Look at everything that hasn't gone through UT, a priori there are 2 of them (loops)
- Delete excess files (squirel)
- Section on Rtools and TMB in the readme
- Make an excalidraw of the repo

Cervan : 

- Reply to Juliette on the ticket
- Cron
- unitiary tests on "big", comparison on a sub

# 2023-03-27 - Intermediate Delivery

## Presence

- Sebastien
- Swann
- Cervan
- Juliette
- Baptiste
- Mathieu

## What-s new since 2023-03-13 :

Assessment : 

As explained by Sébastien in his e-mail of 22-03-2023, the structure of the package is finalized. The management of unit tests and usability tests of the package has become flexible.

Nevertheless, in our estimation, we had not taken into account the time to integrate your feedbacks which implies a list of new features less important than what was planned during our intermediate point of March 13th.

Over the last three days, we have concentrated our efforts to deliver a properly structured and tested package. Furthermore, regarding the list previously sent by Sebastien on March 22, we were also able to implement :

- 0.5 day to integrate the 1e-4 tolerance parameters in the expect_equal() of the fit_model()
- 0.5 day to flat file the graph functions

I propose to give you an overview of the new features: 

- The structure of the package
    - One flat file per function
    - The parameters of the functions are correctly defined
- The unit tests take into account two models and a thumbnail allows to know how to maintain these tests
- Script sources have been removed
- Tolerance thresholds are integrated

You can find the updated weekly here : 

https://github.com/balglave/FishMap/wiki/Weekly

### Summary

=> The package installs and works on windows as a user:

We have installed and used the package following the thumbnail: 

```
vignette("user-running-fishmap", package = "FishMap")
```

With the following versions:

    R 4.2.3
    INLA/version: 22.12.16
    TMB/version: 1.9.2  

RAS on the operation and the result of the graph is as follows:

![image](https://user-images.githubusercontent.com/37626302/227980479-f52c2720-9cd1-4619-b689-e560169734e1.png)

## Board tour

- Let's see the board on the "validation" tickets
https://github.com/users/balglave/projects/1

- Do we delete the original scripts in the package?
    - we can delete them

- A last minute issue, which we will deal with on April 3rd.

## What's next

### Revoir les : Mission success criteria - customer

- The package can be used by people who don't put their nose in stats
- The only constraint is that users put their data in the format specified by the package => "data-raw/Solea_solea"
    - We are happy if it works for another species in the Bay of Biscay
- If the package succeeds in reproducing the current output, with the current data, by calling `library(FishMap)`, we are happy
    - Package installed from GitHub on Linux and Windows
    - No vocation to put it on the CRAN, but as much as possible ready
- Baptiste and Juliette can take over the development after the delivery (we don't do a disguised training - doc + tests equivalent N2 ThinkR)
- ThinkR does not have to change geographical area, but the package takes into account that later, we can test other geographical areas
- In the long run, a high-level function that looks like: `Y ~ cov1 + cov2`
    - Today, the covariate matrix is done in another project
    - example: https://www.tidymodels.org/start/models/

### Agenda

We have, on the agenda, a slot for the return of receptions scheduled for 11-04-2023 from 15:30 to 17:00. 

- Is it still good for Juliette, Baptiste and Mathieu? ok, we keep the slot

Then, we will have April 12 and April 13 (morning) to implement and correct the package.

A final delivery is scheduled for April 13 from 3:30 to 5:00 pm.

- Is this still good for you?

In order to make the best use of the remaining time, here is what we propose.

##### Testing the package:

The aim of the next two weeks is to

- Know how to use the package ? install, use and vary the parameters.

- Test the package with the 
https://balglave.github.io/FishMap/articles/user-running-fishmap.html

- Understand the structure of the package with the different flat files. Modifications are made in these files and nowhere else.


- Understand how testing works on the "small" model and read the vignette on how to update unit tests
https://balglave.github.io/FishMap/articles/dev_how_to_maintain_my_tests_and_examples.html


- Testing the package with a new species

- How to handle covariates and the creation of covariate matrices

#### How to open an exit for a good reception

Let's take a look at the next page together:

https://github.com/balglave/FishMap/wiki/How-to-open-an-issue

> There is not much time left after the feedback, we should prioritise. This is the objective of the meeting on 11 April. Let's go and see what already exists: https://github.com/balglave/FishMap/wiki/Agenda

# 2023-03-22 - ThinkR point

## Bilan précédent

* [x] Update the "developer" schema on the Readme
* [x] Name the thumbnails "dev-" in title
* [x] Unit tests of function 1 (0.5d)
* [ ] Remove sources from function 1 (2 days)
* [i] What level of accuracy for the unit tests for the 'fit model()' function? (1j) => tolerance: 1e-6
* [x] Remove the source of the 'fit_model' function (1d)
* [ ] Make a YAML file for the input parameters (0.5d) OK
* [ ] Installation on Windows (1d ?)
* [ ] Set up a CRON to launch the GitHub Action every month
* [-] Do we make a general function that launches everything at once (0.5d)

## Ce qu'on a fait en plus

=> Dans l'estimation de la semaine dernière, nous n'avions pas pris en compte le temps de ré-intégration des tickets "Bloqués"

* [x] Comparaison avec les nouvelles versions de packages => Avec recommandations ... **+1j**
    + Pas de différence à `1e-4`, mais des différences à `1e-5`
* [x] Tests unitaires avec sauvegarde intermédiaire, pour pouvoir mettre à jour les expected de manière abordable, et utiliser les sorties pour les exemples et réduire le temps de check => Fonction 1, 2, 3 générales => **+1.5j**
    + [ ] Passer les exemples en `\donttest{}` => Faire tourner le check en local, avec la balise "donttest".
* [x] Refaire les paramètres des fonctions, changement des paramètres par défaut qui a impliqué de retravailler chaque exemple et test (notamment des valeurs par défaut qui passe à `NULL`, nécessitent d'être remplie pour les exemples. **+1j**
* [x] Réaliser le test unitaire sur le workflow complet, avec les fonctions qui s'enchainent pour de vrai (pas de stockage des variables intermédiaires) **+0.5j**

## L'avenir

Il reste actuellement encore 6 jours de développement. Voici notre proposition pour ces 6 jours :

* 1.5 jours consacrés à la mise en fonction des sources de script dans les fonctions => `fm_load_data()`
* 0.5 jour pour l'intégration des paramètres de tolérance à `1e-4` dans les `expect_equal()` du `fit_model()`
    + Version minimale dans DESCRIPTION
* 0.5 jour pour la documentation sur la mise à jour des fichiers de test
    + Info sur les raisons de fail des tests unitaires => Numéro de version
    + Un fichier de config qui indique avec quelle version on a créé les tests : `Config/FishMap/TMB(INLA)_version` dans DESCRIPTION
* **3 jours pour implémenter vos retours d'utilisation**

Qu'est ce qui ne sera pas abordé ?

* 0.5 jour pour la mise en flat file des fonctions de graphiques
* 0.5 jour pour la restitution
* Réparer le CI pour windows (1j)
* Les tests avec les modèles 'high resolution' (2j)
* Tester le code sur une autre espèce (mais c'est peut être l'occasion pour vous de le faire) (1j)
* Faire un YAML de configuration (0.5j)
* Mettre un CRON sur Github (0.5j)
* Utiliser {terra} (5j)

# 2023-03-16 - ThinkR Point

## Precision

- expect_equivalent() instead expect_equal() 
- Set precision 1E-4 / 1E-5 in expect_equal / expect_equivalent

## Tour of the board

- Ticket #47 -> Ready

## Question

- Increase the code coverage by taking into account the `if()`.
- The flat_main does not contain a `function` chunk, only `{r}` for the usage thumbnail and a `test-global, filename="global.R"` chunk which is output in a dedicated file.
- 7-8 min time to do the complete check, with the thumbnails
	+ Store files in "inst/" for re-use in examples, rather than in "tests/testthat/".
	+ Check no-thumbnails between each commit. check full before push
	
## TODO

- Finish PR + Validation
- 

- flat_update_expected_test_outputs => thumbnail of "dev
	+ Why & How to update test outputs
		+ If TMB/INLA give different outputs: think to update the minimal version in DESCRIPTION, then update the expects
		+ If the functions have changed, update the expects
	+ Code: run all and save all expects rds as `eval=FALSE`.
```r
Sys.setenv("FISHMAP_TEST_RESOLUTION" = "small") # "full
Sys.setenv(FISHMAP_UPDATE_TEST_OUTPUTS = "TRUE")
Sys.setenv(FISHMAP_OUTPUT_DIR = here::here("tests/testthat/"))
testthat::test_file("tests/testthat/test-fm_load_data.R")

=> We know the tests will crash the first time
=> The second time should be good
testthat::test_file("tests/testthat/test-fm_load_data.R")
```
	+ => This flat comes out in thumbnail only.
=> Resume in cherry-pick the commit sent on `45-follow-up

# 2022-03-14 - ThinkR internals

> Part 1 - variables
- Bringing up the "k" as a parameter of function 1 => Swann + Cervan: https://github.com/balglave/FishMap/issues/34
    - And the others listed by Juliette
- Update the "developer" schema on the Readme: Swann : https://github.com/balglave/FishMap/issues/35
- Name the thumbnails "dev-" in title: Swann : https://github.com/balglave/FishMap/issues/44
- usethis::edit_r_environ(): Swann : https://github.com/balglave/FishMap/issues/35

- Unit tests of function 1 (0.5j): Swann : https://github.com/balglave/FishMap/issues/45
    - Can be stored in "inst/". Can be used for examples.
    - `if (file.exists())` => relative paths
    - A code, documented for devs that tells how and what to copy from the output folder (var. env.), to "inst/" or "testthat/" as appropriate
    - withr::with_seed(1234, {}) in tests => `fit_models()`

- Remove the sources of function 1 (2j): Swann


> Part 2 - fit
- [x] What level of accuracy for unit tests for the 'fit model()' function? (1j): Seb : https://github.com/balglave/FishMap/issues/38
    - k = 0.75 => ticket
    - ticket * 3 for Baptiste's differences
- Prepare unit tests for fit_model: Cervan : https://github.com/balglave/FishMap/issues/36
    - Variable envt (k) for more precise tests: Cervan
- Remove the source of the "fit_model" function (1j): Cervan


- Make a YAML file for the input parameters (0.5j) OK
    - First identify the parameters to pull up
    - Structure by category (data, spatial, model) => Ask how to order them
- Installation on Windows (1 day ?)
- Set up a CRON to launch the GitHub Action every month
- Do we make a general function that launches everything at once (0.5d)
    - Rather not for: We have only 3 functions, that's fine


# 2022-03-13 - Intermediate Delivery

## Presence

- Sébastien, ThinkR
- Mathieu, Ifremer
- Juliette, Ifremer
- Baptiste, UW

## Where we are

Good news, the package is installable and usable as is!

- I propose to make you the demo: https://balglave.github.io/FishMap/

- Launch the "Running FishMap" thumbnail: https://balglave.github.io/FishMap/articles/running-fishmap.html

## Board tour

- Tickets in validation
    - Ticket [#19](https://github.com/balglave/FishMap/issues/19): 
        - Can we validate it together?
        - Ticket blocked to be processed for parameters: URL
- Ticket [#15](https://github.com/balglave/FishMap/issues/15) to be processed
    - :heavy_check_mark: Ticket is not ready
    - https://balglave.github.io/FishMap/articles/check_model_reproducibility.html#loading-clients-output
    - Which versions of TMB, INLA? 
    - Which version of R?
        - Baptiste: Microsoft R Open
    - Which OS?
    - How do we manage outputs?
        - Test on all values?
        - Which values are relevant to test?
        - What will happen if the TMB version changes?
        - Tolerance?

=> Should we run the comparison on a higher spatial resolution to compare the values before making a decision on the accuracy of the unit tests?
    + What parameter to put back? `k = 0.75` ?
```r
 # Mesh parameterization
  # reduce the mesh size (k = 0.25 now) reduces the number of knots at which the spatial random effect is computed.
  k <- 0.75
```
+ For Baptiste:
=> Spatial more accurate
=> Update TMB + INLA => Run again
=> Change version of R => Run again
+ For ThinkR
=> We can put an environment variable to perform unit tests on more precise data when we pour in 'main' or on manual request (dev_history)
=> usethis::edit_r_environ()

## Agenda

- We did 10.5 days of development
    - 20 days sold + 5 junior days
    - 2 days consumed more than what was planned in the schedule
    - We have 14.5 days left to do
- Let's move the delivery date
- Make the invitation for March 27 - Intermediate delivery
    - 4pm - 5pm
    - => consumed : 21.5 days
    - => :heavy_check_mark:  Meeting to be held
- Recipe time => 2 weeks
- Resume on April 11 afternoon => Meeting to be held
    - Feedback / prioritization
    - 15h30 - 17h00
    - => :heavy_check_mark:  Meeting to be held
- Final delivery later
    - 3.5 days after acceptance
- => Final on April 13, afternoon
    - => :heavy_check_mark:  Meeting to be held
    - 15h30 - 17h00

## What's next

=> LeadDev needed: 1h/0.5d (~0.5d / 2d dev)
- Update the "developer" schema on the Readme
- Name the thumbnails "dev-" in title
- Unit tests of function 1 (0.5d)
- Remove sources from function 1 (2 days)
- What level of accuracy for the unit tests for the 'fit model()' function? (1j)
- Remove the source of the 'fit_model' function (1d)
- Make a YAML file for the input parameters (0.5d) OK
- Installation on Windows (1d ?)
- Set up a CRON to launch the GitHub Action every month
- Do we make a general function that launches everything at once (0.5d)

## Satisfaction

:+1: 

# 2023-03-08 - Meeting

- Description of what happened till now, and problems encountered
- Validation of priorities
	+ Do not focus on spatial packages problems
	+ Do not focus on CI problems with MacOS and Windows
	+ Do not include the second species if not necessary for unit tests
- It is better to properly finish the first step with proper functions, doc and tests, even if we stop before; than having half realised, not tested all functions.

## Next steps

- Finish transformation of parts as big functions in the dev/flat_main.Rmd
- Compare outputs of Baptiste, Juliette and Swann to see whats similar and whats different
	+ Define with Ifremer what is acceptable difference and what is not, to include in unit tests
- Put second species on the side, for future tests with the vignette
	+ Add a section in the "Agenda"
- Go back to function 1 and transform it as a proper function, without calls to source, and with datapat as parameters
	+ Data in "inst/" should only be called for examples and tests
	+ There are not even default values. The function should fail if data is missing.


# 2023-03-02 - Complementary information

Information from Baptiste (Issue #10):  

I modified the main codes to make it faster. It is in 'client' branch. [link](https://github.com/balglave/FishMap/blob/0f327801e81c1c8f99dcff041d7c16716c7ea49a/dev/r_scripts_orig/main.R)

The model now runs in 2min30 (I only run nlminb, sdreport can be left appart).

To do so, I:

- reduced the time span to only 1 month (should be enough for validation)
- reduce the mesh size (k = 0.25 now) --> this is equivalent to reducing the spatial extent. I only reduce the number of knots at which the spatial random effect is computed.
- skipped the sdreport step. This is a step for computing standard deviations and they are not required in the codes.

Let me know if this ok.

- Otherwise another possibility is to limit the number of iteration in optimization without looking at model convergence. This is the maxit argument in nlminb. You can reduce it to 50 or 10.

# 2023-03-01 - Intermediate meeting

- We managed to output graphs: that's a good point
- We presented how to validate tickets ousing the board
- We discussed how to accelerate the calculations of the modek
    + During compile, use `TMB::compile(here::here("inst/model.cpp"))`. That may not help a lot.
    + Use `samp_process = 0` to highly accelerate, but that will make impossible to generate `eta` graphs.  
=> Baptiste is OK to use this config during check tests


# 2023-02-27 - KickOff - FishMap

## Participants

- Swann, dev, ThinkR
- Cervan, Co-leaddev, ThinkR
- Sébastien, Resp. de Production, Leaddev, ThinkR
- Mathieu, Chercheur Ifremer
- Marie- Pierre Etienne - MCF Institut Agro
- Baptiste Alglave, postdoc Seattle
- Juliette, CDD Ifremer


## Presentation of ThinkR's functioning

- Slides kickoff_en.Rmd
	- Tour of the GitLab
	- First issue to validate with the client

- Wiki: https://github.com/balglave/FishMap/wiki
- [ ] checkbox 

- Validation section for complete sections, for users
- N2 training: https://thinkr.fr/formation-au-logiciel-r/creation-de-packages-r/

## Background - client


- Marine spatial planning: trade-off between different activities at sea. Need for knowledge of species distribution in space and time.
- Scientific data rare and off-season
- Fishermen's declaration data: logbook
    - Crossed with VMS data
    - Multiple fleets in VMS data = Multiple subgroups of vessels
- Model: Taking into account the difference in spatial and temporal resolution of the data
- Optimization of the model parameters by automatic differentiation methods by the TMB package
    - Maybe problems with the installation of the {TMB} package?
        - Document the info in the README
        - Maybe problems in continuous integration depending on OS
            - C++ compiler (Rtools + link between TMB and Rtools)
            - https://github.com/kaskr/adcomp/wiki
            - installation: https://github.com/kaskr/adcomp/wiki/Download
    - Maybe problems to include {TMB} in a R package
        - Maybe need {TMBTools}: 
            - https://github.com/kaskr/TMB_contrib_R
            - https://github.com/mlysy/TMBtools
- Production of maps as output from the model
- Prospects: potentially use the package on non-fisheries data

### Code structure

- main.R": main script that calls the other codes
    - samp_process: can be changed or not. 0 by default because faster. Must be == 1 to create the map eta
    - l_131: Fit_model = default values
    - l_155 made by tmb
    - l_170: TMB::compile compiles the cpp if it is not already detected

- report$S_p: the data that will be used to create the maps
- eta: effort distribution
- In output: 
    - Maps: functions to make maps
    - Model outputs: report and SD

- In the code, there are several blocks defined, but do not hesitate to modify if it seems relevant

## Verification that we have everything we need

- Data set : 
    - Anonymized (boat positions changed)
    - 3-4 months 2018 (Oct-Dec), Bay of Biscay
    - very small dataset compared to real use case
    - real use case
    - study_domain.Rdata : spatial domain used to create the irregular mesh
- Data, reprex for unit tests, accesses, ...

## Mission success criteria - customer

- The package can be used by people who don't put their nose in stats
- The only constraint is that users put their data in the format specified by the package => "data-raw/Solea_solea"
    - We are happy if it works for another species in the Bay of Biscay
- If the package succeeds in reproducing the current output, with the current data, by calling `library(FishMap)`, we are happy
    - Package installed from GitHub on Linux and Windows
    - No vocation to put it on the CRAN, but as much as possible ready
- Baptiste and Juliette can take over the development after the delivery (we don't do a disguised training - doc + tests equivalent N2 ThinkR)
- ThinkR does not have to change geographical area, but the package takes into account that later, we can test other geographical areas
- In the long run, a high-level function that looks like: `Y ~ cov1 + cov2`
    - Today, the covariate matrix is done in another project
    - example: https://www.tidymodels.org/start/models/

## Extra questions

- Which language for written communication ?
    - Package: all in English + Commit
    - Repository in English: Issue + Wiki + CR
- Who do I assign to validation ?
    - Baptiste, Juliette
- Who do I assign to blocked issues ?
    - Baptiste, Juliette
- Who are the authors ?
    - Juliette : ORCID :
    - Baptiste : ORCID : 0000-0001-6263-1447
- Who's the cph ? => A ticket to open
    - Funders in the DESCRIPTION file
    - Funders in the Readme
- Which License ? Under which name ? 
    - MIT**
- A dev account for Cervan on GitHub
    - OK
- Code coverage : codecov
    - Surely OK: https://app.codecov.io/github/balglave/FishMap/commits
        - Waiting for real features
- Data: 
    - There are codes to pass from raw data, to the package data formats
- Resumption of the dev of the package: 
    - Baptiste, Juliette
- What are the output files?
    - The current code is functional at Baptiste and Juliette

## Reminder of the agenda

- Remind the client of the dates of the mission and make sure that he will be available every day of the mission because he will be asked to do a lot.
- Define intermediate delivery meetings
- Propose a meeting in the middle of the project

## Where do we start?

- Define with the client the title of the first two tickets that we will process during our next slot
    - Intermediate data file with existing scripts + data, to use as a test base
    - Each file sourced first to test + document




Translated with www.DeepL.com/Translator (free version)# 2023-02-17 - Set up project

- Set up project overview
- Set up Wikis

