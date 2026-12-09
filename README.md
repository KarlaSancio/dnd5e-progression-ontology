# Ontologia de Referência da Progressão de Personagens em D&D 5e

Modelo conceitual em OntoUML, especificado na DSL Tonto e fundamentado na *Unified Foundational Ontology* (UFO). Trabalho desenvolvido para a disciplina de Ontologias e Grafos de Conhecimento na Universidade Federal do Espírito Santo (UFES).

## Materiais

* [Apresentação do Projeto (Google Slides)](https://docs.google.com/presentation/d/1NcQMgNxMgdCYbKAWyoyY838nSnQ_G7F2/edit?slide=id.p1#slide=id.p1)

## Escopo do Modelo

A ontologia representa as entidades, os relatores e os eventos da progressão de personagens no sistema *Dungeons & Dragons 5th Edition* (D&D 5e):

* **Agência:** representação de pessoas e dos papéis de Jogador e Mestre.
* **Progressão e Multiclasse:** acúmulo de XP, níveis, classes, espécies e subclasses.
* **Regras e Habilidades:** concessão de características, escolha de talentos e aprendizado de magias.
* **Inventário e Recursos:** posse de equipamentos, moedas, proficiências e contadores de recursos.
* **Eventos e Descansos:** registro de eventos de progresso, subidas de nível, Descanso Curto e Descanso Longo.

## Estrutura do Repositório

* `dnd5e_progression.tonto`: especificação consolidada da ontologia.
* `modulo1_agencia.tonto`: Módulo 1 — Agência, Espécie e Multiclasse.
* `modulo2_regras.tonto`: Módulo 2 — Regras, Habilidades e Magias.
* `modulo3_inventario.tonto`: Módulo 3 — Inventário e Recursos.
* `modulo4_eventos.tonto`: Módulo 4 — Eventos e Descansos.

## Ferramentas e Tecnologias

* **Fundamentação e Linguagem:** UFO e OntoUML
* **Especificação:** Tonto DSL (Visual Studio Code)
* **Validação e Diagramação:** Graphviz, PlantUML e yEd
* **Documentação:** LaTeX (classe `ceurart`)

## Autoria

* Karla Sancio
* Gianluca Mantovaneli
