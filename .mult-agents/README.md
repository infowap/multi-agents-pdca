# Multi-Agents PDCA

Estrutura genérica para um sistema multi-agente de desenvolvimento de software orientado por fluxo PDCA (Plan, Do, Check, Act), pronta para ser versionada no GitHub e reutilizada em qualquer projeto.

## Objetivo

Este projeto organiza papéis, processos, artefatos e critérios de qualidade para conduzir entregas de software com:

- rastreabilidade de ponta a ponta;
- governança técnica e funcional;
- foco em qualidade, segurança e documentação;
- adaptação para qualquer stack tecnológica.

A proposta é simples: o orquestrador central coordena os agentes por fase do PDCA e só encerra a demanda quando todos os gates obrigatórios forem aprovados.

## Para quem é

- Times de produto e engenharia que querem padronizar fluxo de execução.
- Projetos que precisam de autonomia para repetir processo em diferentes repositórios.
- Equipes que desejam reduzir retrabalho com critérios claros de entrada e saída por fase.

## Estrutura de pastas

A raiz operacional é a pasta [.mult-agents](.mult-agents).

Principais blocos:

- [orchestrator](orchestrator): coordenação central, roteamento, escalonamento e quality gates.
- [agents](agents): definição dos papéis especializados.
- [fluxos](fluxos): fluxo PDCA e subprocessos.
- [story](story): histórias de negócio.
- [features](features): detalhamento técnico por story.
- [templates](templates): modelos prontos para padronização.
- [artifacts](artifacts): evidências e entregáveis finais.
- [knowledge](knowledge): base de padrões e diretrizes.

## Como funciona

### 1. PLAN

- PO cria/atualiza a história.
- BA refina requisitos e critérios.
- ARCH define estratégia técnica.
- Saída mínima: story e feature com critérios claros.

### 2. DO

- DEV implementa a solução.
- DEV cria/atualiza testes unitários.
- Feature é atualizada com status e evidências técnicas.

### 3. CHECK

- QA valida critérios de aceite e regressão.
- REVIEW valida código e aderência técnica.
- SEC valida segurança e conformidade.
- Resultado obrigatório: APROVADO ou REPROVADO.

### 4. ACT

Se houver reprovação:

- retorna para refinamento/desenvolvimento;
- registra defeito, causa raiz, correção e evidência;
- inicia novo ciclo PDCA.

Encerramento só ocorre com todos os gates aprovados.

### 5. PUBLISH (GitHub)

- Rafael-GITOPS executa commit e push.
- Rafael-GITOPS cria/atualiza PR.
- Publicação só acontece com gates aprovados.

## Regras de qualidade

Gates obrigatórios:

- história aprovada;
- critérios de aceite definidos;
- código revisado;
- testes aprovados;
- segurança validada;
- documentação atualizada.
- publicação SCM validada (commit/push/PR).

Referência: [orchestrator/quality-gates.md](orchestrator/quality-gates.md)

Regras de publicação: [orchestrator/scm-rules.md](orchestrator/scm-rules.md)

## Uso rápido em um projeto

1. Copie a pasta [.mult-agents](.mult-agents) para a raiz do seu projeto.
2. Descreva para o orquestrador o objetivo da demanda (o que precisa ser resolvido).
3. Os agentes preenchem a história e a feature com base nessa demanda usando [templates/story-template.md](templates/story-template.md) e [templates/feature-template.md](templates/feature-template.md).
4. Execute o ciclo PDCA seguindo [fluxos/fluxo-pdca.md](fluxos/fluxo-pdca.md).
5. Armazene evidências em [artifacts/test-evidence](artifacts/test-evidence) e especificações em [artifacts/specifications](artifacts/specifications).
6. Feche a entrega apenas quando os gates estiverem aprovados.

## Templates explicados de forma simples

Pense assim:

- [templates/story-template.md](templates/story-template.md): descreve o problema de negócio e o que precisa ser entregue.
- [templates/feature-template.md](templates/feature-template.md): descreve como a solução será feita tecnicamente.
- [templates/task-template.md](templates/task-template.md): quebra a feature em tarefas pequenas.
- [templates/bug-template.md](templates/bug-template.md): registra defeitos e correções.
- [templates/review-template.md](templates/review-template.md): registra resultado da revisão técnica.
- [templates/documentation-template.md](templates/documentation-template.md): consolida documentação final da entrega.

Fluxo prático para usar templates:

