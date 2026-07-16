# A Maldição dos Running Backs

### Todo mundo repete que RBs "acabam" cedo. Os dados contam uma história diferente nos detalhes que mais importam.

No futebol americano existe um consenso tão antigo que virou cláusula de contrato: Running Back é a posição mais descartável da NFL. Os contratos são os mais curtos, o draft os desvaloriza ano após ano, e todo torcedor tem na memória um corredor que era imparável numa temporada e desapareceu na seguinte. Chamam isso de a maldição dos Running Backs.

O dataset montado para este estudo cobre 44.020 jogos de 1.124 Running Backs, todas as temporadas regulares de 2000 a 2025, com a idade de cada jogador verificada manualmente. A conclusão curta é que a maldição existe, mas não é o que a lenda diz. O "penhasco" súbito causado por excesso de carga, o vilão favorito da sabedoria popular, **desaparece quando se aplica o controle estatístico certo**. O que sobra no lugar é mais interessante: um declínio contínuo que as análises comuns escondem, e uma janela de elite tão curta que explica sozinha por que a posição parece amaldiçoada.

Esta é a história do que os dados mostraram, na ordem em que cada análise foi feita.

## Glossário para quem não acompanha futebol americano

**Running Back (RB):** o corredor da equipe, o jogador que recebe a bola da mão do quarterback e avança pelo campo. É a posição mais castigada fisicamente do esporte, pois absorve tackles de defensores de alto porte em quase todas as jogadas.

**NFL:** a liga profissional de futebol americano dos Estados Unidos, a principal do mundo. Tem 32 equipes e a temporada regular passou de 16 para 17 jogos em 2021.

**Draft:** o sistema de recrutamento de novos jogadores, onde as equipes selecionam atletas vindos da universidade em rodadas. Jogadores não selecionados são chamados de "undrafted" (não draftados). O round (rodada) em que um jogador é escolhido indica seu valor percebido: picks das primeiras rodadas são os mais cobiçados.

**Carry (corrida):** cada vez que o RB recebe a bola e corre com ela. Um RB de elite costuma ter 200 a 370 carries numa temporada. O corte de 50 carries adotado neste estudo separa jogadores com participação real de especialistas de uso esporádico.

**Yards per Attempt (Y/A ou jardas por corrida):** a média de jardas ganhas a cada carry. É a métrica central de eficiência de um corredor. Um Y/A de 4,5 é razoável; acima de 5,0 é excelente.

**Touch (toque):** qualquer vez que o RB toca a bola, seja por corrida (carry) ou por recepção (target). O total de toques mede a carga de trabalho do jogador numa temporada ou jogo.

**Workhorse:** o RB que carrega a maior parte das corridas do time, com alto volume de carries (tipicamente 200+ por temporada). É o corredor principal, aquele que "carrega o piano".

**Pass-catcher (ou change-of-pace):** RB especializado em receber passes em vez de correr pelo meio da linha. Tem menor volume de corridas, costuma atuar em situações de passe (nickel, screens) e enfrenta defesas mais leves. Sua eficiência por toque tende a ser alta, mas seu volume é baixo.

**Rotacional:** RB que divide carries com outros corredores do time, sem ser o workhorse nem o pass-catcher puro. É o perfil intermediário.

**Backfield:** o conjunto de corredores de uma equipe. O "touch share do time" mede que fatia dos toques do backfield pertence a um RB específico.

**Caixa (box):** a área da defesa próxima à linha de scrimmage, onde ficam os defensores responsáveis por parar corridas. "Caixa carregada" (8+ defensores) torna corridas mais difíceis; "caixa leve" (6-7) favorece o corredor. O workhorse enfrenta caixas carregadas; o pass-catcher costuma correr contra caixas leves.

**Nickel:** pacote defensivo com cinco defensive backs (em vez de quatro), usado em situações de passe. Deixa a caixa mais leve e favorece jogadas de espaço, onde o pass-catcher opera.

**Screen:** jogada de passe curto em que o RB recebe a bola atrás da linha de scrimmage com bloqueadores à frente. É uma rota típica do pass-catcher.

**Rookie:** jogador no primeiro ano de carreira na NFL. O contrato de rookie é relativamente barato e dura tipicamente quatro anos.

