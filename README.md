# Projeto de Data Visualization: Analise de Acidentes Rodoviários  

# Clima adverso aumenta a letalidade dos acidentes nos finais de semana?

**Resposta encontrada:** Não nos registros analisados. A taxa de acidentes com pelo menos uma morte foi de **6,73% sob clima adverso**, contra **8,54% sob clima normal** — uma diferença de **1,81 ponto percentual**.

Este projeto apresenta uma **Análise Exploratória de Dados (EDA)** para investigar a relação entre condições meteorológicas e a gravidade dos acidentes rodoviários.

A comunicação dos resultados segue os princípios do livro *Storytelling with Data*, priorizando clareza, simplicidade visual e uma narrativa orientada por evidências.

---

## 1. A pergunta de pesquisa

> **Nos finais de semana, a letalidade dos acidentes é maior sob clima adverso (chuva, garoa, neblina, granizo e neve) do que sob clima normal?**

Condições meteorológicas adversas podem comprometer a visibilidade, a aderência dos veículos e as condições de circulação nas rodovias.

Diante disso, formulou-se a hipótese de que os acidentes ocorridos nessas condições apresentariam maior letalidade.

**Objetivo:** comparar a proporção de acidentes fatais sob clima normal e adverso, considerando apenas os registros de sábados e domingos.

## 2. Conhecendo a base de dados

![Indicadores gerais da análise](assets/01_panorama.png)

A base utilizada possui **54.895 registros de acidentes**, contendo informações sobre:

- Localização geográfica.
- Data e horário da ocorrência.
- Condições meteorológicas.
- Características das rodovias.
- Causas e tipos de acidentes.
- Quantidade de vítimas e mortes.

Para responder à pergunta, foram selecionadas as seguintes variáveis:

| Variável | Finalidade |
|---|---|
| `id` | Identificar e contar acidentes |
| `data_inversa` | Identificar o período |
| `dia_semana` | Selecionar sábados e domingos |
| `condicao_metereologica` | Classificar as condições climáticas |
| `mortos` | Identificar acidentes fatais |

**Ferramenta utilizada:** Microsoft Excel Online, por meio do SharePoint.

## 3. Preparação e tratamento dos dados

Antes da análise, foi necessário organizar as condições meteorológicas em grupos comparáveis.

### Classificação climática

| Grupo | Condições consideradas |
|---|---|
| **Normal** | Céu Claro, Nublado e Sol |
| **Adverso** | Chuva, Garoa/Chuvisco, Nevoeiro/Neblina, Granizo e Neve |
| **Excluir da comparação** | Ignorado e Vento |

Os registros classificados como **Ignorado** e **Vento** foram mantidos na base original, mas excluídos da comparação, pois não atendiam aos critérios climáticos estabelecidos na pesquisa.

### Criação de variáveis auxiliares

Foram criadas três variáveis:

**`grupo_clima`**

Classifica as condições meteorológicas em Normal, Adverso ou Excluir.

**`periodo_semana`**

Identifica se o acidente ocorreu em um dia útil ou no final de semana.

**`acidente_fatal`**

Recebe o valor **1** quando o acidente apresenta pelo menos uma morte e **0** quando não apresenta mortes.

Essas transformações permitiram realizar cruzamentos e calcular indicadores proporcionais.

---

## 4. A maioria dos acidentes ocorreu sob clima normal

![Distribuição dos acidentes por clima](assets/02_distribuicao_clima.png)

Dos **54.895 acidentes**, **17.447 ocorreram nos finais de semana**.

Após a exclusão de 276 registros sem classificação climática comparável, foram selecionados **17.171 acidentes**.

| Condição climática | Acidentes | Participação |
|---|---:|---:|
| **Normal** | 14.438 | **84,1%** |
| **Adverso** | 2.733 | **15,9%** |
| **Total** | **17.171** | **100%** |

**Primeira descoberta:** a maioria dos acidentes registrados nos finais de semana ocorreu sob condições meteorológicas normais.

Entretanto, essa informação não permite concluir qual condição apresenta maior letalidade.

**Quantidade de acidentes não é sinônimo de gravidade.**

Para responder à pergunta, precisamos comparar a proporção de acidentes fatais em cada grupo.

---

## 5. Como foi medida a letalidade?

Neste projeto, a letalidade foi definida como a **taxa de acidentes fatais**, ou seja, a proporção de acidentes que resultaram em pelo menos uma morte.

**Fórmula:**

Taxa de acidentes fatais (%) = (Acidentes com pelo menos uma morte / Total de acidentes) × 100

Essa metodologia evita confundir o número de pessoas mortas com o número de acidentes fatais.

Por exemplo, um acidente que resulte em três mortes representa **um acidente fatal**, e não três acidentes fatais.

A utilização de taxas permite comparar grupos com quantidades diferentes de acidentes.

## 6. A descoberta: o clima normal apresentou maior taxa de acidentes fatais

