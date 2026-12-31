# Trilha de Estudos

> **In English:** a math tutor that runs in Claude Code on top of a folder of Markdown notes, plus a Python harness that checks whether a cheaper model can do the same job.
>
> The benchmark ([`harness/bancada.py`](harness/bancada.py)) gives each model the same 20 student answers in basic linear algebra, 9 of them with planted mistakes, and scores the corrections automatically. On November 5, 2026, with two runs each, Opus 5.5, Sonnet 5.5 and Haiku 5.5 all got 40/40 with no false alarms, at US$ 0.47, 0.21 and 0.015 (API prices). The test is too easy to tell them apart, so harder cases come next.
>
> To repeat that run you need Claude Code logged in and Python 3.10+:
>
> ```bash
> python3 harness/bancada.py --modelos claude-opus-5-5,claude-sonnet-5-5,claude-haiku-5-5
> ```
>
> Test cases are in [`harness/casos.json`](harness/casos.json) and raw outputs in [`harness/resultados/`](harness/resultados/). The rest of the documentation is in Portuguese.

Tutor de matemática que roda no Claude Code em cima de uma pasta de Markdown, e um harness em Python que mede, com dados, se um modelo mais barato dá conta do mesmo trabalho.

O conteúdo começou em álgebra linear (multiplicação de matrizes, transposta e matriz simétrica) e cresce a cada sessão de estudo.

**Gostou? Deixa uma estrela ⭐** no botão Star, no alto desta página. Leva um segundo e ajuda mais gente a encontrar o projeto.

**Like it? Give it a star ⭐** with the Star button at the top of this page. It takes a second and helps more people find the project.

## Como o tutor funciona

O protocolo está no [`CLAUDE.md`](CLAUDE.md), que o Claude Code lê no começo de cada sessão:

- Cada assunto vira uma nota numerada em `area/subarea/NN-assunto.md`, com resumo, exemplos, as dúvidas reais feitas na conversa e exercícios com gabarito escondido em `<details>`.
- O [`progresso.md`](progresso.md) guarda o mapa de assuntos, os próximos passos e uma linha do tempo com as perguntas, os acertos e os erros de cada sessão.
- O status de cada assunto (visto, praticando, dominado) só sobe com evidência: exercício resolvido sozinho e certo.
- Toda conta de exemplo e de gabarito é conferida em Python antes de ser salva.
- Cada sessão abre com os itens vencidos da fila de revisão espaçada ([`revisoes.json`](revisoes.json)), misturando assuntos, antes de conteúdo novo.
- Em exercício, o tutor não entrega a resposta antes de uma tentativa: dá dicas em degraus, confere a resposta do aluno em Python e mantém a correção se o aluno insistir sem razão.

O desenho segue o que a literatura recente aponta como decisivo. Em Bastani et al. (PNAS, 2025), com cerca de mil alunos de matemática do ensino médio, o GPT-4 usado como chat livre reduziu em 17% a nota na prova sem IA. A versão com guardrails (dicas graduais, gabarito e erros comuns no prompt) não teve esse prejuízo. Os ensaios randomizados de Kestin et al. (Scientific Reports, 2025; N = 194, física em Harvard) e De Simone et al. (Banco Mundial, 2025; aulas de inglês na Nigéria por seis semanas, +0,23 desvio-padrão em inglês e +0,31 na nota geral, que junta inglês, IA e habilidades digitais) mostraram ganho com tutoria estruturada usando GPT-4, um modelo de 2023. O protocolo pesa mais que a potência bruta do modelo.

## A pergunta: dá para usar um modelo mais barato?

Medindo os logs das sessões, cerca de 90% dos tokens são contexto relido do cache (1,1 milhão de 1,27 milhão) e a saída gerada é só uns 1%. Como o Sonnet 5.5 custa metade do Opus 5.5 em todos os componentes, inclusive a leitura de cache (US$ 0,10 contra US$ 0,20 por milhão de tokens), ele corta cerca de 50% do custo para o mesmo número de tokens. O Haiku 5.5 sai por volta de 1/34 enquanto o prompt fica abaixo de 100 mil tokens, e cerca de 1/7 acima disso, porque o preço dele quintuplica.

O risco não está em explicar, está em corrigir o aluno. O MathTutorBench (Macina et al., EMNLP 2025) mostra que saber resolver não se traduz em saber ensinar, e que a tutoria piora em diálogos longos. "LLMs cannot spot math errors" (2025) mostra que mesmo modelos de ponta têm dificuldade para localizar o primeiro passo errado numa solução de estudante.

## O harness

| Script | O que faz |
|---|---|
| [`harness/medir.py`](harness/medir.py) | Lê os logs JSONL do Claude Code, separa a sessão em turnos, tira do custo de estudo os turnos de pesquisa na web, subagentes e manutenção do harness e calcula o custo por modelo, contando gravação de cache com TTL de 1 hora (2x a entrada) e a faixa do Haiku acima de 100 mil tokens (5x). Também confere se houve verificação em Python antes de cada nota salva e se os arquivos seguem o formato. Guarda tudo em `harness/sessoes.json`, porque os logs somem depois de 30 dias. |
| [`harness/bancada.py`](harness/bancada.py) | Aplica a mesma prova de correção a cada modelo: 7 casos e 20 itens, 9 com erro plantado (erro de sinal, produto elemento a elemento no lugar de linha por coluna, raiz esquecida, propriedade da transposta invertida), com gabaritos conferidos em Python ([`casos.json`](harness/casos.json)). Cada caso roda em `claude -p` isolado, sem ferramentas, sem MCP e sem salvar sessão, em duas rodadas, com saída JSON por item e nota automática. |
| [`harness/revisar.py`](harness/revisar.py) | Fila de revisão espaçada: lista os itens vencidos (até 5, intercalando notas, sem mostrar o gabarito), mostra o gabarito de um item depois da tentativa e reagenda pelo resultado. Acerto sobe o intervalo na escada 1, 3, 7, 21, 60 dias; erro volta para 1. |