**Target (alvo):** cada vez que o quarterback lança a bola na direção do RB, seja ou não completada. Targets medem oportunidade de recepção, mas só são confiáveis nos dados a partir de 2009.

**Fumble:** quando o RB perde a bola após ser tackleado. Fumbles por toque medem a segurança de bola do corredor.

**Bye week:** a semana de folga que cada equipe tem uma vez por temporada. Jogos após o bye têm mais dias de descanso (12+).

**Short week:** semana com 5 ou menos dias de descanso entre jogos, tipicamente quando uma equipe joga na quinta-feira após um jogo no domingo.

**Fantasy points (PPR):** sistema de pontuação fantasy football onde recepções valem 1 ponto extra (point per reception). O top-12 num temporada indica os 12 RBs mais produtivos nesse formato.

**Special Teams:** unidades de jogo de situações especiais (kickoffs, punts, field goals). RBs de Special Teams ocasionalmente registram carries que não refletem seu papel ofensivo.

![Universo de RBs ativos por temporada de 2000 a 2025, mostrando população estável e a transição para 17 jogos em 2021](outputs/nb1/rbs_por_temporada.png)

## O cemitério

Antes de qualquer curva sofisticada, uma contagem simples: para cada um dos 497 RBs que em algum momento tiveram uso real (pelo menos uma temporada com 50+ corridas), foi registrada a última temporada em que isso aconteceu e o que veio depois.

O resultado parece um obituário coletivo. De 497 jogadores, **285 foram rebaixados** (seguiram na liga, mas nunca mais receberam a bola de verdade) e **147 saíram da NFL**, apenas 65 seguem ativos. A idade mediana dessa última temporada relevante: **27 anos**. E o padrão de saída não é um crepúsculo suave; é interruptor. A maioria está produzindo numa temporada e irrelevante na seguinte.

![Histograma da idade na última temporada qualificada, com mediana em 27 anos](outputs/nb2/cemiterio_idade_saida.png)

A curva de permanência conta o mesmo em outra escala: **metade dos RBs está fora da liga por volta da 6ª temporada de carreira**. Na 10ª, restam 15%.

![Curva de retenção: percentual de RBs ainda ativos por temporada de carreira, mostrando meia-vida na 5ª ou 6ª temporada](outputs/nb5/curva_retencao.png)

Até aqui, a lenda parece confirmada. Mas o cemitério esconde uma armadilha e é ela que compromete quase toda análise de envelhecimento baseada em médias por idade.

## O corte de 50 corridas e o viés que ele revela

Antes de medir eficiência, é preciso definir o que conta como "participação significativa". Uma temporada de 7 corridas não diz nada sobre o talento de um corredor: Y/A com denominador minúsculo é ruído puro. O corte mínimo de 50 carries não é arbitrário; é empírico. Ao agrupar temporadas por faixa de volume e medir a dispersão de Y/A em cada uma, a variância cai acentuadamente até ~50 corridas e achata depois. Abaixo disso, as taxas são instáveis; acima, estabilizam.

![Dispersão (desvio-padrão e IQR) de Y/A por faixa de carries, estabilizando por volta de 50](outputs/nb2/estabilidade_ypc.png)

Mas o corte tem uma segunda função, mais sutil, que não pode se confundir com a primeira. Ele garante estabilidade de métricas de eficiência, mas **não filtra a população de sobrevivência**. Cair abaixo de 50 carries numa temporada é *evento* (o jogador deixou de ser relevante), não exclusão (o jogador sai do estudo). Essa distinção é o que separa uma análise honesta de uma que mascara o declínio.

O viés de sobrevivência aparece visualmente quando se compara a composição etária da amostra em cortes diferentes. Com 20 carries, a amostra tem de tudo: jovens, auge, veteranos. Com 100 carries, a amostra se concentra no auge, entre 25 e 28 anos. Os veteranos desapareceram não porque envelheceram, mas porque pararam de receber a bola. Cortes mais altos apagam as pontas etárias e fabricam uma amostra "elite" que não representa ninguém real.

![Densidade de idade nos cortes de 20, 50 e 100 carries, mostrando o deslocamento da amostra para o auge à medida que o corte sobe](outputs/nb2/composicao_por_limiar.png)

