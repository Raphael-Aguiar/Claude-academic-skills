# Skill: radar-qualis — Radar Qualis (recomendação de periódicos para submissão)

**Versão**: 2.1 (2026-12-13; busca pelo tema, banco único e rotina) · 2.0 (2026-07-14) · **Status**: Ativa

**Radar Qualis** é o nome do sistema (assim que Raphael o chama). Dado um
manuscrito, uma semente da Wiki ou um tema/abstract, produz uma
**shortlist ranqueada e justificada de periódicos para submissão** pelo critério
**VIGENTE** da CAPES (ciclo 2025-2028), combinando consolidação Área 22,
aderência temática, tipo de estudo, APC, open access, tempo até 1ª decisão,
indexação e uma estimativa qualitativa de chance de aceite. **Todo dado tem
fonte + data; dado ausente aparece como "não disponível" — nunca se inventa
APC, ISSN, percentil ou consolidação.**

Tarefa DISTINTA da `pesquisa-academica` (que monta referências). Aqui a
unidade é o periódico (ISSN), não o artigo.

## ⚠️ Regras de 2025-2028 (o essencial — ler antes de operar)

Regras relidas nos documentos oficiais em 07/12/2026 (Documento de Área e
ficha da Saúde Coletiva, de 02/05/2025; Documento Orientador de APCN, de
19/06/2026). Relatório com tudo: Cockpit, `Relatórios/Novo sistema de
avaliação da CAPES e os periódicos consolidados (07-12-2026)`.

O **Qualis Periódicos acabou** para a CAPES: a lista 2021-2024 só classifica
artigos publicados até 2024, e a CAPES não publica mais lista de revistas.
Na Área 22 o que conta é se o periódico é **consolidado**:

- **Via Scopus ou Web of Science**: indexado em uma das bases, com
  indicador de impacto **igual ou maior que o percentil 50** em pelo menos
  uma área de indexação relacionada à Saúde Coletiva.
- **Via SciELO**: coleção **SciELO Saúde Pública** com **h5 do Google
  Scholar acima de 25** (o texto de 2025 fala em percentil 60, sem publicar
  o universo; o de 2026 escreve "maior do que 25").

O tooling devolve um **veredito em três estados**:

| Veredito | Quando |
|---|---|
| `consolidado` | cumpre uma das vias em categoria de saúde |
| `incerto` | depende de ponto que a área não definiu (percentil 50 só em Educação, Comunicação ou Computação; SciELO fora da coleção Saúde Pública com h5 acima de 25) ou de dado que falta (h5, percentil); também revista bem colocada mas com Qualis C |
| `nao_consolidado` | não cumpre nenhuma via pelo que foi conferido |

**Duas réguas, sempre lado a lado.** A consolidação é a régua da CAPES. O
Qualis 2021-2024 continua valendo no **credenciamento do PPG em Saúde
Pública** (Resolução 02/2025: A1 100, A2 85, A3 75, A4 60, B1 35 pontos).
Uma revista pode valer muito numa e nada na outra (RECIIS e Sustinere são
A1 e A2 e não são consolidadas). O relatório e o `painel` mostram as duas.

**Checar uma revista (o primeiro recurso a usar quando Raphael perguntar
"essa revista é consolidada?").** `python -m tools journals checar "nome ou
ISSN"` responde na hora, sem rede, para qualquer revista das bases locais
(Scopus, Scimago, SciELO, Qualis): veredito, motivo, pendências, Qualis com
os pontos e se é das áreas dele. No site, a mesma busca está em
radar.sus.wiki.br/periodicos/checar/ (aceita `?q=` no endereço).

**Filtro por área de interesse (ligado por padrão).** `recommend` e `painel`
só consideram revistas que dialogam com as áreas de Raphael (saúde coletiva,
políticas, atenção primária, saúde digital, educação, tecnologia e IA; lista
em `tools/journals/pesos.yaml`, `areas_de_interesse`). Revista de outra área
aparece só quando a busca daquele tema a encontra, com a flag "fora das suas
áreas habituais": dizer isso na shortlist. `--todas-as-areas` desliga. Se
Raphael disser que uma revista ou área deve entrar ou sair, ajustar a lista
(ou `sempre`/`nunca` por ISSN-L) e rodar `recalcular`.

