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