A sensibilidade das conclusões ao corte também é visível: quanto maior o limiar, menos temporadas sobrevivem e maior o Y/A agregado, porque só sobram os bons. O corte adotado, 50 carries, fica no ponto onde a variância estabiliza sem distorcer a composição etária.

![Dois painéis: número de temporadas e Y/A médio por limiar de carries, com linha vertical no corte adotado de 50](outputs/nb2/sensibilidade_limiar.png)

## A curva que todo mundo mostra e o que ela esconde

A análise clássica de envelhecimento calcula a média de desempenho por idade: pega todos os RBs de 24 anos, tira a média de jardas por corrida, repete aos 25, 26, e desenha a curva. Parece razoável. É estatisticamente traiçoeiro.

O problema é o cemitério que acabamos de visitar. Aos 24 anos, a amostra tem de tudo, astros e medianos. Aos 31, os medianos já foram cortados; **só os sobreviventes de elite continuam gerando dados**. A média de cada idade é calculada sobre um grupo cada vez mais seleto, e a curva resultante fica artificialmente plana, nestes dados, ela chega a *subir* nas idades avançadas, onde a "amostra" dos 37 anos é literalmente um jogador.

Isso tem nome na estatística: **viés de sobrevivência**, ou viés de composição. A amostra muda de composição ao longo do eixo de idade, e a média reflete essa seleção, não a trajetória real de nenhum jogador. É o mesmo princípio que faz a renda média dos ex-alunos de uma escola parecer subir com o tempo: os que pararam de ganhar dinheiro saem da amostra, porque pararam de responder ao questionário. Aqui, os que pararam de produzir saem da amostra, porque pararam de jogar.

A correção tem nome e vem da sabermetria do beisebol: o **método delta**. Em vez de comparar os jogadores de 29 anos com os de 24 (grupos diferentes), compara-se **cada jogador consigo mesmo**, medindo a variação de um ano para o outro, e agregam-se as variações. A troca de elenco da amostra deixa de contaminar a curva. A ponderação é pela média harmônica do volume dos dois anos: uma variação entre uma temporada de 300 carries e uma de 20 não pode pesar como uma entre duas de 300, porque a primeira é quase toda ruído de amostra pequena.

Os dois métodos, lado a lado, sobre os mesmos dados. À esquerda, a curva ingênua: estável, quase otimista. À direita, o método delta: **declínio contínuo e sem trégua**, a eficiência relativa de um RB cai o equivalente a ~1,2 jarda por corrida até os 29 anos e segue caindo. O mesmo dado, dois métodos, duas conclusões opostas. É a demonstração visual de por que a maldição é tão mal medida: a ferramenta padrão foi construída, sem querer, para escondê-la.

![Dois métodos lado a lado: à esquerda a curva ingênua (estável, quase otimista), à direita o método delta (declínio contínuo)](outputs/nb3/duas_curvas_vies.png)

A idade contínua confirma o mesmo padrão com outra resolução. Em vez de agrupar por temporada inteira, Y/A por jogo é plotado contra a idade em dias, com uma curva LOESS por cima. O declínio é suave, não em degraus anuais. Os degraus das curvas por temporada são artefato de discretização; o envelhecimento real é contínuo e começa cedo.

![Dispersão de Y/A por jogo contra idade contínua, com curva LOESS mostrando declínio suave](outputs/nb3/idade_continua_loess.png)

## O que quebra primeiro

Com o método certo em mãos, dá para perguntar algo mais fino: o declínio chega de uma vez, ou por partes?

Por partes e numa ordem reveladora. Ao rodar a mesma curva delta para cada dimensão do jogo, **a explosividade (corridas de 20+ jardas) e a disponibilidade (estar em campo) deterioram antes da eficiência média**. A velocidade de ponta vai primeiro; o corredor experiente compensa com leitura de jogo e mantém a média respeitável por mais um tempo, enquanto, silenciosamente, as corridas longas somem e os jogos perdidos aumentam. A participação na rotação do time (a fatia de toques que o backfield reserva para ele) cai **junto** com esses sinais, não antes: os técnicos *reagem* ao declínio visível; não o antecipam.

