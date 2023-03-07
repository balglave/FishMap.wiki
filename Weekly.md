# 2023-03-07

## Summary of the past week

We propose you a short meeting tomorrow afternoon to speak about issues below: Wednesday 8th, 16:00-16:30 (Métropole).  
Would you be available ?  

:hourglass_flowing_sand: 9 days remaining

This week, we faced multiple problems with installation and use of the package.  
- You saw the problems of time of calculations. Thank you for your quick answers and propositions. This makes it quicker for us
- We opened new issue blocked concerning spatial packages ([#12](https://github.com/balglave/FishMap/issues/12)). The fix proposed by Juliette helps, but for the sake of your package, you may want to think about upgrading spatial packages.
- We opened a new issue blocked concerning installation on Windows/MacOS in the CI ([#24](https://github.com/balglave/FishMap/issues/24))

Please have a look at these issues.  
This problems highly impaired the time security margin we had. If you look at the [agenda](https://github.com/balglave/FishMap/wiki/Agenda), you will see that finishing the general transformation as proper R functions will require **6 days** if we do not face newer problems, over the **9 days** remaining (which should include meetings as well).  

Hence, we suggest to continue function transformation, make sure that the CI works on Linux only, so that you have a good basis to continue development.  
At least, there will be a general test that assures the full workflow is tested on the final outputs.  
Intermediate steps will be divided and tested block by block, in a second time. If we cannot finish this small steps transformation, at least, you will have everything set up to allow you to continue in a safe environment.

## Weekly update

Please have a look at the weekly update, that you can also find there: https://github.com/balglave/FishMap/wiki/Weekly  
Note that we did not close some "Validation" and "Blocked" issues as they are treated by Juliette but not Baptiste. 

:white_check_mark: Realised and validated

- ETQ client, j'ai compris le fonctionnement de la validation des tickets: [issue 5 (closed)](https://github.com/balglave/FishMap/issues/5) - Not assigned
- As client, I'd like to follow the steps of development: [issue 2 (closed)](https://github.com/balglave/FishMap/issues/2) - @balglave
- Bienvenue sur le suivi de projet GitHub: [issue 4 (closed)](https://github.com/balglave/FishMap/issues/4) - @balglave
- As LeadDev, I'd like the project with a R package structure: [issue 1 (closed)](https://github.com/balglave/FishMap/issues/1) - @balglave
- [dev] Checklist mise en place: [issue 6 (closed)](https://github.com/balglave/FishMap/issues/6) - Not assigned
- [feat] As dev, I'd like to be sure that original scripts work: [issue 7 (closed)](https://github.com/balglave/FishMap/issues/7) - @balglave
- [test] As dev, I'd like my test to run on a toy dataset in a reasonable time frame : [issue 10 (closed)](https://github.com/balglave/FishMap/issues/10) - @balglave
- [bug] As user, I'd like the spatial data preparation to work properly: [issue 22 (closed)](https://github.com/balglave/FishMap/issues/22) - Not assigned


:stop_sign: Blocked

- As dev, I'd like to know if the outputs of the model are the same between our machine and the client's machine: [issue 15](https://github.com/balglave/FishMap/issues/15) - @balglave
- [bug] As user, I'd like to be able to use the last version of spatial packages: [issue 12](https://github.com/balglave/FishMap/issues/12) - Not assigned
- [ci] As dev, I'd like {FishMap} to run on Windows and MacOS installations: [issue 24](https://github.com/balglave/FishMap/issues/24) - @statnmap
- As dev, we would like Cervan to be added as contributor of the project: [issue 25](https://github.com/balglave/FishMap/issues/25) - Not assigned


:thumbsup: Realised and to validate

- [feat] As dev, I'd like to easily and safely export outputs of the original scripts out of the project dir: [issue 9](https://github.com/balglave/FishMap/issues/9) - @balglave
- [feat] As user, I'd like to have a scheme of the use of the package: [issue 20](https://github.com/balglave/FishMap/issues/20) - @balglave
- [feat] As user, I'd like the 'main.R' file to be presented as a vignette of the package: [issue 18](https://github.com/balglave/FishMap/issues/18) - @dagousket


:spiral_notepad: In progress

- [feat] As client, I'd like part 1 of the flat_main to be a documented and tested function: [issue 19](https://github.com/balglave/FishMap/issues/19) - @dagousket


:seedling: New issues opened

- As dev, we would like Cervan to be added as contributor of the project: [issue 25](https://github.com/balglave/FishMap/issues/25) - Not assigned
- [ci] As dev, I'd like {FishMap} to run on Windows and MacOS installations: [issue 24](https://github.com/balglave/FishMap/issues/24) - @statnmap
- [bug] As user, I'd like the spatial data preparation to work properly: [issue 22 (closed)](https://github.com/balglave/FishMap/issues/22) - Not assigned
- [feat] As user, I'd like to have a scheme of the use of the package: [issue 20](https://github.com/balglave/FishMap/issues/20) - @balglave
- [feat] As client, I'd like part 1 of the flat_main to be a documented and tested function: [issue 19](https://github.com/balglave/FishMap/issues/19) - @dagousket
- [feat] As user, I'd like the 'main.R' file to be presented as a vignette of the package: [issue 18](https://github.com/balglave/FishMap/issues/18) - @dagousket
- As dev, I'd like to know if the outputs of the model are the same between our machine and the client's machine: [issue 15](https://github.com/balglave/FishMap/issues/15) - @balglave
- [bug] As user, I'd like to be able to use the last version of spatial packages: [issue 12](https://github.com/balglave/FishMap/issues/12) - Not assigned
- [test] As dev, I'd like my test to run on a toy dataset in a reasonable time frame : [issue 10 (closed)](https://github.com/balglave/FishMap/issues/10) - @balglave
- [feat] As dev, I'd like to easily and safely export outputs of the original scripts out of the project dir: [issue 9](https://github.com/balglave/FishMap/issues/9) - @balglave
- [feat] As dev, I'd like to be sure that original scripts work: [issue 7 (closed)](https://github.com/balglave/FishMap/issues/7) - @balglave

# 2023-02-24

:stop_sign: Blocked

- As LeadDev, I'd like the project with a R package structure: [issue 1](https://github.com/balglave/FishMap/issues/1) - Not assigned
- Bienvenue sur le suivi de projet GitHub: [issue 4](https://github.com/balglave/FishMap/issues/4) - Not assigned

:thumbsup: Realised and to validate

- As client, I'd like to follow the steps of development: [issue 2](https://github.com/balglave/FishMap/issues/2) - @statnmap
- ETQ client, j'ai compris le fonctionnement de la validation des tickets: [issue 5](https://github.com/balglave/FishMap/issues/5) - Not assigned

:spiral_notepad: In progress

- [dev] Checklist mise en place: [issue 6](https://github.com/balglave/FishMap/issues/6) - Not assigned


:seedling: New issues opened

- [dev] Checklist mise en place: [issue 6](https://github.com/balglave/FishMap/issues/6) - Not assigned
- ETQ client, j'ai compris le fonctionnement de la validation des tickets: [issue 5](https://github.com/balglave/FishMap/issues/5) - Not assigned
- Bienvenue sur le suivi de projet GitHub: [issue 4](https://github.com/balglave/FishMap/issues/4) - Not assigned
- As client, I'd like to follow the steps of development: [issue 2](https://github.com/balglave/FishMap/issues/2) - @statnmap
- As LeadDev, I'd like the project with a R package structure: [issue 1](https://github.com/balglave/FishMap/issues/1) - Not assigned