## O que continua aproximado (dizer sempre)

1. **Percentil**: o oficial é o do CiteScore (Scopus) ou do Fator de
   Impacto (Web of Science). O tooling usa o **quartil SJR do Scimago**
   (1º e 2º quartis valem como percentil 50 ou mais), salvo quando há
   percentil oficial registrado (`registrar-percentil`), que vence.
2. **Categorias de saúde**: nenhum documento da área diz quais categorias
   contam. A lista `HEALTH_CATEGORIES` é curadoria do Radar.
3. **Web of Science**: não é consultada. Revista fora da Scopus sai como
   não consolidada com essa ressalva.

## Infraestrutura

- CLI: `cd ~/bin/escrita-tooling && .venv/bin/python -m tools journals <cmd>`
- **Banco único na VPS** (desde 13/12/2026): `data/journals/periodicos.db` da
  VPS, o mesmo que o site radar.sus.wiki.br lê. Em outra máquina o comando
  se encaminha sozinho para lá (copia os arquivos de entrada, roda e traz os
  de saída); não existe mais banco no pc-casa. `status` mostra contagens
  (incl. consolidados) e registros vencidos.
- **Toda recomendação vai para o site**: `recommend` grava a versão sem
  julgamento em `data/journals/relatorios/` (radar.sus.wiki.br/recomendacoes,
  regenerado de hora em hora) e `report` com julgamento sobrescreve o mesmo
  arquivo.
- **Rotina agendada** (cron da VPS, 15/01 e 15/07, check no Healthchecks):
  `rotina` carrega a edição nova do Scimago, renova os dados vencidos e
  recalcula. `faxina` reaplica as correções de dados conhecidas.
- O OpenAlex limita a busca sem chave (cerca de 100 por dia por IP); cada
  recomendação gasta de 2 a 4 buscas. Com chave, `OPENALEX_API_KEY` no `.env`.
- Cache = o banco (TTLs por família). Qualis 2021-2024, categorias Scimago e
  coleção SciELO SP são **estáticos** (ingestão anual/única).

### Bootstrap (só se `status` mostrar base vazia)

```bash
python -m tools journals init-db
python -m tools journals download-qualis          # XLSX Sucupira (legado)
python -m tools journals ingest-qualis --arquivo data/journals/raw/qualis_2021_2024.xlsx
python -m tools journals ingest-scimago-categorias --csv data/journals/raw/scimago_categorias_2025.csv  # quartis por categoria
python -m tools journals ingest-scielo-sp          # coleção SciELO Saúde Pública
python -m tools journals ingest-scopus --xlsx data/journals/raw/scopus_ext_list_Oct_2026.xlsx
python -m tools journals download-scielo && python -m tools journals ingest-scielo-colecao
python -m tools journals capturar-h5 --idioma pt -o data/journals/raw/h5_google_pt_AAAA-MM-DD.csv
python -m tools journals ingest-h5 --csv data/journals/raw/h5_google_pt_AAAA-MM-DD.csv
python -m tools journals recalcular                # reaplica as regras, sem rede
python -m tools journals painel -o painel.md       # as duas réguas, base inteira
python -m tools journals ingest-scimago --csv <CSV SJR>   # SJR geral (opcional)
python -m tools journals seed-from-vault
```

(As fontes estáticas `scimago_categorias_2025.csv` e
`scielo_saude_publica.json` são geradas do parquet sjrdata e do articlemeta;
ver README do subpacote. Atualizar categorias anualmente — Scimago sai em
junho.)

## Arquitetura multi-modelo (regra de custo)

| Papel | Modelo | Como |
|---|---|---|
| Perfil do manuscrito | **Sonnet** (subagente) | 1 chamada, JSON estruturado |
| Coleta de APIs + consolidação | **nenhum LLM** | `recommend`/`enrich` (Python) |
| Extração das instruções aos autores | **Sonnet** (lotes de ~50 revistas) ou Antigravity | `extracao_instrucoes.md`, conferida por substring |
| Julgamento final de fit | **modelo da sessão** (Fable/Opus) | 1 análise sobre ≤12 finalistas |
| Re-varredura em massa (opcional) | Ollama local | `tools/journals/llm.py` |

## Fluxo

