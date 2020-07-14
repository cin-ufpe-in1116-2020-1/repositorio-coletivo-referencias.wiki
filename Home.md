Wiki que será usada como repositório coletivo de referências sobre Agentes Inteligentes para turma de 2020.1
# Introdução aos Agentes Inteligentes <!-- omit in toc -->

- [Ferramentas e Plataformas](#ferramentas-e-plataformas)
  - [Google Classroom](#google-classroom)
  - [Slack](#slack)
  - [Google Meet](#google-meet)
  - [GitHub Classroom](#github-classroom)
  - [Jupyter](#jupyter)
  - [Wiki](#wiki)
  - [PubPub](#pubpub)
- [Conteúdo da Disciplina](#conteúdo-da-disciplina)
  - [Introdução: Inteligência Artificial](#introdução-inteligência-artificial)
  - [Arquitetura de Agentes Inteligentes](#arquitetura-de-agentes-inteligentes)
  - [Resolução de Problemas por meio de Busca](#resolução-de-problemas-por-meio-de-busca)
    - [Busca Não-informada](#busca-não-informada)
      - [Busca em Largura](#busca-em-largura)
      - [Busca em Profundidade](#busca-em-profundidade)
      - [Busca de Custo Uniforme](#busca-de-custo-uniforme)
    - [Busca Informada ou Heurística](#busca-informada-ou-heurística)
      - [Busca Gulosa do Melhor Primeiro](#busca-gulosa-do-melhor-primeiro)
      - [Busca A*](#busca-a)
  - [Raciocínio e Representação do Conhecimento](#raciocínio-e-representação-do-conhecimento)
  - [Sistemas Multiagentes](#sistemas-multiagentes)
- [Referências para atividades](#referências-para-atividades)
  - [Escrevendo na Wiki](#escrevendo-na-wiki)
  - [Aprendendo Python](#aprendendo-python)
  - [Aprendendo Git e Github](#aprendendo-git-e-github)
  - [Usando a Wikipedia API](#usando-a-wikipedia-api)
  - [Fazendo o Projeto](#fazendo-o-projeto)
- [Miscelâneas](#miscelâneas)

***

## Ferramentas e Plataformas

### Google Classroom
Código do Classroom: `hf5m6wx`

* [Link da Sala](https://classroom.google.com/u/1/c/NjI2NDE0NTc2OTRa)

### Slack
* [Convite para o Slack da disciplina](https://join.slack.com/t/in1116-iai-2020-1/shared_invite/zt-eisr2cit-DDWel8CmVExawMtLsRhfmw)

### Google Meet

* [Sala do Google Meet](https://meet.google.com/lookup/h5wqhf4fl7?authuser=1&hs=179)

### GitHub Classroom

* [GitHub Organization: CIn-UFPE - Introdução aos Agentes Inteligentes - 2020.1](https://github.com/cin-ufpe-in1116-2020-1)
* [Convite para GitHub Classroom](https://classroom.github.com/classrooms/65828560-cin-ufpe-introducao-aos-agentes-inteligentes-2020-1-classroom-1)
* [Submetendo a resposta usando o Repl.it](https://classroom.github.com/help/student-experience-replit)

### Jupyter

### Wiki

* [GitHub Wiki](https://github.com/cin-ufpe-in1116-2020-1/repositorio-coletivo-referencias/wiki)

### PubPub
* [PubPub da Disciplina](https://cin-ufpe-agentes-inteligentes.pubpub.org/)

## Conteúdo da Disciplina

### Introdução: Inteligência Artificial

* [(Youtube) Filipe Deschamps - Qual a diferença entre Inteligência Artificial, Machine Learning, Data Science, Deep Learning, etc?](https://youtu.be/ccZ2pyr3YDw)
* [(Youtube) UNIVESP Profa. Renata Wassermann - Inteligência Artificial - Introdução à Inteligência Artificial - Visão Geral da área](https://www.youtube.com/watch?v=Bcw5YZA-Avw)
* [(Youtube) Dialogos na USP - Inteligencia Artificial (Bloco 1)](https://www.youtube.com/watch?v=7QCepggAQNs)
* [(Youtube) Dialogos na USP - Inteligencia Artificial (Bloco 2)](https://www.youtube.com/watch?v=v9w5dl_b_Wo)
* [(Youtube) Discovery Brasil - Inteligência Artificial - IBM](https://www.youtube.com/watch?v=W95YlM5-iPk)
* [(Youtube) Nerdologia - Ultron e a revolução da inteligência artificial](https://www.youtube.com/watch?v=CRy2g_-SqKY)
* [(Youtube) Nerdologia - Robôs vão tomar o seu emprego? Automatização do trabalho](https://www.youtube.com/watch?v=OEo14_iw7ho)

### Arquitetura de Agentes Inteligentes

* [(Medium) Rational Agents for Artificial Intelligence](https://hackernoon.com/rational-agents-for-artificial-intelligence-caf94af2cec5)
* [(Youtube) DeepMind - The Role of Multi-Agent Learning in Artificial Intelligence Research](https://www.youtube.com/watch?v=yE62Zwhmzi8)

### Resolução de Problemas por meio de Busca

* [(Youtube) UNIVESP Profa. Renata Wassermann - Inteligência Artificial - Resolução de Problemas através de Busca](https://www.youtube.com/watch?v=42uCagWoVeM&list=PLxI8Can9yAHfY4b6dAzpH5_Z-gz4wM-Jq&index=3)
* [(Site Interativo) AIMA Javascript - Solving Problems by Searching](http://aimacode.github.io/aima-javascript/3-Solving-Problems-By-Searching/)
* [(Site) Ray Toal - Notes on Problem Solving](https://cs.lmu.edu/~ray/notes/problemsolving/)
* [(Youtube) Floor Coverage Lab Test | Roomba® | iRobot®](https://www.youtube.com/watch?v=7FSUtSurqA4) 
* [(Wikipedia) Maze generation algorithm](https://en.wikipedia.org/wiki/Maze_generation_algorithm) 

#### Busca Não-informada

##### Busca em Largura

* [(Site) Breadth-First Search Part 1 - Coding Challenge #68.1 · The Coding Train](https://thecodingtrain.com/CodingChallenges/068.1-bfs-kevin-bacon.html)
* [(Site) Breadth-First Search Part 2 - Coding Challenge #68.2 · The Coding Train](https://thecodingtrain.com/CodingChallenges/068.2-bfs-kevin-bacon.html)
* [(Youtube) MIT OpenCourseWare - 13. Breadth-First Search (BFS)](https://www.youtube.com/watch?v=s-CYnVz-uh4)

##### Busca em Profundidade

* [(Site) MIT OpenCourseWare Lecture 14: Depth-First Search (DFS), Topological Sort](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-006-introduction-to-algorithms-fall-2011/lecture-videos/lecture-14-depth-first-search-dfs-topological-sort/)

##### Busca de Custo Uniforme

#### Busca Informada ou Heurística

* - [ ] Wikipedia dos Patinhos de Borracha

##### Busca Gulosa do Melhor Primeiro

##### Busca A*

* [(Site) Coding Train - A* Pathfinding Algorithm - Part 1](https://thecodingtrain.com/CodingChallenges/051.1-astar.html)
* [(Site) Coding Train - A* Pathfinding Algorithm - Part 2](https://thecodingtrain.com/CodingChallenges/051.2-astar.html)
* [(Site) Coding Train - A* Pathfinding Algorithm - Part 3](https://thecodingtrain.com/CodingChallenges/051.3-astar.html)

### Raciocínio e Representação do Conhecimento

- [ ] Item

### Sistemas Multiagentes

## Referências para atividades

### Escrevendo na Wiki

* [(Site) GitHub: Documenting your project with wikis](https://help.github.com/en/github/building-a-strong-community/documenting-your-project-with-wikis)
* [(Site) Referência para editar a Wiki](https://www.mediawiki.org/wiki/Help:Formatting/pt-br)

### Aprendendo Python

* [(Youtube_Playlist) Curso de Python 3 - Mundo 1: Fundamentos](https://www.youtube.com/playlist?list=PLHz_AreHm4dlKP6QQCekuIPky1CiwmdI6)
* [(Imagem) Python 3 in one pic](https://www.reddit.com/r/Python/comments/gzila7/python_3_in_one_pic/)

### Aprendendo Git e Github

* [(Curso_Udemy) Curso Gratuito de Git e Github para Iniciantes](https://www.udemy.com/course/git-e-github-para-iniciantes/)

### Usando a Wikipedia API

* [(Site) Getting Started with Python's Wikipedia API](https://stackabuse.com/getting-started-with-pythons-wikipedia-api/)
* [(Site) Coding Train - Coding Challenge #75](https://thecodingtrain.com/CodingChallenges/075-wikipedia-api.html) - exemplo em JavaScript
* [(Medium) Wikipedia API for Python](https://towardsdatascience.com/wikipedia-api-for-python-241cfae09f1c)

### Fazendo o Projeto

* [(Site) Projeto do PacMan (em Python 2.70)](http://ai.berkeley.edu/project_overview.html)
* [(Site) Port do Pacman da Berkeley para Python 3](https://github.com/jspacco/pac3man)

## Miscelâneas

* [(Youtube_Playlist) UNIVESP Profa. Renata Wassermann - Curso Engenharia da Computação - Inteligência Artificial](https://www.youtube.com/watch?v=lFIIpCbb6Do&list=PLxI8Can9yAHfY4b6dAzpH5_Z-gz4wM-Jq)
* [(Site) Materiais da disciplina CS188x da Berkeley University](http://ai.berkeley.edu/home.html)
* [Princípios da Educação Online](http://horizontes.sbc.org.br/index.php/2020/05/23/principios-educacao-online/)
* [Yuval Noah Harari, Inteligência Artificial, Educação e Futuro](https://outline.com/wUMtAy)