![Curvas delta normalizadas de Y/A, explosividade, touch share e disponibilidade sobrepostas, mostrando a ordem do declínio](outputs/nb3/sequenciamento.png)

A leitura é contraintuitiva. O senso comum diria que o time, vendo o jogador declinar, corta o toques *antes* que a eficiência caia, uma antecipação preventiva. Os dados dizem o oposto: o share cai junto com os sinais observáveis, não antes. O time reage ao que vê em campo (menos explosividade, menos disponibilidade), não ao que prevê. Não há sabedoria preventiva na gestão de carreira do RB; há reação ao declínio já instalado.

Há até um sinal dentro da própria temporada: comparando o início (semanas 1 a 6) com a reta final (semanas 13+) de cada jogador em cada ano, os veteranos "desbotam" mais no fim do calendário, um dado invisível em qualquer análise feita com totais anuais, e que só existe porque a base é jogo a jogo. A ressalva é necessária: essa curva é transversal por idade, não within-player como o método delta, e nas pontas etárias (32+) só sobreviventes de elite geram dados, então o viés de composição não foi totalmente eliminado. O sinal existe, mas é ruidoso e não-monotônico, e não deve ser superdimensionado num resultado que o método não suporta plenamente.

![Barras do fade médio (Y/A fim menos início) por idade, com n anotado](outputs/nb3/fade_intra_temporada.png)

A disponibilidade tem curva de envelhecimento própria. A taxa de jogos disputados cai com a idade de forma mensurável: parte da "maldição" é simplesmente não estar em campo. Essa dimensão é independente da eficiência e costuma ser ignorada em análises que só olham jardas por corrida.

![Taxa média de jogos disputados por idade, mostrando declínio próprio da disponibilidade](outputs/nb5/disponibilidade_idade.png)

## O julgamento do Penhasco

Agora, o vilão da lenda. A versão mais popular da maldição diz que o colapso tem uma causa: a temporada de carga brutal. O time dá 370, 400 toques ao corredor num ano e no seguinte ele é uma carcaça. Na primeira passada, os dados pareciam concordar espetacularmente: jogadores vindos de temporadas de 350+ toques tinham sobrevida muito pior, com uma significância estatística de fazer inveja (p ≈ 8×10⁻⁹).

Mas esse teste tem um defeito de nascença. Temporadas de 350+ toques são, por definição, temporadas *excepcionais* e o ano seguinte a qualquer ano excepcional tende a ser pior, com ou sem desgaste. É a regressão à média, o mais velho dos truques que os dados pregam. Um corredor que correu para 1.800 jardas num ano provavelmente teve poucas lesões, muita sorte em esquema e contexto, e jogou perto do seu teto. O ano seguinte, mesmo sem nenhum desgaste físico, tenderia a ser pior só porque o teto é difícil de sustentar.

O teste honesto exige um grupo de controle: para cada temporada de carga extrema, um jogador-espelho foi encontrado, mesma eficiência, mesma idade, mesma temporada da liga, que **não** carregou o piano. Oitenta e seis pares casados, com a guarda de só contar o "ano seguinte" se fosse realmente o ano seguinte (sem buracos de ausência, 3,4% das temporadas têm gap de 2+ anos, e cruzar esse gap mede regressão à média numa janela temporal errada). Se o desgaste físico fosse real, o grupo da carga alta deveria cair *mais* que seus espelhos.

Não caiu. Queda do grupo de alta carga: −0,077 jarda por corrida. Queda dos controles: −0,187. Diferença: **+0,110, p = 0,24**, indistinguível de zero. O Penhasco, medido com controle, **não existe**: aquela associação espetacular da primeira passada era regressão à média vestida de causalidade.

![Comparação do Δ Y/A na temporada seguinte entre alta carga (−0,077) e controle pareado (−0,187), mostrando que o "penhasco" some sob controle de regressão à média](outputs/nb6/penhasco.png)

