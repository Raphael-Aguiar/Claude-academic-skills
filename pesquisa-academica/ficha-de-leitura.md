---
name: ficha-de-leitura
description: "Lê e ficha cada referência que vai sustentar o texto, com o registro do que foi lido (texto completo, só resumo ou não lida) e campos próprios do tipo de estudo. Usar depois de reunir as referências e antes de extrair fatos, sintetizar e escrever."
status: ativa
version: 2.0
date: 2026-12-24
---

# Ficha de leitura

## Propósito

Registrar o que cada referência mostra, com que desenho e com que limites, e **o que dela foi de fato lido**. As fichas alimentam a síntese (`sintese.md`) e dizem até onde o texto pode ir.

Fiche as referências que vão sustentar o texto, não tudo o que o pipeline trouxe.

**Onde ficam:** `pipeline/fichas.md`, um arquivo por projeto, uma seção por referência. A ficha é do projeto: não vai para a página da referência no Memex, e o Resumo e o "Serve para" de lá, escritos por agente, não servem de fonte para ela.

**De onde vem o texto:** a página da referência no Memex (seção "Texto original"), pela página-mapa do projeto em `projetos_memex.json`; sem página, `pipeline/refs/*.md`; sem nenhum dos dois, o PDF que Raphael obtiver pela lista `to-obtain.md`.

## Leitura: o registro que vale para todas

| Valor | Quando usar | O que o texto pode fazer com ela |
|---|---|---|
| **Texto completo** | Método e resultados lidos no artigo; na norma, os artigos citados e os que os condicionam | Sustentar qualquer afirmação |
| **Só resumo** | Só o resumo dos autores estava disponível | Afirmar só o que o resumo diz; nunca sustentar sozinha uma afirmação central |
| **Não lida** | Só título, metadados ou citação por terceiros | Não sustenta nada: obter o texto, citar pela fonte que a cita (*apud*) ou tirar |

- **Afirmação central** é a que sustenta a tese, traz o número em que o argumento se apoia ou contrasta estudos. Ela pede texto completo.
- **Conhecimento do modelo sobre a obra não é leitura**, nem quando o artigo é um clássico. O que veio daí é "Não lida".
- Se o texto completo não pôde ser obtido, a afirmação central é atenuada, ganha outra referência ou vai à entrega como `[LEITURA PENDENTE: referência]`.
- Na ficha feita pelo resumo, o campo sem resposta fica "não consta do resumo". Não se deduz método nem limitação.

O mesmo valor entra na coluna "Leitura" de `notas_pesquisa.md`.

## Campos comuns

```markdown
## [N] Sobrenome et al. (Ano) — Título

**DOI ou endereço:** <completo, nunca cortado>
**Publicação:** revisado por pares | preprint (versão publicada: <DOI> ou "não localizada em <data>") | institucional | norma
**Tipo:** experimental | observacional | qualitativo | revisão | conceitual | norma
**Leitura:** texto completo | só resumo | não lida — <data e fonte: página do Memex, PDF, PubMed>

**Pergunta:** <o que o trabalho quis saber ou defender>
**Achado principal:** <uma frase, com o número e a localização no texto>
<campos do tipo>
**Limitações admitidas pelos autores:** <com a localização; "nenhuma declarada", se for o caso>
**Crítica de quem lê:** <o que os autores não dizem e enfraquece a conclusão>
**Uso no projeto:** <eixo ou seção, e que afirmação ela sustenta>
```

As duas últimas leituras ficam separadas de propósito: a limitação admitida se atribui aos autores no texto; a crítica é nossa e assim se apresenta.

Em preprint com versão publicada, leia e cite a publicada. Resultados e conclusões às vezes mudam entre uma e outra.

## Campos por tipo de estudo

| Tipo | Registrar | Perguntar na crítica |
|---|---|---|
| **Experimental** (ensaio randomizado, experimento controlado, quase-experimento) | População e cenário; intervenção e comparação; alocação e cegamento; desfechos e quando foram medidos; efeito com intervalo de confiança; perdas | A comparação é justa? O desfecho foi definido antes? O efeito importa na prática, além de ser significativo? |
| **Observacional** (transversal, coorte, caso-controle, ecológico, teste de ferramenta, análise documental) | Desenho; fonte e período dos dados; amostra; exposição e desfecho; medida de associação; ajustes | Confunde associação com causa? O que ficou sem ajuste? Quem não está na amostra? |
| **Qualitativo** | Referencial; participantes e como foram escolhidos; produção e análise dos dados; categorias, com um trecho de cada uma | A interpretação decorre dos dados mostrados? Os autores situam a própria posição? O texto generaliza o que é do contexto? |
| **Revisão** (sistemática, de escopo, integrativa, narrativa, meta-análise) | Bases e período; critérios; número de estudos; avaliação da qualidade; como sintetizou; heterogeneidade | O dado que interessa é da revisão ou de um estudo incluído? Se é do estudo, ir a ele e citá-lo |
| **Conceitual** (ensaio, teoria, opinião, diretriz de organismo) | Tese; conceitos, com a definição literal; passos do argumento; com quem discute | O que faria a tese falhar? O texto a cita como argumento ou, por engano, como evidência? |
| **Norma** | Espécie, órgão, número e data; situação, com a data da conferência; artigos aplicáveis, transcritos; a quem obriga | O que ela não diz? Norma prova que a regra existe, não que é cumprida nem o seu efeito |

Estudo de métodos mistos leva os campos dos dois tipos.

## Como trabalhar

1. Leia a pergunta e os eixos no `scope.yaml`.
2. Fiche uma referência por vez, gravando cada uma antes de passar à seguinte.
3. Números que o texto vai usar seguem também para o Facts Registry (`extract-facts.md`).
4. Referência já fichada não se refaz, salvo se a leitura subiu de "Só resumo" para "Texto completo"; aí a ficha é reescrita, não acrescentada.
5. Ao terminar, informe quantas estão em cada nível de leitura e quais afirmações centrais dependem de texto que falta. Siga para `sintese.md`.

*Fichas por tipo de publicação inspiradas em [Geek96/paper-research-skill](https://github.com/Geek96/paper-research-skill) (licença MIT), refeitas para a saúde coletiva.*
