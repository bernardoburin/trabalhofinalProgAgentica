# Relatório de Bernardo: registro de 03/12/2026

Harness: Claude Code (app desktop), modelo Claude Opus 5.5, pela assinatura (sem `ANTHROPIC_API_KEY` exportada).
Gasto com modelo hoje: R$ 0 (só Ollama local).

## 1. Ambiente local (feito pelo agente, a pedido do Bernardo)

- Máquina: Mac M5, 16 GB. Go 1.26.4, Docker 29.5.3 (`postgres:17`), Ollama 0.40.19 (Homebrew).
- `go vet` e `go test ./...` passam; `gabarito` confere 35 perguntas com fonte json **e** com fonte banco.
- Primeira execução real de `internal/fonte/banco.go` com o pgx v5.13.0: funcionou sem ajuste
  (era o item "não verificado" da §13 do CONTEXTO).
- Travou em: o Postgres.app (v18) do meu Mac já ocupava a porta 5432; o programa conectava nele
  e dava `role "horas_leitura" does not exist`. Solução do agente, aceita por mim:
  `docker-compose.yml` passou a usar `${HORAS_PORTA:-5432}`, e o meu `.env` (fora do git) usa 5433.
- Teste de fumaça com `qwen3:8b`, modo B, aluno 2022101, "mais 6 meses de estágio": respondeu 10h
  (certo; teto da Categoria IV), 2 chamadas, ~18 mil tokens de entrada, 1m48s.

## 2. Rodada com modelo maior (antes do resultado)

Pedido: rodar uma versão "mais esperta" do Qwen em todas as perguntas, nos modos A e B.

- Modelo escolhido pelo agente: `qwen3.5:9b` (6,6 GB). Motivo: geração mais nova que o `qwen3:8b`,
  com ferramentas e raciocínio, e cabe em 16 GB com o `num_ctx` de 32768 fixo no código.
  Descartados: `qwen3:14b` (9,3 GB, geração anterior, apertado em memória) e `qwen3.6` (só 27B+).
  Nenhum modelo `:cloud`.
- Configuração igual nos dois modos: `HORAS_MODELO=qwen3.5:9b`, `HORAS_HOJE=2026-11-25`,
  `HORAS_FONTE=banco`, `num_ctx` 32768, `temperature` 0, 35 perguntas de `testes/perguntas.json`.
- Ordem: modo A inteiro, depois modo B inteiro (um de cada vez, para não disputar memória).
- **Atenção metodológica:** eu ainda não tinha commitado a previsão de quantas perguntas A e B erram
  (§17, passo 3). Esta rodada é, portanto, **exploratória**. A previsão formal, se for registrada,
  vale para as rodadas seguintes, não para esta.
- A correção que o agente fizer das respostas é **preliminar**. A correção que vale para o artigo é
  a manual, às cegas, feita por alguém que não escreveu o código.

### 2.1 O qwen3.5:9b não coube no tempo (20:21–20:40)

- A pergunta 1 do modo A estourou o timeout fixo de 10 min do cliente (`ollama.go`) e voltou vazia
  (`resultados/2026-12-03_2021_modo-A_ollama_qwen3.5-9b.jsonl`; o `.md` ficou vazio porque parei o processo).
- Medição: ~20 tokens/s. Numa conta trivial ele raciocinou 3.607 tokens (~3 min) e acertou; com
  `think: false` respondeu em 57 tokens e **errou** (somou 90 + 30 = 140h). No modo A, com o regulamento
  inteiro e sem ferramentas, passou de 12 mil tokens de raciocínio sem terminar.
- Também anotar: no teste de fumaça do modo B ele acertou, mas levou 5m20s (4 chamadas).
- Decisão minha: **voltar ao `qwen3:8b`**, sem mudar código. Alternativas descartadas: subir o timeout
  para 30 min (8–12 h de rodada) ou desligar o raciocínio (rápido, mas mais fraco).
- Teste do `qwen3:8b` na pergunta 1, modo A (fora de `resultados/`): 1m24s, respondeu 30h (errado;
  o esperado é 10h pelo teto da Categoria IV). Vi essa resposta antes da rodada completa.

### 2.2 Rodada que vale

`HORAS_MODELO=qwen3:8b`, resto igual ao item 2. Modo A inteiro, depois modo B inteiro.

### 2.3 Rodada do qwen3:8b cancelada (21:00)

- A rodada fazia ~2 min por pergunta (de 34 s a 4m23s); a previsão era terminar A e B por volta das 23h30.
- Cancelei depois de 7 perguntas do modo A (`resultados/2026-12-03_2044_modo-A_ollama_qwen3-8b.*`, parcial),
  para trocar por Claude pela API, que responde em segundos.

## 2.4 Troca para Claude Haiku 5.5 pela API (antes do resultado)