1. O usuário informa a necessidade de negócio para o orquestrador.
2. O agente PO gera a story em [story](story) usando [templates/story-template.md](templates/story-template.md).
3. O agente ARCH/DEV gera a feature em [features](features) usando [templates/feature-template.md](templates/feature-template.md).
4. Durante o desenvolvimento, os agentes usam [templates/task-template.md](templates/task-template.md) para tarefas técnicas.
5. Se houver falhas, os agentes registram no [templates/bug-template.md](templates/bug-template.md).
6. No CHECK e fechamento, os agentes registram revisão e documentação final com [templates/review-template.md](templates/review-template.md) e [templates/documentation-template.md](templates/documentation-template.md).
7. No PUBLISH, Rafael-GITOPS faz commit/push/PR conforme [orchestrator/scm-rules.md](orchestrator/scm-rules.md).

## Como publicar no GitHub para reuso

### Opção A: Repositório template (recomendado)

1. Publique este conteúdo em um repositório dedicado, por exemplo: multi-agents-pdca.
2. Nas configurações do repositório no GitHub, marque a opção Template repository.
3. Para um novo projeto, use Use this template.
4. O novo repositório já nasce com a estrutura pronta para uso autônomo.

### Opção B: Submódulo Git

1. Mantenha este projeto em um repositório central.
2. Em cada projeto consumidor, adicione como submódulo na pasta .mult-agents.
3. Atualize a versão do submódulo quando houver evolução do framework.

### Opção C: Copiar versão congelada

- Copie a pasta .mult-agents para o projeto consumidor.
- Ideal quando você quer independência total do projeto origem.

## Automação de PR e Quality Gates (GitHub)

Este projeto agora inclui automação pronta para GitHub:

- Template de PR: [.github/PULL_REQUEST_TEMPLATE.md](../.github/PULL_REQUEST_TEMPLATE.md)
- Workflow de validação: [.github/workflows/quality-gates.yml](../.github/workflows/quality-gates.yml)

O que o workflow valida:

1. Estrutura mínima do framework (orchestrator, scm-rules e agente GitOps).
2. Bloqueio de arquivos legados com extensão `.m`.
3. Presença do gate de publicação SCM no quality-gates.
4. Existência do template de Pull Request.
5. Se houver mudança de código da aplicação, exige atualização de pelo menos 1 story e 1 feature.

Como ativar no seu repositório:

1. Faça push dos arquivos para o GitHub.
2. Em Settings > Branches, proteja a branch principal.
3. Em regras de proteção, marque o status check do workflow "Multi-Agents Quality Gates" como obrigatório.
4. Exija Pull Request para merge.

Com isso, merge sem quality gates mínimos deixa de ser possível.

## Uso nas principais IDEs

Este framework funciona em qualquer IDE porque ele depende de arquivos Markdown e processo, não de plugin específico.

Resumo em 1 linha:

- Abra o projeto, descreva a demanda, deixe os agentes preencherem story/feature, implemente código, registre evidências e finalize com os gates aprovados.

### VS Code

1. Abra a pasta raiz do projeto (que contém .mult-agents).
2. Descreva a demanda para o orquestrador em linguagem simples.
3. Os agentes criam e atualizam story/feature automaticamente com base no pedido.
4. Desenvolva normalmente no código.
5. Atualize status e evidências nos arquivos Markdown.

Recomendado no VS Code:

- extensão GitHub Pull Requests and Issues;
- extensões de lint/test da stack em uso;
- tarefas de CI local para validar gates antes do push.

### IntelliJ IDEA

1. Abra o projeto normalmente no IntelliJ.
2. Mantenha a pasta .mult-agents no mesmo repositório.
3. Informe a demanda ao orquestrador para os agentes preencherem story/feature.
4. Salve evidências de testes em artifacts/test-evidence.

Recomendado no IntelliJ:

- configuração de Run Configurations para testes e validações;
- inspections ativas para reforçar qualidade;
- integração com GitHub para revisar PR e checklist de gates.

### Android Studio

Como Android Studio é baseado em IntelliJ, o uso é o mesmo:

1. Abra o projeto Android normalmente.
2. Mantenha .mult-agents na raiz do repositório.
3. Use story/feature para planejar e rastrear cada entrega.
4. Registre evidências de testes instrumentados e unitários em artifacts/test-evidence.

### Outras IDEs (Visual Studio, Eclipse, Fleet, etc.)

- O requisito mínimo é abrir e versionar a pasta .mult-agents no mesmo repositório.
- O processo PDCA continua igual, independentemente da IDE.
- A IDE entra como ferramenta de execução técnica; a governança fica nos arquivos do framework.

## Uso com assistentes de IA (Copilot, Codex, Gemini, Claude e outros)

