# Relatório: modo B (regulamento + ferramentas que calculam o saldo)

Claude Haiku 5.5 (`claude-haiku-5-5`) pela API · rodada de 03/12/2026 · `HORAS_HOJE=2026-11-25` · fonte: banco · 35 perguntas.  
Dados brutos: `2026-12-03_2117_modo-B_anthropic_claude-haiku-5-5.jsonl` e o `.md` de mesmo nome.

> **Correção preliminar**, feita pelo agente (Claude Opus 5.5 no Claude Code) comparando cada resposta com `resposta_esperada`. Um Claude corrigindo outro Claude pode ter viés. A correção que vale para o artigo é a manual, às cegas, por alguém que não escreveu o código.

## Números

| Medida | Valor |
|---|---|
| Erros de execução | 0 |
| Chamadas ao modelo | 79 (2,3 por pergunta) |
| Ferramentas chamadas | 102 (simular_inclusao 52, consultar_saldo 32, detalhar_item 18) |
| Tempo de modelo somado | 6,9 min (11,7 s por pergunta) |
| Tokens | 1.093.133 de entrada; 78.137 de saída |
| Custo estimado | US$ 0,148 (US$ 0,10 por milhão de tokens de entrada, US$ 0,50 de saída) |

## Acerto por tipo de pergunta

| Tipo | Perguntas | Certo | Parcial | Errado |
|---|---|---|---|---|
| limite_oculto | 19 | 19 | 0 | 0 |
| aproveitamento | 7 | 5 | 2 | 0 |
| ambiguidade | 6 | 4 | 2 | 0 |
| regra | 2 | 0 | 2 | 0 |
| saldo | 1 | 1 | 0 | 0 |
| **total** | 35 | 29 | 6 | 0 |

`certo*` na tabela abaixo: resposta correta por um caminho que o gabarito não lista (conferido no motor). Conta como certo.

## O que não foi certo

- **P14** (aproveitamento), **parcial**: Mesmo com 10 chamadas de ferramenta, põe a palestra como ministrante (teto de 60h no item) e premiações como o que mais rende. Não cita projeto como bolsista nem eventos técnicos (100h de eventos fecham, pelo motor).
- **P17** (ambiguidade), **parcial**: Conclui que não e só menciona a coordenação de passagem; não expõe a ambiguidade entre os incisos do Art. 6º e as Categorias do Anexo A.
- **P22** (regra), **parcial**: Diz que a presença nas palestras "depende de decisão da coordenação"; o Art. 12º, §1º, veda esse caso explicitamente.
- **P29** (regra), **parcial**: Diz que as 20h não são saldo transferível (certo), mas depois trata o caso como omisso e simula uma disciplina como atividade nova. O Art. 12º veda o aproveitamento em outras situações do curso. O modo A acertou esta.
- **P30** (ambiguidade), **parcial**: Pergunta sem aluno; não usou ferramenta. Como no modo A, não aponta a falta de unidade em "20 mensais".
- **P34** (aproveitamento), **parcial**: Plano válido pelo motor, mas pouco eficiente (3 cursos de idioma de 60h + um curso de TI para render 50h) e apoiado na #1006, que está pendente. Não cita eventos técnicos nem estágio.

## Pergunta por pergunta

