---
project: Mekano
module: propagation-guard
audience: [tecnica]
status: draft
---

# Propagation Status

> **Última verificação:** 20/12/2026
> **Módulo:** Mekano
> **Método:** `gm-cr-propagation-guard` sem `gm-scan.mjs` (inexistente nesta instalação) e sem git (o workspace não é repositório): varredura própria por `RN-NNN` em cada artefato derivado, com a data de modificação do arquivo como referência. Presença de ID não prova reflexo do texto; o reflexo do delta das CR-001 a CR-008 foi conferido por leitura em `specs/`, `glossaries/`, `quality/`, `analysis/` e `delivery/fase-4/`.
> **CRs ativas:** 10 (CR-001 a CR-010, todas `approved`; nenhuma `implemented`). Todas datadas de 19/12/2026 e aprovadas por victor-souza-dev na mesma data. Todos os artefatos derivados foram modificados em 20/12/2026 (depois da aprovação).

## Pendentes

| RN | CR | Artefatos Stale | Detectado em |
|---|---|---|---|
| — | — | Nenhum artefato stale | 20/12/2026 |

## Resolvidos

| RN | CR | Artefato | Detectado em | Resolvido em |
|---|---|---|---|---|
| RN-014 (e RN-049) | CR-001 | API_CONTRACTS, ARCHITECTURE, ACCEPTANCE_CRITERIA, TRACEABILITY, DEV_GLOSSARY, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-011, RN-013, RN-014, RN-020, RN-022, RN-024, RN-028, RN-034, RN-044, RN-046, RN-059 | CR-002 | DATA_MODEL, API_CONTRACTS, ARCHITECTURE, ACCEPTANCE_CRITERIA, TRACEABILITY, analysis, feature (ERROR_CATALOG, SECURITY e glossário onde se aplica) | 20/12/2026 | 20/12/2026 |
| RN-028, RN-030, RN-034, RN-041, RN-043, RN-044, RN-046, RN-058, RN-059 | CR-003 | DATA_MODEL, API_CONTRACTS, ARCHITECTURE, ACCEPTANCE_CRITERIA, TRACEABILITY, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-028, RN-043, RN-046, RN-059, RN-061 | CR-004 | DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, ACCEPTANCE_CRITERIA, TRACEABILITY, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-003, RN-013, RN-018, RN-020, RN-028, RN-038, RN-043 | CR-005 | DATA_MODEL, API_CONTRACTS, ARCHITECTURE, ACCEPTANCE_CRITERIA, TRACEABILITY, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-046, RN-056 | CR-006 | API_CONTRACTS, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA, TEST_STRATEGY, TRACEABILITY, DEV_GLOSSARY, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-013, RN-028, RN-050, RN-052, RN-053, RN-062, RN-063 | CR-007 | DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA, TEST_STRATEGY, TRACEABILITY, glossários, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-028, RN-050, RN-052, RN-056, RN-062, RN-063, RN-064 | CR-008 | DATA_MODEL, API_CONTRACTS, ERROR_CATALOG, ARCHITECTURE, SECURITY, ACCEPTANCE_CRITERIA, TEST_STRATEGY, DEFINITION_OF_DONE, TRACEABILITY, VALIDATION_REPORT, glossários (DEV, BUSINESS, USER), analysis e feature das 7 RNs (RN-064 criada nesta passada) | 20/12/2026 | 20/12/2026 |
| RN-050 | CR-009 | ARCHITECTURE, SECURITY, TRACEABILITY, analysis, feature | 20/12/2026 | 20/12/2026 |
| RN-004, RN-016 | CR-010 | ACCEPTANCE_CRITERIA, TRACEABILITY | 20/12/2026 | 20/12/2026 |

### Cobertura por RN afetada (presença do ID: DM, API, ERR, ARQ, SEG, AC, TEST_STRATEGY, TRACEABILITY, glossário DEV, glossário BUSINESS, análise, feature)

`✅` = presente; `—` = não se aplica (sem artefato esperado para a RN, não é staleness); `ℹ️` = ausência por desenho.