![Taxa de acidentes fatais por clima](assets/03_taxa_acidentes_fatais.png)

Os resultados apresentaram um comportamento contrário ao inicialmente esperado.

| Indicador | Clima adverso | Clima normal |
|---|---:|---:|
| Total de acidentes | 2.733 | 14.438 |
| Acidentes fatais | 184 | 1.233 |
| **Taxa de acidentes fatais** | **6,73%** | **8,54%** |

**Principal descoberta:** a taxa de acidentes fatais sob clima normal foi **1,81 ponto percentual maior** do que sob clima adverso.

Portanto, a hipótese de maior letalidade sob condições climáticas adversas **não foi confirmada pelos dados analisados**.

É importante destacar que essa diferença representa uma associação observada, não uma relação de causa e efeito.

---

## 7. A tendência se mantém aos sábados e domingos?

![Comparação entre sábado e domingo](assets/04_comparacao_dias.png)

Para aprofundar a investigação, os acidentes foram separados entre sábados e domingos.

| Dia | Clima | Acidentes | Acidentes fatais | Taxa |
|---|---|---:|---:|---:|
| Sábado | Adverso | 1.376 | 82 | **5,96%** |
| Sábado | Normal | 7.205 | 571 | **7,93%** |
| Domingo | Adverso | 1.357 | 102 | **7,52%** |
| Domingo | Normal | 7.233 | 662 | **9,15%** |

A análise revelou duas descobertas adicionais.

**1. A maior taxa sob clima normal permanece nos dois dias.**

Tanto aos sábados quanto aos domingos, os acidentes ocorridos sob clima normal apresentaram maior proporção de resultados fatais.

**2. Os domingos apresentaram taxas superiores às dos sábados.**

Esse comportamento foi observado tanto sob clima normal quanto sob clima adverso.

Assim, a tendência identificada na análise geral também aparece quando os dias são avaliados separadamente.

---

## 8. Interpretando os resultados

Embora os acidentes sob clima normal tenham apresentado maior taxa de resultados fatais, isso **não significa que dirigir em condições meteorológicas adversas seja mais seguro**.

A gravidade de um acidente pode estar associada a diversos fatores, como:

- Velocidade dos veículos.
- Comportamento dos condutores.
- Características e condições das rodovias.
- Volume de tráfego.
- Horário e fase do dia.
- Localização geográfica.

A pesquisa considera apenas acidentes registrados e não dispõe de informações sobre o volume de veículos expostos a cada condição meteorológica.

Consequentemente, **não é possível calcular a probabilidade de sofrer um acidente** sob clima normal ou adverso com esses dados isoladamente.

Também não foram realizados testes de significância estatística ou ajustes para possíveis fatores de confusão.

**Associação não significa causalidade.**

---

## 9. Conclusão

> **Nos finais de semana, os acidentes sob clima adverso não apresentaram maior letalidade do que aqueles ocorridos sob clima normal, considerando a métrica e os registros analisados.**

A taxa de acidentes fatais foi de:

- **6,73% sob clima adverso.**
- **8,54% sob clima normal.**

A diferença de **1,81 ponto percentual** também apresentou a mesma direção quando os sábados e domingos foram analisados separadamente.

Portanto, os resultados **não sustentam a hipótese inicial** de maior letalidade dos acidentes sob condições meteorológicas adversas.

A principal contribuição deste estudo é demonstrar como a utilização de indicadores proporcionais permite comparar grupos de tamanhos diferentes e produzir interpretações mais adequadas.

---

## 10. Próximos passos

Como continuidade da investigação, recomenda-se:

- Avaliar a relação entre **tipo de pista** e letalidade.
- Investigar as taxas por **horário e fase do dia**.
- Comparar as principais **causas dos acidentes**.
- Analisar diferenças entre **estados e rodovias**.
- Aplicar testes estatísticos para avaliar a incerteza das diferenças observadas.

Essas análises podem ajudar a compreender quais fatores estão associados à gravidade dos acidentes.

---

## Tecnologias e habilidades utilizadas

**Ferramentas**
- Microsoft Excel Online (SharePoint).
- Tabelas Dinâmicas.
- Fórmulas e indicadores.
- Gráficos para análise de dados.

**Competências**
- Análise Exploratória de Dados (EDA).
- Tratamento e classificação de dados.
- Construção de indicadores.
- Comparação de taxas.
- Interpretação de resultados.
- Storytelling com Dados.

### Identidade visual

A apresentação utiliza a seguinte paleta:

- `#2B5059` — clima normal e informações principais.
- `#4E7986` — elementos secundários.
- `#CF5947` — clima adverso e destaques.
- `#FFFFFF` — fundo.

### Referência metodológica

KNAFLIC, Cole Nussbaumer. *Storytelling with Data: A Data Visualization Guide for Business Professionals*. Wiley, 2015.

### Fonte dos dados

**[Inserir o link oficial da base de acidentes e o período coberto pelos registros antes da publicação.]**
