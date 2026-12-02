# Interpretação completa: clusters de criminalidade no Rio de Janeiro (2022)

Este documento explica o que os clusters mostram e o que não mostram. Todos os números vêm do notebook `notebooks/Clusters_RJ_2022.ipynb` e dos arquivos em `results/`.

## 1. Resumo

1. O município tem **41 delegacias (CISPs)**, que foram agrupadas em 4 perfis a partir de taxas por 100 mil habitantes de 4 indicadores: CVLI, letalidade violenta, roubo de rua e roubo de veículo.
2. O risco **não se distribui de forma proporcional à população**: o grupo de maior violência letal tem 24% dos moradores, mas concentra 40,5% dos CVLI e 41,4% dos roubos de veículo.
3. Entre as CISPs, a taxa de CVLI vai de **1,2 a 26,3 por 100 mil** (sem contar as 3 CISPs do Centro, que formam o cluster 3): diferença de cerca de 20 vezes dentro da mesma cidade.
4. Violência letal e roubo de veículo andam juntos; **roubo de rua é outra dimensão** e é bem mais parecido entre as regiões.
5. O **Centro** é um caso à parte: poucos moradores e muita gente circulando, o que distorce qualquer taxa por residente.
6. Os clusters 0, 1 e 2 formam um contínuo, não grupos nítidos. É um mapa de **tendência**, não uma classificação oficial de bairros.

## 2. O que foi medido

| Item | Escolha |
|---|---|
| Unidade de análise | CISP (circunscrição de delegacia), depois projetada nos bairros |
| Ano | 2022, último ano com população por CISP |
| Variáveis | CVLI, letalidade violenta, roubo de rua, roubo de veículo, todas por 100 mil hab. |
| Técnica | `StandardScaler` + K-Means (k = 4) + PCA para visualizar |
| Tratamento especial | CISP 1 ajustada fora do modelo e classificada depois |

Definições (segundo o ISP-RJ): **CVLI** reúne homicídio doloso, latrocínio e lesão corporal seguida de morte. **Letalidade violenta** soma ao CVLI as mortes por intervenção de agente do Estado. **Roubo de rua** reúne roubos a transeunte, de celular e em coletivo. **Taxa por 100 mil** = ocorrências ÷ população × 100.000.

## 3. Panorama: população x crimes

| Cluster | % da população | % dos CVLI | % da letalidade violenta | % do roubo de rua | % do roubo de veículo |
|---|---:|---:|---:|---:|---:|
| 0 - Menor risco | 42,1 | 24,1 | 19,6 | 27,8 | 18,5 |
| 1 - Risco intermediário | 32,7 | 33,0 | 35,0 | 31,3 | 39,2 |
| 2 - Violência letal e roubo de veículos elevados | 24,1 | 40,5 | 43,5 | 29,9 | 41,4 |
| 3 - Centro | 1,1 | 2,4 | 1,8 | 11,0 | 0,9 |

Taxas agregadas por 100 mil hab. (soma do cluster ÷ população do cluster):

| Cluster | CVLI | Roubo de rua | Roubo de veículo |
|---|---:|---:|---:|
| 0 | 7,3 | 366 | 90 |
| 1 | 12,9 | 531 | 246 |
| 2 | 21,5 | 690 | 353 |
| 3 | 27,3 | 5.446 | 169 |

Leitura: do cluster 0 para o 2, o **CVLI triplica** (7,3 → 21,5) e o **roubo de veículo quadruplica** (90 → 353), mas o **roubo de rua só cerca de dobra** (366 → 690). Nas medianas por CISP usadas na tabela do README, a razão é de ~4x para CVLI e ~6x para roubo de veículo; a diferença vem de a mediana ignorar o peso das CISPs maiores.

No total do município, em 2022 as 41 CISPs somam 875 CVLI, 1.319 casos de letalidade violenta, 38.023 roubos de rua e 14.052 roubos de veículo.

## 4. Leitura de cada cluster

### Cluster 0 - Menor risco (17 CISPs, 61 bairros, 2,88 mi de habitantes)
- **Perfil:** menores taxas em todos os indicadores. Mediana de CVLI 6,0, letalidade 8,4, roubo de veículo 67.
- **Onde:** Zona Sul, Barra da Tijuca, Ilha do Governador, Zona Oeste distante (Campo Grande, Santa Cruz, Guaratiba) e partes de Jacarepaguá, Tijuca e Vila Isabel.
- **Extremos:** as menores taxas de CVLI do município estão aqui, como a CISP 15 (Gávea, Jardim Botânico, Lagoa, São Conrado e Vidigal), com 1,2, e a CISP 13 (Copacabana, parte), com 1,3.
- **Cuidado:** são taxas calculadas sobre 1 ou 2 casos por ano. Pequenas variações mudam muito o número.
- **Cuidado 2:** "menor risco registrado" não é "ausência de risco". O registro policial depende de as pessoas procurarem a delegacia.

### Cluster 1 - Risco intermediário (12 CISPs, 52 bairros, 2,24 mi)
- **Perfil:** violência letal cerca de 2 vezes a do cluster 0 (mediana de CVLI 12,8) e roubo de veículo cerca de 4 vezes (277). O roubo de rua é parecido com o do cluster 0 (533 x 474).
- **Onde:** Méier e adjacências, Bangu, Realengo, Vigário Geral, parte de Jacarepaguá e São Cristóvão.
- **O que o separa do cluster 0:** o roubo de veículo e a violência letal, não o roubo de rua. Um exemplo é a CISP 23 (Cachambi, Méier e Todos os Santos): CVLI baixo (9 por 100 mil), mas roubo de veículo de 482, entre os cinco maiores do município.
- **Ponte:** funciona como transição entre os clusters 0 e 2 (ver PCA).

