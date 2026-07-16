<p align="center">
  <img src="data/assets/KING-HENRY.jpg" width="600" alt="Derrick Henry">
</p>

# A Maldição dos Running Backs

**Até quando um Running Back consegue produzir em alto nível na NFL?**

Existe um consenso de que Running Back é a posição mais descartável da NFL: contratos curtos, desvalorização no draft, carreiras que acabam de repente. Quase ninguém mediu direito. As análises comuns calculam a média de desempenho por idade e concluem que a curva é suave, sem perceber que, aos 29 anos, só os sobreviventes de elite ainda estão na amostra (viés de sobrevivência).

A maldição existe, mas é mal medida. Com o método certo, comparar cada jogador **consigo mesmo** (método delta) e usar dados **jogo a jogo**, dá para dizer QUANDO ela chega, POR QUE (idade ou desgaste?) e QUEM escapa dela.

A análise completa, com todas as argumentações, figuras e o glossário para quem não acompanha futebol americano, está no **[EDA.md](EDA.md)**.

## Dados

Dois datasets imutáveis em `data/raw/`, construídos, auditados e normalizados numa fase anterior. O `rb_gamelog.csv` tem 44.020 linhas em nível de jogador por jogo, cobrindo 2000 a 2025 só em temporada regular, com gameday, birth_date, age_days, entry_year, season_number, draft_status e rushing_10/20/40. O `rb_seasons.csv` tem 4.453 linhas em nível de jogador por temporada, agregado do game log, com age, ypc, yards_per_touch e n_teams.

As coberturas de birth_date, age_days, entry_year e season_number são de 100%. draft_number aparece em 72,4% dos casos (o restante é undrafted/desconhecido, tratado como categoria, não buraco). team foi 100% corrigido na fonte.

### Capítulo de qualidade dos dados (resumo do build)

A fase de build envolveu 2.024 correções de time na fonte nflverse, onde os rosters de 2000 a 2004 estavam incompletos. O matching de draft por fuzzy produziu 134 falsos positivos, todos detectados e revertidos; o fuzzy foi 100% falso-positivo e descartado. As idades foram verificadas manualmente a partir de uma lista curada, com validação cruzada contra os rosters; a convenção de idade por temporada é 31 de dezembro (padrão PFR). Fullbacks foram mantidos na base, mas a qualificação por uso (>= 50 carries em ao menos uma temporada) exclui bloqueadores puros naturalmente. Cerca de 50 jogadores truncados (undrafted já ativos em 2000, como Priest Holmes) têm season_number subestimado: ficam fora das análises por ano de carreira, dentro de tudo por idade.

## Arquitetura

**Notebooks finos, funções centralizadas.** Todo notebook de análise abre com `%run 00_funcoes.ipynb`, que define constantes e funções compartilhadas e roda a auto-verificação. O `00` só define, nunca carrega dados nem processa nada no nível de módulo.

| Notebook | Função |
|---|---|
| `00_funcoes.ipynb` | Constantes e funções com asserts |
| `01_dados_qualidade.ipynb` | Apresenta e re-verifica os dados, materializa features |
| `02_sensibilidade_cemiterio.ipynb` | Corte de carries e Cemitério de RBs |
| `03_curvas_envelhecimento.ipynb` | Método delta e identificação do sinal que cai primeiro |
| `04_perfis_outliers.ipynb` | Arquétipos e exceções (Henry aparece como resultado) |
| `05_sobrevivencia.ipynb` | Kaplan-Meier: quantas temporadas de alto nível um RB sustenta |
| `06_inferencia_consolidacao.ipynb` | Modelo misto, idade vs. carga e veredito final |

A comunicação entre notebooks é por arquivos em `data/processed/`, nunca por variáveis em memória. `data/raw/` é somente leitura.

## Reprodutibilidade

Ambiente Python 3.12 em `.venv/` (criado com `uv`). Ordem de execução: `00` -> `01` -> ... -> `06`. Validação final: `jupyter nbconvert --execute` em cada notebook, kernel novo, de cima a baixo. Seed fixa (`SEED = 42`) em tudo que envolve bootstrap/resampling.

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python pandas numpy scipy matplotlib seaborn \
    statsmodels lifelines pyarrow jupyter nbformat nbconvert ipykernel
.venv/bin/jupyter nbconvert --to notebook --execute --inplace 00_funcoes.ipynb
```

## Principais achados (resumo)

A análise completa com todas as figuras está no **[EDA.md](EDA.md)**. Resumo:

O declínio é contínuo, não um penhasco. Pelo método delta, o Y/A relativo à era cai **-0,091 por ano de idade** (modelo de efeitos mistos, p approx 7x10^-41, robusto ao corte de carries). A curva transversal ingênua esconde isso por viés de sobrevivência.

A janela de elite é curtíssima. A mediana de sobrevida em "alto nível" é de **~2 temporadas** nas três definições testadas (Kaplan-Meier). Metade dos RBs sai da liga pela 5ª ou 6ª temporada de carreira.

O "Efeito Penhasco" não sobrevive ao controle. Comparado a um grupo pareado por nível e idade, a queda pós-carga-extrema **não excede** a do controle (dif +0,110 Y/A, p = 0,24): era regressão à média, não desgaste.

A idade pesa mais que a carga acumulada. As duas são colineares (r = 0,66) e a carga é endógena; ao entrarem juntas, a idade permanece o preditor robusto (p approx 0) e a carga vira marginal (p=0,09). A "maldição" é sobre tempo, não sobre quilometragem.

As exceções são estatísticas, não famosas, e há duas rotas de fuga. A régua de eficiência ponderada por volume revela quem manteve qualidade por toque *com volume* depois dos 27: Tiki Barber, Derrick Henry, Adrian Peterson. A régua de produção revela quem sustentou *carga de workhorse*: **Frank Gore #1** e **Derrick Henry #3**. A rota do especialista (encolher o papel) é a comum; a do workhorse (sustentar o volume) é a rara.
