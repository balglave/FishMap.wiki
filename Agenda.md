# Key Dates

> 15 days (+ 5 junior days)

- 27 February, 14h30-17h30 - KickOff - Swann, Sébastien, (Florence ?)
- dev
- 13 March, 16h00 - 17h00 - Point intermédiaire
- 27 March, 13h30-16h30 - Final delivery

# Emoji Legend

* ✅ Done
* ⚠️ We faced a problem, and took more time than estimated
* ⏳ Number of days estimated for a section
* 🟣 We are on it at the moment
* 🔴 You decided that we will not realise it
* ⏸️ You decided it is not mandatory, but nice if we have time

# Steps

## ✅ M1 - Create package structure

:heavy_check_mark: Delivery: _28 Feb._

- pkgdown, codecov, CI, structure du package

## ✅⚠️ M2 - Make sure current scripts work

:timer_clock: Nb days: 1 day  

:heavy_check_mark: Delivery: ~28 Feb~ ~1st March~ ~2nd March~ 6 March

- Execute all scripts
- Get outputs of each step => drived by `source()`
- Validation that outputs on our machine are the same outputs on the client machine
    - `set.seed()` may help to reproduce outputs
- Need to define the precision accepted by outputs
- Outputs are the targets of our future unit tests

:warning: 