| RN | CRs | DM | API | ERR | ARQ | SEG | AC | TS | TR | GL | AN | FT | Observação |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RN-003 | 005 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | |
| RN-011 | 002 | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-013 | 002, 005, 007 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| RN-014 | 001, 002 | ✅ | ✅ | — | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | ✅ | conciliada com RN-049 (presente em API, ARQ, AC, TS, TR, DEV) |
| RN-018 | 005 | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-020 | 002, 005 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-022 | 002 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | |
| RN-024 | 002 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-028 | 002, 003, 004, 005, 007, 008 | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CR-008 (schema da Evolution): DM §2.2.8, ARQ §6.2, feature RN-028-7 |
| RN-030 | 003 | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | |
| RN-034 | 002, 003 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | |
| RN-038 | 005 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-041 | 003 | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | — | ✅ | ✅ | |
| RN-043 | 003, 004, 005 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-044 | 002, 003 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | |
| RN-046 | 002, 003, 004, 006 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-049 | 001 | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| RN-050 | 007, 008 | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CR-008 (ADR-021): ARQ §7 e §9, feature RN-050-13 a 17 |
| RN-052 | 007, 008 | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CR-008: gate da observabilidade sem 80% (TS L-04, ARQ §6, RN-052-7) |
| RN-053 | 007 | — | — | — | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | RN de qualidade: sem DM/API/ERR/SEG por desenho |
| RN-056 | 006, 008 | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CR-008: SEG §3, §5 e §6, retenção de 7 dias, RN-056-12/13/16 |
| RN-058 | 003 | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | ✅ | |
| RN-059 | 002, 003, 004 | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| RN-061 | 004 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| RN-062 | 007, 008 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CR-008: perfil só `cliente` (DM §2.3.1, SEG §1.1, AC, RN-062-1/7) |
| RN-063 | 007, 008 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | CR-008: `POST /usuarios-equipe`, seed do 1º administrador, RN-063-7 |
| RN-064 | 008 (nova) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `analysis/RN-064 — …/` (2 arquivos) e `RN-064 — … — Feature.md` criados em 20/12/2026 |

### Observações (não bloqueiam; sem staleness)

1. **UI_SPEC não se aplica** (produto sem front-end, ADR-006); nenhuma RN espera esse artefato.
2. **USER_GLOSSARY não cita IDs de RN por desenho** (linguagem de usuário final); os termos alterados pela CR-008 (Login, Observabilidade, Evolution API, Token JWT, Usuários da equipe) foram revistos por leitura.
3. **TEST_STRATEGY** rastreia por nível e por limitação (L-01 a L-13), não por RN; a CR-008 aparece em L-04 (resolvida), L-06, L-12, L-13 (nova), §1.2, §1.3, §4, §5 e §6.
4. **Decisões ainda "propostas" que exigem confirmação do operador** (não são staleness, são lacunas de decisão; ARCHITECTURE §9.2 itens 17 a 19): contadores e resposta `429` da RN-064; manutenção de usuários da equipe (troca e recuperação de senha, edição, inativação); dependência da função de login e da observabilidade em relação à rede e ao cluster da OS (ADR-021).
5. **Fechamento documental:** a CR-008 foi propagada nos mesmos artefatos que a CR-007; a feature RN-050 manteve as tasks 14 a 17 numeradas, marcadas como substituídas pela ADR-021.
6. **Documentos-fonte** (REQUIREMENTS, DECISIONS, CHANGE_REQUESTS, CHANGELOG, charter, meetings, reverse) não foram editados por este guard.

### Legenda

| Coluna | Descrição |
|--------|-----------|
| Pendentes — RN | RN afetada pelo CR, presente no artefato mas não atualizada |
| Pendentes — CR | Change Request que aprovou/implementou a mudança |
| Pendentes — Artefatos Stale | Artefatos que contêm a RN mas não foram atualizados desde a aprovação |
| Resolvidos — Artefato | Artefato que estava stale e foi regenerado |
