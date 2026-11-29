# DECISIONS

Este documento registra as principais decisões técnicas e arquiteturais tomadas durante o desenvolvimento do Formatta, bem como suas respectivas justificativas.

## 15-06-2026

### Estrutura inicial do projeto

Foi decidido iniciar o projeto com documentação desde o primeiro dia para facilitar sua organização, manutenção e evolução ao longo do desenvolvimento.

### Escolha da stack

Após análise dos objetivos do projeto, foi definida inicialmente a seguinte stack:

- PHP
- Laravel
- PostgreSQL
- HTML5
- CSS3
- JavaScript

#### Motivos

- Boa organização da estrutura do projeto;
- Facilidade de manutenção;
- Escalabilidade;
- Alinhamento com os conhecimentos atuais do desenvolvedor;
- Grande comunidade e ampla documentação.

Essas tecnologias foram escolhidas visando criar uma base sólida para o desenvolvimento e permitir a evolução futura do Formatta.

## 25-11-2026

### SCOPE.md como referência do MVP

O `SCOPE.md` passa a ser a fonte de verdade para o escopo do MVP. O `README.md` e o `PRODUCT.md` foram atualizados para incluir o upload de `.docx` e o download do documento formatado, que já constavam no escopo.

**Motivo:** evitar divergência entre documentos sobre o que faz parte da primeira versão.

### Prova de conceito de formatação antecipada para a Sprint 1

A formatação automática de `.docx` é o núcleo do produto e o maior risco técnico do projeto. Por isso, uma prova de conceito (abrir um `.docx`, aplicar margens, fonte e espaçamento e salvar um novo arquivo) foi movida para a Sprint 1, logo após a criação do projeto Laravel.

**Motivo:** validar cedo a viabilidade técnica e a escolha da biblioteca, antes de investir em autenticação, dashboard e gerador de modelos. O resultado da prova de conceito será registrado neste documento.

### Segurança e testes como critério de pronto

Validação de entradas, manutenção das proteções padrão do Laravel e testes passam a ser requisitos de cada funcionalidade, e não apenas tema da última sprint. A Sprint 10 passa a ser uma revisão final.

**Motivo:** corrigir falhas de segurança e falta de testes no final é mais caro do que construí-los junto com cada funcionalidade.

### Recuperação de senha e perfil do usuário fora do MVP

Esses itens saíram da Sprint 2 e foram para o backlog pós-MVP.

**Motivo:** não são necessários para validar a ideia central do produto, e a Sprint 2 fica focada em cadastro, login, logout e proteção de rotas.

### Regras ABNT documentadas em arquivo próprio

Será criado o `ABNT_RULES.md`, com cada regra que o sistema aplicará e o valor esperado (margens, fonte, espaçamento, recuos, paginação etc.), começando na Sprint 1.

**Motivo:** o documento serve como especificação do código de formatação e base dos testes.

### Privacidade dos arquivos enviados

A política de armazenamento e descarte dos documentos enviados pelos usuários (onde ficam, por quanto tempo e como são apagados) será definida antes da implementação do upload, na Sprint 5.

**Motivo:** os documentos podem conter trabalhos inéditos, e o tratamento deles precisa respeitar a LGPD.

## 25-11-2026 (modelagem)

### Nomenclatura em inglês

Tabelas, colunas, classes e variáveis serão nomeadas em inglês. A interface e a documentação permanecem em português.

**Motivo:** consistência com as convenções do Laravel e do Eloquent, evitando mistura de idiomas no código.

### Histórico dentro da tabela `documents`

O histórico de documentos processados será a própria tabela `documents`, sem tabela separada.

**Motivo:** no MVP, cada documento já representa uma entrada de histórico, e isso evita duplicação de dados.

### Valores controlados por enum no PHP, não no banco

As colunas `source` e `status` serão `string` no PostgreSQL, com os valores validados por enum no PHP.

**Motivo:** alterar um enum nativo do PostgreSQL em migrations é mais trabalhoso do que alterar valores controlados pela aplicação.

## 26-11-2026 (arquitetura e identidade visual)

### Arquitetura

O Formatta seguirá o padrão MVC do Laravel, com as seguintes diretrizes:

- Telas em Blade, com JavaScript puro onde houver interação (sem SPA);
- Controllers enxutos; validação em Form Requests;
- Regras de acesso em Policies (cada usuário acessa apenas os próprios documentos);
- Lógica de negócio em Services (`app/Services`); a formatação ABNT ficará isolada em um serviço próprio, atrás de uma interface, para permitir a troca da biblioteca de `.docx`;
- Enums do PHP para `source` e `status`;
- Arquivos no storage privado do Laravel, com download protegido por rota que confere o dono do documento;
- Processamento síncrono no MVP; filas (Jobs) só se a formatação ficar lenta;
- Testes automatizados como parte dos critérios de pronto.

**Motivo:** aproveitar as convenções do framework, manter o código organizado e permitir a evolução do projeto sem retrabalho.

### Identidade visual

Foi definida a identidade visual inicial, descrita em `BRAND.md`:

- Símbolo "antes e depois": duas linhas, uma ondulada (documento bagunçado) e outra reta (documento formatado);
- Nome "formatta" em minúsculas, fonte Sora, com o "tt" em azul;
- Azul Formatta (`#2457D6`) como cor principal e azul profundo (`#12264F`) como apoio;
- Interface em Inter.

**Motivo:** o símbolo conta a história do produto (da bagunça à organização) e se diferencia de ícones que usam caixas azuis com letras.

## 29-11-2026 (ambiente de desenvolvimento)

### PHP completo em vez do PHP mínimo do `php.new`

O PHP instalado pelo comando `php.new` (indicado na documentação do Laravel) é uma versão mínima, que não traz o driver `pdo_pgsql`. Por isso, foi instalada a versão oficial completa do PHP para Windows, com as extensões necessárias ativadas.

**Motivo:** o Laravel não consegue se conectar ao PostgreSQL sem o driver `pdo_pgsql`, e o `php.new` assume o SQLite como banco.

### Laravel sem starter kit e com front-end em Blade

O projeto foi criado sem *starter kit*, e o front-end usa Blade.

**Motivo:** seguir a arquitetura definida (telas em Blade, sem SPA) e construir a autenticação manualmente na Sprint 2, para compreender seu funcionamento.

### Node.js atualizado

As ferramentas de front-end do Laravel exigem Node.js 20 ou superior, então a versão 18 foi substituída por uma versão LTS mais recente.

### Arquivos de instruções para IA

Os arquivos `CLAUDE.md` e `AGENTS.md`, gerados pelo instalador do Laravel (Laravel Boost), foram removidos.

**Motivo:** contêm instruções para assistentes de IA que rodam comandos automaticamente, e poderiam reinstalar o PHP mínimo, desfazendo a correção do `pdo_pgsql`. Podem ser recriados no futuro, com conteúdo próprio do projeto.