### 1. Perfil do manuscrito (Sonnet)

Subagente Sonnet lê o manuscrito/semente/tema e devolve APENAS:

```json
{"titulo": "<nome curto do artigo, vira o título no site>",
 "tema": "<1 frase>", "tipo_de_estudo": "<original|revisão|ensaio|protocolo|relato de experiência|...>",
 "populacao": "<ou null>", "idioma_manuscrito": "<pt|en|...>",
 "keywords_en": ["5 a 8 termos de busca em inglês, do mais ao menos central"],
 "keywords_pt": ["4 a 6 termos em português, se o manuscrito for em português"]}
```

As palavras-chave se buscam duas a duas: cada termo deve fazer sentido
combinado com qualquer outro (nada de termo genérico como "method"). Com
`keywords_pt`, as revistas brasileiras do tema aparecem pela busca (no teste
de 13/12/2026, 6 das 8 revistas do caso do Internato Rural entraram entre as
12 primeiras, contra 5 sem elas).

### 2. Candidatos + dados verificados (determinístico)

```bash
python -m tools journals recommend --perfil perfil.json --top 12 -o finalistas.json
```

Descoberta via OpenAlex /works (palavras-chave duas a duas, só revistas,
desde 2016) → revistas que publicam o tema; ∪ revistas da base cujos tópicos
cobrem as palavras-chave; ∪, para manuscrito em português, as gerais da
Saúde Coletiva brasileira. Lista de curadoria não entra só por estar na
lista. Enriquece novos ISSNs cache-first (isso já calcula a **consolidação
Área 22**). Ranqueia por aderência ao tema (0,40) + consolidação (0,35) +
APC + idioma + OA (desde 13/12/2026). **Nada é excluído por não
ser consolidado** — a rota do destaque qualitativo permanece; periódicos
incertos ou não consolidados entram ranqueados e **sinalizados** (❓/❌).

### 3. Instruções aos autores (taxa, prazo, tipos aceitos)

Desde 13/12/2026 (melhoria 3 da revisão de 07/12/2026) o Radar lê a página
de **instruções aos autores**, não a página inicial: SciELO pelo acrônimo,
endereço que a revista declarou ao DOAJ, padrões de MDPI, Frontiers, PLOS e
OJS, e o link "instruções aos autores" da página inicial. As revistas das
áreas de interesse já foram lidas uma vez; para finalista ainda sem leitura:

```bash
python -m tools journals instrucoes --issn <ISSN> [--issn ...] --trechos <pasta>
```

SAGE e Taylor & Francis não são tentadas; Springer/BMC, Elsevier, Wiley e
OUP respondem com bloqueio anti-robô. Bloqueio **não se contorna**: fica
`instrucoes_status = "não lida: ..."`, e o relatório manda conferir à mão.

Para cada arquivo de `<pasta>` (só os trechos com palavras de taxa, prazo e
tipos), um subagente **Sonnet** (ou o Antigravity, em lote) segue
`tools/journals/extracao_instrucoes.md` e devolve JSON com valor, trecho
literal e endereço por campo. Depois:

```bash
python -m tools journals import-extraction --arquivo extracoes.json
```

A importação recusa trecho que não seja substring da página guardada e grava
o trecho junto (`tipos_trecho`, `tempo_trecho`, `taxa_trecho`,
`apc_pagina_trecho`). A taxa lida na página (`apc_pagina_valor`) vence a do
DOAJ na consulta abaixo e aparece na página da revista no site.

### 3b. "Melhor Qualis que aceita este tipo de artigo"

Pergunta que Raphael fez duas vezes (24/11/2026 e 01/12/2026). Quando o
tipo de estudo não é artigo original (relato de experiência, ensaio,
comunicação breve, protocolo...), rodar também:

```bash
python -m tools journals melhor-qualis --tipo relato-de-experiencia --palavras "health information systems,dashboard" -o escada.md
```

Filtra as revistas das áreas de interesse, do A1 ao B1 no Qualis 2021-2024,
cujos tipos lidos na página aceitam o tipo pedido; ordena pelo estrato,
depois pelo veredito de consolidação, e põe lado a lado Qualis (pontos),
veredito, quartil, SJR, h5, taxa e prazo, com o trecho literal e o link.
Diz quantas revistas ficaram de fora por não ter os tipos lidos. Opções:
`--so-consolidadas`, `--estrato-minimo`, `--todas-as-areas`, `--json`.

