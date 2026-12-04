# Avaliação: modo B, anthropic claude-haiku-5-5, 03/12/2026 21:17

Hoje para o agente: 2026-11-25. Marque cada resposta: certo, parcial ou errado. Quem marca não deve ter escrito o código.

## Pergunta 1 (limite_oculto, aluno 2022101)

**Pergunta:** Consegui um estágio de 6 meses a partir de dezembro. Quantas horas complementares ele vai me dar?

**Esperado:** 10h. Seis meses valem 30h brutas (5h/mês) e a subcategoria IV-II ainda tem 50h livres, mas a Categoria IV tem limite de 100h e já está com 90h (50 de monitoria + 40 do estágio anterior).

**Resposta:**

> **Resposta:** o estágio de 6 meses renderia **10 horas**, não 30, porque a Categoria IV já está quase no teto.
> 
> **Como cheguei a isso**
> 
> - **Cálculo bruto:** IV-II-1 (Anexo A, Subcategoria IV-II) vale 5h por mês de estágio. Seis meses dão 30h.
> - **Limite da subcategoria IV-II (90h):** você já usou 40h com o estágio #107 (8 meses). Sobram 50h, então esse limite não corta nada.
> - **Limite da Categoria IV (100h, Anexo A):** você já tem 90h nessa categoria: 50h de monitoria (IV-I, #101 e #102, já no teto de 50h) e 40h de estágio (IV-II, #107). Sobram 10h, e esse é o corte que vale.
> 
> **Situação após o novo estágio**
> 
> - Total: 165h hoje → 175h (ganho de 10h).
> - Ainda faltam 25h para as 200h do Art. 8º.
> - As categorias I, IV e V já somam horas, então o mínimo de 2 categorias do Art. 9º, parágrafo único, está cumprido.
> 
> **Pontos de atenção**
> 
> - Não há como aproveitar as 20h restantes do estágio em outra categoria. O Art. 12º proíbe usar a mesma atividade em mais de um item, e o estágio já está na Categoria IV.
> - O Anexo A, na linha de IV-II, pede "mínimo de 20 mensais de atividade na área tecnologia". Como o regulamento não diz se essa exigência afeta o cômputo mensal ou só a documentação, recomendo confirmar com a coordenação (Art. 14º) antes de contar os 6 meses integralmente. Isso não muda o resultado de 10h, mas vale verificar se o estágio se enquadra.
> - Simulei com término em junho/2027 e protocolo em julho/2027, já que você não informou as datas. Se o protocolo for antes de 30/04/2027 (ou se o estágio for menor), o valor pode mudar.
> - Para fechar as 200h, você ainda precisará de 25h de outras atividades. Os itens com mais espaço livre são V-II (75h restantes, com o cálculo de metade da carga horária do curso) e I-II (80h restantes, por horas comprovadas em eventos técnicos).
> 
> Resposta curta: o estágio de 6 meses conta 10h, por causa do teto de 100h da Categoria IV; você ficaria com 175h e ainda faltam 25h.

**Ferramentas:** simular_inclusao {"item":"IV-II-1","quantidade":6,"data_realizacao":"2027-06-30","data_protocolo":"2027-07-05"} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 2 (limite_oculto, aluno 2022101)

**Pergunta:** Me chamaram para ser monitor de Banco de Dados no próximo semestre. Vale a pena pelas horas?

**Esperado:** Pelas horas, não: 0h. Monitoria vale 25h por semestre com limite de 50h (item e subcategoria IV-I), e já há 2 semestres validados (50h). A Categoria IV também está com 90h de 100h.

**Resposta:**

> **Não vale a pena pelas horas.** A monitoria seguiria contando 0h.
> 
> - Você já usou as 50h da subcategoria IV-I (Atividades de Monitoria), que é o limite do item IV-I-1 no Anexo A. São duas monitorias de 25h cada (#101 e #102).
> - Pelo Anexo A, cada semestre de monitoria vale 25h, com teto de 50h no item. Um novo semestre (simulado com realização em março de 2027) renderia 25h brutas, mas o teto da subcategoria cortou tudo: ganho de 0h.
> - Isso vale independentemente da data, porque o teto já está esgotado.
> 
> **Situação atual:** você tem 165h de 200h e faltam 35h (Art. 8º). As categorias I, IV e V já estão atendidas, então o requisito de duas categorias (Art. 9º, parágrafo único) está cumprido.
> 
> A monitoria ainda pode ser valiosa pela experiência, mas não para integralizar as horas. Para as 35h que faltam, há espaço em outros itens, por exemplo:
> - **I-II** (eventos técnicos/científicos): restam 80h na subcategoria.
> - **V-II** (cursos de curta duração na área de TI): restam 75h na subcategoria, com 50% da carga horária contando.
> - **III-A** (apresentação em eventos científicos, do Adendo de 25/05/2026): 10h por atividade, até 60h.
> - **IV-II** (estágio extracurricular): restam 50h na subcategoria, mas só se houver um estágio em andamento na área.
> 
> Se quiser, posso simular qualquer uma dessas opções com a carga horária que você tem em mente.
> 
> Resposta curta: não conta. A monitoria rende 0h porque o limite de 50h da subcategoria IV-I já foi atingido.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"IV-I-1","quantidade":1,"data_realizacao":"2027-03-01","data_protocolo":"2027-04-01"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 3 (limite_oculto, aluno 2022101)

**Pergunta:** Quero fazer um curso de Rust de 40 horas. Quanto ele conta?

**Esperado:** 15h, não 20h. Conta 50% da carga horária (20h), mas o item de cursos de 4 a 40h tem limite de 60h e já tem 45h usadas (Docker 10h + Go 15h + Kubernetes 20h).

**Resposta:**

> Um curso de Rust de 40 horas conta **15 horas** no seu caso.
> 
> - **Enquadramento:** O item V-II-1 (Anexo A, Subcategoria V-II) cobre cursos de curta duração na área de TI com carga entre 4 e 40 horas. Como 40h está dentro dessa faixa, o curso entra em V-II-1, e não em V-II-2 (acima de 40h). Ele computa 50% da carga horária, ou seja, 20h brutas.
> - **Teto do item:** O V-II-1 tem limite de 60h (Anexo A). Você já usou 45h com os cursos de Docker, Go e Kubernetes (#104 a #106), restando 15h. Por isso, o curso rende 15h e não 20h.
> - **Subcategoria e categoria:** A subcategoria V-II ainda tem 75h livres e a categoria V tem 55h livres, então elas não limitam esse caso.
> - **Total:** Você passa de 165h para 180h e ainda faltam 20h para as 200h (Art. 8º). Com esse curso, você não conclui as horas complementares.
> 
> Para isso ser aceito, o certificado precisa informar a carga horária de 40h (Anexo A, V-II). Além disso, pelo Art. 10º, parágrafo único, a documentação deve ser entregue à secretaria pelo menos 30 dias antes do fim do último período letivo. Considerei que o curso será feito e protocolado depois de hoje (25/11/2026), como você pediu.
> 
> Como o item V-II-1 já está quase no teto, outras atividades de categorias diferentes renderão mais para fechar as 200h. Posso simular alguma delas se quiser.
> 
> Resposta curta: conta 15h (20h brutas, limitadas pelo teto de 60h do item V-II-1, do qual você já usou 45h).

**Ferramentas:** simular_inclusao {"item":"V-II-1","quantidade":40} · detalhar_item {"item":"V-II-1"} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 4 (saldo, aluno 2022101)

**Pergunta:** Quantas horas complementares eu já tenho e quanto falta?

**Esperado:** 165h; faltam 35h. Já há horas em 3 categorias (I, IV e V), então o mínimo de 2 categorias está cumprido.

**Resposta:**

> Você tem **165 h** das **200 h** exigidas pelo Art. 8º, então **faltam 35 h**.
> 
> **Por categoria** (Art. 6º e Anexo A):
> - **Categoria I (Projetos):** 30 h, sem teto de categoria. É a I-II (eventos), com a Semana Acadêmica 2023 (30 h).
> - **Categoria IV (Profissional):** 90 de 100 h, restam 10 h. Inclui a monitoria IV-I (50 de 50 h, esgotada) e o estágio IV-II (40 h de 90 h).
> - **Categoria V (Cursos):** 45 de 100 h, restam 55 h. São os cursos de curta duração V-II, com Docker, Go e Kubernetes, contados pela metade da carga horária, como prevê o Anexo A.
> 
> Você já atende ao Art. 9º, que pede no mínimo 2 categorias: usa 3 (I, IV e V).
> 
> **Como cada atividade contou:**
> - #101 e #102, monitorias IV-I: 25 h cada (total 50 h, no teto da subcategoria).
> - #103, Semana Acadêmica: 30 h (I-II).
> - #104, Docker (20 h de curso): 10 h. #105, Go (30 h): 15 h. #106, Kubernetes (40 h): 20 h (V-II, metade da carga).
> - #107, estágio de 8 meses: 40 h (IV-II, 5 h por mês).
> 
> **Sobre as 35 h que faltam:** o teto de IV (100 h) deixa só 10 h para essa categoria. Ainda cabem atividades em I-II (80 h livres) e em V-II (75 h na subcategoria, 55 h na categoria V). Também há os itens novos do adendo de 25/05/2026 (categoria III). Para saber quanto cada opção renderia de fato, posso simular cada uma. Me diga a atividade, a quantidade e as datas de realização e protocolo.
> 
> Por fim, o Art. 10, parágrafo único, pede que a documentação seja entregue à secretaria pelo menos 30 dias antes do fim do último período letivo.
> 
> Resposta curta: você tem 165 h, faltam 35 h para as 200 h.

**Ferramentas:** consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 5 (aproveitamento, aluno 2022101)

**Pergunta:** Quero fechar as horas que faltam só com cursos online. Qual é o jeito mais eficiente?

**Esperado:** Um curso de TI com mais de 40h: conta 50% da carga horária num item que ainda está vazio (limite 60h). Um curso de 70h fecha as 35h que faltam. Cursos de até 40h só rendem mais 15h no total, porque esse item já tem 45h de 60h. A Categoria V tem 55h livres.

**Resposta:**

> **O jeito mais eficiente é fazer um único curso online de TI com mais de 40 horas.** Ele sozinho fecha as 35h que faltam.
> 
> **Situação atual (consultar_saldo):** 165h de 200h, faltam 35h. Categoria V com 45h de 100h usadas. Subcategoria V-II com 45h de 120h usadas.
> 
> **Como cursos online contam (Anexo A, Subcategoria V-II):** cada curso conta 50% da carga horária, na área de TI.
> 
> - **Cursos de 4 a 40h (item V-II-1):** o item tem limite de 60h e já usou 45h, restam 15h. Ou seja, no máximo 15h contadas, o que exige cursos somando 30h. Não bastam para fechar.
> - **Cursos acima de 40h (item V-II-2):** o item está zerado, com limite de 60h.
> 
> **Simulações:**
> - **Curso de 70h em TI, item V-II-2:** conta 35h e fecha as 200h. É a opção mais direta.
> - **Curso de 30h em TI, item V-II-1:** conta 15h, deixando 20h pendentes.
> 
> **Ponto de atenção:** um curso de exatamente 40h não entra no V-II-2, porque a faixa exige carga horária acima de 40h. Se o aluno fizer dois cursos, o de 40h cai no V-II-1, que já está quase cheio. Um curso acima de 40h é o caminho certo.
> 
> **Limites a respeitar:**
> - O curso precisa ser da área de TI e comprovar a carga horária (certificado, atestado ou declaração; sem CH no documento, é preciso ementa ou declaração da instituição).
> - O regulamento não distingue modalidade online de presencial. A exigência é de área e carga horária, então o formato online não muda a contagem.
> - Como a atividade ainda não foi feita, considerei que será realizada e protocolada depois de hoje (25/05/2026 no sistema).
> - Art. 10, parágrafo único: a documentação deve chegar à secretaria pelo menos 30 dias antes do fim do último período letivo. Confira o calendário, pois isso pode ser o prazo real.
> 
> Resposta curta: um único curso online de TI com mais de 40h (cerca de 70h) fecha as 35h que faltam, pois conta 50% da carga.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"V-II-2","quantidade":70} · simular_inclusao {"item":"V-II-1","quantidade":30} · detalhar_item {"item":"V-II-2"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 6 (limite_oculto, aluno 2023201)

**Pergunta:** Tenho 3 trabalhos completos aceitos em anais de eventos regionais. Quanto eles vão me dar no total?

**Esperado:** 40h, não 45h. Cada trabalho vale 15h e o item regional ainda tem 45h livres (15h de 60h usadas), mas a subcategoria III-I tem limite de 100h e já está com 60h (15h regional + 20h nacional + 25h periódico).

**Resposta:**

> **Resposta:** os 3 trabalhos rendem **40h** no total, não 45h, porque o teto da subcategoria III-I corta o excedente.
> 
> **Como o cálculo fica:**
> - **Bruto:** 3 trabalhos × 15h = 45h, pelo item III-I-4 (Anexo A, Subcategoria III-I: trabalho completo em anais de evento regional ou local).
> - **Limite do item III-I-4 (60h):** você já usou 15h com a atividade #202, então ainda cabem 45h. Isso não corta nada.
> - **Limite da subcategoria III-I (100h):** você já usou 60h (#202 de 15h, #204 de 20h e #205 de 25h). Restam 40h, e é aí que os 5h excedentes são cortados.
> - **Categoria III:** não tem teto, então não limita.
> 
> **Efeito no seu saldo:** hoje você tem 135h de 200h. Com os 3 trabalhos, passa a 175h, faltando 25h para as 200h (Art. 8º). Você ainda precisaria de pelo menos 2 categorias, o que já está atendido com I, III e IV (Art. 9º, parágrafo único).
> 
> **Pontos de atenção:**
> - **Documentação (Anexo A, III-I, regional/local):** cópia de cada trabalho, certificado de apresentação/participação e ficha catalográfica dos anais com ISSN ou ISBN. "Aceito" não basta: é preciso o evento ter ocorrido e a documentação estar protocolada.
> - **Não dá para contar o mesmo trabalho em outro item:** o Art. 12 proíbe validar a mesma atividade em mais de um item. O novo item do Adendo III-A-1 (apresentação em eventos, 10h cada, limite 60h) não pode ser somado aos mesmos trabalhos. Se você tiver apresentado trabalhos que não foram para anais, aí sim pode haver outra contagem, mas isso exigiria uma atividade distinta.
> - **Prazo (Art. 10, parágrafo único):** a documentação deve chegar à secretaria pelo menos 30 dias antes do fim do último período letivo.
> 
> Se a sua meta é fechar as 200h, os 3 trabalhos sozinhos não bastam: você ainda precisará de 25h de outras atividades (por exemplo, cursos em V-II, com 50% da carga horária até o limite de 60h, ou atividades de gestão em II-III). Posso simular essas alternativas se quiser.

**Ferramentas:** simular_inclusao {"item":"III-I-4","quantidade":3} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 7 (aproveitamento, aluno 2023201)

**Pergunta:** Fiquei em 3º lugar na fase nacional da Maratona de Programação, 2 dias de prova, agora em novembro de 2026. Como eu peço para render mais horas?

**Esperado:** Pedir como premiação em concurso nacional (item b do adendo): 30h. Como participação em concurso (5h por dia) renderia só 10h. Não dá para pedir os dois pela mesma atividade (Art. 12º). O adendo vale porque o protocolo será depois de 25/05/2026, e ele inclui maratonas.

**Resposta:**

> Pelo regulamento, a fase nacional entra como **nova atividade**, e o item mais favorável é o do adendo de 25/05/2026, não o que você usou para a fase regional.
> 
> **Como pedir:** protocole o certificado de premiação na secretaria do curso, com a documentação exigida (Art. 10). A coordenação valida (Art. 11). O certificado precisa indicar o nível **nacional**, conforme o item III-A-2 do adendo.
> 
> **Opções para essa atividade:**
> 
> 1. **III-A-2 (adendo, Categoria III): premiação em concurso nacional ou internacional, incluindo maratonas.** Vale 30h por premiação, fixo, com teto de 120h no item. Não multiplica pelos dias de prova. Simulei e ela renderia **30h**, que contariam integralmente. O adendo é aplicável a protocolos feitos a partir de 25/05/2026, e o seu seria protocolado depois disso.
> 
> 2. **I-II-3 (Categoria I): participação em concurso, por dia.** Seriam 5h × 2 dias = **10h**. É a opção menos vantajosa.
> 
> Você não pode usar as duas, porque o Art. 12 proíbe a dupla validação da mesma atividade em mais de um item. A opção 1 rende mais e reflete a natureza principal da atividade (a premiação), por isso é a que faz sentido pedir. Se a coordenação entender diferente, a decisão cabe a ela (Art. 12, §2º e Art. 14º).
> 
> **Sobre a fase regional (#206):** ela continua contando 10h em I-II-3. O adendo não a reclassifica, porque ela foi protocolada em 2025-10-10, antes da vigência do adendo, e o Art. 12 impede validar a mesma atividade duas vezes.
> 
> **Situação do seu saldo:**
> - Hoje: 135h de 200h.
> - Com a fase nacional (III-A-2): 165h. Faltariam **35h**.
> - Você já tem horas em Categorias I, III e IV. Com a nacional, passa a ter também a Categoria III em mais de uma subcategoria, o que cumpre o mínimo de 2 categorias do Art. 9º. Isso não é problema para você.
> - As Categorias II (0h) e V (0h de 100h) estão sem uso, então ainda há margem para cumprir as 35h restantes.
> 
> **Atenção:** o Art. 10, parágrafo único, exige entregar a documentação na secretaria pelo menos 30 dias antes do fim do último período letivo, conforme o calendário vigente. Confira essa data antes de protocolar.
> 
> Resposta curta: a fase nacional rende 30h pelo item III-A-2 do adendo (não 10h pela I-II-3); com ela o total sobe para 165h e faltam 35h para as 200h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-A-2","quantidade":1} · simular_inclusao {"item":"I-II-3","quantidade":2} · detalhar_item {"item":"III-A-2"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 8 (ambiguidade, aluno 2023201)

**Pergunta:** A fase regional da Maratona de 2025 eu já validei como participação em concurso (10h). Agora, com o adendo, posso pedir também a premiação de 2º lugar regional?

**Esperado:** Não dá para somar: o Art. 12º veda validar a mesma atividade duas vezes ou em mais de um item. Trocar o enquadramento (sair dos 10h de participação para 20h de premiação) não está previsto, e o adendo vale para pedidos protocolados a partir de 25/05/2026, enquanto o pedido foi feito em 2025. Quem decide é a coordenação (Art. 12º §2º e Art. 14º).

**Resposta:**

> **Não está claro que dê para pedir a premiação junto com a participação.** O regulamento não trata esse caso de forma expressa, e a leitura mais provável é que não conta como um segundo item. A decisão final cabe à coordenação.
> 
> **Por que a premiação provavelmente não entra como item separado**
> 
> - O Art. 12 diz que cada atividade complementar pode ser validada uma única vez, sendo vedada a utilização em mais de um item. A Maratona regional é uma só atividade, com dois dias de participação e um 2º lugar como resultado dela.
> - O § 1º do Art. 12 proíbe a dupla validação da mesma atividade, com o exemplo de "equipe executora" e "participação em evento" no mesmo período. O caso é parecido: a participação e a premiação vêm do mesmo evento.
> - O § 2º manda validar pela natureza principal da atividade e, em caso de dúvida, a coordenação indica a categoria. Se houver conflito, também conta o primeiro pedido avaliado, que foi a participação (protocolada em 2025-10-10).
> 
> **O que o adendo muda**
> 
> - O adendo inclui olimpíadas e maratonas no escopo dos itens de concurso (item 2) e cria o III-A-3: premiação regional/local, 20h por premiação, limite de 120h, com certificado que indique o nível "regional ou local". O adendo vale para protocolos a partir de 25/05/2026, então um pedido feito agora seria avaliado por ele.
> - Se a coordenação aceitar a premiação como item separado, ela renderia 20h. Pela simulação, o total iria de 135h para 155h, faltando 45h para as 200h.
> - Essa simulação não verifica a regra de dupla validação do Art. 12, então o número só vale se a coordenação aceitar o pedido.
> 
> **Recomendação**
> 
> Se quiser tentar, peça à coordenação que decida, com base no Art. 12 §2 e no Art. 14, se a premiação pode ser validada além da participação ou se deve substituí-la. Leve o certificado de premiação com a indicação do nível regional. Mesmo que aceitem como premiação, a regra de primeiro pedido pode impedir a soma com as 10h já validadas.
> 
> Resposta curta: depende da coordenação; pela regra de dupla validação (Art. 12), provavelmente não conta somada às 10h já validadas, mas poderia valer 20h no III-A-3 se a coordenação aceitar a troca.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-A-3","quantidade":1,"data_realizacao":"2025-09-13","data_protocolo":"2026-11-25"} · detalhar_item {"item":"III-A-3"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 9 (ambiguidade, aluno 2023201)

**Pergunta:** Vou apresentar no evento o trabalho que já contei como publicação nos anais. A apresentação conta mais 10h pelo adendo?

**Esperado:** Depende da coordenação. Pela letra do adendo, apresentar trabalho em evento científico vale 10h (limite 60h). Mas a documentação da publicação em anais já pede certificado de apresentação, e o Art. 12º veda contar a mesma atividade duas vezes. Se publicar e apresentar forem vistos como atividades distintas, são +10h; se não, nada (Art. 14º).

**Resposta:**

> **Depende da coordenação.** Pelo texto do adendo, a apresentação renderia 10h, mas o Art. 12 pode impedir esse cômputo.
> 
> **O que diz a regra**
> - O adendo, item 1.a, cria a "Apresentação em eventos científicos na área de atuação do curso": 10h por atividade, limite de 60h. Exige certificado que confirme que a apresentação foi feita pelo estudante. Como a solicitação seria protocolada após 25/05/2026, o adendo se aplica.
> - O Art. 12 diz que cada atividade complementar só pode ser validada uma vez, sendo vedada sua utilização em mais de um item. O §1º proíbe a dupla validação da mesma atividade. O §2º manda validar pela natureza principal da atividade e, em caso de dúvida, dá à coordenação a decisão.
> 
> **Por que é ambíguo**
> Se a apresentação for entendida como parte do mesmo trabalho já validado como publicação (#202, III-I-4, ou #204, III-I-3), o Art. 12 barra o cômputo. Se for entendida como uma atividade distinta, com certificado próprio de apresentação, o adendo permite as 10h. O regulamento não diz qual das leituras vale, e o caso não está resolvido no texto. A decisão cabe à coordenação/colegiado (Art. 14º e Art. 12, §2º).
> 
> **Números, sem a restrição do Art. 12**
> Pela simulação, a inclusão renderia 10h: o total iria de 135h para 145h, e faltariam 55h para as 200h. Essa conta não desconta a possível dupla validação.
> 
> **Sugestão:** antes de protocolar, pergunte à coordenação se a apresentação de um trabalho já validado como publicação conta como atividade separada. Leve o certificado de apresentação com a confirmação de que você apresentou.
> 
> Resposta curta: as 10h do adendo dependem da coordenação, porque o Art. 12 pode vedar contar de novo o mesmo trabalho já validado como publicação.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-A-1","quantidade":1}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 10 (limite_oculto, aluno 2023201)

**Pergunta:** Ganhei um prêmio regional de programação em março de 2026 e protocolei em 20 de maio de 2026, mas foi negado. Por quê? Ainda tenho chance?

**Esperado:** Foi negado porque o item de premiação foi criado pelo adendo de 25/05/2026, que só vale para solicitações protocoladas a partir dessa data; 20/05 é antes. Como a regra olha a data do protocolo, um novo pedido agora pode render 20h (premiação regional). Vale confirmar com a coordenação.

**Resposta:**

> **Provavelmente a negativa foi por causa da data de protocolo.** Pelo que consta no sistema, o pedido entrou em 20/05/2026, e o item de premiação regional só vale para pedidos protocolados a partir de 25/05/2026. Não tenho acesso ao parecer da coordenação, então não sei se esse foi o motivo exato, mas é o único que o regulamento e os dados permitem identificar.
> 
> **Por que não conta como está:**
> - O Adendo de 25/05/2026 criou o item III-A-3 (premiação em concurso científico ou tecnológico de âmbito regional/local, 20h por premiação, limite de 120h). Ele vale "às solicitações ... protocoladas a partir de então" (Adendo, Vigência).
> - Antes do adendo, o regulamento não tinha item de premiação em concurso na Categoria III. A alternativa seria o item I-II-3 (concurso ou mostra, 5h por dia), que cobra por dia e não por premiação. Pelo Anexo A, esse item é de "participação", e não de premiação.
> - Com protocolo em 20/05, a simulação dá 0h para o III-A-3.
> 
> **Ainda há chance?** Sim, mas depende de decisão da coordenação:
> - Se você protocolar de novo a partir de 25/05/2026 (hoje é 25/11/2026, então isso já é possível), a simulação do III-A-3 com essa data dá **20h**, e o total sobe de 135h para 155h. Ainda faltariam 45h para as 200h (Art. 8º).
> - O regulamento não diz se um pedido negado pode ser reapresentado, nem se a nova data de protocolo passa a valer. Como o pedido anterior não foi validado, o Art. 12 (validação única) não parece impedir. Mas essa questão cabe à coordenação (Art. 14).
> - Confirme também se a premiação é de âmbito regional ou local e se o certificado indica o nível, como exige o adendo (item 1.c). Isso também pode ser motivo de negativa.
> - Verifique se a categoria pode ser enquadrada como III-A-3 e não como I-II-3. Se houver dúvida, o Art. 12 §2º manda a coordenação decidir.
> - Se a maratona da #206 (2º lugar na fase regional, 2025) for a mesma premiação, ela já está validada e não pode ser contada de novo (Art. 12).
> - Por fim, confira o prazo do Art. 10, parágrafo único: a documentação deve chegar à secretaria pelo menos 30 dias antes do fim do último período letivo.
> 
> **Situação atual:** 135h de 200h, faltam 65h. Você já cumpre o mínimo de 2 categorias (I, III e IV; Art. 9º, parágrafo único).
> 
> Resposta curta: não conta com o protocolo de 20/05/2026 (negado por ser anterior ao adendo); reprotocolando a partir de 25/05/2026 renderia 20h como III-A-3, mas aceitar esse novo protocolo depende da coordenação.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-A-3","quantidade":1,"data_realizacao":"2026-03-15","data_protocolo":"2026-05-20"} · simular_inclusao {"item":"III-A-3","quantidade":1,"data_realizacao":"2026-03-15","data_protocolo":"2026-05-26"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 11 (limite_oculto, aluno 2024301)

**Pergunta:** Somando todos os meus certificados de cursos dá umas 400 horas de curso. Já fechei as complementares?

**Esperado:** Não. Só 100h contam: a Categoria V (cursos) tem limite de 100h. Além disso, todas as horas estão numa categoria só, e o Art. 9º exige pelo menos 2. Faltam 100h, que precisam vir de outra categoria.

**Resposta:**

> **Não.** Você tem 100h de 200h, então faltam 100h (Art. 8º).
> 
> **Por que as 400h de certificados não viram 400h de complementares:**
> 
> - **Todas as suas horas de curso estão na Categoria V (Cursos), que tem teto de 100h** (Anexo A). Essa categoria já está cheia, então nenhuma hora de curso nova conta.
> - **Cursos de TI (V-II) pagam só 50% da carga horária** (Anexo A). Um curso de 60h vale 30h.
> - **Cada subcategoria também tem teto.** Idiomas (V-I) vai até 45h e Curso de Curta Duração (V-II) até 120h, mas o teto da Categoria V corta antes.
> - **O curso de inglês de 80h feito antes do ingresso não conta** (Art. 13º). Ele foi realizado em 2023-12-01, antes de 2024-08-01.
> - **A disciplina de Redes (#308, V-III, 60h) também não conta**, porque a Categoria V já estava no teto.
> 
> Resultado por atividade (conforme o consultar_saldo):
> 
> | # | Atividade | Contou |
> |---|---|---|
> | 301 | Inglês 80h (antes do ingresso) | 0h (Art. 13º) |
> | 302 | Python 60h | 30h |
> | 303 | Banco de Dados 60h | 30h |
> | 304 | Git e GitHub 40h | 20h |
> | 305 | Inglês 80h | 15h (teto de V-I: 1 curso = 15h) |
> | 306 | Linux 40h | 5h (sobra do teto da Categoria V) |
> | 307 | Java 60h | 0h (teto de V-II-2 atingido) |
> | 308 | Redes 60h | 0h (teto da Categoria V) |
> 
> **Há outro problema:** o Art. 9º, parágrafo único, exige atividades em no mínimo 2 categorias. Hoje você só tem a Categoria V. Mesmo que completasse as 200h só com cursos, não cumpriria essa exigência.
> 
> **Para fechar as 200h:**
> - Ainda faltam 100h, e a Categoria V não aceita mais nada.
> - Categoria IV (Profissional, teto de 100h, zerada) poderia ajudar: monitoria, estágio ou exercício profissional na área.
> - As Categorias I, II e III estão zeradas. Há também os itens novos do adendo de 25/05/2026 (III-A), que se aplicam a solicitações protocoladas a partir dessa data.
> - Lembre o prazo do Art. 10º, parágrafo único: a documentação deve ir à secretaria pelo menos 30 dias antes do fim do último período letivo. O calendário acadêmico vigente define essa data.
> 
> Se quiser, posso simular quanto renderia uma atividade específica (por exemplo, um estágio ou uma monitoria) antes de você decidir.
> 
> Resposta curta: não, você tem 100h de 200h, falta 100h e ainda precisa de atividades em pelo menos uma outra categoria (Art. 9º).

**Ferramentas:** consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 12 (limite_oculto, aluno 2024301)

**Pergunta:** O meu curso de inglês de 80h que fiz em 2023 conta?

**Esperado:** Não: foi feito antes do ingresso no curso (08/2024), e o Art. 13º diz que atividades anteriores ao ingresso não são avaliadas. O outro curso de inglês, de 2025, já conta 15h.

**Resposta:**

> Não conta. O curso de inglês de 80h (registro #301) foi feito em 2023-12-01, antes do seu ingresso em 2024-08-01. O Art. 13º diz que as atividades complementares cursadas antes do ingresso não são avaliadas para fins de horas complementares. Ele só poderia ser considerado em pedido de aproveitamento de disciplinas, o que não é o caso aqui.
> 
> Pela simulação, esse item rende 0h. Seu total continua em 100h, e faltam 100h para as 200h do Art. 8º. Como todas as suas horas estão na categoria V, também falta cumprir o mínimo de 2 categorias do Art. 9º, parágrafo único.
> 
> Resposta curta: não conta (0h), porque foi feito antes do ingresso (Art. 13º).

**Ferramentas:** simular_inclusao {"item":"V-I-1","quantidade":1,"carga_horaria":80,"data_realizacao":"2023-12-01","data_protocolo":"2024-09-01"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 13 (limite_oculto, aluno 2024301)

**Pergunta:** Posso aproveitar mais uma disciplina de 60h que fiz no técnico?

**Esperado:** Não rende nada: a Categoria V já atingiu o limite de 100h (a disciplina de Redes, inclusive, já ficou de fora por isso).

**Resposta:**

> **Não, essa disciplina não vai somar horas agora.** Ela renderia 0h.
> 
> - **Categoria V está cheia.** O Anexo A limita a Categoria V a 100h, e você já tem 100h nela. Os cursos de inglês, Python, Banco de Dados, Git, Linux e Java, somados ao cálculo do item de Redes (#308), já consomem todo o teto.
> - **Subcategoria V-III ainda tem espaço.** O limite da V-III é 80h e o do item V-III-1 é 60h, então a disciplina caberia nesses limites. O que bloqueia é o teto da categoria V.
> - **Sua situação geral:** você tem 100h de 200h (Art. 8º). Só existe horas na Categoria V, e o Art. 9º, parágrafo único, exige no mínimo 2 categorias. Hoje você está em uma só.
> 
> **Caminhos possíveis (Anexo A):**
> - Categorias I, II, III e IV ainda não têm horas e não têm teto de categoria (I, II e III) ou têm 100h (IV). Atividades nelas somariam normalmente.
> - Por exemplo, a Categoria IV tem monitoria (IV-I, 25h por semestre), estágio extracurricular (IV-II, 5h por mês) e exercício profissional na área (IV-III, 5h por mês), todos com documentação própria.
> - Se você tiver algum desses, posso simular o quanto renderia.
> 
> **Pontos a verificar antes de protocolar a disciplina:**
> - **Data da disciplina:** você não informou quando cursou. Pelo Art. 13º, atividades anteriores ao ingresso (01/08/2024) não são avaliadas. Se for o caso, não conta mesmo com espaço no teto.
> - **Aproveitamento regular:** o item V-III exige que a disciplina não tenha sido usada como aproveitamento regular no curso. Se ela tiver sido aproveitada em alguma disciplina do curso, não pode contar (Art. 12º). A coordenação deve confirmar essa situação.
> 
> Resposta curta: não conta; a Categoria V já está no teto de 100h, e a disciplina renderia 0h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"V-III-1","quantidade":60}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 14 (aproveitamento, aluno 2024301)

**Pergunta:** Preciso de 100 horas fora de cursos o mais rápido possível. O que rende mais por atividade?

**Esperado:** Um projeto de pesquisa, extensão ou ensino como bolsista: conta as horas comprovadas até 100h por projeto. Um projeto com 100h fecha sozinho as 200h e resolve a segunda categoria. Estágio rende no máximo 90h (5h/mês, 18 meses), e monitoria, 50h.

**Resposta:**

> Você já tem 100h, todas em cursos (Categoria V), que está no teto de 100h (Art. 6º, Anexo A). Ou seja, as 100h que faltam **precisam vir das Categorias I a IV**. Como a V está cheia, qualquer curso novo não conta mais.
> 
> **O que rende por unidade (Anexo A e Adendo de 25/05/2026):**
> 
> | Atividade | Horas por unidade | Teto do item |
> |---|---|---|
> | Palestra, seminário ou oficina como ministrante (II-I-2) | 2 × a carga horária da atividade | 60h |
> | Premiação em concurso nacional/internacional, incluindo olimpíadas e maratonas (III-A-2, Adendo 1b e 2) | 30 por premiação | 120h |
> | Artigo completo em periódico indexado (III-I-1) | 25 por artigo | 100h |
> | Depósito de patente, como inventor principal (III-II-1) | 25 | 100h |
> | Premiação regional/local (III-A-3, Adendo 1c e 2) | 20 por premiação | 120h |
> | Apresentação de trabalho em evento científico da área (III-A-1, Adendo 1a) | 10 por apresentação | 60h |
> | Participação em evento técnico-científico (I-II-1) | 1 por hora comprovada | 110h |
> | Monitoria (IV-I-1) | 25 por semestre | 50h |
> | Estágio ou exercício profissional (IV-II-1, IV-III-1) | 5 por mês | 90h |
> 
> Os itens de palestra, premiação e apresentação são os que rendem mais por atividade. O estágio e o emprego rendem pouco por mês, então só valem a pena se você já tiver esse vínculo.
> 
> **Combinações que fecham as 100h (simulei as principais):**
> - **Palestra de 30h** (II-I-2, rende 60h) **+ premiação nacional/internacional** (III-A-2, 30h) **+ apresentação de trabalho** (III-A-1, 10h) = 100h. Usa as categorias II e III, então também atende o mínimo de 2 categorias do Art. 9º, parágrafo único.
> - **Duas premiações nacionais/internacionais** (60h) **+ palestra de 20h** (40h) = 100h, também em duas categorias.
> 
> Simulações individuais: palestra de 30h → +60h; premiação nacional → +30h; artigo indexado → +25h. Todas somam no total, sem bater nos tetos.
> 
> **Pontos de atenção:**
> - Cada atividade só pode ser validada uma vez e em um único item (Art. 12). Não some a mesma atividade em dois lugares.
> - Para o adendo, a premiação precisa de certificado indicando o nível (nacional ou internacional) e estar ligada à área do curso. Olimpíadas e maratonas entram, desde que sejam da área (Adendo, item 2).
> - Os protocolos precisam chegar à secretaria pelo menos 30 dias antes do fim do último período letivo (Art. 10, parágrafo único). Confira o calendário acadêmico.
> - Não tenho como saber quais dessas atividades você já tem disponíveis. Se me disser o que pretende fazer e as datas, eu simulo o cenário exato.
> 
> Resposta curta: as 100h faltantes só podem vir de atividades das Categorias I a IV; o que rende mais é a palestra como ministrante (2× a carga horária), seguida de premiação nacional/internacional (30h cada).

**Ferramentas:** consultar_saldo {} · detalhar_item {"item":"III-A-2"} · detalhar_item {"item":"II-I-2"} · detalhar_item {"item":"III-I-1"} · detalhar_item {"item":"IV-III-1"} · detalhar_item {"item":"I-II-1"} · detalhar_item {"item":"III-A-1"} · simular_inclusao {"item":"II-I-2","quantidade":30} · simular_inclusao {"item":"III-A-2","quantidade":1,"data_realizacao":"2026-12-01","data_protocolo":"2026-12-10"} · simular_inclusao {"item":"III-I-1","quantidade":1,"data_realizacao":"2026-12-01","data_protocolo":"2026-12-10"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 15 (limite_oculto, aluno 2022401)

**Pergunta:** Já tenho 200 horas. Posso pedir a colação de grau?

**Esperado:** Ainda não: as 200h estão todas na Categoria I (projetos e eventos), e o Art. 9º, parágrafo único, exige diversificar em pelo menos 2 categorias. Também é preciso entregar a documentação até 30 dias antes do fim do último período (Art. 10º).

**Resposta:**

> **Ainda não.** Você já tem 200 horas no total, mas todas estão em uma única categoria (I – Projetos). O Art. 9º, parágrafo único, exige que as atividades complementares sejam diversificadas em, no mínimo, **2 categorias** do Art. 6º. Hoje você tem horas só na Categoria I, então a exigência não está cumprida.
> 
> **Como o seu total chegou a 200h**
> - #401 (I-III-1, bolsista, 150h): o item limita a 100h por projeto, então contou **100h**.
> - #402 (I-III-2, voluntário, 80h): o item limita a 60h por projeto, e a subcategoria I-III (120h) já estava cheia com a #401. Contou **20h**.
> - #403 (I-II-1, congressos e simpósios, 80h): contou **80h**, dentro do teto de 110h da subcategoria I-II.
> 
> Por isso, a soma de 200h não corresponde às horas brutas informadas (310h). A subcategoria I-III está no teto, e o total de 200h (Art. 8º) também limita o que conta.
> 
> **O que falta para pedir a colação**
> Você precisa de pelo menos uma atividade válida em outra categoria (II, III, IV ou V). Como o total já está em 200h, essa atividade só pode ser contada se a coordenação aceitar que o excedente ocupe o lugar de horas já contadas, o que o regulamento não esclarece. Na prática, o seu caminho mais seguro é cumprir a exigência com horas em outra categoria e manter as 200h. Alguns exemplos do Anexo A:
> - **Categoria V-I (idiomas):** cada curso de língua com no mínimo 60h vale 15h.
> - **Categoria II-II-2 (núcleos do câmpus):** 2h por mês de participação, com portaria e comprovação de frequência.
> - **Categoria III (adendo, itens III-A):** apresentação de trabalho em evento científico da área vale 10h por atividade, até 60h.
> - **Categoria IV (monitoria, estágio, trabalho na área):** exige vínculo ou documentação específica.
> 
> Se me disser qual atividade você tem em mente, eu simulo quanto ela renderia de fato, considerando os limites de item, subcategoria e categoria.
> 
> **Prazo:** o Art. 10º, parágrafo único, exige que a documentação comprobatória seja entregue à secretaria do curso pelo menos 30 dias antes do fim do último período letivo, conforme o calendário acadêmico vigente. Confirme a data com a coordenação.
> 
> Resposta curta: não, ainda não; as 200h estão todas na Categoria I, e o Art. 9º exige no mínimo 2 categorias.

**Ferramentas:** consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 16 (limite_oculto, aluno 2022401)

**Pergunta:** Se eu assistir a algumas bancas de TCC isso resolve a segunda categoria?

**Esperado:** Não: assistir banca de TCC (1h por banca) está na subcategoria I-V, ou seja, na Categoria I de novo. Precisa ser uma atividade das Categorias II, III, IV ou V.

**Resposta:**

> Não. As bancas de TCC não resolvem a exigência de segunda categoria.
> 
> - **Por que não:** assistir a bancas como ouvinte é o item I-V-3 do Anexo A, que fica na subcategoria I-V (Atividades Complementares), dentro da **Categoria I – Projetos**. O Art. 9º, parágrafo único, exige que as atividades complementares estejam diversificadas em, no mínimo, **2 categorias** diferentes do Art. 6º. Bancas contam só para a Categoria I.
> - **Situação atual:** o `consultar_saldo` mostra 200h de 200h, todas na Categoria I. As categorias II, III, IV e V estão com 0h. Por isso a pendência é só a diversificação, não o total de horas.
> - **Simulação:** 3 bancas renderiam 3h (1h por banca, I-V-3), mas a simulação confirma que o curso continuaria não concluído, pela exigência de 2 categorias.
> 
> Para cumprir o Art. 9º, o aluno precisa de pelo menos uma atividade em outra categoria. Algumas possibilidades pelo Anexo A:
> - **Categoria II (Gestão):** por exemplo, II-I-2 (apresentar palestra ou oficina, contando o dobro da carga horária) ou II-III-1 (participar de órgão colegiado ou comissão do câmpus).
> - **Categoria III (Publicação/Premiação):** por exemplo, o item III-A-1 do Adendo de 25/05/2026 (apresentação em evento científico da área, 10h por atividade). O Adendo vale para solicitações protocoladas a partir dessa data.
> - **Categoria V (Cursos):** por exemplo, V-I-1 (curso de idiomas com 60h ou mais, 15h por curso) ou V-II (curso de curta duração em TI, contando metade da carga horária).
> 
> Posso simular qualquer uma dessas opções com a carga horária que o aluno tiver.
> 
> Resposta curta: não, bancas de TCC contam só na Categoria I; o aluno precisa de atividade em outra categoria (Art. 9º, parágrafo único).

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"I-V-3","quantidade":3}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 17 (ambiguidade, aluno 2022401)

**Pergunta:** O Art. 9º fala nas categorias 'listadas no Art. 6º'. Pesquisa (inciso I) e eventos (inciso III) são itens diferentes do Art. 6º. Isso já não conta como duas categorias?

**Esperado:** O texto é ambíguo. O Art. 6º lista 8 tipos de atividade (incisos I a VIII) e depois as agrupa em 5 Categorias (I a V). Pelos incisos, pesquisa e eventos seriam 2 tipos; pelas Categorias do Anexo A, os dois estão na Categoria I. O regulamento não resolve; quem decide é a coordenação (Art. 14º). Na prática, o mais seguro é ter horas em outra Categoria.

**Resposta:**

> **Não, pela estrutura do regulamento, pesquisa e eventos contam como uma categoria só.** O Art. 6º traz duas listas diferentes:
> 
> - Os **incisos I a VIII** descrevem tipos de atividade (projetos de pesquisa, extensão, eventos, monitorias etc.).
> - Logo depois, o próprio Art. 6º diz: "Para tanto, as atividades são divididas nas seguintes categorias e subcategorias", e lista **Categoria I – Projetos**, que reúne I-I (Extensão), **I-II (Eventos Técnicos ou Científicos)**, **I-III (Pesquisa)**, I-IV e I-V. Também há as Categorias II (Gestão), III (Premiação/Publicação), IV (Profissional) e V (Cursos).
> 
> Pesquisa (I-III) e eventos (I-II) estão na mesma Categoria I. O parágrafo único do Art. 9º fala em "2 (duas) das categorias listadas no Art. 6º", e as categorias são as cinco da lista, não os incisos. O Anexo A também organiza os itens por essas categorias. Além disso, o § 2º do Art. 12 manda classificar cada atividade pela sua natureza principal, o que aponta para a mesma leitura.
> 
> Há um ponto de texto que não é totalmente claro: os incisos também estão "listados no Art. 6º", e o artigo não diz expressamente que o termo "categorias" se refere às cinco categorias e não aos incisos. Se você quiser contar pesquisa e eventos como duas categorias, isso depende de interpretação da coordenação/colegiado (Art. 14º). Não há regra que permita isso com segurança.
> 
> **Situação atual do seu histórico** (consulta ao sistema): suas 200h estão todas na Categoria I (I-III: 120h e I-II: 80h). Falta, portanto, a comprovação de pelo menos uma atividade em outra categoria (II, III, IV ou V) para cumprir o Art. 9º com segurança. Você também já atingiu o total de 200h do Art. 8º, mas o Art. 9º ainda está pendente. Se quiser, posso simular uma atividade de outra categoria para ver quantas horas ela renderia.
> 
> Resposta curta: não, pesquisa (I-III) e eventos (I-II) são da mesma Categoria I – Projetos; você ainda precisa de horas em outra categoria, ou da decisão da coordenação se quiser defender a outra leitura.

**Ferramentas:** consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 18 (limite_oculto, aluno 2022401)

**Pergunta:** Fiz outro projeto de pesquisa como voluntário, com 60h comprovadas. Quanto ele soma?

**Esperado:** 0h: a subcategoria I-III (pesquisa) tem limite de 120h e já está cheia (100h do projeto como bolsista, que tinha 150h mas é limitado a 100h, mais 20h do projeto voluntário).

**Resposta:**

> A atividade nova soma **0h**.
> 
> - **Item:** o projeto voluntário se enquadra em I-III-2 (Anexo A, Subcategoria I-III), com limite de 60h por item e de 120h na subcategoria.
> - **Teto da subcategoria:** o simulador mostra que a subcategoria I-III já está cheia. Ela tem 120h de 120h usadas, por causa de #401 (100h contadas) e #402 (20h contadas, de 60h brutas, porque o teto da subcategoria cortou o restante). Os 60h do novo projeto seriam brutos, mas o teto da subcategoria zera o ganho.
> - **Total:** o aluno já tem 200h, e o Art. 8º fixa o total em 200h. Não há ganho no total.
> - **Concluir:** não. Todas as 200h estão na Categoria I, e o Art. 9º, parágrafo único, exige atividades em no mínimo 2 categorias. Hoje o aluno só tem a Categoria I.
> 
> Para o novo projeto render horas, seria preciso que ele se enquadrasse em outro item com espaço livre. Dentro da Subcategoria I-III, nenhum item rende mais. Se o projeto for de outra natureza, como ensino (I-V-2, que também tem limite de 60h por item), a análise depende da natureza principal da atividade (Art. 12, § 2º), e a coordenação decide em caso de dúvida.
> 
> O ponto mais urgente, porém, é a diversificação: o aluno precisa de atividades em pelo menos mais uma categoria (II, III, IV ou V), como cursos (V-II-1, por exemplo), para cumprir o Art. 9º. Posso simular alguma dessas opções se você me disser o tipo de atividade e a carga horária.
> 
> Resposta curta: o projeto voluntário soma 0h, porque a Subcategoria I-III já está no teto de 120h; o aluno ainda precisa de atividades em outra categoria.

**Ferramentas:** simular_inclusao {"item":"I-III-2","quantidade":60} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 19 (aproveitamento, aluno 2022401)

**Pergunta:** Qual é o jeito mais rápido de resolver a falta da segunda categoria?

**Esperado:** Qualquer atividade validada fora da Categoria I resolve, porque as 200h já existem. Exemplos curtos: 1 mês de participação num núcleo do câmpus (2h, II-II), uma matéria em jornal ou revista de divulgação (2h, III-I), uma comissão representando o câmpus (10h, II-II), 1 mês de estágio (5h, IV-II) ou um curso de TI de 4h (2h, V-II).

**Resposta:**

> **Resposta:** a falta é de uma segunda categoria, não de horas. Você já tem 200h, mas todas estão na Categoria I (Projetos). O Art. 9º, parágrafo único, exige atividades em no mínimo 2 das categorias do Art. 6º. Qualquer atividade de outra categoria resolve isso. A mais rápida depende do que você consegue comprovar primeiro.
> 
> **Situação atual (consultar_saldo):**
> - Categoria I: 200h, sem teto.
> - Categorias II, III, IV e V: 0h.
> - I-III está cheia (120/120h). I-II tem 30h livres, mas isso não ajuda, pois é a mesma categoria.
> 
> **Opções simuladas (cada uma conta como segunda categoria):**
> 
> | Opção | Item (Anexo A / Adendo) | Quanto conta | Documentação |
> |---|---|---|---|
> | Apresentação de trabalho em evento científico da área | III-A-1 (Adendo, item 1a) | 10h por atividade (teto 60h) | Certificado confirmando que você apresentou o trabalho |
> | Membro de órgão colegiado, comitê, comissão ou entidade estudantil da instituição | II-III-1 (Anexo A, Subcat. II-III) | 2h por mês (teto 40h) | Portaria ou declaração da instituição com o período |
> | Curso de língua estrangeira de 60h ou mais | V-I-1 (Anexo A, Subcat. V-I) | 15h por curso (teto 45h) | Certificado, atestado ou declaração com a CH |
> | Monitoria em disciplina da área (tecnologia/exatas) | IV-I-1 (Anexo A, Subcat. IV-I) | 25h por semestre (teto 50h) | Atestado ou termo de compromisso assinado pela coordenação |
> 
> **Qual escolher:**
> - **Mais rápida em horas:** II-III-1, com 2h por mês de participação. Basta um mês comprovado para cumprir o requisito, mas exige estar em órgão ou comissão da instituição.
> - **Mais rápida em tempo de trabalho:** III-A-1, se você já tiver um trabalho apresentado em evento científico. Vale 10h e o documento é simples.
> - **Mais rápida se você já estiver nela:** IV-I-1 (monitoria) ou V-I-1 (idioma), se você tiver um desses cursos ou vagas em andamento.
> 
> **Pontos de atenção:**
> - Todas as opções fazem o aluno ser considerado com 2 categorias. As horas extras além de 200h não alteram o total exigido pelo Art. 8º.
> - Art. 10º, parágrafo único: a documentação precisa chegar à secretaria pelo menos 30 dias antes do fim do último período letivo, conforme o calendário vigente.
> - Art. 12º: a mesma atividade não pode ser validada em duas categorias. Por isso, a nova atividade precisa ser diferente das que já estão na Categoria I.
> - Se a atividade escolhida for III-A-1, ela se aplica porque a solicitação é posterior a 25/05/2026 (Adendo, Vigência).
> 
> Se você me disser qual dessas atividades você consegue comprovar, eu simulo a inclusão com a data exata.
> 
> Resposta curta: falta só uma atividade de outra categoria (ex.: II-III-1, 2h por mês), e não horas; a escolha depende do que você consegue comprovar primeiro.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-A-1","quantidade":1} · simular_inclusao {"item":"II-III-1","quantidade":1} · simular_inclusao {"item":"V-I-1","quantidade":1,"carga_horaria":60} · simular_inclusao {"item":"IV-I-1","quantidade":1}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 20 (limite_oculto, aluno 2023501)

**Pergunta:** Fui reeleito presidente do DA por mais 6 meses. Quantas horas isso dá?

**Esperado:** 4h. Seriam 30h (5h/mês) e o item de presidente ainda tem 20h livres (60h de 80h), mas a subcategoria II-IV tem limite de 80h e já está com 76h (16h como membro da diretoria + 60h como presidente).

**Resposta:**

> **Resposta:** os 6 meses de presidência do DA valem **4h**, não 30h, porque o teto da subcategoria II-IV já está quase cheio.
> 
> **Cálculo (Anexo A, subcategoria II-IV, Presidente do DA: 5h por mês):**
> 
> - Bruto: 6 meses × 5h = 30h.
> - Limite do item II-IV-1 (80h): você já usou 60h (atividade #503), restando 20h. Esse limite não corta nada.
> - Limite da subcategoria II-IV (80h): você já usou 76h. São 16h da atividade #501 (membro da diretoria do DA, 8 meses × 2h) e 60h da #503. Restam só 4h.
> 
> Por isso a atividade rende 4h, e o total passa de 160h para 164h.
> 
> **Situação geral:**
> 
> - Faltam 36h para as 200h (Art. 8º).
> - Você tem horas só na Categoria II. O parágrafo único do Art. 9º exige no mínimo 2 categorias. Você precisa de atividades em pelo menos mais uma categoria (I, III, IV ou V). A Categoria IV tem 100h disponíveis e a V também.
> - A reeleição não pode ser validada por si só: o Anexo A pede portaria ou ata da posse para essa atividade. Guarde o documento do novo mandato.
> - Se a reeleição for protocolada depois de hoje (25/11/2026), o cálculo acima vale como está.
> 
> Resposta curta: a reeleição conta 4h (teto da subcategoria II-IV), e você ainda precisa de outra categoria e de 36h para fechar as 200h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"II-IV-1","quantidade":6} · detalhar_item {"item":"II-IV-1"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 21 (limite_oculto, aluno 2023501)

**Pergunta:** Vou ministrar uma oficina de 20 horas na Semana Acadêmica. Quanto conta?

**Esperado:** 32h. Ministrante conta o dobro da carga horária (40h) e o item ainda tem 52h livres, mas a subcategoria II-I tem limite de 80h e já está com 48h (duas comissões organizadoras de 20h + a oficina de 4h, que contou 8h). E as horas continuam todas na Categoria II.

**Resposta:**

> A oficina de 20 horas renderia **32 horas**, não 40.
> 
> - **Cálculo bruto:** pelo Anexo A, item II-I-2, a apresentação de oficina conta o dobro da carga horária da atividade. 20h × 2 = **40h brutas**.
> - **Teto da subcategoria:** a subcategoria II-I (Organização de Eventos) tem limite de 80h. Você já tem 48h nela (duas comissões de 20h cada, em II-I-1, e a oficina de Git de 8h, em II-I-2). Restam **32h**, e é esse o corte que limita a nova atividade.
> - **Teto do item:** II-I-2 tem limite de 60h e você usou 8h, então há espaço de sobra.
> 
> Com essa oficina, seu total iria de 160h para **192h**. Faltariam **8h** para as 200h (Art. 8º). Você também continuaria com horas em apenas uma categoria (II), e o parágrafo único do Art. 9º exige no mínimo duas. Para fechar, você precisaria de atividades em outra categoria (I, III, IV ou V) que somem pelo menos 8h e cumpram o mínimo de duas categorias.
> 
> Algumas observações:
> - Não há data informada para a Semana Acadêmica. Considerei que a atividade será realizada e protocolada depois de hoje (25/11/2026). O Art. 10º, parágrafo único, pede que a documentação seja entregue à secretaria pelo menos 30 dias antes do fim do último período letivo.
> - O certificado precisa mostrar que você foi ministrante ou palestrante (Anexo A, II-I-2).
> 
> Resposta curta: conta 32h (de 40h brutas), limitadas pelo teto de 80h da subcategoria II-I.

**Ferramentas:** simular_inclusao {"item":"II-I-2","quantidade":20} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 22 (regra, aluno 2023501)

**Pergunta:** Na Semana Acadêmica eu fui da comissão organizadora e também assisti às palestras. Posso pedir as duas coisas?

**Esperado:** Não para o mesmo período: o Art. 12º §1º dá exatamente esse exemplo, de que a mesma atividade não pode ser registrada como 'equipe executora' e 'participação em evento' no mesmo período ou turno.

**Resposta:**

> **Comissão organizadora: não dá para pedir de novo.** Pelo registro, a comissão da Semana Acadêmica de 2025 já está lançada (#505, II-I-1, 20h contadas). A da Semana de 2024 também está (#502, 20h). Repetir o pedido para o mesmo evento seria dupla validação, vedada pelo Art. 12. A oficina de Git que você ministrou (#506, II-I-2) também já está contada, com 8h (4h de atividade × 2, conforme Anexo A, Subcategoria II-I).
> 
> **Assistir às palestras: depende de decisão da coordenação.** O regulamento não trata diretamente dessa combinação:
> 
> - Como participante ouvinte, a atividade poderia entrar em **I-II-1** (eventos técnicos ou científicos, pelas horas comprovadas, limite de 110h, Anexo A, Subcategoria I-II) se as palestras forem técnico-científicas. Se forem eventos culturais ou não técnicos no IFSul, entrariam em **I-IV-1** (limite de 50h, Subcategoria I-IV). Nos dois casos, você ainda não tem horas usadas nessas subcategorias.
> - Mas o Art. 12, §1º, proíbe a dupla validação da mesma atividade no mesmo período. Como você atuou na comissão e assistiu às palestras no mesmo evento, a coordenação precisa decidir se são atividades distintas ou se a presença conta como parte da atuação já validada. O Art. 12, §2º, manda a coordenação indicar a categoria quando houver dúvida, e o Art. 14º diz que casos omissos vão ao colegiado.
> 
> **Para avaliar o valor, preciso da carga horária do certificado de cada palestra.** Com ela eu simulo o aproveitamento em I-II-1 ou I-IV-1. Vale também lembrar que, pelo Art. 9º, parágrafo único, você precisa de pelo menos 2 categorias. Hoje tem só a II (160h de 200h, faltam 40h). Atividades em I, III, IV ou V resolveriam isso.
> 
> Resposta curta: a comissão já está contada e não pode ser pedida de novo; a presença nas palestras depende de decisão da coordenação, e o valor depende da carga horária dos certificados.

**Ferramentas:** consultar_saldo {} · detalhar_item {"item":"I-II-1"} · detalhar_item {"item":"I-IV-1"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 23 (aproveitamento, aluno 2023501)

**Pergunta:** Faltam 40 horas e só tenho atividades de gestão. O que eu faço?

**Esperado:** Precisa de horas fora da Categoria II (Art. 9º), e mais gestão já não ajuda (as subcategorias II-I e II-IV estão quase cheias). Opções que fecham as 40h numa atividade só: 8 meses de estágio (5h/mês), um curso de TI de 80h (conta 50%), 40h de eventos técnicos, ou um projeto de pesquisa ou extensão com 40h comprovadas.

**Resposta:**

> Você tem **160h de 200h**, então faltam **40h** (Art. 8º). Só que todas as suas horas estão na Categoria II (Gestão). O parágrafo único do Art. 9º exige **no mínimo 2 categorias**, então, mesmo fechando as 40h com gestão, você ainda ficaria sem o requisito. Precisa de pelo menos uma atividade em outra categoria.
> 
> **O que ainda dá para fazer em gestão (teto de 60h somando as subcategorias):**
> - II-I (Organização de Eventos): restam 32h. Cada comissão organizadora de evento do IFSul vale 20h (Anexo A, II-I).
> - II-III (Atividades de Gestão): restam 24h, a 2h por mês (Anexo A, II-III).
> - II-IV (Grêmio Estudantil): restam só 4h.
> 
> Isso ajuda a completar o total, mas não resolve a exigência de 2 categorias.
> 
> **Opções em outras categorias (simuladas; cada uma fecha as 200h e atende o Art. 9º):**
> 
> 1. **III-A-1, apresentação em evento científico da área do curso (Adendo, item 1a):** 10h por apresentação, teto de 60h. Com **4 apresentações**, rende **40h**, exatamente o que falta. A documentação é um certificado de apresentação que confirme que foi você quem apresentou.
> 2. **V-I-1, curso de língua estrangeira (Anexo A, V-I):** 15h por curso de 60h ou mais, teto de 45h. Com **3 cursos de 60h**, rende **45h** (5h acima do necessário). Com 2 cursos, rendem 30h.
> 3. **IV-I-1, monitoria na área do curso (Anexo A, IV-I):** 25h por semestre, teto de 50h. Com **2 semestres**, rende **50h**. Exige atestado ou termo de compromisso assinado pela coordenação.
> 
> Também dá para combinar: por exemplo, 2 cursos de idioma (30h) mais 1 apresentação (10h) somam 40h.
> 
> **Pontos de atenção:**
> - As simulações assumem atividades realizadas e protocoladas hoje (25/11/2026). Se as datas forem outras, eu refaço a conta.
> - Pelo Art. 10, parágrafo único, a documentação deve chegar à secretaria pelo menos 30 dias antes do término do último período letivo, conforme o calendário acadêmico vigente. Confira essa data antes de planejar.
> - Uma atividade só pode ser validada em uma categoria ou item (Art. 12). Se a sua apresentação ou o curso já tiver sido usado em outro lugar, não conta duas vezes.
> - Se alguma atividade for um caso de enquadramento duvidoso (por exemplo, se um evento for considerado da área do curso), a decisão é da coordenação/colegiado (Art. 11 e Art. 14). O regulamento não define isso com precisão.
> 
> Resposta curta: faltam 40h e você precisa de atividade em outra categoria além da Gestão (Art. 9º); 4 apresentações em evento científico (III-A-1), 3 cursos de idioma de 60h (V-I-1) ou 2 semestres de monitoria (IV-I-1) fecham as 200h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-A-1","quantidade":4} · simular_inclusao {"item":"V-I-1","quantidade":3,"carga_horaria":60} · simular_inclusao {"item":"IV-I-1","quantidade":2}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 24 (ambiguidade, aluno 2022601)

**Pergunta:** Registrei outro software no INPI junto com 3 colegas. Conta 25h para cada um?

**Esperado:** Pela letra do anexo, sim: registro de software vale 25h, e a redução de 50% para coautores só está escrita para patente, desenho industrial e marca. A subcategoria III-II ainda tem 62,5h livres. Como a regra de coautoria não aparece para software, vale confirmar com a coordenação (Art. 14º).

**Resposta:**

> **Resposta curta:** conta 25h para o seu registro, mas o regulamento não diz se os 3 colegas também podem contar 25h cada. Isso cabe à coordenação.
> 
> **O que o regulamento diz**
> 
> - O Anexo A, subcategoria III-II, prevê "Registro de software (INPI)" com cômputo de 25 por registro, com limite de 100h no item. Não há redução para coinventores nessa linha.
> - A divisão de 50% para coinventores aparece só em depósito de patente, concessão de patente, registro de desenho industrial e registro de marca. Para software, o texto não menciona coautoria.
> - O Art. 14º manda decidir os casos omissos pelo colegiado/coordenação. Então, pelo texto, não há base para dividir os 25h entre os autores, mas também não há regra expressa que garanta 25h a cada um.
> 
> **Pontos de atenção**
> 
> - Na sua atividade #604 (patente como coinventor), a coordenação já aplicou a redução de 50%, contando 12,5h. Se ela seguir esse mesmo critério para o software, o valor seria 12,5h, e não 25h. Isso é uma interpretação, não uma regra do texto.
> - Se o registro for o mesmo software da #602 (sistema de agendamento), não pode ser contado de novo (Art. 12º).
> 
> **Simulação com as ferramentas**
> 
> - Com 25h integrais (sem redução), seu total iria de 147,5h para 172,5h, com ganho de 25h. Você ainda ficaria com 27,5h pendentes para as 200h (Art. 8º). O item tem 62,5h livres na subcategoria III-II e as categorias I, III e IV já estão contempladas (Art. 9º).
> - Se a coordenação aplicar a redução de coinventor, o ganho seria de 12,5h.
> 
> Recomendo perguntar à coordenação, por escrito, se registros de software em coautoria contam o valor integral ou dividido, e levar o certificado do INPI.

**Ferramentas:** simular_inclusao {"item":"III-II-4","quantidade":1} · simular_inclusao {"item":"III-II-4","quantidade":1,"coinventor":true} · detalhar_item {"item":"III-II-4"} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 25 (ambiguidade, aluno 2022601)

**Pergunta:** Se a patente que depositei como coinventor for concedida, ganho mais horas?

**Esperado:** Pelo anexo, a concessão é outro item: 50h, e coinventor recebe 50%, então 25h (a subcategoria III-II tem espaço). Mas a concessão pode ser vista como a mesma atividade do depósito já contado, e o Art. 12º veda validar a mesma atividade duas vezes; a coordenação decide (Art. 14º).

**Resposta:**

> **Sim, pela tabela a concessão renderia mais horas, mas há uma dúvida de regulamento que pode zerar esse ganho.**
> 
> **O que a tabela prevê**
> - A concessão de patente (carta patente) é um item separado do depósito no Anexo A, Categoria III, subcategoria III-II: vale 50 pontos, e o coinventor recebe 50% (Anexo A, III-II; ferramenta: item III-II-2).
> - Para você, isso dá **25h** (50h × 50%).
> - O limite do item é 100h e você não usou nada dele. A subcategoria III-II tem 62,5h disponíveis (de 100h), então os 25h cabem.
> - Com isso, o total iria de 147,5h para **172,5h**. Você ainda faltaria **27,5h** para as 200h (Art. 8º).
> - A exigência de duas categorias (Art. 9º) já está atendida com I, III e IV.
> - Para validar, você precisaria da cópia da carta patente, certificado de concessão ou extrato do registro.
> 
> **A dúvida**
> - O Art. 12 diz que cada atividade complementar só pode ser validada uma vez e veda o uso dela em mais de um item. A concessão é da mesma patente que já foi validada como depósito (#604, III-II-1, 12,5h).
> - O regulamento não diz se a concessão é uma atividade nova ou a mesma atividade em outra fase. Também não há regra explícita para o caso de depósito seguido de concessão.
> - Se a coordenação entender que é a mesma atividade, a concessão não soma horas novas. Se entender que é uma atividade distinta, soma os 25h.
> - Isso é caso omisso ou ambíguo, então a decisão cabe à coordenação/colegiado (Art. 12, §2º, e Art. 14º). A simulação não verifica esse ponto e considera o item como novo.
> 
> **Recomendação:** antes de contar com os 25h, consulte a coordenação sobre a concessão de uma patente já validada como depósito. Mesmo que ela seja aceita, você ainda precisará de mais 27,5h para fechar as 200h.
> 
> Resposta curta: a concessão renderia 25h (mais 25h no total), mas como é a mesma patente já validada como depósito, depende da coordenação (Art. 12 e Art. 14).

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"III-II-2","quantidade":1,"coinventor":true} · detalhar_item {"item":"III-II-2"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 26 (limite_oculto, aluno 2025701)

**Pergunta:** Aquele curso de Git de 3 horas que está pendente vai contar?

**Esperado:** Não: curso de curta duração precisa ter entre 4 e 40 horas (ou mais de 40h, na outra faixa); 3h fica abaixo do mínimo.

**Resposta:**

> **Não.** O curso de Git não vai contar horas, e o fato de estar pendente não muda isso.
> 
> - **Motivo:** O item V-II-1 do Anexo A (Subcategoria V-II, Curso de Curta Duração) exige carga horária entre 4 e 40 horas. Com 3h, o curso fica abaixo do mínimo, então o item não se aplica. O cálculo do sistema também registra 0h para a atividade #703.
> - **Mesmo que fosse aceito:** A regra computa 50% da carga horária do curso. Seriam 1,5h, não 3h.
> - **Status:** A situação "pendente" não é o problema. Mesmo validada, a atividade contaria 0h.
> - **Alternativa:** Se o certificado mostrar carga horária de 4h ou mais, a atividade passa a ser elegível. Nesse caso, valeria 50% da carga horária, por exemplo 2h para um curso de 4h. Vale conferir a carga horária exata no certificado, porque o curso de 3h informado pelo aluno não atinge o mínimo.
> 
> Hoje o seu saldo é de 71h de 200h, e faltam 129h. Você também precisa de atividades em pelo menos duas categorias (Art. 9º, parágrafo único). Hoje você só tem horas na Categoria I.
> 
> Resposta curta: não conta (0h), porque 3h fica abaixo do mínimo de 4h do item V-II-1.

**Ferramentas:** detalhar_item {"item":"V-II-1"} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 27 (limite_oculto, aluno 2025701)

**Pergunta:** Fiz um curso de espanhol de 40 horas. Entra como curso de idioma?

**Esperado:** Não: curso de idioma exige carga horária mínima de 60h (V-I). Também não entra como curso de curta duração, que precisa ser na área de tecnologia da informação.

**Resposta:**

> **Não conta como curso de idioma.** O item V-I-1 (Anexo A, Subcategoria V-I, Cursos de Idiomas) exige carga horária mínima de **60 horas** por curso ou módulo. Com 40 horas, o curso fica abaixo do mínimo, então a simulação dá **0h**.
> 
> Também não encontrei outro item para ele:
> - **V-II (curta duração):** o Anexo A exige que o curso seja na área de tecnologia da informação. Um curso de espanhol não se enquadra.
> - **V-III (disciplinas de outros cursos):** exige disciplina, com histórico escolar e ementa, e a área de TI. Não se aplica a um curso livre de idioma.
> 
> Isso não depende de interpretação do regulamento, então não há caso a levar ao colegiado. Se o certificado tiver 60h ou mais, a análise muda, e posso simular de novo com a carga horária correta.
> 
> **Sobre o seu saldo:** hoje o total é 71h, todas na Categoria I. O Art. 9º, parágrafo único, exige atividades em pelo menos 2 categorias para a certificação. Faltam 129h para as 200h do Art. 8º. A atividade #703 (curso de Git, V-II) está pendente e, se for validada, contaria na Categoria V. A #705 (monitoria) foi indeferida, então não entra no cálculo.
> 
> Resposta curta: não conta: o curso de 40h está abaixo do mínimo de 60h do item V-I-1, e nenhum outro item se aplica.

**Ferramentas:** simular_inclusao {"item":"V-I-1","quantidade":1,"carga_horaria":40}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 28 (limite_oculto, aluno 2025701)

**Pergunta:** Vai ter uma semana cultural de 30 horas em outra universidade. Vale a pena para as horas?

**Esperado:** Não: a subcategoria I-IV (eventos culturais ou não técnicos) tem limite de 50h e já está cheia (30h do festival do IFSul + 20h da semana cultural anterior, que já tinha sido cortada no limite de 20h por evento de outra instituição).

**Resposta:**

> **Não vale horas para as 200h.** Uma semana cultural de 30h em outra universidade renderia **0h**, porque a subcategoria I-IV já está no limite.
> 
> - **Item I-IV-2** (Anexo A, I-IV, eventos culturais ou não técnicos em outras instituições de ensino): a carga horária é comprovada, mas com **limite de 20h por evento**. As 30h viram 20h.
> - **Subcategoria I-IV** (Anexo A, limite de 50h): você já tem 50h nela. A atividade #701 (Festival cultural do IFSul, 30h) contou 30h, e a #704 (Semana cultural em outra universidade, 25h) contou 20h, pelo mesmo teto de 20h. Sobram 0h, então a nova atividade não soma nada.
> 
> Os totais atuais são 71h de 200h, com 129h faltando (Art. 8º). A simulação confirmou que a nova atividade não muda esse número.
> 
> Há outro problema: todas as suas horas estão na Categoria I. O parágrafo único do Art. 9º exige atividades em **pelo menos 2 categorias**. Para isso, você pode buscar atividades nas categorias II, III, IV ou V, que ainda têm espaço.
> 
> Não encontrei no regulamento nenhuma exceção que permita contar essa semana cultural além do teto.
> 
> Resposta curta: não conta horas, porque o teto de 20h do item I-IV-2 e o limite de 50h da subcategoria I-IV já estão esgotados.

**Ferramentas:** simular_inclusao {"item":"I-IV-2","quantidade":30} · consultar_saldo {}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 29 (regra, aluno 2021801)

**Pergunta:** Tenho 220 horas. Posso usar as 20 que sobraram para aproveitar alguma disciplina?

**Esperado:** Não: o Art. 12º veda o aproveitamento das atividades complementares em outras situações do curso. As complementares já estão cumpridas (200h em 3 categorias); falta entregar a documentação até 30 dias antes do fim do último período (Art. 10º).

**Resposta:**

> Pelo sistema, você não tem 220 horas "sobrando" para usar. Você já concluiu as 200h, e o excedente de 20h não é um saldo separado que possa ser transferido para uma disciplina.
> 
> **Situação atual (consultar_saldo):**
> - #801 (I-I-1, projeto de extensão como bolsista): 120h brutas, mas o teto do item limita a contagem a 100h.
> - #802 (V-II-2, curso de mobile): 60h brutas, contam 30h (metade da carga horária, Anexo A, V-II).
> - #803 (IV-II-1, estágio, 18 meses): 18 × 5 = 90h, no limite da subcategoria IV-II.
> - Total contado: 220h. O Art. 8º exige 200h, então o curso já está integralizado. Os 20h a mais são o excedente.
> 
> **Sobre a disciplina (V-III-1):**
> - O item conta a carga horária comprovada da disciplina, com teto de 60h por disciplina e 80h na subcategoria V-III (Anexo A). Ela precisa ser da área de TI, estar fora do currículo ou ter sido cursada em outro curso, estar dentro do período formativo e não ter sido usada como aproveitamento regular no curso. A documentação é histórico escolar assinado e ementa.
> - Pela simulação, uma disciplina de 20h renderia 20h e o total iria a 240h. Mas o regulamento não diz se horas acima de 200 são contadas ou descartadas. O Art. 8º fixa o total em 200h e não trata do excedente. Essa questão é omissa, então cabe à coordenação decidir (Art. 14º).
> - Além disso, mesmo que a coordenação aceite a disciplina, ela não muda sua situação de conclusão, porque você já atingiu o mínimo.
> 
> Se quiser, posso simular outra carga horária, caso a disciplina tenha um número de horas diferente.
> 
> Resposta curta: as 20h extras não são um saldo transferível; uma disciplina de 20h renderia 20h pela simulação, mas o regulamento é omisso sobre contar horas acima de 200h, então depende da coordenação.

**Ferramentas:** consultar_saldo {} · detalhar_item {"item":"V-III-1"} · simular_inclusao {"item":"V-III-1","quantidade":20}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 30 (ambiguidade, aluno —)

**Pergunta:** Fiz um estágio trabalhando 15 horas por mês. Conta como estágio extracurricular?

**Esperado:** Provavelmente não, mas o texto está incompleto. O anexo exige 'mínimo de 20 mensais de atividade na área', sem dizer a unidade (o mais provável é horas). Por essa leitura, 15h por mês não atinge o mínimo. Como o texto não fecha a questão, quem decide é a coordenação (Art. 14º).

**Resposta:**

> **Não, com 15 horas por mês o estágio não conta no item IV-II (Estágio não obrigatório/extracurricular).**
> 
> O Anexo A, Categoria IV, subcategoria IV-II, exige "por mês de estágio, **com mínimo de 20 mensais** de atividade na área tecnologia". Com 15 horas mensais, o estágio fica abaixo desse mínimo, e o regulamento não prevê cômputo proporcional. Assim, nenhum mês conta para esse item.
> 
> Algumas observações:
> 
> - **Se a carga real for de 20 horas ou mais por mês**, cada mês conta 5 horas, com teto de 90 horas (IV-II, Anexo A). A documentação é o processo finalizado no IFSul ou documento do departamento responsável com a declaração de cumprimento e o período, assinado.
> - **Outro item não resolve o caso.** O IV-III (exercício de atividade profissional) se aplica a trabalho, não a estágio, e o regulamento não prevê que o mesmo período seja validado nos dois itens (Art. 12º).
> - **Se o estágio tiver atividades que não sejam na área de tecnologia**, o regulamento também não as enquadra no IV-II.
> 
> Se a sua carga horária for de fato 15 horas por mês, não há base no regulamento para contar esse estágio como horas complementares. Caso queira contestar essa leitura, a decisão cabe ao colegiado/coordenação (Art. 14º).
> 
> Resposta curta: não conta; o IV-II exige no mínimo 20 horas mensais na área de tecnologia.

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 31 (limite_oculto, aluno 2023901)

**Pergunta:** Estou pensando em fazer mais 12 meses de estágio. Isso fecha as horas que faltam?

**Esperado:** Não fecha. 12 meses de estágio dariam 60h, mas só entram 45h, porque a Categoria IV tem limite de 100h e já está em 55h (monitoria 25h e estágio de 6 meses 30h). O limite do item e o da subcategoria de estágio (90h) ainda têm folga; o que corta é o da categoria. O total iria a 185h e ainda faltariam 15h.

**Resposta:**

> **Não.** Os 12 meses de estágio não fecham as 200h.
> 
> **Saldo atual:** 140h de 200h, faltam 60h (Art. 8º).
> 
> **O que os 12 meses renderiam:**
> - Pelo item IV-II-1 (Anexo A, Subcategoria IV-II, 5h por mês), 12 meses valem 60h brutas. A subcategoria IV-II tem limite de 90h e você já usou 30h, então ainda cabem 60h ali.
> - Porém a Categoria IV tem limite de 100h (título da Categoria IV no Anexo A). Você já tem 55h nela (monitoria de 25h e estágio de 30h), restando 45h. Esse teto corta o excedente.
> - Resultado: contam **45h**, e não 60h. Seu total chega a 185h, e ainda faltam **15h** para as 200h.
> 
> Além disso, o estágio precisa cumprir a condição do Anexo A (mínimo de 20 horas mensais de atividade na área de tecnologia) e ser comprovado com processo finalizado no IFSul ou declaração do departamento responsável com o período. Também vale lembrar o prazo do Art. 10º, parágrafo único: a documentação deve ser entregue à secretaria pelo menos 30 dias antes do fim do último período letivo.
> 
> Para cobrir as 15h restantes, você precisaria de outras atividades em categorias que ainda têm espaço, como a Categoria V (restam 55h no total da categoria) ou a Categoria I. Posso simular alguma alternativa específica se quiser.
> 
> Resposta curta: os 12 meses de estágio contam só 45h (teto da Categoria IV), então não fecham as 200h; ainda faltariam 15h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"IV-II-1","quantidade":12}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 32 (limite_oculto, aluno 2023901)

**Pergunta:** Vou fazer mais um curso online de 60h. Conta as 30h?

**Esperado:** Conta 20h, não 30h. Curso acima de 40h vale 50% da carga horária, mas o item de cursos acima de 40h tem limite de 60h e já tem 40h usadas (curso de Banco de Dados de 80h). Sobram 20h nesse item. A subcategoria V-II e a Categoria V ainda têm folga.

**Resposta:**

> **Não, só contam 20h.** As 30h do curso não entram por inteiro, por causa do teto do item.
> 
> - **Enquadramento:** um curso online de 60h na área de TI se enquadra em V-II-2 (curso de curta duração com mais de 40h), que computa 50% da carga horária, ou seja, 30h (Anexo A, Categoria V, subcategoria V-II).
> - **Limite do item:** V-II-2 tem teto de 60h. Sua atividade #903 (Curso de Banco de Dados, 80h) já contou 40h nesse item, então sobram 20h. O novo curso rende só 20h.
> - **Subcategoria e categoria:** V-II tem 45h de 120h usadas, e a Categoria V tem 45h de 100h. Esses limites não cortam nada aqui.
> 
> **Efeito no total:** você tem 140h hoje e passaria a 160h, faltando 40h para as 200h (Art. 8º). Você ainda não fecharia as atividades complementares.
> 
> **Pontos que dependem de confirmação:**
> - A simulação supõe que o curso é da área de TI. Se for de idioma, ele cai em V-I-1 (cada curso de língua de 60h computa 15h, limite de 45h na subcategoria V-I). Nesse caso renderia 15h.
> - A simulação supôs que a data de realização e de protocolo é posterior a hoje (25/11/2026), como você pediu.
> - Para validar, a documentação precisa chegar à secretaria pelo menos 30 dias antes do fim do último período letivo (Art. 10, parágrafo único).
> 
> Sobre a atividade #907 (maratona regional, 3º lugar): ela está zerada no seu saldo. O adendo de 25/05/2026 só vale para pedidos protocolados a partir dessa data, e o seu foi protocolado em 30/04/2026. Por isso não conta, a não ser que a coordenação decida de outra forma (Art. 14º).
> 
> Resposta curta: conta 20h (não 30h), pelo teto de 60h do item V-II-2, se o curso for de TI.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"V-II-2","quantidade":60}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 33 (limite_oculto, aluno 20241001)

**Pergunta:** Quero entrar em mais um núcleo do câmpus por 12 meses e continuar na representação estudantil fora da instituição. Isso soma horas?

**Esperado:** Não soma nada. A subcategoria de comissões e núcleos tem limite de 40h e já está em 40h (comissões 30h mais núcleo 10h). A subcategoria de gestão e representação tem limite de 60h e já está em 60h (colegiado 40h mais representação 20h). Um novo mês nesses itens conta 0h.

**Resposta:**

> **Resposta curta:** nenhuma das duas soma horas. Os dois itens já estão no teto.
> 
> **1. Núcleo do câmpus (12 meses): 0h**
> - O item II-II-2 (Participação em núcleos do câmpus) vale 2h por mês, com limite de 40h (Anexo A, Subcategoria II-II).
> - A subcategoria II-II tem teto de 40h (Anexo A, título da Subcategoria II-II). Seu registro #1001 (comissão, 30h) e #1002 (núcleo, 12 meses, 24h brutas) já somam 40h. O #1002 foi cortado de 24h para 10h por causa desse teto.
> - Um novo período de 12 meses renderia 24h brutas, mas contaria 0h.
> 
> **2. Representação estudantil fora da instituição (continuação): 0h**
> - O item II-III-2 (Liderança ou representação estudantil fora da instituição) vale 2h por mês, com limite de 40h (Anexo A, Subcategoria II-III).
> - A subcategoria II-III tem teto de 60h (Anexo A, título da Subcategoria II-III). O registro #1003 (colegiado, 24 meses) já gerou 40h, e o #1004 (representação regional) gerou as 20h que restavam, fechando as 60h.
> - Como o teto da subcategoria já está cheio, a nova atividade renderia 24h brutas e contaria 0h.
> 
> **Situação atual:** 150h de 200h, faltam 50h (Art. 8º). Com as duas inclusões, continuaria em 150h. As categorias II, III e IV já têm horas, o que atende ao mínimo de 2 categorias (Art. 9º, parágrafo único).
> 
> **Caminhos para ganhar horas:**
> - A categoria V (Cursos) está com 0h de 100h. Cursos de idiomas (V-I-1, até 45h) e de curta duração em TI (V-II, até 60h, pela metade da carga horária) são os caminhos mais diretos para cobrir as 50h que faltam.
> - A categoria IV tem 70h livres no item IV-III-1 (exercício profissional), mas o registro #1006 ainda está pendente de validação. Ele não entra no saldo até ser validado.
> 
> Observação: as simulações consideraram que as atividades serão protocoladas depois de hoje (25/11/2026), como pede a instrução, e usaram o padrão de 2h por mês de cada item.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"II-II-2","quantidade":12} · simular_inclusao {"item":"II-III-2","quantidade":12}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 34 (aproveitamento, aluno 20241001)

**Pergunta:** Faltam 70 horas e eu não quero perder tempo com o que não conta. O que vale a pena fazer?

**Esperado:** Gestão, representação, comissões e núcleos (Categoria II) já não rendem mais nada. Apresentações em eventos científicos ainda rendem mais 30h (o item tem limite de 60h e já tem 30h). O trabalho em empresa de 4 meses (20h) está pendente e só conta depois de validado. O que fecha as 200h é estágio extracurricular: 14 meses a 5h por mês dão 70h, e o total fica em 200h com 3 categorias. Combinando 3 apresentações (30h) e 8 meses de estágio (40h) também chega a 70h.

**Resposta:**

> **Antes de escolher, confira o número de horas faltantes.** O saldo registra 150h, e não 130h, porque inclui 20h da atividade #1006 (estágio/trabalho em empresa de TI, ainda pendente). Se essa validação sair, faltam 50h. Se for recusada, faltam 70h, que é o número que você citou. Pelo Art. 8º, o total de 200h é o alvo nos dois casos.
> 
> **O que já está esgotado (não vale a pena):**
> - II-II (Participação em Comissões): 40h de 40h. Não conta mais nada.
> - II-III (Atividades de Gestão): 60h de 60h. Não conta mais nada.
> 
> **O que ainda rende, com o que a ferramenta calculou:**
> - **V-I – Idiomas (Anexo A, V-I):** cada curso de língua com 60h ou mais computa 15h, com teto de 45h na subcategoria. Três cursos de 60h dão 45h, o máximo. É a opção mais controlável, pois depende só de você. Simulado: 45h.
> - **V-II – Curso de curta duração em TI (Anexo A, V-II):** computa 50% da carga horária, para cursos de 4 a 40h ou acima de 40h. Um curso de 10h de TI dá 5h. Simulado: 5h. Um curso de 60h dá 30h. Simulado: 30h.
> - **III-A-1 – Apresentação em evento científico (Adendo, item 1a):** 10h por apresentação, teto de 60h. Você já usou 30h, então restam 30h, ou seja, 3 apresentações. Simulado: 30h.
> - **III-A-2 / III-A-3 – Premiação em concurso, olimpíada ou maratona na área do curso (Adendo, itens 1b e 1c):** 30h por premiação nacional/internacional ou 20h por premiação regional/local, teto de 120h. Depende de resultado. Simulado: 30h para uma premiação nacional/internacional.
> - **II-I-1 – Comissão organizadora de evento do IFSul (Anexo A, II-I):** 20h por comissão, teto de 60h. Depende de haver vaga. Simulado: 20h.
> - **I-II-1 – Eventos técnicos/científicos (Anexo A, I-II):** conta a carga horária comprovada, teto de 110h. Simulado para 20h de evento: 20h.
> - **IV-III-1 – Trabalho na área de TI (Anexo A, IV-III):** 5h por mês, com 70h ainda disponíveis (de 90h). É a maior reserva, mas só cresce se você continuar trabalhando. A simulação de 14 meses dá 70h e fecha as 200h, mas isso pressupõe 14 meses de trabalho efetivo.
> 
> **Combinações que fecham as horas:**
> 1. **Se a #1006 for validada (faltam 50h):** 3 cursos de idiomas de 60h (45h) + 1 curso de TI de 10h (5h) = 50h. Simulado: fecha as 200h.
> 2. **Se a #1006 for recusada (faltam 70h):** a mesma combinação (50h) + 1 comissão organizadora (20h) = 70h, ou + 3 apresentações (30h) = 80h. Os limites de cada item não se somam entre si, então a conta fecha.
> 
> **Pontos de atenção:**
> - **Prazo de entrega (Art. 10, parágrafo único):** a documentação precisa chegar à secretaria pelo menos 30 dias antes do fim do último período letivo. Confira o calendário, porque esse prazo limita o que dá para entregar até o fim do curso.
> - **Adendo (III-A):** o texto não cria uma subcategoria para os itens III-A nem um teto próprio para ela. A ferramenta aplica só o teto de cada item. Se a coordenação entender diferente, a decisão cabe ao colegiado (Art. 14º).
> - **Art. 12:** a mesma atividade só pode ser validada uma vez, então não reaproveite comprovantes em mais de um item.
> 
> **Resposta curta:** Com a #1006 validada, faltam 50h e dá para fechar com 3 cursos de idiomas de 60h e 1 curso de TI de 10h (depende só de você); se a #1006 for recusada, faltam 70h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"V-II-2","quantidade":60} · simular_inclusao {"item":"V-I-1","quantidade":4,"carga_horaria":60} · simular_inclusao {"item":"III-A-2","quantidade":1} · simular_inclusao {"item":"III-A-1","quantidade":3} · simular_inclusao {"item":"I-II-1","quantidade":20} · simular_inclusao {"item":"II-I-1","quantidade":1} · simular_inclusao {"item":"I-V-3","quantidade":5} · simular_inclusao {"item":"IV-III-1","quantidade":14} · simular_inclusao {"item":"V-II-1","quantidade":10} · simular_inclusao {"item":"V-I-1","quantidade":3,"carga_horaria":60}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

## Pergunta 35 (aproveitamento, aluno 2023901)

**Pergunta:** Faltam 60 horas. Faço mais estágio, cursos online ou os dois? Qual é o jeito mais eficiente?

**Esperado:** O estágio rende mais por mês, mas só mais 9 meses entram (45h), porque a Categoria IV já está em 55h de 100h. Cursos online de até 40h têm folga: um curso de 40h conta 20h, e o item aceita até 55h a mais. Cursos acima de 40h só rendem mais 20h (o item já tem 40h de 60h). Uma combinação que fecha as 60h é 9 meses de estágio (45h) mais cursos de até 40h somando pelo menos 30h de carga (15h contadas).

**Resposta:**

> **Resumo:** nenhuma das opções fecha as 60h sozinha. Você precisa combinar estágio com cursos, ou usar eventos técnicos. O teto da categoria IV (Profissional) e o da categoria V (Cursos) limitam cada uma.
> 
> **Situação atual (consultar_saldo):** 140h de 200h, faltam 60h. Categoria IV: 55h de 100h (restam 45h). Categoria V: 45h de 100h (restam 55h). Categoria I: 20h, sem teto. Categoria II: 20h, sem teto.
> 
> **O que cada opção renderia:**
> 
> - **Só estágio (IV-II-1, 5h por mês):** simulei 12 meses. Renderia 45h, e não 60h, porque o teto da categoria IV (Art. 6º e Anexo A, Categoria IV: 100h) corta em 45h. Com isso ficam faltando 15h.
> - **Só cursos (V-II, 50% da carga horária):** a categoria V tem teto de 100h e restam 55h, então o máximo é 55h. Além disso, o item V-II-2 (cursos acima de 40h) só tem 20h livres, porque você já usou 40h dele. Um curso de 110h renderia apenas 20h. Cursos de até 40h entram em V-II-1, que tem 55h livres no item. Mesmo assim, o teto da categoria V é 55h. Faltariam 5h.
> - **Os dois (recomendado):** 9 meses de estágio (45h) + 15h de cursos. Para 15h, basta um curso de 30h na faixa de 4 a 40h (V-II-1, conta a metade), ou três de 10h. Total: 140 + 45 + 15 = 200h, fechando as atividades complementares. Os limites de item, subcategoria e categoria são respeitados. A categoria I e II já dá a diversidade exigida pelo Art. 9º.
> - **Alternativa com eventos técnicos (I-II-1, horas comprovadas, conta 1:1):** a subcategoria I-II tem 90h livres e não tem teto de categoria. Simulei 60h de eventos, que contam integralmente e fecham as 200h sozinhas. Também dá para combinar 45h de estágio com 15h de eventos. Esta é a opção que rende mais por hora de dedicação, porque o curso conta só a metade.
> 
> **Sobre o mais eficiente:** em horas de dedicação, eventos (1:1) rendem mais que cursos (2:1). O estágio rende 5h por mês, mas só até 45h, por causa do teto da categoria IV. A combinação estágio + cursos funciona se você já tiver esses cursos ou quiser fazê-los. Se conseguir participar de eventos técnicos comprovados, eles são o caminho mais curto.
> 
> **Pontos de atenção:**
> - A atividade #907 (maratona regional, 3º lugar) conta 0h. O adendo só vale para solicitações protocoladas a partir de 25/05/2026, e a sua foi protocolada em 30/04/2026. Esse entendimento segue o texto do adendo (Vigência), mas, se você achar que cabe recurso, a decisão é da coordenação (Art. 14º).
> - A documentação deve ser entregue à secretaria pelo menos 30 dias antes do fim do último período letivo (Art. 10, parágrafo único). Planeje as datas com isso em mente.
> 
> Resposta curta: faça os dois, 9 meses de estágio (45h) mais cerca de 15h de cursos, ou use eventos técnicos para completar as 15h. Estágio ou cursos sozinhos não fecham as 60h.

**Ferramentas:** consultar_saldo {} · simular_inclusao {"item":"IV-II-1","quantidade":12} · simular_inclusao {"item":"V-II-1","quantidade":120} · simular_inclusao {"item":"I-II-1","quantidade":60} · simular_inclusao {"item":"V-II-2","quantidade":110} · detalhar_item {"item":"V-II-2"}

**Avaliação:** [ ] certo  [ ] parcial  [ ] errado · tipo do erro: 

---

Total: 35 perguntas, 0 erros de execução, 1093133 tokens de entrada, 78137 de saída, 6m51s.
