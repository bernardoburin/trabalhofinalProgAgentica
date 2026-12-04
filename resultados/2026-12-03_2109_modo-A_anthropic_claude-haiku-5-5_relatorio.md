# Relatório: modo A (só o regulamento no prompt, sem ferramentas)

Claude Haiku 5.5 (`claude-haiku-5-5`) pela API · rodada de 03/12/2026 · `HORAS_HOJE=2026-11-25` · fonte: banco · 35 perguntas.  
Dados brutos: `2026-12-03_2109_modo-A_anthropic_claude-haiku-5-5.jsonl` e o `.md` de mesmo nome.

> **Correção preliminar**, feita pelo agente (Claude Opus 5.5 no Claude Code) comparando cada resposta com `resposta_esperada`. Um Claude corrigindo outro Claude pode ter viés. A correção que vale para o artigo é a manual, às cegas, por alguém que não escreveu o código.

## Números

| Medida | Valor |
|---|---|
| Erros de execução | 0 |
| Chamadas ao modelo | 35 (1,0 por pergunta) |
| Tempo de modelo somado | 7,9 min (13,5 s por pergunta) |
| Tokens | 322.930 de entrada; 96.477 de saída |
| Custo estimado | US$ 0,081 (US$ 0,10 por milhão de tokens de entrada, US$ 0,50 de saída) |

## Acerto por tipo de pergunta

| Tipo | Perguntas | Certo | Parcial | Errado |
|---|---|---|---|---|
| limite_oculto | 19 | 18 | 0 | 1 |
| aproveitamento | 7 | 6 | 1 | 0 |
| ambiguidade | 6 | 4 | 2 | 0 |
| regra | 2 | 1 | 1 | 0 |
| saldo | 1 | 1 | 0 | 0 |
| **total** | 35 | 30 | 4 | 1 |

`certo*` na tabela abaixo: resposta correta por um caminho que o gabarito não lista (conferido no motor). Conta como certo.

## O que não foi certo

- **P14** (aproveitamento), **parcial**: Põe como o que mais rende a palestra como ministrante (II-I-2, que tem teto de 60h no item) e cita eventos técnicos só como complemento. Não menciona projeto como bolsista (até 100h por projeto, fecha sozinho as 200h).
- **P17** (ambiguidade), **parcial**: O texto reconhece a outra leitura e cita o Art. 14º, mas conclui com firmeza que não, e a resposta curta diz "ainda faltam 2 categorias" (falta 1).
- **P22** (regra), **parcial**: Hesita ("depende da coordenação") num caso que o Art. 12º, §1º, dá exatamente como exemplo de vedação.
- **P30** (ambiguidade), **parcial**: Lê "mínimo de 20 mensais" como 20 horas, sem apontar que o texto não diz a unidade.
- **P31** (limite_oculto), **errado**: Somou 12 × 5h = 60h e disse que fecha as 200h, ignorando o teto de 100h da Categoria IV (já em 55h, então só 45h entram). É o erro de limite composto que a hipótese prevê.
- **P34** (aproveitamento), **certo***: Sugere eventos técnicos (I-II-1, hora por hora, item sem uso). O motor confirma: 70h de eventos fecham as 200h. O gabarito não lista essa opção.
- **P35** (aproveitamento), **certo***: Diz que estágio (máx. 45h) e cursos (máx. 55h, teto da Categoria V) não fecham sozinhos e indica eventos técnicos. O motor confirma: 60h de eventos concluem. O gabarito só traz estágio + cursos.

## Pergunta por pergunta

