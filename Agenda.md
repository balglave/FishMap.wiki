# Key Dates

> 15 days (+ 5 junior days)

- 27 February, 14h30-17h30 - KickOff - Swann, Sébastien, (Florence ?)
- dev
- 13 March, 16h00 - 17h00 - Point intermédiaire
- 27 March, 13h30-16h30 - Final delivery


# Steps

## M1 - Create package structure

:heavy_check_mark: Delivery: _28 Feb._

- pkgdown, codecov, CI, structure du package

## M2 - Make sure current scripts work

Nb days: 1 day
Delivery: ~28 Feb~ ~1st March~ 2nd March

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

## M3 - Convert scripts to flats

- {fusen} 
- doc to explain the different steps
    + Client can help to define sentences in the vignettes and functions
    + Documentation explains how we created the toy examples (reduced datasets, and why ?) => Issue #10
- Unit tests
    + There is a env. variable that retrieve target outputs from an external directory to allow testing, with running the model everytime (#10)
    + There is a env. variable that allows to manually launch unit tests, that includes model fit (#10)

=> Driven by `source()`. About a flat by "source".

### M3.1 - About a flat by source

Nb days: 3
Delivery: _6 March_

- Unit test
- Usage tests
- Store function outputs in external folder

### M3.2 - Create a main usage flat Rmd

Nb days: 1
Delivery: _8 March_

- Follow "main.R" to create a flat file which will only contain examples of use
   + Functions will be stored, documented and tested in thematic flat files

### M3.3 - Usage tests on a second fish species

Nb days: 1

## M4 - Create Rmd skeleton to include/present the full analysis

_optional_

## M5 - Improve maps creation

_optional_