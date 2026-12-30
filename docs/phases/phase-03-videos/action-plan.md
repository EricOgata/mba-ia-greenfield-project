# Plano de Ação — Fase 03: Upload e Processamento de Vídeos

> Arquivo operacional para conduzir e acompanhar a execução do desafio.
> Os artefatos oficiais da fase (`context.md`, `validation.md`, `library-refs.md`,
> `phase-03-videos.md` e `progress.md`) serão criados/atualizados nos checkpoints
> correspondentes.
>
> **Status geral:** Em andamento
> **Criado em:** 2026-12-30
> **Última atualização:** 2026-12-30

## Legenda

- `[ ]` Pendente
- `[~]` Em andamento
- `[x]` Concluído
- Status de checkpoint: `Pendente` | `Em andamento` | `Aguardando revisão` | `Concluído`

## Decisões fechadas

| Tema | Decisão |
|---|---|
| Ferramenta | OpenCode + port mínimo da fundação de IA (`AGENTS.md` na raiz e em `nestjs-project/`), mantendo `.claude/` intacto e atualizando os `CLAUDE.md` |
| Fila | Redis + BullMQ |
| Upload | Multipart upload pré-assinado direto no MinIO (partes padrão de 100 MiB → ~103 partes para 10 GB), com endpoints para iniciar, assinar partes, concluir e abortar |
| Streaming/download | API proxy com suporte a `Range`/`206 Partial Content` (`/stream`) e `Content-Disposition: attachment` (`/download`), anônimos para vídeos `READY` |
| Worker | Container `video-worker` separado no Compose, NestJS standalone, com `ffmpeg`/`ffprobe` na imagem |
| Status | `DRAFT → PROCESSING → READY \| ERROR`; BullMQ com 3 tentativas; erro final gravado com motivo, objeto mantido no storage |
| URL única | `publicId` curto (NanoID) com constraint `UNIQUE` no banco, separado do UUID interno |
| API | Iniciar upload, assinar partes, concluir/abortar, consultar status/metadados, stream, download e thumbnail |
| Thumbnail | JPEG 640px, frame a ~10% da duração (mínimo 1s), endpoint público `GET /videos/:publicId/thumbnail` para vídeos `READY` |
| Autorização | Upload e gestão exigem usuário autenticado dono do canal; stream/download/thumbnail são anônimos para vídeos `READY` |
| Git | `dev` a partir da `main`; branches `feature/*` por etapa/SI; merge em `dev`; merge final `dev → main`; nada direto na `main` |
| Entrega | Tudo local, sem push |
| Execução | Checkpoints ao fim de research, planejamento e cada SI |

## Estratégia de branches

- `main`: somente recebe o merge final de `dev`.
- `dev`: branch de integração, criada a partir da `main`.
- `feature/phase-03-research`: decisões técnicas.
- `feature/phase-03-planning`: pipeline de planejamento (`context`, `validation`, `library-refs`, plano).
- `feature/phase-03-si-xx-...`: uma branch por Step Implementation, criada a partir de `dev` e mergeada em `dev`.
- Merge final: `dev → main`.

## Skills por etapa (execução via `.claude/skills/`)

As skills de `.claude/skills/` têm `disable-model-invocation: true` e não são expostas como slash commands no OpenCode. Cada etapa é executada carregando o `SKILL.md` correspondente e seguindo suas instruções integralmente (mesmos artefatos e portões de validação).