Os parentes da hipótese também foram testados. A famosa "Curse of 370" (370+ corridas condenam o ano seguinte): só 11 casos em 26 temporadas de NFL, sugestivo na direção, inconclusivo no tamanho. O Δ Y/A seguinte nas 11 temporadas de 370+ é −0,702, contra −0,161 nas de 200 a 369: a direção bate, mas com n=11 qualquer inferência é frágil, e o mesmo controle de regressão à média que derrubou o Penhasco provavelmente derrubaria esta também, se houvesse casos suficientes para casar. E a versão fisiológica, "veteranos pagam mais caro por jogos pesados", testada sobre 20.674 pares de jogos consecutivos: o efeito da carga no jogo seguinte existe (−0,0045, p=0,02), mas **não cresce com a idade** (interação p=0,80). Um resultado nulo, reportado como tal. A intuição de que o corpo velho recupera pior não sobrevive ao teste, o preço de um jogo pesado é o mesmo aos 24 e aos 32.

## Então o que destrói um Running Back?

Se não é a quilometragem, sobra a suspeita óbvia. Idade e carga acumulada de carreira foram colocadas frente a frente num modelo de efeitos mistos, o teste formal, com cada jogador servindo de seu próprio controle. A variável dependente é Y/A relativo à liga na temporada (normalizado por era, para corrigir mudanças de regras e o salto de 16 para 17 jogos); os efeitos fixos são idade centrada e idade ao quadrado; o efeito aleatório é o intercepto por jogador, que captura o componente within-player.

Sozinha, a idade prevê o declínio com força esmagadora: **−0,09 jarda por corrida a cada ano** (p < 10⁻⁴⁰). Sozinha, a carga acumulada também prevê. Juntas e aqui está a resposta, **a idade permanece robusta (p≈0) e a carga vira marginal** (p=0,09, não significante a 5%). Quando as duas entram juntas, a idade atenua de −0,091 para −0,065 e a carga de −0,045 para −0,014: a colinearidade (r=0,66) faz cada uma absorver parte do efeito da outra, mas a idade sobrevive e a carga não.

![Forest plot dos coeficientes com IC dos modelos: idade é o preditor robusto, a carga acumulada não a supera](outputs/nb6/forest_plot.png)

Com uma ressalva que precisa acompanhar qualquer versão desta frase: carga de carreira é uma variável viciada, porque bons corredores acumulam corridas *por serem bons*, parte de qualquer efeito dela é seleção, não desgaste. O carry total de carreira foi computado sobre **todas** as temporadas do jogador, não só as qualificadas (≥50 carries), para não subestimar a carga de quem teve temporadas de baixo uso entre as de elite. Mesmo assim, a endogeneidade permanece: não é um experimento, e nenhum coeficiente aqui tem leitura causal de "desgaste puro".

A conclusão sobre idade é robusta ao corte de carries: refazendo o modelo com limiar de 100 em vez de 50, o coeficiente atenua de −0,091 para −0,083 mas permanece altamente significante (p < 10⁻³⁰). Não é artefato do limiar.

## A janela de elite

O veredito da comparação: **a maldição é sobre tempo, não sobre odômetro.** E ela é implacável no cronômetro. Definindo "alto nível" de três formas diferentes, produtor de elite (800+ jardas com eficiência acima da mediana da liga), relevância de fantasy (top-12) ou eficiência mínima sustentada (Y/A acima da mediana com 100+ carries), a análise de sobrevivência devolve a mesma resposta nas três: a mediana de temporadas que um RB consegue sustentar em alto nível é **duas**.

![Kaplan-Meier de sobrevida em alto nível, critério elite, com mediana de 2 temporadas e tabela de risco](outputs/nb5/km_criterio_A.png)

A sobreposição das três definições confirma que a resposta não depende da régua: todas convergem para uma mediana de 2 a 3 temporadas. A queda mais acentuada é logo após a primeira e segunda temporada de elite.

![Três curvas KM sobrepostas (elite, top-12 fantasy, eficiência mínima), medianas em 2 a 3 temporadas](outputs/nb5/km_tres_definicoes.png)

Duas temporadas. É essa janela, não um evento de colapso, que sustenta a percepção da maldição. O torcedor não viu um penhasco; viu uma carreira de elite que, na mediana, cabe num contrato de rookie. A experiência subjetiva de "acabou de repente" é real, mas a causa não é o que se imagina: não foi a temporada de 370 carries que destruiu o joelho; foi o relógio que simplesmente chegou ao fim da janela.

