<img src="https://github.com/G-R-Martins/GiraffeMoor/assets/68667588/6cb7cf51-3c46-4d1a-bfb5-6f6e7675bdbe"  width="40%">

Welcome to the GiraffeMoor wiki!



- [What is GiraffeMoor?](#what-is-giraffeMoor)
- [GiraffeMoor's history](#giraffeMoors-history)
- [Authors](#authors)
- [Disclaimers](#disclaimers)


# What is GiraffeMoor?

**GiraffeMoor** is a preprocessor tool for the FEM platform **Giraffe** (acronym of “Generic Interface Readily Accessible for Finite Elements”), 
started by [Prof. Alfredo Gay Neto](http://sites.poli.usp.br/p/alfredo.gay/#me-section) at the [University of São Paulo](https://www5.usp.br/#english), Brazil. 
The main goal of **GiraffeMoor** is to help the user to generate FEM models of mooring systems with little information and invoke the Giraffe solver. 
**GiraffeMoor** also summarizes the mooring system static configuration, with information like geometrical configuration (whether the lines are catenaries, lazy waves, etc), touchdown point, top tension, stiffness matrix, etc. 

GiraffeMoor does not have the mission of being a completely generic and detailed subsea structures modeler, which would be too ambitious. Structural problems, however, which may include different mooring lines, power cables, and also the floating unit can be sketched in such a way that permits easily including other features and integration with other tools – not only GIRAFFE.

# GiraffeMoor's history

GiraffeMoor implementation was started in 2019 by Prof. Alfredo Gay Neto, at the University of São Paulo, Brazil. The master student Giovanni Aiosa do Amaral contributed with a (inextensible) catenary formulation implementation – which was developed by himself and later expanded to extensible multi-segment catenaries. 
Later Guilherme Rocha Martins joined the group and became the main responsible for the GiraffeMoor. During his development, some features were included like different ways to impose displacement, change constraints, and features to model structures like risers and umbilicals, like multi-segment extensible catenaries.


# Authors


## Alfredo Gay Neto
<img src="http://sites.poli.usp.br/p/alfredo.gay/images/alfredo.jpg" width=200>

Associate Professor at University of São Paulo. Mechanical Engineer at Polytechnic School at the University of São paulo, Doctor of Sciences at the same institution and post-doc with a part-time at Leibniz Universität-Hannover, Germany. Researches computational mechanics models,  with a focus on contact problems.


**Contact:**

- e-mail: alfredo.gay@usp.br
- Research Gate: http://www.researchgate.net/profile/Alfredo_Neto2

***

## Guilherme Rocha Martins
<img src="https://avatars.githubusercontent.com/u/68667588?v=4" width=200>

MSc student at Polytechnic School of University of São Paulo and Bachelor at the same school. Besides the research about modeling and analysis of mooring system of floating offshore wind turbine (FOWT), I've worked as an analyst in Accenture, a global consulting company, and since Jan/23 I have been a trainee at Nitro, a Brazilian chemical industry.


**Contact:**

- e-mail: guilherme.rocha.martins@usp.br
- LinkedIn: https://www.linkedin.com/in/guilherme-r-martins/
- Research Gate: https://www.researchgate.net/profile/Guilherme-Martins-57


<br>

# Disclaimers


## Code usage and warranty

The purpose of this content is purely educational and there is no warranty of any kind.
The goal is to help researchers who want to use a free FEM-based solver (Giraffe) to simulate subsea systems.

The usage responsibility is of each user and programmer entirely. The authors are not in charge of any responsibility or consequence(s) about the usage of this repository content.

Make sure to be compliant with the GiraffeMoor [LICENSE](https://github.com/G-R-Martins/GiraffeMoor/blob/master/LICENSE).

## IDE and OS supported

GiraffeMoor is built and tested only with MSVC (Microsoft Visual Studio) and Windows platform. It is possible - and planned - to expand to Linux and Mac and support other compilers, but this is far from being the current priority.
Pull requests to encompass other platforms and compilers are welcome, the CMake file might facilitate this.

## Coding style

The first scratch of the code was heavily influenced by the C language.
Due to a "more in-depth" contact later with C++ (and a personal preference), the code has been slowly converted to a "modern C++ style", but you might see some style mixing - e.g., raw and smart pointers. 