| Etapa / Checkpoint | Skill(s) | Artefato(s) | Observação |
|---|---|---|---|
| Checkpoint 0 — Setup e baseline | — (sem skill de workflow) | — | Setup/baseline manual |
| Checkpoint 1 — Research | `research` | `docs/decisions/technical-decisions-phase-03-videos.md` | Executada via `SKILL.md`; auditoria de aderência nas observações do checkpoint |
| Checkpoint 2 — Planejamento | `plan-pipeline` (convenções) → `plan-context` → `plan-validate` (iterar até `clean`) → `plan-resolve` → `plan-validate` (revalidar) → `plan-build`; `plan-test-specs` só se o plano gerar `**Test Specs:**` (fase backend pura: provavelmente pulado) | `context.md`, `validation.md`, `library-refs.md`, `phase-03-videos.md` | Ordem canônica; `plan-phase` é legado e não será usado |
| Checkpoint 3 — Implementação SI a SI | `implement` (um SI por vez) + apoio: `nestjs-best-practices`, `typeorm`, `testing-guide-nestjs-project` | código + `progress.md` | `implement-phase` é legado; skills de apoio carregadas conforme os artefatos do SI |
| Checkpoint 4 — Fechamento | `testing-guide-nestjs-project` (conferência final de testes) + DoD manual | docs atualizados e resumo final | Sem skill específica de fechamento |
| Mudança de decisão já tomada (se necessário) | `decide` | edição/revisão de TD | Só para Revision/Supersede após decisões fechadas |
| Fora de escopo | `next-best-practices`, `vercel-react-best-practices`, `playwright-cli`, `figma-*`, `screen-inventory`, `generate-test-guide`, `plan-rule-author` | — | Frontend/UI e autoria de regras fora do escopo da Fase 03 (backend) |

**Nota de caminhos/slug:** o `research/SKILL.md` usa `technical-decisions-{slug}.md` e o `plan-pipeline` deriva `docs/phases/phase-NN-{slug}/`, enquanto o `DESAFIO.md` e este plano fixam `docs/decisions/technical-decisions-phase-03-videos.md` e `docs/phases/phase-03-videos/` (mesmo padrão das Fases 01/02). Na execução manual do pipeline, manter os caminhos exigidos pelo desafio e registrar a adaptação nos artefatos do Checkpoint 2.

## Checkpoint 0 — Setup e baseline

**Status:** Concluído
**Branch:** `feature/phase-03-research` (mergeada em `dev`)

- [x] Subir a infraestrutura atual (`db`, `mailpit`, `nestjs-api`) e conferir `docker compose ps`
- [x] Rodar baseline no container:
  - [x] `npm test -- --runInBand`
  - [x] `npm run test:e2e`
  - [x] `npx tsc --noEmit`
  - [x] `npm run lint`
- [x] Criar branch `dev` a partir da `main`
- [x] Criar port mínimo da fundação de IA para OpenCode:
  - [x] `AGENTS.md` na raiz espelhando `CLAUDE.md`
  - [x] `nestjs-project/AGENTS.md` espelhando `nestjs-project/CLAUDE.md`
- [x] Commitar o `DESAFIO.md` e este plano na branch de research/planejamento (não commitar diretamente na `main`)

**Observações do checkpoint:**

- Infra atual no ar: `db` (healthy), `mailpit` (healthy) e `nestjs-api` (running); `pg_isready` retornou `accepting connections`. Containers órfãos de execuções anteriores (`minio`, `minio-init`, `redis`, `video-worker`) foram deixados intactos.
- `.env` local criado a partir de `.env.example` (gitignored), com `MAIL_FROM` devidamente entre aspas para o parser do Compose. O `.env.example` ainda contém a versão sem aspas adequadas — corrigir quando a infra da fase tocar esse arquivo.
- Banco local continha resíduos de execuções anteriores (`videos` table e enum `verification_tokens_type_enum`); objetos removidos para restaurar o schema da Fase 02 antes do baseline.
- Baseline: `npm test -- --runInBand` — 23 suites / 144 testes verdes; `npm run test:e2e` — 3 suites / 52 testes verdes; `npx tsc --noEmit` — exit 0. `npm run lint` falha com dívida pré-existente da Fase 02: 190 problemas (150 erros, 40 warnings) em arquivos TS não alterados neste checkpoint.
- `AGENTS.md` na raiz e em `nestjs-project/` espelham os `CLAUDE.md` correspondentes (apenas o título muda); `.claude/` mantido intacto.
- `DESAFIO.md`, este plano e os `AGENTS.md` commitados na `feature/phase-03-research` e mergeados em `dev`; nada enviado ao remoto.

## Checkpoint 1 — Research

**Status:** Aguardando revisão
**Branch:** `feature/phase-03-research` (mergeada em `dev`)
**Artefato:** `docs/decisions/technical-decisions-phase-03-videos.md`

