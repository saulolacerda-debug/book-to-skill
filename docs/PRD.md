# PRD — Referência externa: Book-to-Skill

- **Status:** proposta para aprovação
- **Repositório:** `book-to-skill`
- **Atualizado em:** 2026-08-10

## Problema

Ferramenta externa para converter fontes em skills de agentes.

## Objetivo

Avaliar e usar como referência para criação de skills internas a partir de materiais autorizados.

## Escopo da primeira versão

- processamento de fontes permitidas
- geração e validação de skills
- registro de origem/licença.

## Fora do escopo

- não processa conteúdo sem direito de uso e não é produto proprietário BPO27.

## Requisitos de governança

- Todo requisito material, fonte de dados e integração deve ter responsável e trilha de decisão.
- Segredos, credenciais e dados reais de clientes ou pessoas não podem entrar no Git.
- Mudanças automatizadas devem ter limites de permissão, logs e revisão humana proporcional ao risco.
- APIs, contratos e regras relevantes precisam de versão e testes de regressão.

## Critérios de aceitação

- fonte e licença registradas
- skill gerada passa por revisão humana.

## Métricas de sucesso

- adoção e utilização do fluxo principal;
- taxa de execução concluída sem erro;
- tempo de tratamento/retrabalho evitado;
- eventos, decisões e evidências rastreáveis.

## Dependências e riscos

Dependências específicas devem ser registradas em ADRs/decisões técnicas. Riscos comuns: alteração de fontes ou integrações, dados incorretos, acesso indevido, regressão e expansão de escopo. Mitigar com versionamento, testes, menor privilégio, evidência e revisão humana.
