# Arquitetura Bacuri Agenda

Aplicação Laravel/PHP voltada a agenda, atendimentos, clientes, serviços e rotinas clínicas/financeiras.

```mermaid
flowchart LR
  U[Equipe ou cliente] --> H[Rotas web]
  H --> C[Controllers]
  C --> S[Serviços de agenda e atendimento]
  C --> M[Modelos Eloquent]
  S --> M
  M --> T[Escopo e integridade da empresa]
  T --> B[(MySQL ou MariaDB)]
  C --> V[Views e respostas]
  S --> P[Armazenamento clínico privado]
```

| Caminho | Responsabilidade |
|---|---|
| [routes/web.php](../routes/web.php) | Rotas da interface e fluxos públicos |
| [app/Http/Controllers](../app/Http/Controllers/) | Agenda, autenticação, atendimento e módulos administrativos |
| [Availability](../app/Services/Availability.php) | Disponibilidade de agenda |
| [ClinicalAttachmentStorage](../app/Services/ClinicalAttachmentStorage.php) | Armazenamento de anexos clínicos |
| [TenantIntegrity](../app/Support/TenantIntegrity.php) | Verificações de integridade entre empresas |
| [BelongsToCompany](../app/Models/Concerns/BelongsToCompany.php) | Vínculo/escopo de empresa |
| [database](../database/) | Migrações e estrutura de dados |
| [tests](../tests/) | Suíte PHPUnit |

## Ambiente e qualidade

A instalação nova usa PHP 8.4.1+, Composer e banco MySQL/MariaDB; siga o [README](../README.md) e o instalador apenas em diretório/banco novos. A raiz pública deve ser public/. O ambiente de testes usa SQLite em memória e não acessa o banco real.

```bash
mkdir -p bootstrap/cache storage/framework/{cache/data,sessions,views,testing} storage/logs storage/app/{private,public,clinical-private}
composer install
APP_ENV=testing vendor/bin/phpunit
```

A [execução aprovada](https://github.com/domgaga79/agenda-app/actions/runs/50427362056) registrou 154 testes e 1.247 assertions. A fixture de agendamento externo foi corrigida sem desabilitar TenantIntegrity.

## Limites

A suíte não substitui homologação MySQL/MariaDB, teste de impressão, permissões de anexos, concorrência de agendamentos e verificação em dispositivos reais. Use dados fictícios e mantenha documentos clínicos e credenciais fora do Git. Não execute o script de atualização diretamente sobre produção sem backup e verificação de divergências.