### 4. Julgamento de fit (modelo da sessão — NUNCA delegar a modelo barato)

Ler `finalistas.json` (que traz consolidação + evidência + Qualis legado).
Escolher 5-7 com justificativa. Gravar `julgamento.json`:

```json
{"aviso": "Chance de aceite é estimativa qualitativa; o percentil vem do quartil do Scimago quando não há CiteScore registrado.",
 "shortlist": [{"issn_l": "...", "titulo": "...",
   "chance_estimada": "alta|média|baixa",
   "justificativa": "<fit temático e de tipo de estudo, citando dados de finalistas.json>",
   "trade_offs": "<ex.: consolidada no 1º quartil e cara vs consolidada pela via SciELO, nacional e sem taxa>"}]}
```

Regras do julgamento:
- Priorizar **consolidadas**; entre elas, as de Qualis A, que servem às
  duas réguas. Dizer sempre o veredito e os pontos de cada finalista.
- **Incerta** só entra na shortlist com a incerteza dita em uma frase (o
  que falta a área definir ou o dado que falta conferir).
- **Não consolidada** com Qualis A serve só ao credenciamento: dizer isso
  com todas as letras, nunca apresentar como boa escolha para o programa.
- A ficha da área pede oito produtos por docente no quadriênio, seis com
  docentes, discentes ou egressos do programa e cinco em autoria
  qualificada: lembrar ao recomendar onde gastar um artigo bom.
- Citar só dados do JSON (nada de APC/percentil de memória).

### 5. Relatório e destino

```bash
python -m tools journals report --finalistas finalistas.json --julgamento julgamento.json -o <destino>
```

- Manuscrito de projeto → `~/.local/state/escrita-tooling/projetos/<Projeto>/pipeline/radar-qualis.md`.
- Semente → subseção `## Sugestões do Radar Qualis (gerado em AAAA-MM-DD)`
  no CORPO; **sem propriedade de frontmatter nova** (autoria é de Raphael).
- Pergunta avulsa → chat.

## Verificação manual que o tooling NÃO substitui

Antes de submeter, confirmar no **Scopus Sources** (scopus.com/sources) o
percentil do CiteScore na categoria de saúde e registrá-lo com
`registrar-percentil` (fica guardado e passa a valer no veredito).
Percentis mudam todo ano (o CiteScore sai em junho).

## Manutenção da base

- Qualis 2021-2024: nunca re-ingerir (descontinuado).
- Categorias Scimago + SJR: a `rotina` de julho faz sozinha (baixa o
  parquet do sjrdata e ingere).
- Lista de fontes da Scopus: baixar o `ext_list_<mês>_<ano>.xlsx` de
  elsevier.com/products/scopus/content e rodar `ingest-scopus` (a lista sai
  algumas vezes por ano).
- Coleções SciELO: `ingest-scielo-sp` (Saúde Pública) e `download-scielo`
  + `ingest-scielo-colecao` (Brasil); re-ingerir uma vez por ano.
- h5: `capturar-h5 --idioma pt` e `es`, revisar o CSV e `ingest-h5`; o
  Google Scholar atualiza as métricas em julho.
- Revistas do Qualis 2021-2024 da Saúde Coletiva (A1 a B1) que ainda não
  estão na base: `ampliar --auditoria <csv>` (só as das áreas de interesse;
  feito em 13/12/2026, 344 entraram).
- Depois de qualquer ingestão: `recalcular`.
- APC/DOAJ/métricas: a `rotina` de janeiro e julho renova os vencidos;
  fora dela, `enrich --all`.

## Regras de honestidade (invioláveis)

1. Todo dado no relatório traz fonte + data.
2. Dado ausente = "não disponível". Proibido estimar percentil, APC, ISSN.
3. Percentil pelo Scimago é aproximação do CiteScore — sempre dito; a
   Web of Science não é consultada.
4. `import-extraction` rejeita trecho que não seja substring do snapshot e guarda o trecho aceito.
5. Chance de aceite: "estimativa qualitativa, não probabilidade".
6. Periódico incerto ou não consolidado é **sinalizado, nunca escondido**.
