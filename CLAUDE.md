# Rent Munich

## Objetivo
Automação que monitoriza alertas de arrendamento em Munique (WG-Gesucht, Immobilienscout24, Immowelt) que chegam ao Gmail,
extrai os dados com o Gemini, calcula percursos MVV/MVG e envia alertas por Telegram e Gmail.
Detalhes e regras de negócio em português: `LE-ME.md`. Visão geral: `README.md`.

## Stack
- **Google Apps Script** (`Code.gs`, `appsscript.json`, runtime V8, fuso Europe/Berlin): corre no Google, com acionador de 5 minutos.
- **Node.js** (local): `extractor/` (servidor/CLI de extração com o Obscura), `scripts/`, `tests/`.
- Gemini para extração, MVG para trânsito, Telegram + Gmail para alertas.

## Comandos
- `npm test` — testes do filtro (`tests/filter.test.cjs`).
- `npm run test:all` — filtro + parsers + script de scrape. Corre isto antes de dar uma alteração por boa.
- `npm run setup:obscura` — descarrega o binário do Obscura (vai para `bin/`, que não vai para o git).
- `npm run extractor` / `npm run extract` / `npm run scrape` — extração local.

## Deploy (manual)
Não há `clasp push` documentado: a atualização faz-se copiando `Code.gs` para o editor do Apps Script, guardando e
executando `ativar` para recriar o acionador. Segundo o `LE-ME.md`, **não executar `reanalisarComPaginas`** numa
atualização normal (não é preciso apagar o histórico; propriedades e credenciais são preservadas).
**Nunca faças deploy sem eu pedir.** O script de produção corre sozinho de 5 em 5 minutos.

## Segredos
- As chaves (Gemini, Telegram, etc.) vivem nas **Propriedades do Script** do Apps Script, não no código nem no repo.
  Nunca as escrevas em ficheiros, commits ou mensagens.
- Nunca ler nem mostrar: `.env*`, `.clasp.json`, `*credentials*.json`, `*secret*.json`, `*-estado.json`
  (todos no `.gitignore`; a leitura está também bloqueada em `.claude/settings.json`).

## Regras
- Responder em português (PT).
- Antes de instalar MCPs, skills ou repos novos: confirmar comigo.
- Não mexer na lógica de filtro sem correr `npm run test:all` e mostrar o resultado.