O framework também é independente de provedor de IA. A regra é simples: sempre dar contexto antes de pedir código.

Passo a passo curto:

1. Abra a story e a feature que serão trabalhadas.
2. Se story/feature ainda não existirem, peça ao orquestrador para os agentes criarem esses arquivos.
3. Peça para a IA implementar apenas o que está no escopo.
4. Peça para atualizar evidências e documentação junto com o código.
5. Se algo falhar, peça para registrar REPROVADO e criar plano de correção (ACT).

### Regra prática

Sempre pedir para o assistente:

1. Ler story e feature antes de sugerir implementação.
2. Respeitar os gates em orchestrator/quality-gates.md.
3. Atualizar os artefatos (feature, evidências e documentação) junto com o código.
4. Declarar APROVADO ou REPROVADO na fase CHECK com justificativa.

### Prompt base (copie e adapte)

Use este prompt com qualquer assistente:

"Você está executando o framework .mult-agents deste repositório. Leia story e feature relacionadas, implemente somente o escopo definido, respeite os quality gates, registre evidências de teste e atualize a documentação da entrega. Se algum gate falhar, registre REPROVADO e inicie plano de correção no ciclo ACT."

### Boas práticas por assistente (simples)

- Copilot: melhor para escrever e ajustar código rapidamente.
- Codex: melhor para executar tarefas técnicas com começo, meio e fim.
- Gemini: melhor para refinar requisitos e critérios de aceite.
- Claude: melhor para revisão técnica e análise arquitetural.

Não existe bloqueio de ferramenta: qualquer assistente pode participar, desde que siga os arquivos do orquestrador e do PDCA.

## Modelo de adoção autônoma em novos projetos

1. Copie ou gere o repositório com a pasta .mult-agents.
2. Informe a primeira demanda; os agentes criam story e feature pelos templates.
3. Defina no README do projeto qual assistente de IA será usado em cada fase (PLAN, DO, CHECK, ACT).
4. Configure CI para checar testes e gates mínimos.
5. Exija que toda PR atualize pelo menos story/feature/evidências.

Com isso, você consegue reutilizar a estrutura em VS Code, IntelliJ, Android Studio e qualquer stack, com ou sem IA, mantendo o mesmo padrão operacional.

## Convenções recomendadas

- Story: story-0001.md, story-0002.md...
- Feature: feature-0001-story-0001.md...
- Evidências: nome com data e contexto (ex.: 2026-06-19-login-regressao.md).
- Sempre atualizar status em story e feature por fase.

## Modelo operacional do orquestrador

Referências principais:

- [orchestrator/orchestrator.md](orchestrator/orchestrator.md)
- [orchestrator/directives.md](orchestrator/directives.md)
- [orchestrator/routing-rules.md](orchestrator/routing-rules.md)
- [orchestrator/escalation-rules.md](orchestrator/escalation-rules.md)
- [orchestrator/scm-rules.md](orchestrator/scm-rules.md)

A lógica é:

- interpretar demanda;
- selecionar agentes;
- executar em sequência por fase;
- validar gates;
- publicar no GitHub com regras de SCM;
- repetir ciclo até aprovação total.

## Personalização para qualquer stack

Este framework é intencionalmente agnóstico.

Você pode adaptar para:

- linguagens: Java, Python, Go, .NET, Node.js, Rust, mobile etc.;
- arquitetura: monolito, microsserviços, serverless, orientada a eventos;
- bancos: SQL, NoSQL, híbrido;
- práticas: TDD, BDD, trunk-based, GitFlow.

Recomendação: ajuste apenas conteúdo de regras e templates, sem quebrar a espinha dorsal do PDCA.

## Checklist de início

- [ ] Story criada
- [ ] Feature vinculada à story
- [ ] Critérios de aceite definidos
- [ ] Arquitetura definida
- [ ] Plano de testes definido
- [ ] Plano de segurança definido
- [ ] Estratégia de evidência definida

## Checklist de encerramento

- [ ] Critérios de aceite atendidos
- [ ] Testes aprovados
- [ ] Revisão técnica aprovada
- [ ] Segurança aprovada
- [ ] Arquitetura respeitada
- [ ] Documentação atualizada
- [ ] Evidências arquivadas

## Roadmap sugerido para evolução do framework

- Versionamento semântico do framework (v1.0.0, v1.1.0...).
- Changelog com mudanças de templates e regras.
- Exemplos de stories/features por tipo de projeto.
- Guia de integração com CI/CD para validação automática de gates.

## Licença

Defina uma licença no repositório GitHub para permitir reuso em outros projetos. Sugestão comum para adoção ampla: MIT.