A sobrevivência varia por estrato, e os estratos contam algo. O round de draft desloca as curvas, mas o log-rank não é significante a 5% (p=0,096): undrafted não é sentença. Já o perfil inicial de jogo é significante (p=0,0017): pass-catchers e rotacionais têm sobrevida diferente de workhorses. E a carga extrema prévia (ter tido uma temporada de 350+ toques) antecipa a queda de forma altamente significante (p=8,2×10⁻⁹), o sinal que motivou o controle do Penhasco no notebook de inferência.

![Curvas KM estratificadas por round de draft, com log-rank p=0,0955](outputs/nb5/km_draft.png)

![Curvas KM estratificadas por perfil inicial, com log-rank p=0,0017](outputs/nb5/km_perfil.png)

![Curvas KM estratificadas por carga extrema prévia, com log-rank p=8,2e-09](outputs/nb5/km_peak.png)

## Os que escapam

Toda maldição tem seus imunes, e aqui os dados deram a melhor surpresa do projeto, mas só depois que a métrica foi revisada.

A primeira versão do ranking de "longevidade produtiva" somava o desempenho de cada RB *acima do esperado para a idade*, depois dos 27, sem nenhum nome como premissa. O método: ajusta um LOESS (suavização local) de Y/A relativo vs. idade sobre todos os jogadores, calcula o resíduo de cada temporada, e acumula os resíduos-z por jogador nas temporadas de idade ≥ 27. O resultado era Darren Sproles em primeiro, com folga e Derrick Henry num constrangedor nono lugar. A métrica não estava equivocada no cálculo; estava medindo outra coisa que não o rótulo prometia.

O problema é o volume. A régua somava resíduos de eficiência por toque sem ponderar pelas corridas, uma temporada de 53 carries com Y/A alto valia o mesmo que uma de 325. Pior: Y/A em amostras pequenas tem variância maior, então desvios extremos são mais fáceis de atingir com 50 corridas do que com 300. Sproles jogou até os 33 colecionando temporadas pequenas e eficientes como especialista; cada uma depositava um z positivo na conta. Henry tem menos temporadas depois dos 27 e cada uma monstruosa dele pesava o mesmo que uma migalha do Sproles. Há ainda um viés de papel: o change-of-pace corre em situações escolhidas (nickel, screens, caixa leve); o workhorse enfrenta caixas carregadas 25 vezes por jogo. Y/A entre papéis não é comparável sem condicionamento.

A correção veio em duas réguas, e cada uma conta uma história diferente.

A primeira, **ponderada pelo volume da temporada** (resíduo-z multiplicado pelas corridas), rebaixa as migalhas. Sproles despencou do primeiro para o 11º lugar. O topo são workhorses longevos: **Tiki Barber** (1.825), **Derrick Henry** (1.426), Adrian Peterson (1.419), Priest Holmes (1.338), Fred Taylor (1.255), quem manteve qualidade por toque *carregando o piano*, não escondido dele. O rótulo verdadeiro dessa régua é "longevidade de eficiência", e nela Sproles é legitimamente extraordinário por toque, mas não por volume. Sproles com 426 carries totais na faixa etária não pertence ao mesmo universo que Henry com 1.480.