### Cluster 2 - Violência letal e roubo de veículos elevados (9 CISPs, 47 bairros, 1,65 mi)
- **Perfil:** mediana de CVLI 22,8, letalidade 33,9 e roubo de veículo 397. É o grupo de maior concentração de violência letal.
- **Onde:** Inhaúma, Irajá, Pavuna, Penha, Ramos, Anchieta, Rio Comprido, Madureira e o entorno do Alemão e da Maré.
- **Extremos:** as CISPs 29 (Madureira e arredores), 40 (Coelho Neto, Honório Gurgel, Rocha Miranda) e 44 (Del Castilho, Inhaúma, Maria da Graça) têm CVLI de 23 a 24 por 100 mil e roubo de veículo entre 470 e 540 por 100 mil.
- **Letalidade x CVLI:** a distância entre letalidade violenta (33,9) e CVLI (22,8) é maior aqui do que no cluster 0 (8,4 contra 6,0). Como a letalidade inclui mortes por intervenção de agente do Estado, isso pode indicar maior presença desse tipo de morte nas áreas do cluster 2, mas a leitura depende das definições do ISP e não permite conclusões sobre causas.
- **Cuidado:** a CISP 6 (Cidade Nova, Rio Comprido, Estácio e parte do Centro) tem a maior taxa de CVLI do grupo (26,3), mas parte do território é Centro, com muita população flutuante.

### Cluster 3 - Centro (3 CISPs: 1, 4 e 5; 6 bairros; 77 mil moradores)
- **Perfil:** roubo de rua de 5.446 por 100 mil hab. (agregado), cerca de 8 vezes o do cluster 2. CVLI baixo em número absoluto: 2, 10 e 9 casos.
- **Onde:** Centro, região portuária e Paquetá, conforme a tabela de territórios do ISP.
- **Como ler:** a população residente é pequena (a CISP 1 tem ~1.800 pessoas), mas milhões de pessoas circulam por lá. A taxa por morador não representa o risco de quem transita. O grupo reúne 1,1% da população e 11% dos roubos de rua.
- **Não é** "o lugar mais violento do Rio". É o lugar onde a taxa por residente deixa de ser uma boa medida.

## 5. Principais achados

1. **Desigualdade espacial forte.** O CVLI varia cerca de 20 vezes entre CISPs fora do Centro (1,2 a 26,3 por 100 mil). Os 24% de moradores do cluster 2 concentram 40% dos CVLI.
2. **Duas dimensões, não uma.** O PCA mostra que a primeira componente (64% da variância) é a intensidade geral de violência letal e roubo de veículo. A segunda (23%) é quase só roubo de rua (peso 0,91). Na correlação entre as CISPs (sem a CISP 1), CVLI e letalidade têm 0,93, CVLI e roubo de veículo 0,58, mas roubo de rua e roubo de veículo só 0,13.
3. **Roubo de rua é mais "espalhado".** Entre os clusters 0 e 2 ele cerca de dobra, enquanto CVLI triplica e roubo de veículo quadruplica.
4. **Taxa muda a história.** O agrupamento por taxa difere bastante do por contagem (ARI ≈ 0,23). Áreas grandes e populosas lideram em volume, mas isso não significa maior risco por morador.
5. **O mapa é um contínuo.** A silhueta é 0,42 (0,48 com k = 3) e os clusters 0, 1 e 2 se encadeiam no PCA. As fronteiras são em parte arbitrárias.

## 6. O que não dá para concluir

- **Causas.** O estudo é descritivo. Não explica por que uma região tem mais crime, nem avalia política pública.
- **Risco individual.** Um cluster descreve a delegacia, não a rua ou a pessoa. Dentro de uma mesma CISP há bairros e quarteirões muito diferentes.
- **Bairro = delegacia.** Bairros atendidos por mais de uma CISP têm um cluster consolidado (11 casos); seis bairros fora da tabela do ISP herdam o cluster do vizinho mais próximo.
- **Tendência.** Há um único ano. Não dá para dizer se algo está melhorando ou piorando.
- **Crime real.** Os dados são registros policiais; a subnotificação varia entre regiões e tipos de crime.
- **Precisão das taxas.** A população por CISP é estimada por área, e a soma (6,85 mi) fica acima do Censo 2022 (~6,2 mi). Taxas em CISPs com poucos casos são instáveis.
- **Escolha de k.** k = 4 foi uma escolha interpretativa; a silhueta é maior com k = 3.

## 7. Glossário

- **CISP:** Circunscrição Integrada de Segurança Pública, a área de atuação de uma delegacia.
- **CVLI:** Crimes Violentos Letais Intencionais.
- **Letalidade violenta:** CVLI mais mortes por intervenção de agente do Estado (definição do ISP).
- **Taxa por 100 mil:** ocorrências divididas pela população e multiplicadas por 100.000, para comparar áreas de tamanhos diferentes.
- **K-Means:** algoritmo que agrupa observações parecidas em k grupos.
- **PCA:** técnica que resume várias variáveis em poucas dimensões para visualização.
- **Silhueta:** medida de quão bem separados estão os grupos (de -1 a 1).
- **ARI:** índice que compara dois agrupamentos (1 = idênticos, 0 = sem relação).
- **População flutuante:** pessoas que circulam por uma área sem morar nela.
