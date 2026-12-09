# Ontologia de Referência da Progressão de Personagens em D&D 5e

Ontologia de referência desenvolvida em OntoUML, especificada na DSL Tonto e fundamentada na *Unified Foundational Ontology* (UFO). Projeto realizado para a disciplina de Ontologias e Grafos de Conhecimento na Universidade Federal do Espírito Santo (UFES).

## Materiais

* [Apresentação do Projeto (Google Slides)](https://docs.google.com/presentation/d/1NcQMgNxMgdCYbKAWyoyY838nSnQ_G7F2/edit?slide=id.p1#slide=id.p1)

Esta ontologia estabelece um vocabulário de referência neutro para representar o ciclo de progressão de personagens, distinguindo entidades endúricas (personagens, classes, itens), entidades peridúricas (eventos de progresso e descansos), tipos rígidos, papéis anti-rígidos e relatores.

## Arquitetura Modular

O modelo organiza-se em quatro módulos interdependentes:

1. **Módulo 1 — Agência, Espécie e Multiclasse (`modulo1_agencia.tonto`):** modela a entidade `Pessoa` (*kind*), os papéis `Jogador` e `Mestre` (*roles*), a entidade `Personagem` (*kind*), a origem biológica (`Especie`), as vocações (`Classe` e `Subclasse`) e os relatores de alocação de níveis (`VinculoClasse`) e seleção de especialização (`EscolhaSubclasse`).
2. **Módulo 2 — Regras, Habilidades e Magias (`modulo2_regras.tonto`):** separa o catálogo de regras do sistema (`RegraConcessaoCaracteristica`, `RegraConcessaoCaracteristicaSubclasse`, `RegraConcessaoCaracteristicaEspecie`) da posse na ficha do personagem (`AquisicaoCaracteristica`, `AprendizadoMagia`, `EscolhaDeProgressao`), abrangendo `Caracteristica`, `Talento` (*subkind*) e `Magia`.
3. **Módulo 3 — Inventário e Recursos (`modulo3_inventario.tonto`):** especifica os tipos de contadores (`Recurso`), capacitações (`Proficiencia`), padrões monetários (`Moeda`) e itens (`Equipamento`), vinculados ao personagem pelos relatores `RecursoDoPersonagem`, `ProficienciaAdquirida` e `PosseEquipamento`.
4. **Módulo 4 — Eventos Peridúricos e Descansos (`modulo4_eventos.tonto`):** representa ocorrências temporais (`EventoProgresso`, `EventoSubidaNivel`, `Descanso`, `DescansoCurto` e `DescansoLongo`) conectadas ao personagem por relações de participação (`vivenciou` e `realizouDescanso`) com restrição `addOnly`, além das associações de restauração de recursos (`restaura` e `restauraCompleto`).

## Estrutura do Repositório

* `dnd5e_progression.tonto`: especificação consolidada da ontologia.
* `modulo1_agencia.tonto`: especificação do Módulo 1 (Agência, Espécie e Multiclasse).
* `modulo2_regras.tonto`: especificação do Módulo 2 (Regras, Habilidades e Magias).
* `modulo3_inventario.tonto`: especificação do Módulo 3 (Inventário e Recursos).
* `modulo4_eventos.tonto`: especificação do Módulo 4 (Eventos Peridúricos e Descansos).

## Fontes e Referências

* Wizards of the Coast. *System Reference Document 5.1 (SRD 5.1) — Dungeons & Dragons 5th Edition*, 2016.
* Guizzardi, Giancarlo. *Ontological Foundations for Structural Conceptual Models*. Tese de Doutorado, University of Twente, 2005.

## Ferramentas e Tecnologias

* **Fundamentação e Linguagem:** UFO e OntoUML
* **Especificação:** Tonto DSL (Visual Studio Code)
* **Diagramação e Grafos:** PlantUML e Graphviz (DOT)
* **Documentação:** LaTeX (classe `ceurart`)

## Autoria

* Karla Sancio
* Gianluca Mantovaneli