- [x] Consultar documentação oficial/context7 das libs candidatas (BullMQ, SDK S3/MinIO, presigned multipart, NestJS)
- [x] Escrever `docs/decisions/technical-decisions-phase-03-videos.md` com opções, trade-offs e escolha para:
  - [x] Tecnologia da fila (BullMQ vs RabbitMQ vs SQS)
  - [x] Estratégia de upload multipart pré-assinado (incluindo o limite de 5 GB do PUT simples)
  - [x] Estratégia de streaming/download com Range/206
  - [x] Worker separado + FFmpeg/ffprobe e regra do thumbnail
  - [x] Ciclo de status, retries e falhas
  - [x] Identificador público único (`publicId`)
  - [x] Organização de buckets/chaves no storage
  - [x] Superfície da API, autorização, matriz de autorização e catálogo de erros
  - [x] Pontos operacionais: endpoint interno vs público do MinIO para pré-assinatura, CORS e backpressure no streaming
- [x] Auditar o resultado do Checkpoint 1 com `.claude/skills/research/SKILL.md` (e convenções do `plan-pipeline`)
- [x] Commitar na branch e mergear em `dev`

**Checkpoint de revisão:** aguardar validação do usuário antes de iniciar o planejamento.

**Observações do checkpoint:**

- Documento criado com 12 TDs (`TD-01` a `TD-12`), alinhadas às "Decisões fechadas" deste plano, mais seção de contratos derivados (fila, variáveis de ambiente, notas operacionais) e fontes consultadas.
- Pontos confirmados em documentação oficial/context7: limite de 5 GB do `PutObject` simples (AWS S3); multipart com até 10.000 partes de 5 MiB–5 GiB; `CompleteMultipartUpload` exige ETags em ordem crescente; URLs pré-assinadas SigV4 válidas por até 7 dias e vinculadas ao host do endpoint (daí `S3_ENDPOINT` interno vs `S3_PUBLIC_ENDPOINT` para o browser); MinIO não suporta `PutBucketCors`/`DeleteBucketCors` (CORS habilitado por padrão para todos os verbos, restringível por `MINIO_API_CORS_ALLOW_ORIGIN`); BullMQ com `attempts`/`backoff`/`jobId` e `@nestjs/bullmq` (`@Processor`/`WorkerHost`).
- O plano de ação (`Checkpoint 3`) mencionava "CORS no bucket"; o documento registra que no MinIO o CORS é configuração de servidor, não operação de bucket — redação ajustada nos pontos técnicos obrigatórios para `MINIO_API_CORS_ALLOW_ORIGIN`.
- Nada foi validado em runtime neste checkpoint (apenas documentação); códigos HTTP e nomes finais de erros/endpoints serão fixados no Checkpoint 2.
- Commits na `feature/phase-03-research` e merge em `dev`; nada enviado ao remoto.
- **Auditoria com skills (2026-12-30):** revisão do documento contra `.claude/skills/research/SKILL.md` e convenções de slug/frontmatter do `.claude/skills/plan-pipeline/SKILL.md`:
  - **Corrigido:** `Capability:` de múltiplas bullets normalizado para `Transversal — covers: "<bullet>", ...` (TD-02, TD-04, TD-05, TD-06, TD-07, TD-09, TD-10, TD-11, TD-12); TD-02 (handshake de upload) e TD-12 (catálogo de erros) reclassificados para `Scope: Cross-layer`, com impacto no futuro cliente Next.js explicitado em `Context` e bullet de `next-frontend/` atualizado.
  - **Conforme:** 12 TDs com `Scope`, `Capability`, `Context`, `Options` (2–4 opções), `Recommendation` e `Decision`; todas as 9 capabilities da Fase 03 cobertas por bullets literais; ambos os subprojetos justificados; frontmatter `scope_type: phase`, `related_phases: [3]`, `status: decided`; sem marcadores de supersede/Revisions (correto para research).
  - **Desvios aceitos/registrados:** `Decision` preenchido e `status: decided` porque as decisões já estão fechadas neste plano (convenção das Fases 01/02); nome do arquivo e diretório da fase seguem o `DESAFIO.md` (ver "Nota de caminhos/slug" acima), adaptação a observar no `plan-context`/`plan-validate`.
- Próximo comando canônico indicado pelo `research/SKILL.md` após a validação do usuário: `/plan-context 03` (ou slug `phase-03-videos`).

