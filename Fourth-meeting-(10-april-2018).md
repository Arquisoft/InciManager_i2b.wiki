# Extracting duplicate code
Alejandro, who previously worked on the InciDashboard project alongside the other team, noticed that a lot of their code (like entities) also appeared in InciManager. As we know, repeating code is a recipe for disaster, and not maintainable at all. 

![Duplicate code](https://memegenerator.net/img/instances/54140343/duplicate-code-duplicate-code-everywhere.jpg)

It was decided that the code common to both modules will be extracted to a different github repository, and each module will import it as a Maven dependency. The teacher was noticed and he agreed so the new repository was created. 

Sergio from the InciDashboard team will be working on this