- Installation requires packages that are not on CRAN: {INLA} and deps.
- Model fit is quite long and reduce dev efficiency
- Change R script: Reduce time period and spatial precision to allow small unit tests and examples. (Issue #10)

## ⚠️M3 - Convert scripts to flats

- {fusen} 
- doc to explain the different steps
    + Client can help to define sentences in the vignettes and functions
    + Documentation explains how we created the toy examples (reduced datasets, and why ?) => Issue #10
- Unit tests
    + There is a env. variable that retrieve target outputs from an external directory to allow testing, with running the model everytime (#10)
    + There is a env. variable that allows to manually launch unit tests, that includes model fit (#10)

=> Driven by `source()`. About a flat by "source".

### ✅⚠️M3.1 - Create a main usage flat Rmd

:timer_clock: Nb days: 2
Delivery: _8 March_

=> Transform main.R => flat of examples => complete vignette
=> Tansform each chunk as a big function, with saved outputs (rds), and add a unit test


:warning: 

- Problem of obsolete spatial packages that impair spatial data manipulation
- Declaration of spatial dependencies that are Suggests of dependencies
- Compilation of TMB by different OSes

#### ✅M3.1.1

:heavy_check_mark: Delivery 7 March

- les sources dans "inst/" pour faire du `source(system.file(package = "FishMap"))`
    + Transformer "main.R" en conséquence, pour qu'il soit toujours fonctionnel
- Follow "main.R" to create a flat file => 3-4 parties following existing divisions

#### ✅ M3.1.2

- Each part of the 'main.Rmd' is a function
- Each function is tested with at least `expect_error(NA)`
- Functions will be stored, documented and tested in thematic flat files

##### ✅ M3.1.2.1
✅ Delivery: 8 March
- Part one of flat_main is a function stored, documented and tested

##### ✅ M3.1.2.2
✅ Delivery: 8 March
- Part two "fit model" of flat_main is a function stored, documented and tested

##### ✅ M3.1.2.3
✅ Delivery: 9 March
- Part three "generate output graphs" of flat_main is a function stored, documented and tested

### ✅⚠️ M3.2 - Compare outputs to create proper unit tests

⏳ Nb days: 2
Delivery: ~14 March~ 21 March

- Compare outputs of Baptiste, Juliette and Swann to see whats similar and whats different
	+ Define with Ifremer what is acceptable difference and what is not, to include in unit tests
- Probably use {waldo}

Need to test:

#### ✅ Lowres 

- dataset: https://balglave.github.io/FishMap/articles/check_model_reproducibility.html 
#### ✅ highres 
- data: https://github.com/balglave/FishMap/issues/38 

#### ✅⚠️ Update of packages

⏳ Nb days: +1  

- https://github.com/balglave/FishMap/issues/53
    - Includes Update of R

### ✅⚠️ Rewrite storage for quicker tests

#### ✅⚠️ Rewrite unit tests for intermediate storage

⏳ Nb days: +2

Outputs are reproducible, main functions unit tests can be more precise

- ✅ fm_load_data(): Low resolution output only
- ✅ fm_fit_model(): Low resolution output only
- ✅ fm_generate_graphs(): Low resolution output only

#### ✅⚠️ Create a full workflow test

⏳ Nb days: +0.5  

- All functions tested in a unique workflow, to compensate intermediate storage elsewhere

#### ✅ Explain how to update tests outputs in a vignette

⏳ Nb days: +0.5

### ✅ Impact of changing tolerance on function tests 

⏳ Nb days: +0.5
- Impact of changing tolerance

### ✅ M3.3- About a flat by source

⏳  Nb days: 3
Delivery: ~6 March~ 15 March

- Go back to block functions and transform them as proper functions, without calls to `source()`, and with data path as parameters
	+ Data in "inst/" should only be called for examples and tests
	+ There are not even default values. The function should fail if data is missing.

- Unit test
- Usage tests
- Store function outputs in external folder
- Edit schematic of the package

#### ✅⚠️ Impact on re-writting default parameters

⏳  Nb days: +1

##### ✅ M3.3.1: "data prep"
⏳  Nb days: 1
Delivery: 
- Part "data prep" has become a proper function documented and tested, in a separate flat file than 'flat_main.Rmd'
- "dev/flat_main.Rmd" now only calls the `fm_load_data()` function directly, and is used for general doc, and full usage unit test.

##### ✅ M3.3.2: "fit model"
⏳  Nb days: 1
Delivery: 

- Part "fit model" has become a proper function documented and tested, in a separate flat file than 'flat_main.Rmd'
- "dev/flat_main.Rmd" now only calls the `fm_fit_model()` function directly, and is used for general doc, and full usage unit test.

##### ✅ M3.3.3
⏳  Nb days: 1
Delivery: 

- Part "generate output graphs" has become a proper function documented and tested, in a separate flat file than 'flat_main.Rmd'
- "dev/flat_main.Rmd" now only calls the `fm_generate_graphs()` function directly, and is used for general doc, and full usage unit test.

##### ⚠️ Test on loop `create_mesh == "from_data"`

- https://github.com/balglave/FishMap/issues/66#issuecomment-1479311524

##### ⚠️ Test on loop `scientific_observation == "Density"`

- https://github.com/balglave/FishMap/issues/70#issuecomment-1479625265

### ⏸️ M3.4 - Deal with high resolution unit tests

⏳  Nb days: 2

Please for `fm_fit_model`, find informations about what to test in comment of this closed issue : https://github.com/balglave/FishMap/issues/47

#### ✅ Prepare tests structure to allow future highres

⏳  Nb days: 1

- Define variables and data storage to allow for higher resolution tests

#### ⏸️ Write specific unit tests for higres

⏳  Nb days: 1

## ⏸️ M4 - Usage tests on a second fish species

⏳  Nb days: 1

See : https://github.com/balglave/FishMap/tree/client

- Run the main vignette with another species to be sure we did not miss anything

## ⏸️ M5 - Make it run on Windows and MacOS

⏳  Nb days: 1
_optional_

- CI fails. Set back the CI with windows and MacOS
- See: https://github.com/balglave/FishMap/issues/24

## 🔴 M6 - Make a YAML file for the input parameters 

⏳  Nb days: 0.5j

- First identify the parameters to pull up
- Structure by category (data, spatial, model) => Ask how to order them

## ⏸️ M7 - Set up a CRON to launch the GitHub Action every month

⏳  Nb days: 0.5j

## ⏸️ M8 - Improve maps creation, and use more recent packages

:timer_clock: Nb days: 5
_optional_

- Move from {raster} to {terra}, and from {sp} to {sf}
- See: https://github.com/balglave/FishMap/issues/12

## 🔴 M9 - Create Rmd skeleton to include/present the full analysis

_optional_

:timer_clock: Nb days: 1

## ✅  Recettage

- ✅ Look at everything that hasn't gone to UT, a priori there are 2 (loops)
     - A list of available in issue #91
- ✅ Delete excess files (squirel)
- ✅ Archive thumbnails
- ✅ Section on Rtools and TMB in the Readme
- ✅ Do an excalidraw of the repo
- ✅ Reply to Juliette on the ticket
- ✅ Cron
- ✅ unit tests on "big", comparison on a sub element

Additional tasks : 

- ✅ Testing for part of the list #91