## Checkpoint 2 — Planejamento

**Status:** Pendente
**Branch:** `feature/phase-03-planning` (a partir de `dev`)
**Artefatos:** `docs/phases/phase-03-videos/context.md`, `validation.md`, `library-refs.md`, `phase-03-videos.md`

- [ ] `plan-context` → `context.md` no formato da Fase 02
- [ ] `plan-validate` → `validation.md`, iterando até fechar em `status: clean`
- [ ] `plan-resolve` → `library-refs.md` com versões e APIs confirmadas via context7 (BullMQ, ioredis, `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`, nanoid etc.)
- [ ] `plan-build` → `phase-03-videos.md` com:
  - [ ] Step Implementations:
    - [ ] SI-03.1 — Infra Compose: MinIO, Redis, `video-worker`; FFmpeg na imagem; envs e healthchecks
    - [ ] SI-03.2 — Domínio/persistência: entidade `Video`, migration, repository, enum de status, `publicId`, relação com canal
    - [ ] SI-03.3 — Storage module: cliente S3/MinIO, criação de bucket, multipart (criar/pré-assinar partes/completar/abortar), leitura por range
    - [ ] SI-03.4 — Módulo de vídeos/API: controllers, services, DTOs, autorização, upload, status, stream/download/thumbnail, erros
    - [ ] SI-03.5 — Fila + worker: produtor BullMQ, worker standalone, ffprobe/metadados, thumbnail, atualização de status e retry
    - [ ] SI-03.6 — E2E completo, fixture de vídeo pequeno gerado por FFmpeg, testes de multipart e Range, docs e fechamento
  - [ ] Technical Specifications:
    - [ ] Data Model
    - [ ] API Contracts
    - [ ] Authorization Matrix
    - [ ] Error Catalog
    - [ ] Events/Messages (fila)
  - [ ] Dependency Map
  - [ ] Deliverables
- [ ] Revisar criticamente todos os artefatos
- [ ] Commitar na branch e mergear em `dev`

**Checkpoint de revisão:** aguardar validação do usuário antes de implementar.

**Observações do checkpoint:**

- _(preencher ao concluir)_

## Checkpoint 3 — Implementação SI a SI

**Status:** Pendente
**Regra:** para cada SI, criar `feature/phase-03-si-xx-...` a partir de `dev`, implementar, testar, atualizar `progress.md`, commitar, mergear em `dev` e apresentar checkpoint.

Pontos técnicos obrigatórios na implementação:

- `S3_ENDPOINT` interno (`http://minio:9000`) para o backend e `S3_PUBLIC_ENDPOINT` para URLs pré-assinadas acessíveis fora do Docker; CORS do MinIO via configuração de servidor (`MINIO_API_CORS_ALLOW_ORIGIN`; MinIO não suporta `PutBucketCors`).
- Streaming via `pipeline` direto do MinIO para a resposta, sem bufferizar o arquivo inteiro.
- Part size configurável para testes (5 MiB) e padrão de 100 MiB para suportar 10 GB em ~103 partes.
- Testes de integração reais com PostgreSQL, Redis e MinIO; e2e com vídeo de poucos segundos gerado por FFmpeg.
- Seguir padrões existentes do módulo `auth/`, repository pattern, DTOs, validação e tratamento de erros.
- Consultar documentação oficial/context7 antes de implementar com cada biblioteca.

| SI | Branch | Status | Testes do SI | `tsc` | `lint` | Checkpoint |
|---|---|---|---|---|---|---|
| SI-03.1 | `feature/phase-03-si-01-...` | Pendente | [ ] | [ ] | [ ] | [ ] |
| SI-03.2 | `feature/phase-03-si-02-...` | Pendente | [ ] | [ ] | [ ] | [ ] |
| SI-03.3 | `feature/phase-03-si-03-...` | Pendente | [ ] | [ ] | [ ] | [ ] |
| SI-03.4 | `feature/phase-03-si-04-...` | Pendente | [ ] | [ ] | [ ] | [ ] |
| SI-03.5 | `feature/phase-03-si-05-...` | Pendente | [ ] | [ ] | [ ] | [ ] |
| SI-03.6 | `feature/phase-03-si-06-...` | Pendente | [ ] | [ ] | [ ] | [ ] |