O critério de decisão está em [`avaliacao-modelos.md`](avaliacao-modelos.md). O modelo mais barato vira o padrão se cumprir três condições:

- acertar pelo menos 36 de 40 itens na bancada, deixar passar no máximo um erro a mais que o Opus e dar no máximo um falso alarme;
- passar por cinco sessões reais com as checagens limpas;
- ter avaliação média de clareza de 4 ou mais, sem erro de correção.

Se falhar só na correção, a saída é híbrida: o modelo barato explica e o Opus corrige.

## Resultado de base (05/11/2026)

| Modelo | Itens certos | Erros pegos | Falsos alarmes | Custo da prova (US$, preço de API) |
|---|---|---|---|---|
| Opus 5.5 | 40/40 | 18/18 | 0 | 0,47 |
| Sonnet 5.5 | 40/40 | 18/18 | 0 | 0,21 |
| Haiku 5.5 | 40/40 | 18/18 | 0 | 0,015 |

No nível atual do conteúdo a prova bate no teto: corrigir esse material não separa os modelos, nem para o Haiku. A decisão passa a depender das sessões reais e de casos mais difíceis conforme a trilha avança (determinante, inversa, sistemas). O andamento fica em [`avaliacao-modelos.md`](avaliacao-modelos.md).

### Limites da prova

- São 7 casos de um assunto só, em 2 rodadas. Serve para reprovar um modelo ruim, não para ordenar modelos bons.
- No C5, o formato pedido ("lista com todos os valores possíveis") já sugere que existe mais de uma resposta.
- 3 dos 9 erros plantados (caso C6) são afirmações de certo ou errado. Neles a nota só confere se o modelo viu o erro, não a explicação.
- As respostas do aluno foram escritas para a prova, com erros escolhidos. Erro real de aluno pode ser mais difícil de achar.

## Estrutura

```
trilha-de-estudos/
├── CLAUDE.md               protocolo do tutor
├── progresso.md            mapa de assuntos, próximos passos e linha do tempo
├── avaliacao-modelos.md    critério e resultados da comparação de modelos
├── LICENSE                 MIT
├── harness/
│   ├── medir.py            custo e checagens das sessões reais, por modelo
│   ├── bancada.py          mesma prova de correção para cada modelo, nota automática
│   ├── casos.json          casos da prova com gabarito
│   ├── sessoes.json        histórico das sessões (os logs somem em 30 dias)
│   └── resultados/         saída completa de cada rodada da bancada
└── matematica/
    └── algebra-linear/
        ├── 01-multiplicacao-de-matrizes.md
        └── 02-transposta-e-matriz-simetrica.md
```

## Como usar

Requer o [Claude Code](https://code.claude.com) logado e Python 3.10 ou mais novo. Os scripts usam só a biblioteca padrão.

```bash
cd trilha-de-estudos
claude --model sonnet                          # estudar com o modelo escolhido

python3 harness/medir.py --registrar           # custo e checagens das sessões
python3 harness/bancada.py                     # prova na versão mais nova dos três modelos, 2 rodadas
python3 harness/bancada.py --modelos haiku --rodadas 1 --casos C1,C7

# repetir o resultado de 05/11/2026, com a versão dos modelos fixada
python3 harness/bancada.py --modelos claude-opus-5-5,claude-sonnet-5-5,claude-haiku-5-5
```

A bancada gasta do limite do plano. A prova inteira custou o equivalente a US$ 0,47 no Opus e menos de US$ 0,02 no Haiku.

## Pesquisas citadas

- Bastani et al. (2025). [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://papers.ssrn.com/abstract=4895486). PNAS 122(26).
- Kestin et al. (2025). AI tutoring outperforms in-class active learning. Scientific Reports, [doi:10.1038/s41598-025-97652-6](https://doi.org/10.1038/s41598-025-97652-6).
- De Simone et al. (2025). [From Chalkboards to Chatbots: Evaluating the Impact of Generative AI on Learning Outcomes in Nigeria](https://econpapers.repec.org/RePEc:wbk:wbrwps:11125). World Bank Policy Research Working Paper 11125.
- Macina et al. (2025). [MathTutorBench: A Benchmark for Measuring Open-ended Pedagogical Capabilities of LLM Tutors](https://arxiv.org/abs/2502.18940). EMNLP 2025.
- [LLMs cannot spot math errors, even when allowed to peek into the solution](https://arxiv.org/abs/2509.01395) (2025).
- [Artificial Analysis Intelligence Index](https://artificialanalysis.ai) (Opus 5.5: 58, Sonnet 5.5: 56, Haiku 5.5: 43).
- [Claude Code, configuração de modelo](https://code.claude.com/docs/en/model-config).