![Top 15 da régua de eficiência (resíduo z × carries, idade ≥27), com Sproles caindo de #1 para #11](outputs/nb4/ranking_eficiencia.png)

A segunda régua é a que faltava, **longevidade de produção**: jardas terrestres acima da curva etária da liga, depois dos 28. Como jardas já incorporam volume, Henry e Frank Gore disparam; Sproles vai para o *fundo*, com jardas abaixo da curva. Nela, **Frank Gore é o primeiro** (cinco temporadas de elite depois dos 28, 9.586 jardas na faixa, resíduo acumulado de 3.964 jardas acima do esperado), e **Derrick Henry é o terceiro** (três temporadas de elite, incluindo 325 corridas e ~1.900 jardas aos 30, o dado mais anti-maldição do dataset inteiro, 3.631 jardas acima da curva). Sproles nunca teve sequer uma temporada de 800 jardas terrestres na carreira. Ele não desafiou a maldição; saiu do alcance dela encolhendo o papel.

![Top 15 da régua de produção (jardas acima da curva, idade ≥28), com Frank Gore #1 e Derrick Henry #3](outputs/nb4/ranking_producao.png)

E aqui está o achado que vale mais do que o ranking original. **Existem duas rotas de fuga da maldição, não uma.** A do Sproles, abandonar o volume e virar especialista eficiente, é a rota comum, e a matriz de transição de perfis já a mostrava: metade dos workhorses envelhecidos escorrega para papéis menores, quase nunca no sentido inverso. A do Henry, sustentar o próprio volume que deveria destruí-lo, é a rota rara, quase única. A régua antiga só enxergava a primeira, e a super-valorizava; as duas juntas mostram que escapar da maldição por eficiência (encolhendo) e desafiá-la por produção (sustentando) são coisas distintas e só a segunda responde à pergunta do título.

O slope chart de Sproles mostra a rota do especialista com clareza: seus percentis de Y/A e yards/touch se mantêm altos do jovem (≤25) para o veterano (≥29), mas explosividade e disponibilidade caem. Ele sobreviveu encolhendo o papel.

![Slope chart de Darren Sproles comparando percentis entre jovem e veterano, a rota do especialista](outputs/nb4/slope_exemplo.png)

O slope chart de Henry mostra o oposto: ele sustenta volume e explosividade em idades onde a maioria já migrou para papéis menores. É o workhorse que desafia a maldição no próprio eixo que deveria destruí-lo.

![Slope chart de Derrick Henry comparando percentis entre jovem e veterano, a rota do workhorse](outputs/nb4/slope_exemplo_producao.png)

A fama, aliás, mora também na outra ponta do ranking de produção: os colapsos que alimentaram a lenda do penhasco que os dados não confirmam. E os arquétipos importam no resto: estratificando as curvas de envelhecimento por perfil de jogo, pass-catchers, workhorses e corredores de rotação têm inclinações de declínio mensuravelmente distintas (p=0,0017 na sobrevida). Pass-catching tem a maior queda acumulada de Y/A relativo (−2,316), Rotational a menor (−1,544). A matriz de transição entre perfis mostra que Pass-catching é o mais "pegajoso" (77% permanecem de um ano para o outro), enquanto Workhorse só retém 50% e escorrega 26% para Rotacional, o workhorse envelhecido migra para papéis menores, raramente no sentido inverso.

![Curvas delta de Y/A relativo estratificadas por perfil inicial, comparando quem sustenta eficiência por mais tempo](outputs/nb4/curvas_por_perfil.png)

![Mapa de calor da probabilidade de transição entre perfis entre temporadas consecutivas](outputs/nb4/matriz_transicao.png)

## O veredito

A maldição dos Running Backs existe. Mas o mecanismo da lenda difere do que os dados mostram, e a diferença importa.

Não é um penhasco: o colapso súbito por quilometragem não sobrevive ao controle de regressão à média, e a carga acumulada perde para a idade em qualquer especificação honesta. A maldição real são duas coisas, medidas: **um declínio contínuo de eficiência que começa cedo e não dá trégua**, invisível nas curvas transversais que todo mundo usa, porque o viés de sobrevivência as achata, e **uma janela de elite com mediana de duas temporadas**, curta o bastante para que qualquer carreira pareça ter "acabado de repente".

![Síntese final: à esquerda a curva delta de Y/A relativo (declínio contínuo), à direita a curva KM de alto nível (mediana de 2 temporadas)](outputs/nb6/sintese_final.png)

A percepção popular apontou o diagnóstico e atribuiu a causa ao mecanismo errado. RBs não quebram; **expiram** e expiram no relógio, não no hodômetro.

*Sobre os limites: nada aqui é causal. Lesões não são observáveis nos dados e são o confundidor mais importante; carga de carreira é endógena por construção; contexto de linha ofensiva e esquema é mitigado (normalização por era, comparação de cada jogador consigo mesmo), não eliminado. Os seis notebooks com todo o código, as 23 figuras e as decisões metodológicas, incluindo as 2.024 correções de dados na fonte e os 134 falsos positivos de matching detectados no caminho, estão no repositório.*