**Observações do checkpoint:**

- _(preencher ao concluir cada SI)_

## Checkpoint 4 — Fechamento

**Status:** Pendente

- [ ] Rodar Definition of Done completo no container:
  - [ ] `npm test -- --runInBand`
  - [ ] `npm run test:e2e`
  - [ ] `npx tsc --noEmit`
  - [ ] `npm run lint`
- [ ] Atualizar `CLAUDE.md` e `AGENTS.md` (raiz e `nestjs-project/`) com:
  - [ ] Módulo de vídeos e endpoints
  - [ ] Fila, worker e storage
  - [ ] Novos comandos e serviços do Compose
- [ ] Revisar `progress.md` e exportar OpenAPI se aplicável
- [ ] Merge final da última branch em `dev`
- [ ] Merge `dev → main` (sem commits diretos na `main`)
- [ ] Conferir o checklist de critérios de aceite item a item
- [ ] Entregar resumo final (tudo local, sem push)

**Observações do checkpoint:**

- _(preencher ao concluir)_

## Critérios de aceite (checklist final)

### Decisões e planejamento

- [ ] `technical-decisions-phase-03-videos.md` com decisões em aberto resolvidas e justificadas (fila, upload, streaming, processamento/thumbnail, ciclo de status)
- [ ] `docs/phases/phase-03-videos/` com `context.md`, `validation.md` (`clean`), `phase-03-videos.md`, `progress.md` e `library-refs.md`
- [ ] Plano com SIs `SI-03.x`, Technical Specifications (Data Model, API Contracts, Authorization Matrix, Error Catalog, Events/Messages), Dependency Map e Deliverables

### Implementação — feature

- [ ] Upload de até 10 GB sem travar a API, com pré-cadastro do vídeo como rascunho
- [ ] Processamento automático após upload: extração de duração/metadados e geração de thumbnail
- [ ] URL única por vídeo, sem conflito
- [ ] Streaming funcionando (sem download completo) e download disponível
- [ ] Ciclo de status (`DRAFT → PROCESSING → READY | ERROR`) refletido no banco

### Implementação — infraestrutura e qualidade

- [ ] Object storage, fila e worker subindo via `docker compose` junto com o backend
- [ ] Migration cria a tabela de vídeos; entidade ligada ao canal
- [ ] Testes nos níveis adequados, verdes (`npm test` e `npm run test:e2e`)
- [ ] Definition of Done completa: suíte verde + `npx tsc --noEmit` (código 0) + `npm run lint`
- [ ] Git Flow respeitado (`feature/*` a partir de `dev`, sem commit direto na `main`)

### Documentação e ferramenta

- [ ] `CLAUDE.md`/`AGENTS.md` atualizados com a seção de vídeos, coerentes com o código
- [ ] Fundação de IA portada para OpenCode (ou equivalente) e artefatos da fase entregues no mesmo formato

## Registro de execução

| Data | Checkpoint | Branch | Status | Resumo |
|---|---|---|---|---|
| 2026-12-30 | Plano de ação criado e commitado | `feature/phase-03-research` (a partir de `dev`) | Concluído | Decisões fechadas e plano documentado |
| 2026-12-30 | Checkpoint 0 — Setup e baseline | `feature/phase-03-research` (mergeada em `dev`) | Concluído | Infra no ar, baseline executado (`lint` com dívida pré-existente da Fase 02), `AGENTS.md` criados, `DESAFIO.md` e plano commitados |
| 2026-12-30 | Checkpoint 1 — Research | `feature/phase-03-research` (mergeada em `dev`) | Aguardando revisão | 12 TDs documentadas em `technical-decisions-phase-03-videos.md`, fontes oficiais/context7 consultadas; aguardando validação antes do planejamento |
| 2026-12-30 | Auditoria do Checkpoint 1 + mapa de skills por etapa | `feature/phase-03-research` (mergeada em `dev`) | Concluído | Skills por checkpoint documentadas; auditoria com `research/SKILL.md`/`plan-pipeline` corrigiu `Capability` e classificou TD-02/TD-12 como `Cross-layer`; 9/9 capabilities cobertas |
