# ROADMAP - Formatta

Este documento descreve o planejamento de desenvolvimento do Formatta.

As tarefas poderão ser alteradas, adicionadas ou removidas conforme a evolução do projeto e das necessidades identificadas durante o desenvolvimento.

## Critérios de pronto

Uma funcionalidade só é considerada concluída quando:

- As entradas do usuário são validadas (incluindo tipo e tamanho de arquivos enviados);
- As proteções padrão do Laravel (CSRF, escape de XSS no Blade, Eloquent) foram mantidas;
- Existem testes cobrindo o comportamento principal;
- A alteração foi registrada no `CHANGELOG.md` e, quando houver decisão técnica relevante, no `DECISIONS.md`.

---

## Sprint 0 - Planejamento e Arquitetura

- [x] Definir nome provisório
- [x] Criar repositório Git
- [x] Criar README.md
- [x] Criar ROADMAP.md
- [x] Criar DATABASE.md
- [x] Criar CHANGELOG.md
- [x] Criar DECISIONS.md
- [x] Definir MVP
- [x] Definir stack
- [x] Definir escopo do produto
- [x] Definir arquitetura
- [x] Definir padrões de nomenclatura
- [x] Modelar banco de dados (primeiro modelo cobrindo apenas o MVP)
- [x] Definir identidade visual inicial

## Sprint 1 - Estrutura do Projeto e Prova de Conceito

- [x] Criar projeto Laravel
- [x] Configurar PostgreSQL
- [x] Configurar ambiente de desenvolvimento
- [ ] Criar estrutura inicial do banco de dados
- [ ] Configurar estrutura inicial do projeto
- [ ] Prova de conceito da formatação de `.docx`:
- [ ] Avaliar bibliotecas para leitura e escrita de `.docx` em PHP
- [ ] Abrir um `.docx`, aplicar margens, fonte e espaçamento e salvar um novo arquivo
- [ ] Registrar o resultado e a biblioteca escolhida no `DECISIONS.md`
- [ ] Iniciar o documento de regras ABNT (`ABNT_RULES.md`), listando cada regra e o valor esperado

## Sprint 2 - Autenticação

- Cadastro de usuários
- Login de usuários
- Logout
- Proteção de rotas

## Sprint 3 - Dashboard

- Dashboard principal
- Layout base da aplicação
- Menu de navegação
- Histórico de documentos

## Sprint 4 - Gerador de Modelos ABNT

- Seleção do tipo de documento
- Formulário de preenchimento
- Geração automática do documento
- Download do documento
- Registro no histórico

## Sprint 5 - Formatação Automática

- Definir política de armazenamento e descarte de arquivos enviados (privacidade e LGPD)
- Upload de documento (`.docx`) com validação de tipo e tamanho
- Leitura do arquivo
- Aplicação das regras ABNT (conforme `ABNT_RULES.md`)
- Geração do documento formatado, sem alterar o arquivo original
- Download do documento
- Registro no histórico

> Fim do MVP.

---

## Pós-MVP

### Sprint 6 - Comparador Visual

- Comparação lado a lado
- Destaque das alterações
- Visualização das correções realizadas

### Sprint 7 - Relatório ABNT

- Geração de relatório
- Nota de conformidade
- Identificação de problemas
- Sugestões de melhoria

### Sprint 8 - Recursos Inteligentes

- Análise estrutural
- Análise de referências
- Análise de citações
- Recomendações inteligentes

### Sprint 9 - Plataforma Comercial

- Plano gratuito
- Plano Premium
- Integração com pagamentos
- Área administrativa
- Estatísticas de utilização

### Sprint 10 - Revisão de Segurança e Qualidade

Revisão final, já que validação e testes acompanham cada sprint:

- Revisão de segurança geral
- Controle de permissões
- Tratamento de erros
- Sistema de logs
- Ampliação da cobertura de testes

### Backlog

- Recuperação de senha
- Perfil do usuário