- Motivo: velocidade. Estimativa do agente: ~US$ 0,20 por rodada completa (A + B) com o Haiku 5.5
  (US$ 0,10 por milhão de tokens de entrada e US$ 0,50 de saída, com prompt abaixo de 100 mil tokens).
- **Muda o teto de gasto de R$ 0** (novo teto: ver item 2.5, registrado antes de gastar).
- Mudanças no código feitas pelo agente (Claude Code), porque o cliente da Anthropic nunca tinha falado
  com a API real e não servia para os modelos atuais:
  - `internal/llm/anthropic.go`: o Haiku 5.5 raciocina por padrão e a API exige que os blocos `thinking`
    voltem intactos junto com os resultados das ferramentas. A resposta original agora é guardada
    (`Resposta.Bruto` / `Mensagem.Bruto`, em `llm.go`) e reenviada sem mudança. `max_tokens` foi de 2048
    para 16000 (o raciocínio conta nele), o timeout de 2 para 5 min, e resposta recusada ou cortada
    vira erro visível.
  - `internal/agente/agente.go`: uma linha, para passar `Bruto` adiante no histórico.
  - `internal/llm/llm_test.go`: testes novos `TestAnthropicReenviaThinking` e `TestAnthropicCortadoPeloMaxTokens`.
- Diferenças de configuração em relação ao Ollama (valem para A e B igualmente): o Haiku 5.5 **não aceita
  `temperature`** (as respostas não são determinísticas, mais um motivo para repetir rodadas); o esforço de
  raciocínio fica no padrão do modelo (`medium`).

## 2.5 Novo teto de gasto (decidido antes de gastar)

- **Teto: US$ 5** com a API da Anthropic, para todo o trabalho. Decisão minha, em 03/12/2026, ~21h.
- O gasto real de cada rodada vai ser anotado aqui depois, a partir dos tokens que o `avaliar` registra
  e do painel de uso do console.
- A chave fica só no `.env` (fora do git), nunca exportada no terminal do Claude Code.

## 3. Resultado (Claude Haiku 5.5, 21:09–21:24)

Teste de fumaça antes da rodada (aluno 2022101, estágio de 6 meses): A e B responderam 10h (certo), em 7 a 9 s.

| | Modo A (sem ferramentas) | Modo B (com ferramentas) |
|---|---|---|
| Certo / parcial / errado (35) | 30 / 4 / 1 | 29 / 6 / 0 |
| limite_oculto (19) | 18 certo, 1 errado (P31) | 19 certo |
| aproveitamento (7) | 6 certo, 1 parcial | 5 certo, 2 parcial |
| ambiguidade (6) | 4 certo, 2 parcial | 4 certo, 2 parcial |
| regra (2) | 1 certo, 1 parcial | 2 parcial |
| saldo (1) | certo | certo |
| Erros de execução | 0 | 0 |
| Tempo | 7m53s (13,5 s/pergunta) | 6m52s (11,7 s/pergunta) |
| Tokens (entrada / saída) | 322.930 / 96.477 | 1.093.133 / 78.137 |
| Custo estimado | US$ 0,081 | US$ 0,148 |

Relatórios por pergunta: `resultados/*_modo-A_anthropic_claude-haiku-5-5_relatorio.md` e `..._modo-B_..._relatorio.md`.

**Correção preliminar feita pelo agente** (Claude Opus 5.5 corrigindo o Claude Haiku 5.5, então pode haver viés).
A correção que vale para o artigo é a manual e às cegas, feita nos `.md` da rodada por alguém que não escreveu o código.

### O que surpreendeu

- **A hipótese, com este modelo, quase não aparece.** Ela previa que o modo A erraria os limites compostos;
  o Haiku 5.5 acertou 18 de 19 sem ferramentas. O único erro foi exatamente do tipo previsto: P31, 12 meses de
  estágio "fecham as 200h", ignorando o teto de 100h da Categoria IV (só 45h entram). O modo B acertou essa.
- **Ferramenta não resolveu ambiguidade nem regra.** Os parciais dos dois modos ficam em ambiguidade e regra
  (P17, P22, P30, e P29 no B): o modelo hesita onde o Art. 12º é explícito, ou responde com firmeza onde o texto é
  ambíguo. No P29 o modo B foi **pior** que o A: simulou uma disciplina como atividade nova em vez de aplicar o Art. 12º.
- **O gabarito de aproveitamento está incompleto.** O item I-II-1 (participação em eventos técnicos) conta hora por hora,
  com teto de 110h e sem teto por evento. Pelo motor, 70h de eventos fecham as 200h do aluno 20241001 (P34), 60h fecham as
  do 2023901 (P35) e 100h as do 2024301 (P14). O modo A sugeriu eventos em P34 e P35 e foi marcado "certo*". O gabarito
  não lista essa opção. **Não alterei `testes/perguntas.json`**: decidir se o gabarito muda é do grupo, com o motivo anotado aqui.
