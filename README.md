# GenesysOps — gestão operacional do Genesys Cloud (vitrine)

Aplicativo desktop para Windows que reúne, em um só lugar, as tarefas de operação e planejamento de um contact center sobre o Genesys Cloud: acompanhamento em tempo real, edição em massa de agentes, filas, skills e equipes, programação WFM e relatórios.

> O código-fonte é privado, porque a ferramenta foi desenvolvida para uma operação real. Este repositório mostra o que o projeto faz e como foi construído, sem dados reais.

## O que faz

- Aderência WFM em tempo real
- Editor de agente: perfil, skills, filas, grupos, equipe e programação WFM
- Operações em massa: perfis, equipes, skills, filas, certificados, férias e cadastro de pessoas
- **Observador**: regras "gatilho → ação" que rodam em segundo plano (por exemplo, SLA ou espera alta reforça a fila com agentes ociosos)
- Agendador de tarefas
- Histórico de alterações com reversão
- Relatório de ABS, painel de backoffice, auditoria e notificações por WhatsApp

## Decisões de engenharia

- **Núcleo independente de interface** (`nucleo/`): regras, agendador, token e dados não importam Tk nem Qt, e um teste automatizado impede a regressão.
- **Migração de Tkinter para PySide6 por etapas**: primeiro se extrai a lógica pura, depois se refaz a tela.
- **Persistência**: de arquivos JSON para SQLite, com fachada única, backup diário e uma CLI de manutenção.
- **Desempenho**: leituras em paralelo e cache em SQLite. A carga de um dia com 9 filas caiu de 13,5 s para 5,2 s (cache quente).
- **Limites da API**: paginação, tratamento do erro 429, envio em lotes e tokens com renovação automática.
- **Segurança operacional**: modo simulação antes de gravar e reversão das alterações.
- **Conhecimento registrado**: documentação local de 3.100 endpoints da API e um diário das descobertas práticas (limites, formatos, armadilhas).
- **Qualidade**: mais de 2.000 testes automatizados (pytest) e testes de mutação nos módulos mais recentes.

## Telas do aplicativo (dados fictícios)

Capturas da interface real em PySide6, alimentadas com agentes inventados ("Agente 01", "Agente 02"…) e uma unidade de exemplo. Nada aqui vem de uma operação real.

![Aderência ao vivo: indicadores no topo e a lista de agentes com status, presença e atividade](imagens/tela_aderencia.png)

![Grade de escalas: turnos, pausas e refeições por agente ao longo do dia, com a linha do horário atual](imagens/tela_grade_escalas.png)

![Observador: lista de regras com modo, fase e última leitura, e os detalhes da regra selecionada](imagens/tela_observador.png)

![Agendamentos: tarefas agendadas com horário, próxima execução, alvo e ações](imagens/tela_agendamentos.png)

![Perdas de SLA: SLA por bloco, perdas por motivo e a tabela de cada conversa perdida](imagens/tela_perdas_sla.png)

![Recuperação do dia: o que falta para voltar à meta, agentes exigidos pelo Erlang C e plano sugerido](imagens/tela_recuperacao_sla.png)

## Imagens (dados fictícios)

![Arquitetura em camadas: interface, núcleo, segundo plano, API e SQLite](imagens/arquitetura.png)

![Observador: gatilho, regra e ação, com simulação e reversão](imagens/observador.png)

![Acompanhamento do SLA por bloco de 30 minutos](imagens/sla_exemplo.png)

## Stack

Python · PySide6 · SQLite · API REST · WebSocket · pytest · PyInstaller
