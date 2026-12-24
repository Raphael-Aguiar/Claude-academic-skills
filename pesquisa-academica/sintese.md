---
name: sintese
description: "Cruza as fichas de leitura de um projeto antes da redação: quadro comparativo, achados por tema, contradições, lacunas e consequências para o texto. Usar depois de fichar as referências e antes de escrever a seção, e sempre que entrar ou sair uma referência."
status: ativa
version: 1.1
date: 2026-12-24
---

# Síntese

## Propósito

Decidir o que o conjunto das referências permite afirmar antes de escrever. Sem esta etapa, o texto vira um desfile de resumos ("Fulano achou X; Beltrano achou Y") e a contradição entre estudos passa sem ser vista.

A síntese se organiza por tema, nunca por artigo.

**Entrada:** `pipeline/fichas.md` (skill `ficha-de-leitura`) e o Facts Registry (`facts-status`), quando o projeto o usa.
**Saída:** `pipeline/sintese.md`, na pasta de trabalho do projeto. É material de trabalho: vai ao Drive com `python -m tools enviar` e não vira página do Memex.

Texto curto, com poucas referências (aula, relatório breve): bastam as seções 3, 4 e 6.

## Estrutura de `pipeline/sintese.md`

```markdown
# Síntese — <Projeto>

Atualizada em <data>. <N> referências: <a> lidas no texto completo, <b> só no resumo, <c> não lidas (fora dos achados até serem obtidas: <quais>); <d> preprints.

## 1. Pergunta e alcance
A pergunta do scope.yaml, o período e o que ficou de fora.

## 2. Quadro comparativo
| Referência | Tipo e desenho | População e cenário | O que mediu ou defendeu | Resultado | Limitação principal | Leitura |

## 3. Achados por tema
### <O achado, escrito como afirmação>
- **Sustentação:** <n> de <m> estudos do tema: <referências, com o desenho de cada uma>
- **O que enfraquece:** <desenho, tamanho, contexto, leitura só do resumo, preprint>
- **Explicação provável:** <de quem é: dos autores ou inferida aqui>

## 4. Contradições
### <Em que os estudos discordam>
- **De um lado:** <referências e resultado>
- **Do outro:** <referências e resultado>
- **O que pode explicar:** <população, desenho, desfecho, época, versão da ferramenta>
- **Como o texto trata:** <decisão>

## 5. Lacunas
O que nenhuma referência responde, separando a lacuna da literatura da lacuna da nossa busca.

## 6. Consequências para o texto
| Seção | Tese | Achados e referências | O que não dá para afirmar |
```

O quadro muda de colunas conforme o material: estudos empíricos pedem população e efeito; ensaios, tese e interlocutores; normas, alcance e obrigação. Com tipos muito diferentes, faça um quadro por tipo.

## Regras

- **Contagem não é força.** "Cinco de sete estudos" diz quantos, não quanto vale: um ensaio bem feito pode pesar mais que cinco levantamentos. Diga sempre o desenho ao lado do número. Artigos do mesmo grupo sobre os mesmos dados contam como um; revisão e estudo já incluído nela também.
- **Procure a evidência contrária.** Antes de escrever "não há contradição", releia as fichas atrás de resultado nulo ou oposto e, se o achado é central, faça uma busca dirigida. Registre que procurou.
- **Divergência não se resolve por média.** Diferença de resultado entre populações ou desfechos distintos é achado, não ruído.
- **Lacuna só vai ao texto se a busca a sustenta.** "Não há estudos sobre X" exige ter procurado X; o `coverage-report.md` mostra eixo com poucas referências, o que pode ser falha da nossa busca.
- **Toda linha remete a uma ficha, por autor e ano, e todo número ao Facts Registry ou, sem ele, à ficha** (regra em `extract-facts.md`). Conhecimento do modelo sobre o tema não entra como evidência.
- **Achado central exige ao menos uma referência lida no texto completo** (regra em `ficha-de-leitura`). Se só há resumo ou preprint, isso aparece em "O que enfraquece" e na redação.

## Atualização

Entrou, saiu ou foi relida uma referência: reveja o quadro, os achados que ela toca, as contradições, as consequências e as contagens. Reescreva no lugar; nada de anexar "atualização" ao fim. Confira que toda ficha está no quadro ou numa linha final "Lidas e não usadas", com o motivo.

## O que muda nas revisões (`revisao-literatura`)

| Modalidade | Diferença |
|---|---|
| Sistemática | O quadro é a tabela de extração e cobre todos os incluídos; a certeza de cada desfecho sai do GRADE, não da contagem |
| Integrativa | Os temas da seção 3 são as categorias da revisão; a qualidade (MMAT ou CASP) entra no quadro |
| De escopo | Mapeia quantidade, tipo e distribuição dos estudos; não conclui sobre efeito |
| Meta-revisão | Informe a sobreposição de estudos primários entre as revisões; a qualidade é a do AMSTAR-2 |

## Antes de escrever

Mostre a Raphael só o que muda o argumento: os achados centrais, as contradições e como o texto as trata. O resto ele consulta no arquivo.

*Estrutura adaptada do modelo de síntese de [Geek96/paper-research-skill](https://github.com/Geek96/paper-research-skill) (licença MIT, em `LICENCAS-DE-TERCEIROS.md`).*