- O modo B gastou 3,4× mais tokens de entrada (o prompt inteiro é reenviado a cada chamada; 2,3 chamadas por pergunta),
  mas foi um pouco mais rápido por pergunta.

### Limites desta evidência

- Uma rodada de cada modo; o Haiku 5.5 não aceita `temperature` (respostas variam entre rodadas). O plano pede 2 a 3 rodadas.
- Correção feita por IA, não às cegas.
- Modelo diferente do planejado (Ollama local). O resultado do qwen3:8b ficou só parcial (7 perguntas do modo A).

## 4. Tempo: modelo local (Ollama) × Claude Haiku 5.5 pela API

Para o artigo. Todos os tempos foram medidos pelo próprio programa (`Resultado.Duracao`, do envio da pergunta
até a resposta final, contando as chamadas de ferramenta), então o instrumento é o mesmo dos dois lados.
Máquina: Mac M5, 16 GB; Ollama 0.40.19 rodando 100% na GPU. API: rede doméstica.

| Configuração | Medido | Por pergunta | Rodada completa (35 × A + B) |
|---|---|---|---|
| qwen3.5:9b, modo A | 1 pergunta | **> 10 min** (estourou o timeout, sem resposta) | inviável |
| qwen3.5:9b, modo B | 1 pergunta (teste de fumaça) | 5m20s (4 chamadas) | ~3 a 6 h, se nenhuma estourasse |
| qwen3:8b, modo A | 7 perguntas | média 96 s, mediana 82 s (32 s a 4m23s) | A ≈ 56 min (projetado) |
| qwen3:8b, modo B | 1 pergunta (teste de fumaça) | 1m48s (2 chamadas) | B ≈ 63 min (projetado); A + B ≈ **2 h** |
| Claude Haiku 5.5, modo A | 35 perguntas | média 13,5 s, mediana 11,4 s (4 s a 33 s) | 7m53s |
| Claude Haiku 5.5, modo B | 35 perguntas | média 11,7 s, mediana 9,7 s (4 s a 37 s) | 6m52s; A + B = **14m45s** |

Comparações diretas, nas mesmas perguntas:

- **Modo A, perguntas 1 a 7:** qwen3:8b com média de 96 s; Haiku 5.5 com média de 12,6 s. **~7,6× mais rápido.**
- **Modo B, a mesma pergunta do estágio (aluno 2022101), 2 chamadas nos dois:** qwen3:8b em 1m48s; Haiku 5.5 em 7,2 s. **~15× mais rápido.**
- **Rodada inteira:** ~2 h projetadas com o qwen3:8b contra 14m45s medidos com o Haiku. **~8× mais rápido.**

Por que o local é lento: o qwen3.5:9b gerou ~20 tokens/s e processou o prompt a ~92 tokens/s. Os modelos
raciocinam antes de responder: numa conta trivial, o qwen3.5:9b gerou 3.607 tokens de raciocínio (~3 min). No
modo A, com o regulamento inteiro, passou de 12 mil tokens sem terminar. Desligar o raciocínio deixava o
qwen3.5:9b rápido, mas ele errou a mesma conta.

Qualidade nas mesmas 7 perguntas do modo A (minha correção, preliminar):

| Pergunta | Esperado | qwen3:8b | Haiku 5.5 |
|---|---|---|---|
| P1 estágio de 6 meses | 10h (teto da Categoria IV) | 30h, errado | 10h, certo |
| P2 nova monitoria | 0h | não conta, certo | certo |
| P3 curso de Rust de 40h | 15h (teto do item) | 20h, errado | 15h, certo |
| P4 saldo | 165h, faltam 35h | certo | certo |
| P5 fechar só com cursos | curso > 40h, item vazio | ignora o item vazio e propõe "20h de idioma" (impossível: 15h por curso), errado | certo |
| P6 3 trabalhos regionais | 40h (teto da III-I) | 45h, errado | 40h, certo |
| P7 maratona nacional | 30h como premiação | certo | certo |
| **Total** | | **3 de 7** | **7 de 7** |

Os 3 erros de limite do qwen3:8b (P1, P3, P6) são exatamente os que a hipótese previa para o modo A.
Com o Haiku 5.5, esse tipo de erro quase sumiu (1 em 19). **Leitura possível para o artigo:** o efeito previsto na
hipótese depende do modelo. Um modelo pequeno local cai nos limites compostos; um modelo maior, pela API, quase não cai.
Limite: só 7 perguntas do qwen, uma rodada de cada, corrigidas por IA.

Custo: qwen local, R$ 0 (sem contar energia); Haiku 5.5, ~US$ 0,23 a rodada inteira.

### Gasto

- Estimado pelos tokens: US$ 0,229 na rodada + ~US$ 0,005 no teste de fumaça ≈ **US$ 0,23** de um teto de US$ 5.
  Conferir o valor real no painel de uso do console.anthropic.com e anotar aqui.
