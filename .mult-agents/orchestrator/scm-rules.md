# SCM Rules (Commit, Push e PR)

## Objetivo
Garantir publicação consistente no GitHub com rastreabilidade e segurança.

## Regras obrigatórias
- Não fazer push direto em branch protegida.
- Commit e push somente após gates obrigatórios aprovados.
- Todo commit deve referenciar story e feature relacionadas.
- Mensagem de commit deve ser clara e orientada a mudança.

## Padrão de branch
- feature/story-000X-nome-curto
- fix/story-000X-nome-curto
- chore/story-000X-nome-curto

## Padrão de commit
- feat: <resumo curto>
- fix: <resumo curto>
- docs: <resumo curto>
- chore: <resumo curto>

Exemplo:
- feat: implementar validacao de login (story-0001 feature-0001)

## Checklist antes do push
- Story atualizada.
- Feature atualizada.
- Evidências registradas em artifacts/test-evidence/.
- Revisão e segurança aprovadas.

## Checklist após o push
- PR criado/atualizado.
- Descrição da PR com contexto e evidências.
- Referências para story e feature.
