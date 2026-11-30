# LinkAtletas

Plataforma web e mobile que conecta atletas a treinadores e acompanha todo o ciclo do treinamento esportivo: descoberta do profissional, vínculo, prescrição de treinos, execução, feedback, comunicação e cobrança.

Projeto Integrador Interdisciplinar II do curso de Análise e Desenvolvimento de Sistemas da Faculdade de Tecnologia SENAI Félix Guisard, desenvolvido em resposta à demanda SAGA nº 12871 da Ivi-it.

- Aplicação publicada: [link-atletas.vercel.app](https://link-atletas.vercel.app)
- Repositório: [github.com/DaviSouza78/LinkAtletas](https://github.com/DaviSouza78/LinkAtletas)
- Versão: 0.3.0

---

## Sumário

1. [Visão geral](#visão-geral)
2. [Funcionalidades](#funcionalidades)
3. [Arquitetura](#arquitetura)
4. [Tecnologias](#tecnologias)
5. [Estrutura do repositório](#estrutura-do-repositório)
6. [Pré-requisitos](#pré-requisitos)
7. [Instalação e execução local](#instalação-e-execução-local)
8. [Variáveis de ambiente](#variáveis-de-ambiente)
9. [Contas de demonstração](#contas-de-demonstração)
10. [API](#api)
11. [Aplicativo mobile](#aplicativo-mobile)
12. [Testes e qualidade](#testes-e-qualidade)
13. [Implantação](#implantação)
14. [Backup e restauração](#backup-e-restauração)
15. [Segurança e privacidade](#segurança-e-privacidade)
16. [Scripts disponíveis](#scripts-disponíveis)
17. [Documentação complementar](#documentação-complementar)
18. [Limitações conhecidas e evolução](#limitações-conhecidas-e-evolução)
19. [Equipe](#equipe)

---

## Visão geral

O LinkAtletas atende três perfis de usuário:

| Perfil | Responsabilidades principais |
|---|---|
| Atleta | Cria o perfil esportivo, encontra treinadores compatíveis, solicita vínculo, executa treinos, envia feedback e avalia o profissional. |
| Treinador | Comprova o registro profissional (CREF), aceita alunos, publica treinos, acompanha execuções, agenda consultorias e gerencia planos de cobrança. |
| Administrador | Analisa e audita verificações profissionais, modera avaliações, ajusta parâmetros financeiros e acompanha pedidos de privacidade. |

Fluxo principal:

```text
Cadastro e perfil -> Verificação profissional -> Descoberta compatível
-> Solicitação e aceite do vínculo -> Treino publicado -> Execução e feedback
```

Em torno desse fluxo, a plataforma oferece mensagens em tempo real, agenda de consultorias, notificações, avaliações, arquivos privados, financeiro e gestão de consentimentos.

---

## Funcionalidades

### Conta e perfil
- Cadastro e login de atletas e treinadores, com sessão por cookie HttpOnly (web) ou token opaco (mobile).
- Recuperação e redefinição de senha por e-mail, com token de uso único válido por 30 minutos.
- Perfil esportivo com modalidade, objetivos, localização e preferências de atendimento.
- Mais de 30 modalidades suportadas, cada uma com catálogo próprio de métricas (duração, distância e outras).

### Verificação profissional
- Cadastro de treinador condicionado à consulta do nome completo e do CREF/UF na listagem pública do CONFEF.
- Envio de comprovante e análise manual pelo administrador, com justificativa, prazo de validade, suspensão e trilha de auditoria.

### Descoberta e vínculo
- Busca de treinadores aprovados por modalidade, texto, faixa de preço e modalidade de atendimento (presencial ou online).
- Pontuação de compatibilidade com os motivos que compõem a nota.
- Mapa de treinadores (MapLibre).
- Ciclo de vínculo com solicitação, aceite ou recusa, cancelamento justificado e respeito à vigência financeira.

### Treinos
- Criação de fichas com blocos de exercícios pelo treinador.
- Registro de execução pelo atleta: blocos concluídos, percepção de esforço, observações e métricas validadas por modalidade.
- Painéis com indicadores e gráficos para atleta e treinador.

### Comunicação
- Chat por vínculo via WebSocket, com anexos, paginação por cursor e confirmação de leitura.
- Central de notificações.
- Agenda de consultorias com controle de conflitos e integração opcional com Google Agenda/Meet (OAuth do próprio treinador).

### Avaliações
- Avaliação de 1 a 5 com comentário, restrita a vínculos ativos, com resposta do treinador.
- Denúncia de avaliações e moderação pelo administrador com histórico.

### Arquivos privados
- Upload de imagens (JPEG, PNG, WebP), PDF e vídeos (MP4, WebM) vinculados a um recurso específico.
- Envio em partes para arquivos acima de 3 MiB, com sessões de upload que expiram em uma hora.
- Armazenamento cifrado com AES em bucket S3 privado; download em stream com suporte a `Range`.
- Validação de assinatura binária, MIME e extensão.

### Financeiro
- Modo acadêmico (`BILLING_MODE=academic`), sem nenhuma cobrança real.
- Modo Asaas (`BILLING_MODE=asaas`): planos do treinador, checkout hospedado, carteiras para divisão de valores (split), webhook autenticado e conciliação.
- Comissão da plataforma e período de carência configuráveis pelo administrador.

### Privacidade (LGPD)
- Política de privacidade versionada e consentimentos por finalidade (performance, saúde, comunicações), com histórico e revogação.
- Dados de saúde cifrados e gravados somente mediante consentimento.
- Exportação dos dados do titular em JSON.
- Encerramento de conta com reautenticação, eliminação ou anonimização e invalidação de sessões.

---

## Arquitetura

```text
                 +---------------------------+
                 |   Web (React 19 + Vite)   |
                 +-------------+-------------+
                               |  HTTPS / mesma origem /api
 +---------------------+       |       +--------------------------+
 | Mobile (Expo / RN)  +-------+------>|  API Fastify (Node 24)   |
 | Bearer + SecureStore|  REST / WS    |  TypeScript + Zod        |
 +---------------------+               +----+-------+-------+-----+
                                            |       |       |
                              +-------------+  +----+---+  +-+-------------+
                              | PostgreSQL 17 | | S3     |  | SMTP          |
                              | (ou PGlite)   | | privado|  | (Mailpit/Brevo)|
                              +---------------+ +--------+  +---------------+
                                            |
                              Integrações externas opcionais:
                              Asaas, Google Agenda/Meet, consulta CONFEF
```

- A interface web e a API são servidas pelo mesmo domínio; o frontend consome `/api` na mesma origem.
- O aplicativo mobile usa a mesma API, sem backend próprio.
- Contratos de dados compartilhados entre web, API e mobile ficam em `shared/`.
- Tarefas periódicas, como a limpeza de sessões de upload expiradas e o envio da fila de e-mails, rodam pelo processo de jobs (`pnpm jobs`). Na Vercel, são disparadas pela rota interna `/api/internal/jobs`, protegida por `CRON_SECRET`, com trava no PostgreSQL para evitar execução concorrente.
- O esquema do banco é versionado por migrations SQL cumulativas em `server/db/migrations`.

---

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend web | React 19, React Router 7, Vite 8, Motion, MapLibre GL, Hugeicons, Lucide |
| Backend | Node.js 24, TypeScript 5.9, Fastify 5, Zod 4, WebSocket, Swagger/OpenAPI |
| Banco de dados | PostgreSQL 17 (produção e desenvolvimento) ou PGlite (desenvolvimento leve) |
| Armazenamento | S3 compatível: SeaweedFS (local), Tigris (nuvem) |
| E-mail | Nodemailer com Mailpit (local) ou Brevo (nuvem) |
| Mobile | React Native com Expo SDK 57, Hermes, Expo SecureStore |
| Pagamentos | Asaas (checkout hospedado, split, webhooks) |
| Testes | Vitest, Playwright (Chromium, Firefox, WebKit), axe-core |
| Infraestrutura | Docker, Docker Compose, Caddy (TLS), Vercel, GitHub Actions |

---

## Estrutura do repositório

```text
.
├── server/                 API Fastify
│   ├── modules/            Rotas por domínio (auth, profiles, contracts, workouts,
│   │                       matching, media, interactions, billing, verification,
│   │                       cref, map, platform)
│   ├── services/           Integrações externas (Asaas, e-mail)
│   ├── shared/             Criptografia, segurança, validação, erros e OpenAPI
│   ├── db/                 Pool, migrations, seed e criação de administrador
│   ├── app.ts              Montagem da aplicação Fastify
│   ├── index.ts            Ponto de entrada da API
│   └── jobs.ts             Processo de tarefas periódicas
├── src/                    Interface web React
│   ├── pages/              Páginas de atleta, treinador, administrador e públicas
│   ├── components/         Componentes reutilizáveis
│   ├── context/            Contexto de autenticação
│   └── services/           Cliente da API e integrações do navegador
├── shared/                 Contratos TypeScript comuns a web, API e mobile
├── mobile/                 Aplicativo Expo do atleta (manifesto e lockfile próprios)
├── tests/
│   ├── unit/               Testes unitários
│   ├── integration/        Testes de integração com PostgreSQL real
│   └── e2e/                Testes de navegador com Playwright
├── scripts/                Backup, restauração, TLS, carga, OpenAPI e documentação
├── infra/                  Configuração do S3 local e do proxy Caddy
├── docs/                   Requisitos (ERS), API, manuais, diagramas e evidências
├── .github/workflows/      Pipelines de CI (aplicação, documentação e Android)
├── compose.yaml            Serviços locais: PostgreSQL, Mailpit e SeaweedFS
├── compose.production.yaml Pilha de produção local com TLS
├── Dockerfile              Imagem de produção da aplicação
└── vercel.json             Configuração de implantação na Vercel
```

---

## Pré-requisitos

- Node.js 24.x
- pnpm 10.33.2 (`corepack enable` ou `npm install -g pnpm@10.33.2`)
- Docker Desktop em execução (para PostgreSQL, e-mail e S3 locais)
- Google Chrome ou Chromium instalado (usado na consulta de CREF durante o cadastro de treinadores)

Para o aplicativo mobile, consulte também [mobile/README.md](Codigo/mobile/README.md).

---

## Instalação e execução local

```powershell
pnpm install --frozen-lockfile
Copy-Item .env.example .env
docker compose up -d --wait
pnpm db:migrate
pnpm db:seed
pnpm dev:all
```

Os comandos acima instalam as dependências, criam o arquivo de configuração, sobem os serviços locais, aplicam as migrations, carregam os dados de demonstração e iniciam API e interface web juntas.

Endereços disponíveis após a inicialização:

| Serviço | Endereço |
|---|---|
| Aplicação web | http://localhost:5173 |
| API | http://localhost:3001/api |
| Swagger UI | http://localhost:3001/api/docs |
| Especificação OpenAPI | http://localhost:3001/api/openapi.json |
| Verificação de saúde | http://localhost:3001/api/health |
| Caixa de e-mails local (Mailpit) | http://127.0.0.1:8025 |
| PostgreSQL | 127.0.0.1:54329 |
| S3 local (SeaweedFS) | 127.0.0.1:8333 |

Observações:

- Preserve um `.env` existente; as migrations são cumulativas e não exigem apagar volumes.
- `docker compose down` encerra os serviços sem remover os dados.
- Se a porta 5173 estiver ocupada, verifique se o projeto já está aberto em outro terminal e encerre a execução anterior com `Ctrl+C`.

### Modo leve com PGlite

Para desenvolver sem Docker, defina no `.env`:

```text
DATABASE_URL=pglite:.pgdata
```

Em seguida execute `pnpm db:migrate`, `pnpm db:seed` e `pnpm dev:all`. Apenas um processo pode usar o diretório `.pgdata` por vez. A rota `/api/health` informa qual banco está ativo. Os testes de integração continuam exigindo PostgreSQL.

### Consulta de CREF

O cadastro de treinador consulta a listagem do CONFEF por meio de um navegador automatizado. No Windows, a instalação padrão do Chrome é detectada automaticamente. Alternativas:

- Instalar o Chromium do Playwright: `pnpm exec playwright-core install chromium`.
- Definir `CREF_BROWSER_EXECUTABLE_PATH` com o caminho de um navegador local.
- Definir `CREF_BROWSER_WS_ENDPOINT` para um Chromium remoto via CDP (necessário em ambientes sem navegador, como a Vercel).

Se a consulta estiver indisponível, o cadastro de treinador é bloqueado.

---

## Variáveis de ambiente

O arquivo [.env.example](Codigo/.env.example) contém todos os valores necessários para o ambiente local. Principais variáveis:

| Variável | Descrição |
|---|---|
| `DATABASE_URL` | Conexão do PostgreSQL ou `pglite:<diretório>`. |
| `TEST_DATABASE_URL` | Banco isolado para testes de integração (deve terminar em `_test`). |
| `APP_ORIGIN` | Origem autorizada da interface web. Em produção deve usar HTTPS. |
| `API_HOST` / `API_PORT` | Endereço e porta da API (padrão `127.0.0.1:3001`). |
| `DATA_ENCRYPTION_KEY` | Chave AES de 32 bytes em base64. Em desenvolvimento é gerada em `.data-key.local`; em produção é obrigatória. |
| `S3_ENDPOINT`, `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | Armazenamento privado de arquivos. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_FROM`, `SMTP_USER`, `SMTP_PASSWORD` | Envio de e-mails. |
| `BILLING_MODE` | `academic` (sem cobrança) ou `asaas`. |
| `ASAAS_ENVIRONMENT`, `ASAAS_API_KEY`, `ASAAS_WEBHOOK_TOKEN`, `ASAAS_PLATFORM_WALLET_ID` | Integração financeira; configurar somente no servidor. |
| `REVIEW_MIN_DAYS` | Dias de vínculo recomendados antes de uma avaliação (padrão 7). |
| `JOBS_INTERVAL_MS` | Intervalo do processo de tarefas periódicas. |
| `CRON_SECRET` | Segredo (mínimo de 32 caracteres) que autoriza o disparo das tarefas periódicas pela rota interna na Vercel. |
| `VITE_GOOGLE_CLIENT_ID` | Client ID público do Google para a integração com Agenda/Meet (opcional). |
| `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Usadas por `pnpm db:admin` para criar um administrador. |

Nunca versione arquivos `.env`, `.data-key.local` ou credenciais reais. Guarde a chave de criptografia separadamente dos backups: sem ela, os arquivos e dados cifrados não podem ser recuperados.

---

## Contas de demonstração

Criadas por `pnpm db:seed`, exclusivamente para o ambiente local:

| Perfil | E-mail | Senha |
|---|---|---|
| Atleta | `emailatleta@email.com` | `senhaatleta` |
| Treinador | `emailtreinador@email.com` | `senhatreinador` |
| Administrador | `admin@linkatletas.local` | `SenhaAdmin123!` |

Essas credenciais não existem no ambiente publicado; lá, crie contas próprias. O cadastro público cria apenas atletas e treinadores. Para criar um administrador em outro ambiente, configure `ADMIN_NAME`, `ADMIN_EMAIL` e `ADMIN_PASSWORD` e execute `pnpm db:admin`.

---

## API

A API REST fica sob o prefixo `/api` e é documentada em tempo de execução pelo Swagger (`/api/docs`). O guia completo está em [docs/evolucao/api.md](Codigo/docs/evolucao/api.md).

| Grupo | Rotas principais |
|---|---|
| Autenticação | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/session`, `POST /auth/forgot-password`, `POST /auth/reset-password`, variantes `/auth/native/*` |
| Perfil e descoberta | `GET/PUT /profiles/me`, `GET /coaches` |
| Verificação | `GET/POST /verifications`, `GET /admin/verifications`, `PATCH /admin/verifications/:id` |
| Vínculos | `GET/POST /contracts`, `PATCH /contracts/:id`, `POST /contracts/:id/cancel` |
| Treinos | `GET/POST /workouts`, `GET/PUT /workouts/:id`, `PUT /workouts/:id/execution`, `GET /metrics`, `GET /dashboard` |
| Arquivos | `POST/GET /media`, `GET /media/:id/content`, `POST /media/uploads`, `PUT /media/uploads/:id/parts/:part`, `POST /media/uploads/:id/complete` |
| Mensagens e notificações | `GET/POST /contracts/:id/messages`, `PUT /contracts/:id/messages/read`, `GET/PUT /notifications` |
| Avaliações | `GET/POST /reviews`, `PUT /reviews/:id`, `POST /reviews/:id/reply`, `POST /reviews/:id/report` |
| Consultorias | `GET/POST /consultations`, `PATCH /consultations/:id`, `POST /consultations/:id/google-event` |
| Financeiro | `GET /billing/config`, `GET/PUT /billing/plan`, `GET/PUT /billing/wallet`, `POST /billing/checkout`, `GET /billing/summary`, `POST /billing/webhook` |
| Privacidade | `GET /privacy/policy`, `GET/PUT /privacy/consents`, `GET/PUT /privacy/health`, `GET /privacy/export`, `POST /privacy/delete` |

Eventos em tempo real são publicados no WebSocket `/api/events` (`ready`, `message`, `notification`, `read`, `consultation`). As escritas sempre passam pela API REST validada.

Erros seguem o formato `{ code, message, fields? }`, com os códigos HTTP 400, 401, 403, 404, 409, 413, 429 e 503 conforme o caso.

Para exportar a especificação OpenAPI para arquivo:

```powershell
pnpm api:export
```

---

## Aplicativo mobile

O diretório [mobile/](Codigo/mobile) contém o cliente do atleta em React Native/Expo. Treinadores e administradores usam a interface web.

```powershell
pnpm --dir mobile install --frozen-lockfile
Copy-Item mobile/.env.example mobile/.env
pnpm --dir mobile typecheck
pnpm --dir mobile start
```

- Configure `EXPO_PUBLIC_API_URL` com a URL da API terminada em `/api` (no emulador Android: `http://10.0.2.2:3001/api`).
- Builds de produção recusam HTTP e exigem uma URL HTTPS real.
- Existe um APK standalone, **LinkAtletas Local**, que se conecta à API do computador via USB/ADB. Instalação em [docs/evolucao/manual-apk-local.md](Codigo/docs/evolucao/manual-apk-local.md); o comando `pnpm mobile:connect` verifica a API, cria o túnel e abre o aplicativo.

Detalhes adicionais em [mobile/README.md](Codigo/mobile/README.md).

---

## Testes e qualidade

```powershell
pnpm typecheck
pnpm test
pnpm build
pnpm exec playwright install chromium firefox webkit
pnpm test:e2e
```

| Suíte | Escopo |
|---|---|
| Unitários (`tests/unit`) | Criptografia, matching, agendamento, segurança estática, validação de CREF, backup e outros. |
| Integração (`tests/integration`) | API, financeiro, interações, plataforma, concorrência em privacidade e runtime da Vercel, sobre PostgreSQL real. |
| E2E (`tests/e2e`) | Fluxos completos em Chromium, Firefox e WebKit, incluindo auditoria de acessibilidade com axe-core. |

Testes complementares:

| Comando | Finalidade |
|---|---|
| `pnpm test:smoke` | Verificação rápida do servidor em execução. |
| `pnpm test:load` | Teste de carga do matching. |
| `pnpm test:tls` | Validação do TLS da pilha de produção local. |
| `pnpm test:backup` | Ciclo completo de backup e restauração em bases isoladas. |
| `pnpm docs:check` | Verificação de links e consistência da documentação. |

Cuidados:

- Os testes de integração usam exclusivamente o banco definido em `TEST_DATABASE_URL`, cujo nome deve terminar em `_test`. Nunca aponte os testes para dados importantes.
- Não execute Vitest e Playwright ao mesmo tempo sobre a mesma base.

A integração contínua (`.github/workflows`) executa verificação de tipos, testes, build, testes de navegador, checagem de documentação e verificações do APK Android.

O relatório consolidado está em [docs/evolucao/relatorio-testes.md](Codigo/docs/evolucao/relatorio-testes.md).

---

## Implantação

### Vercel (ambiente publicado)

A aplicação publicada usa interface e API no mesmo domínio, com PostgreSQL Neon, armazenamento privado Tigris e SMTP Brevo. A configuração está em [vercel.json](Codigo/vercel.json) e o procedimento completo em [docs/evolucao/vercel.md](Codigo/docs/evolucao/vercel.md).

### Docker com TLS local

```powershell
pnpm production:init
docker compose --env-file .env.production.local -f compose.production.yaml up -d --build --wait
pnpm test:tls
```

- `production:init` gera a configuração de produção local com segredos próprios em arquivos ignorados pelo Git.
- A pilha sobe a aplicação atrás do proxy Caddy em `https://localhost:8443`, com autoridade certificadora local de teste.
- As migrations são aplicadas antes do início do processo da aplicação.
- A imagem ([Dockerfile](Codigo/Dockerfile)) é multi-stage, roda com usuário não privilegiado, inclui Chromium para a consulta de CREF e possui verificação de saúde em `/api/health`.

Publicar em domínio próprio exige configurar domínio, certificados, banco, S3, SMTP e segredos de produção. Em produção são obrigatórios `NODE_ENV=production`, `APP_ORIGIN` com HTTPS, `DATABASE_URL` explícita e `DATA_ENCRYPTION_KEY`.

---

## Backup e restauração

```powershell
pnpm exec tsx scripts/backup.ts <rotulo>
pnpm test:backup
```

- O backup cifra o dump do banco e os objetos do S3, gravando em `BACKUP_ROOT` (padrão `tmp/backups`) com chave mantida separadamente.
- Pause as escritas durante o backup para garantir consistência entre banco e objetos.
- `scripts/restore.ts` restaura somente em destinos isolados e vazios: banco com sufixo `_test` e bucket vazio.
- A verificação compara todas as tabelas e os checksums dos objetos, sem alterar a base original.
- Após restaurar, reaplique pedidos de eliminação de dados feitos depois da data do backup.

---

## Segurança e privacidade

- Senhas armazenadas com hash; tokens de sessão opacos, com apenas o hash persistido no servidor.
- Sessão web por cookie `HttpOnly`, `SameSite=Lax` e `Secure` em HTTPS; mutações exigem `Origin` autorizado.
- Cliente mobile usa token Bearer guardado no Expo SecureStore; tokens nunca trafegam em URLs.
- Limitação de taxa nas rotas sensíveis.
- Validação de toda entrada no servidor com Zod.
- Arquivos e dados de saúde cifrados com AES; bucket sem acesso público e autorização por recurso.
- Webhook financeiro autenticado por token dedicado com comparação em tempo constante e processamento idempotente.
- Segredos de integração (Asaas, SMTP, S3) existem apenas no servidor, nunca no bundle web ou no aplicativo.
- Consentimentos versionados, exportação de dados e encerramento de conta conforme a LGPD.

Relatórios relacionados: [docs/evolucao/seguranca-dependencias.md](Codigo/docs/evolucao/seguranca-dependencias.md) e [docs/evolucao/relatorio-auditoria-linkatletas.pdf](Codigo/docs/evolucao/relatorio-auditoria-linkatletas.pdf).

---

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| `pnpm dev` | Inicia somente a interface web (Vite). |
| `pnpm dev:api` | Inicia somente a API com recarga automática. |
| `pnpm dev:all` | Inicia API e interface web juntas. |
| `pnpm build` | Verifica tipos e gera o build de produção da interface. |
| `pnpm preview` | Serve localmente o build da interface. |
| `pnpm start` | Inicia a API. |
| `pnpm jobs` | Executa o processo de tarefas periódicas. |
| `pnpm db:migrate` | Aplica as migrations pendentes. |
| `pnpm db:seed` | Carrega os dados de demonstração (somente desenvolvimento). |
| `pnpm db:admin` | Cria um administrador a partir das variáveis `ADMIN_*`. |
| `pnpm typecheck` | Verifica tipos da web, da API e dos testes. |
| `pnpm test` | Executa testes unitários e de integração. |
| `pnpm test:e2e` | Executa os testes de navegador. |
| `pnpm test:smoke` | Teste rápido do servidor. |
| `pnpm test:load` | Teste de carga do matching. |
| `pnpm test:tls` | Verifica o TLS da pilha local de produção. |
| `pnpm test:backup` | Verifica backup e restauração. |
| `pnpm api:export` | Exporta a especificação OpenAPI. |
| `pnpm production:init` | Gera a configuração de produção local. |
| `pnpm mobile:connect` | Conecta o APK local à API via USB. |
| `pnpm docs:check` | Valida a documentação. |
| `pnpm docs:build` | Gera os documentos derivados (Word/PDF). |

---

## Documentação complementar

| Documento | Conteúdo |
|---|---|
| [ERS v2](Codigo/docs/evolucao/ERS-v2.md) | Especificação de requisitos de software. |
| [ERS v2.5 (PDF)](Codigo/docs/evolucao/ERS-template-original-atualizada.pdf) | Versão de apresentação no template original. |
| [Manual](Codigo/docs/evolucao/manual.md) | Operação, configuração e diagnóstico. |
| [Guia da API](Codigo/docs/evolucao/api.md) | Rotas, entradas, retornos e regras. |
| [Diagramas](Codigo/docs/evolucao/diagramas.md) | Casos de uso UML, classes conceituais, DER e diagramas de sequência. |
| [Dicionário de dados](Codigo/docs/evolucao/dicionario-dados.md) | Tabelas e colunas do banco. |
| [Rastreabilidade](Codigo/docs/evolucao/rastreabilidade.md) | Ligação entre requisitos, casos de uso e testes. |
| [Backlog](Codigo/docs/evolucao/backlog.md) | Itens planejados e concluídos. |
| [Decisões técnicas](Codigo/docs/evolucao/decisoes.md) | Registro de decisões de arquitetura. |
| [Relatório de testes](Codigo/docs/evolucao/relatorio-testes.md) | Resultados e limites das suítes. |
| [Implantação na Vercel](Codigo/docs/evolucao/vercel.md) | Configuração e evidências do ambiente publicado. |
| [Manual do APK local](Codigo/docs/evolucao/manual-apk-local.md) | Instalação do aplicativo via USB. |
| [Entrega da Sprint 2](Codigo/docs/sprint-2/entrega.md) | Material histórico da entrega inicial. |
| [README anterior](Codigo/docs/evolucao/README-anterior.md) | Versão anterior deste arquivo, com o histórico das revisões. |

---

## Limitações conhecidas e evolução

Dependem de contas, credenciais ou homologação externas:

- Ambiente sandbox e produção do Asaas, incluindo split real.
- Google OAuth em produção para Agenda/Meet.
- Assinatura de distribuição, IPA para iOS e publicação nas lojas de aplicativos.
- Política jurídica operacional de privacidade.

Previstos como evolução futura:

- Recomendação de treinadores com modelo de IA treinado.
- Broker de mensagens para múltiplas instâncias do WebSocket e autoescala.
- Salvamento automático contínuo de formulários.
- Catálogo administrativo para cadastro de novas modalidades.

A lista detalhada de pendências está em [docs/evolucao/pendencias-lucca.md](Codigo/docs/evolucao/pendencias-lucca.md).

---

## Equipe

- Davi Marcondes Paes de Souza
- João Gabriel Floriano Olimpio
- João Pedro Fonseca Alves de Carvalho
- Lucas Souza Silva
- Lucca Castilho Costa
- Miguel Oliveira de Almeida

Projeto acadêmico desenvolvido para a disciplina de Projeto Integrador Interdisciplinar II — Análise e Desenvolvimento de Sistemas, Faculdade de Tecnologia SENAI Félix Guisard.