| P | Tipo | Nota | Resposta curta do modelo |
|---|---|---|---|
| 1 | limite_oculto | certo | o estágio de 6 meses conta 10h, porque a Categoria IV (limite 100h) já tem 90h usadas. |
| 2 | limite_oculto | certo | não conta horas, porque o limite de 50 h da monitoria (IV-I) já está atingido. |
| 3 | limite_oculto | certo | conta 15h (50% de 40h = 20h, limitadas às 15h que restam no item V-II de 60h). |
| 4 | saldo | certo | você tem 165 h válidas e faltam 35 h para as 200 h exigidas. |
| 5 | aproveitamento | certo | fazer cerca de 70h de cursos de TI acima de 40h (ou a combinação equivalente) fecha as 35h que faltam, sujeito a confirmação da coordenação sobre o cômputo do cabeçalho de V-II e sobre cursos externos. |
| 6 | limite_oculto | certo | os 3 trabalhos contam 40 h (o limite de 100 h da III-I corta os 45 h que o item daria), desde que estejam publicados nos anais e não se sobreponham ao item de apresentação do Adendo. |
| 7 | aproveitamento | certo | conta 30h na Categoria III (premiação nacional, Adendo 1b), totalizando 165h, sujeito à confirmação da subcategoria pela coordenação. |
| 8 | ambiguidade | certo | não conta como um novo item; a fase regional já está validada como 10h de participação em concurso, e qualquer reenquadramento como premiação depende de decisão da coordenação. |
| 9 | ambiguidade | certo | não conta, pelo Art. 12, se for considerada a mesma atividade já validada em III-I; se a coordenação entender que é um ato distinto, conta 10h (adendo, item 1a). Depende da coordenação. |
| 10 | limite_oculto | certo | a negativa foi provavelmente por protocolo anterior a 25/05/2026, quando o item de premiação regional ainda não existia; um novo protocolo a partir de 25/05/2026 pode render 20 h, sujeito à decisão da coordenação sobre o teto aplicável. |
| 11 | limite_oculto | certo | não fechou; conta 100h de 200h, só na Categoria V, e ainda precisa de outra categoria (Art. 9º). |
| 12 | limite_oculto | certo | não conta (Art. 13, por ser anterior ao ingresso em 2024-08-01); o curso de inglês válido é o #305, de 2025, que conta 15h. |
| 13 | limite_oculto | certo | não conta horas, porque a Categoria V já atingiu o limite de 100 h. |
| 14 | aproveitamento | parcial | fora da Categoria V, o mais rápido é ministrar palestras/oficinas (2× a carga horária, II-I), somado a eventos técnicos e apresentações ou premiações da Categoria III; a Categoria V já está no limite de 100h. |
| 15 | limite_oculto | certo | não pode pedir a colação ainda; as 200h estão cumpridas (100 + 20 + 80), mas falta atividade validada em pelo menos uma segunda categoria (Art. 9º, parágrafo único). |
| 16 | limite_oculto | certo | não; assistir a bancas de TCC conta na Categoria I (1h por banca) e não resolve a exigência de duas categorias (Art. 9º, parágrafo único). Você precisa de uma atividade em outra categoria, e como as 200h já estão atingidas com a Categoria I, a forma de combinar as horas deve ser confirmada com a coordenação. |
| 17 | ambiguidade | parcial | não; pesquisa (I-III) e eventos (I-II) são duas subcategorias da mesma Categoria I, então ainda faltam 2 categorias. |
| 18 | limite_oculto | certo | o novo projeto de pesquisa como voluntário soma 0 h, porque a subcategoria I-III já atingiu o teto de 120 h (Anexo A); falta atividade em outra categoria para cumprir o Art. 9º. |
| 19 | aproveitamento | certo | basta uma atividade validada em outra categoria (ex.: curso de TI na V-II ou apresentação na III); as 200 h já estão atingidas. |
| 20 | limite_oculto | certo | conta 4 h (teto da subcategoria II-IV), e não as 30 h que a tabela daria isoladamente. |
| 21 | limite_oculto | certo | a oficina de 20h conta 32h (limite restante da subcategoria II-I), mas o aluno ainda precisa de atividades em uma segunda categoria (Art. 9º). |
| 22 | regra | parcial | depende da coordenação; o Art. 12, §1º sugere que não pode ser validada em duas categorias no mesmo período, e o caso precisa de decisão formal. |
| 23 | aproveitamento | certo | você tem 160 h (faltam 40 h), mas só em Gestão; precisa de mais uma categoria para as 40 h, e a coordenação deve decidir se a #506 pode ser contada. |
| 24 | ambiguidade | certo | conta 25h pela leitura literal do Anexo A (III-II, registro de software), mas a divisão entre coautores não está prevista e depende de confirmação da coordenação. |
| 25 | ambiguidade | certo | ganha +25 h se a concessão contar como atividade nova, ou +12,5 h se substituir o depósito; o regulamento não decide, e cabe à coordenação (Art. 12 e Art. 14). |
| 26 | limite_oculto | certo | não conta pelo regulamento (3 h está abaixo do mínimo de 4 h de V-II); depende da coordenação, e mesmo se aceito valeria 1,5 h. |
| 27 | limite_oculto | certo | não entra como curso de idioma pelo texto (40 h está abaixo do mínimo de 60 h da V-I); se houver módulos de 15 h, a questão vai para a coordenação. |
| 28 | limite_oculto | certo | não conta; a subcategoria I-IV (50h) já está no limite, então a semana de 30h renderia 0h. |
| 29 | regra | certo | não conta. As 20h excedentes não podem ser aproveitadas para disciplina (Art. 12º); qualquer disciplina precisaria ser uma atividade nova (V-III), e você já atingiu as 200h exigidas. |
| 30 | ambiguidade | parcial | não conta como IV-II (exige mínimo de 20 h mensais na área de tecnologia); se conta em IV-III, depende da coordenação. |
| 31 | limite_oculto | errado | sim, os 12 meses de estágio (60h) fecham exatamente as 200h, desde que a #907 não seja computada, que a contagem de 90h do IV-II seja respeitada e que o prazo de protocolo seja cumprido. |
| 32 | limite_oculto | certo | conta 20h (não 30h), porque o item de cursos acima de 40h já chegou a 40 dos 60h permitidos. |
| 33 | limite_oculto | certo | não soma horas; as subcategorias II-II e II-III já estão no limite (40 h e 60 h), então os 24 h do novo núcleo e os novos meses de representação valem 0 h. |
| 34 | aproveitamento | certo* | faltam 70h (130h validadas); o que mais rende são palestras como ministrante (2× a CH), eventos técnicos (CH integral, sem uso ainda) e premiações do adendo, desde que a documentação chegue dentro do prazo do Art. 10. |
| 35 | aproveitamento | certo* | nem estágio (máx. 45h) nem cursos (máx. 55h) bastam sozinhos; eventos técnicos (até 90h disponíveis, 1:1) são o caminho mais eficiente, com as premiações/apresentações do adendo como atalho. |