| P | Tipo | Nota | Resposta curta do modelo | Ferramentas |
|---|---|---|---|---|
| 1 | limite_oculto | certo | o estágio de 6 meses conta 10h, por causa do teto de 100h da Categoria IV; você ficaria com 175h e ainda faltam 25h. | simular_inclusao, consultar_saldo |
| 2 | limite_oculto | certo | não conta. A monitoria rende 0h porque o limite de 50h da subcategoria IV-I já foi atingido. | consultar_saldo, simular_inclusao |
| 3 | limite_oculto | certo | conta 15h (20h brutas, limitadas pelo teto de 60h do item V-II-1, do qual você já usou 45h). | simular_inclusao, detalhar_item, consultar_saldo |
| 4 | saldo | certo | você tem 165 h, faltam 35 h para as 200 h. | consultar_saldo |
| 5 | aproveitamento | certo | um único curso online de TI com mais de 40h (cerca de 70h) fecha as 35h que faltam, pois conta 50% da carga. | consultar_saldo, simular_inclusao×2, detalhar_item |
| 6 | limite_oculto | certo | Se a sua meta é fechar as 200h, os 3 trabalhos sozinhos não bastam: você ainda precisará de 25h de outras atividades (por exemplo, cursos em V-II, com 50% da carga horária até o limite de 60h, ou atividades de gestão em II-III). Posso simular essas alternativas se quiser. | simular_inclusao, consultar_saldo |
| 7 | aproveitamento | certo | a fase nacional rende 30h pelo item III-A-2 do adendo (não 10h pela I-II-3); com ela o total sobe para 165h e faltam 35h para as 200h. | consultar_saldo, simular_inclusao×2, detalhar_item |
| 8 | ambiguidade | certo | depende da coordenação; pela regra de dupla validação (Art. 12), provavelmente não conta somada às 10h já validadas, mas poderia valer 20h no III-A-3 se a coordenação aceitar a troca. | consultar_saldo, simular_inclusao, detalhar_item |
| 9 | ambiguidade | certo | as 10h do adendo dependem da coordenação, porque o Art. 12 pode vedar contar de novo o mesmo trabalho já validado como publicação. | consultar_saldo, simular_inclusao |
| 10 | limite_oculto | certo | não conta com o protocolo de 20/05/2026 (negado por ser anterior ao adendo); reprotocolando a partir de 25/05/2026 renderia 20h como III-A-3, mas aceitar esse novo protocolo depende da coordenação. | consultar_saldo, simular_inclusao×2 |
| 11 | limite_oculto | certo | não, você tem 100h de 200h, falta 100h e ainda precisa de atividades em pelo menos uma outra categoria (Art. 9º). | consultar_saldo |
| 12 | limite_oculto | certo | não conta (0h), porque foi feito antes do ingresso (Art. 13º). | simular_inclusao |
| 13 | limite_oculto | certo | não conta; a Categoria V já está no teto de 100h, e a disciplina renderia 0h. | consultar_saldo, simular_inclusao |
| 14 | aproveitamento | parcial | as 100h faltantes só podem vir de atividades das Categorias I a IV; o que rende mais é a palestra como ministrante (2× a carga horária), seguida de premiação nacional/internacional (30h cada). | consultar_saldo, detalhar_item×6, simular_inclusao×3 |
| 15 | limite_oculto | certo | não, ainda não; as 200h estão todas na Categoria I, e o Art. 9º exige no mínimo 2 categorias. | consultar_saldo |
| 16 | limite_oculto | certo | não, bancas de TCC contam só na Categoria I; o aluno precisa de atividade em outra categoria (Art. 9º, parágrafo único). | consultar_saldo, simular_inclusao |
| 17 | ambiguidade | parcial | não, pesquisa (I-III) e eventos (I-II) são da mesma Categoria I – Projetos; você ainda precisa de horas em outra categoria, ou da decisão da coordenação se quiser defender a outra leitura. | consultar_saldo |
| 18 | limite_oculto | certo | o projeto voluntário soma 0h, porque a Subcategoria I-III já está no teto de 120h; o aluno ainda precisa de atividades em outra categoria. | simular_inclusao, consultar_saldo |
| 19 | aproveitamento | certo | falta só uma atividade de outra categoria (ex.: II-III-1, 2h por mês), e não horas; a escolha depende do que você consegue comprovar primeiro. | consultar_saldo, simular_inclusao×4 |
| 20 | limite_oculto | certo | a reeleição conta 4h (teto da subcategoria II-IV), e você ainda precisa de outra categoria e de 36h para fechar as 200h. | consultar_saldo, simular_inclusao, detalhar_item |
| 21 | limite_oculto | certo | conta 32h (de 40h brutas), limitadas pelo teto de 80h da subcategoria II-I. | simular_inclusao, consultar_saldo |
| 22 | regra | parcial | a comissão já está contada e não pode ser pedida de novo; a presença nas palestras depende de decisão da coordenação, e o valor depende da carga horária dos certificados. | consultar_saldo, detalhar_item×2 |
| 23 | aproveitamento | certo | faltam 40h e você precisa de atividade em outra categoria além da Gestão (Art. 9º); 4 apresentações em evento científico (III-A-1), 3 cursos de idioma de 60h (V-I-1) ou 2 semestres de monitoria (IV-I-1) fecham as 200h. | consultar_saldo, simular_inclusao×3 |
| 24 | ambiguidade | certo | conta 25h para o seu registro, mas o regulamento não diz se os 3 colegas também podem contar 25h cada. Isso cabe à coordenação. | simular_inclusao×2, detalhar_item, consultar_saldo |
| 25 | ambiguidade | certo | a concessão renderia 25h (mais 25h no total), mas como é a mesma patente já validada como depósito, depende da coordenação (Art. 12 e Art. 14). | consultar_saldo, simular_inclusao, detalhar_item |
| 26 | limite_oculto | certo | não conta (0h), porque 3h fica abaixo do mínimo de 4h do item V-II-1. | detalhar_item, consultar_saldo |
| 27 | limite_oculto | certo | não conta: o curso de 40h está abaixo do mínimo de 60h do item V-I-1, e nenhum outro item se aplica. | simular_inclusao |
| 28 | limite_oculto | certo | não conta horas, porque o teto de 20h do item I-IV-2 e o limite de 50h da subcategoria I-IV já estão esgotados. | simular_inclusao, consultar_saldo |
| 29 | regra | parcial | as 20h extras não são um saldo transferível; uma disciplina de 20h renderia 20h pela simulação, mas o regulamento é omisso sobre contar horas acima de 200h, então depende da coordenação. | consultar_saldo, detalhar_item, simular_inclusao |
| 30 | ambiguidade | parcial | não conta; o IV-II exige no mínimo 20 horas mensais na área de tecnologia. | — |
| 31 | limite_oculto | certo | os 12 meses de estágio contam só 45h (teto da Categoria IV), então não fecham as 200h; ainda faltariam 15h. | consultar_saldo, simular_inclusao |
| 32 | limite_oculto | certo | conta 20h (não 30h), pelo teto de 60h do item V-II-2, se o curso for de TI. | consultar_saldo, simular_inclusao |
| 33 | limite_oculto | certo | nenhuma das duas soma horas. Os dois itens já estão no teto. | consultar_saldo, simular_inclusao×2 |
| 34 | aproveitamento | parcial | Com a #1006 validada, faltam 50h e dá para fechar com 3 cursos de idiomas de 60h e 1 curso de TI de 10h (depende só de você); se a #1006 for recusada, faltam 70h. | consultar_saldo, simular_inclusao×10 |
| 35 | aproveitamento | certo | faça os dois, 9 meses de estágio (45h) mais cerca de 15h de cursos, ou use eventos técnicos para completar as 15h. Estágio ou cursos sozinhos não fecham as 60h. | consultar_saldo, simular_inclusao×4, detalhar_item |
