# DATABASE

## Objetivo

Este documento descreve a estrutura do banco de dados do Formatta, seus relacionamentos e as decisões de modelagem.

O modelo abaixo cobre apenas o MVP definido no [`SCOPE.md`](SCOPE.md). Novas tabelas serão adicionadas conforme as funcionalidades futuras forem implementadas.

## Padrões de nomenclatura

- Código, banco de dados, classes e variáveis em **inglês**; interface e documentação em **português**;
- Tabelas no plural e em `snake_case` (ex.: `documents`, `document_types`);
- Colunas em `snake_case` (ex.: `original_path`);
- Chave primária sempre `id`;
- Chaves estrangeiras no formato `<tabela_no_singular>_id` (ex.: `user_id`);
- Datas de criação e atualização em `created_at` e `updated_at` (padrão do Laravel);
- Models no singular e em `PascalCase` (ex.: `Document`, `DocumentType`).

## Diagrama de relacionamentos

```mermaid
erDiagram
    users ||--o{ documents : "possui"
    document_types ||--o{ documents : "classifica"

    users {
        bigint id PK
        string name
        string email UK
        string password
        string remember_token
        timestamp created_at
        timestamp updated_at
    }

    document_types {
        bigint id PK
        string name
        string slug UK
        text description
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    documents {
        bigint id PK
        bigint user_id FK
        bigint document_type_id FK
        string title
        string source
        string original_filename
        string original_path
        string formatted_path
        string status
        text error_message
        timestamp processed_at
        timestamp created_at
        timestamp updated_at
    }
```

## Tabelas

### users

Usuários da plataforma. Criada pelo Laravel (migration padrão), com cadastro e login por e-mail e senha.

| Coluna | Tipo | Observações |
| --- | --- | --- |
| id | bigint | Chave primária |
| name | string | Nome do usuário |
| email | string | Único |
| password | string | Armazenada com hash (nunca em texto puro) |
| remember_token | string | Usado pelo Laravel na opção "lembrar de mim" |
| created_at / updated_at | timestamp | Padrão do Laravel |

### document_types

Tipos de modelo acadêmico ABNT disponíveis para geração (ex.: TCC, artigo, relatório).

| Coluna | Tipo | Observações |
| --- | --- | --- |
| id | bigint | Chave primária |
| name | string | Nome exibido ao usuário |
| slug | string | Único; identificador usado no código |
| description | text | Opcional |
| is_active | boolean | Permite desativar um tipo sem apagá-lo |
| created_at / updated_at | timestamp | Padrão do Laravel |

### documents

Um registro por documento do usuário. Também funciona como o **histórico de documentos processados**, portanto não existe uma tabela separada para isso.

| Coluna | Tipo | Observações |
| --- | --- | --- |
| id | bigint | Chave primária |
| user_id | bigint | FK para `users.id` |
| document_type_id | bigint | FK para `document_types.id`; opcional (documentos enviados por upload podem não ter tipo) |
| title | string | Título exibido no histórico |
| source | string | Origem do documento: `generated` (modelo gerado pelo sistema) ou `uploaded` (enviado pelo usuário) |
| original_filename | string | Nome do arquivo enviado; vazio em documentos gerados |
| original_path | string | Caminho do arquivo original enviado; vazio em documentos gerados |
| formatted_path | string | Caminho do arquivo final (formatado ou gerado) |
| status | string | `pending`, `processing`, `completed` ou `failed` |
| error_message | text | Motivo da falha, quando `status` for `failed` |
| processed_at | timestamp | Quando o processamento terminou |
| created_at / updated_at | timestamp | Padrão do Laravel |

**Índice sugerido:** (`user_id`, `created_at`), para listar rapidamente o histórico de cada usuário.

## Regras e decisões de modelagem

- **Isolamento de dados:** cada usuário acessa apenas os próprios documentos. Toda consulta de documentos deve filtrar por `user_id` (por exemplo, via policy do Laravel);
- **Original intacto:** o arquivo original enviado nunca é alterado. O resultado do processamento é sempre salvo em um novo arquivo (`formatted_path`);
- **Arquivos fora do banco:** o banco guarda apenas os caminhos. Os arquivos ficam no storage do Laravel;
- **Status como texto:** `source` e `status` são colunas `string` (e não `enum` nativo do PostgreSQL), com os valores controlados por enum no PHP. Isso facilita futuras alterações via migrations;
- **Exclusão de usuário:** ao remover um usuário, seus documentos devem ser removidos junto (`cascade`);
- **Retenção de arquivos:** a política de armazenamento e descarte dos arquivos (LGPD) será definida na Sprint 5, antes da implementação do upload. Se necessário, o modelo será ajustado nessa etapa.

## Fora do modelo atual

Ficam para sprints futuras: recuperação de senha, perfil do usuário, relatórios de conformidade, planos e pagamentos, modelos específicos por universidade.