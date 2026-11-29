# CHANGELOG

Este documento registra as principais alterações realizadas no projeto ao longo do seu desenvolvimento.

## v0.1.0 - 29-11-2026

### Adicionado

- Projeto Laravel criado na raiz do repositório (front-end em Blade, sem starter kit);
- Conexão com o PostgreSQL (banco `formatta`) e execução das migrations padrão do Laravel;
- Ambiente de desenvolvimento configurado (PHP, Composer, Node.js e PostgreSQL);
- Decisões do ambiente registradas no DECISIONS.md.

### Removido

- Arquivos `CLAUDE.md` e `AGENTS.md` gerados pelo instalador.

## v0.0.4 - 26-11-2026

### Adicionado

- Identidade visual inicial (`BRAND.md`) e símbolo do logo (`assets/logo-symbol.svg`);
- Decisões de arquitetura e de identidade visual registradas no DECISIONS.md.

### Alterado

- ROADMAP.md: Sprint 0 concluída (itens "Definir arquitetura" e "Definir identidade visual inicial").

## v0.0.3 - 25-11-2026

### Adicionado

- Modelagem inicial do banco de dados no DATABASE.md (tabelas `users`, `document_types` e `documents`);
- Padrões de nomenclatura (código em inglês, interface e documentação em português);
- Novas decisões de modelagem registradas no DECISIONS.md.

### Alterado

- ROADMAP.md: itens "Definir padrões de nomenclatura" e "Modelar banco de dados" concluídos.

## v0.0.2 - 25-11-2026

### Alterado

- README.md e PRODUCT.md: MVP alinhado ao SCOPE.md (inclusão de upload de `.docx` e download do documento formatado);
- ROADMAP.md: reorganizado com critérios de pronto, prova de conceito de formatação na Sprint 1, Sprint 2 enxuta e Sprint 10 como revisão final;
- DECISIONS.md: registro das decisões de revisão da documentação.

### Adicionado

- Critérios de pronto no ROADMAP.md (validação, proteções do Laravel, testes e registro de alterações);
- Prova de conceito da formatação de `.docx` na Sprint 1;
- Previsão do documento de regras ABNT (`ABNT_RULES.md`);
- Etapa de definição da política de armazenamento de arquivos antes do upload (Sprint 5).

### Removido

- Recuperação de senha e perfil do usuário da Sprint 2 (movidos para o backlog pós-MVP).

## v0.0.1

### Adicionado

- Criação do repositório do projeto;
- Estrutura inicial da documentação;
- Definição inicial do MVP;
- Definição inicial da stack de tecnologias.