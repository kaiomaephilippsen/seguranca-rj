# Segurança RJ

![Python](https://img.shields.io/badge/python-3.10+-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/an%C3%A1lise-2022-lightgrey)
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaiomaephilippsen/seguranca-rj/blob/main/notebooks/Clusters_RJ_2022.ipynb)

Agrupamento das delegacias (CISPs) do município do Rio de Janeiro por **taxa de criminalidade por 100 mil habitantes** (K-Means + PCA), projetado no mapa de bairros.

![Mapa dos clusters](docs/mapa_clusters.png)

## Sumário
[Principais resultados](#principais-resultados) · [Interpretação completa](INTERPRETACAO.md) · [Método](#método) · [Limitações](#limitações) · [Como reproduzir](#como-reproduzir) · [Estrutura](#estrutura-do-repositório) · [Dados](#dados-e-fontes) · [Sobre](#sobre) · [Bairros por cluster](#bairros-por-cluster)

## Principais resultados

| Cluster | CISPs | Bairros | Pop. (mi) | CVLI | Letalidade violenta | Roubo de rua | Roubo de veículo |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 - Menor risco | 17 | 61 | 2,88 | 6,0 | 8,4 | 474 | 67 |
| 1 - Risco intermediário | 12 | 52 | 2,24 | 12,8 | 19,8 | 533 | 277 |
| 2 - Violência letal e roubo de veículos elevados | 9 | 47 | 1,65 | 22,8 | 33,9 | 742 | 397 |
| 3 - Centro: roubo de rua extremo | 3 | 6 | 0,08 | 29,3 | 35,1 | 5.229 | 176 |

*Medianas por 100 mil habitantes, 2022. Pop. em milhões.*

- **Cluster 0 - Menor risco:** Zona Sul, Barra da Tijuca, Ilha do Governador e Zona Oeste distante.
- **Cluster 1 - Risco intermediário:** Méier e adjacências, Bangu, Realengo, Vigário Geral, parte de Jacarepaguá. Roubo de veículo ~4x o do Cluster 0.
- **Cluster 2 - Violência letal e roubo de veículos elevados:** Inhaúma, Irajá, Pavuna, Penha, Ramos, Anchieta, Rio Comprido, Madureira e entorno do Alemão e da Maré. CVLI ~4x o do Cluster 0.
- **Cluster 3 - Centro:** poucos moradores e muita população flutuante; roubo de rua por morador ~7x o do grupo seguinte. Não deve ser lido como "o lugar mais violento".

Interpretação detalhada, achados e cuidados de leitura: [INTERPRETACAO.md](INTERPRETACAO.md).

Por que taxa e não contagem? Volume e risco por morador respondem a perguntas diferentes: os agrupamentos por taxa e por contagem diferem bastante (ARI ≈ 0,23).

## Método

1. Crimes de 2022 por CISP (ISP-RJ), somados nos 12 meses.
2. População 2022 por CISP (ISP-RJ) → taxa por 100 mil hab. de **CVLI, letalidade violenta, roubo de rua e roubo de veículo**.
3. `StandardScaler` + K-Means (k = 4, `random_state = 42`, `n_init = 10`). PCA para visualização.
4. A **CISP 1** (~1.800 moradores, roubo de rua > 50 mil por 100 mil hab.) é ajustada fora do modelo e classificada no centróide mais próximo.
5. A coluna "unidade territorial" da relação RISP/AISP/CISP é separada em bairros e casada com o shapefile de bairros. Bairros atendidos por mais de uma CISP recebem o cluster mais frequente (empate: o mais grave). Seis bairros fora da tabela do ISP herdam o cluster do vizinho mais próximo (hachurados no mapa).

| Cotovelo e silhueta | PCA |
|---|---|
| ![Cotovelo](docs/cotovelo_silhueta.png) | ![PCA](docs/pca_clusters.png) |

- k = 4 foi escolhido por interpretação: a silhueta é maior com k = 3 (0,48) que com k = 4 (0,42). Os clusters 0, 1 e 2 formam um contínuo, sem fronteiras nítidas.
- PC1 (64%) = intensidade geral; PC2 (23%) = roubo de rua. Juntas explicam ~87% da variância.

## Limitações

- **População estimada:** o ISP distribui a estimativa municipal do IBGE entre as CISPs proporcionalmente à área. A soma (~6,85 mi) fica acima do Censo 2022 (~6,2 mi), então as taxas são aproximadas.
- **População flutuante:** taxa por residente exagera o risco no Centro e pode subestimá-lo em áreas muito povoadas.
- **Contagens pequenas:** nas CISPs 1, 4 e 5 o CVLI tem 2, 10 e 9 casos; a taxa é instável.
- **Registro policial** não é crime real: a subnotificação varia entre regiões.
- Os clusters descrevem **delegacias**, não bairros; bairros atendidos por mais de uma CISP têm um cluster consolidado.
- Um único ano (2022), o último com população por CISP.

## Como reproduzir

**No Colab (mais simples):** clique no badge acima, envie os 4 arquivos de [`data/`](data/README.md) para `/content` e execute todas as células.

**Localmente:**
```bash
git clone https://github.com/kaiomaephilippsen/seguranca-rj.git
cd seguranca-rj
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/Clusters_RJ_2022.ipynb
```
No notebook, remova a linha `!pip install ...` e ajuste `DIR = '/content'` para a pasta com os dados (por exemplo, `'../data'`).

Esperado ao final da etapa de K-Means: `Delegacias por cluster: [17, 12, 9, 3]`. Outra versão do scikit-learn pode alterar levemente o resultado; o notebook avisa se isso acontecer.

## Estrutura do repositório

```
seguranca-rj/
├── notebooks/Clusters_RJ_2022.ipynb   # análise completa, já executada
├── INTERPRETACAO.md                   # leitura completa dos clusters
├── results/
│   ├── bairros_clusters_2022.csv      # cluster de cada bairro
│   └── cisp_clusters_2022.csv         # taxas e cluster por CISP
├── docs/                              # figuras usadas neste README
├── data/README.md                     # onde baixar os dados (arquivos não versionados)
├── requirements.txt
├── LICENSE
└── README.md
```

## Dados e fontes

- **ISP-RJ** (Instituto de Segurança Pública do Estado do Rio de Janeiro), [dados abertos](https://www.ispdados.rj.gov.br/): `BaseDPEvolucaoMensalCisp`, `PopulacaoEvolucaoAnualCisp`, `Relacao_RISPxAISPxCISP`.
- **Limite de Bairros** do Município do Rio de Janeiro (shapefile, SIRGAS 2000 UTM 23S), disponível no portal [Data.Rio](https://www.data.rio/).

Os dados pertencem às instituições de origem; consulte os termos de uso de cada portal. O código deste repositório está sob licença MIT.

## Possíveis próximos passos

- Repetir para outros anos (exige população por CISP de cada ano ou projeção).
- Testar transformação logarítmica das taxas ou outras variáveis (ex.: roubo de carga, lesão corporal).
- Comparar com população do Censo 2022 por bairro, sem a distribuição por área.

## Sobre

Projeto pessoal desenvolvido por **Kaioma Eduarda Philippsen**, graduada em Ciências Econômicas pela Unisinos, para aplicar na prática técnicas de aprendizado não supervisionado (K-Means e PCA) estudadas na graduação.

[LinkedIn](https://www.linkedin.com/in/kaioma-eduarda-philippsen-706250180)

## Bairros por cluster

<details><summary>Cluster 0 - Menor risco (61 bairros)</summary>

Alto da Boa Vista, Andaraí, Bancários, Barra da Tijuca, Barra de Guaratiba, Barra Olímpica, Botafogo, Cacuia, Camorim, Campo Grande, Catete, Cidade Universitária, Cocotá, Copacabana, Cosme Velho, Cosmos, Flamengo, Freguesia (Ilha), Freguesia (Jacarepaguá), Galeão, Glória, Grajaú, Grumari, Guaratiba, Gávea, Humaitá, Ilha de Guaratiba, Inhoaíba, Ipanema, Itanhangá, Jardim Botânico, Jardim Carioca, Jardim Guanabara, Joá, Lagoa, Laranjeiras, Leblon, Leme, Moneró, Paciência, Pechincha, Pedra de Guaratiba, Pitangueiras, Portuguesa, Praia da Bandeira, Recreio dos Bandeirantes, Ribeira, Rocinha, Santa Cruz, Santa Teresa, Santíssimo, Senador Vasconcelos, Sepetiba, São Conrado, Tauá, Urca, Vargem Grande, Vargem Pequena, Vidigal, Vila Isabel, Zumbi

</details>

<details><summary>Cluster 1 - Risco intermediário (52 bairros)</summary>

Abolição, Anil, Bangu, Bento Ribeiro, Cachambi, Caju, Campinho, Campo dos Afonsos, Cidade de Deus, Cordovil, Curicica, Deodoro, Encantado, Engenho de Dentro, Engenho Novo, Gardênia Azul, Gericinó, Imperial de São Cristóvão, Jabour, Jacarepaguá, Jacarezinho, Jacaré, Jardim América, Jardim Sulacap, Lins de Vasconcelos, Magalhães Bastos, Mangueira, Maracanã, Marechal Hermes, Méier, Padre Miguel, Parada de Lucas, Piedade, Pilares, Praça da Bandeira, Praça Seca, Realengo, Riachuelo, Rocha, Sampaio, Senador Camará, São Francisco Xavier, Tanque, Taquara, Tijuca, Todos os Santos, Vasco da Gama, Vigário Geral, Vila Kennedy, Vila Militar, Vila Valqueire, Água Santa

</details>

<details><summary>Cluster 2 - Violência letal e roubo de veículos elevados (47 bairros)</summary>

Acari, Anchieta, Argentino, Barros Filho, Benfica, Bonsucesso, Brás de Pina, Cascadura, Catumbi, Cavalcanti, Cidade Nova, Coelho Neto, Colégio, Complexo do Alemão, Costa Barros, Del Castilho, Engenheiro Leal, Engenho da Rainha, Estácio, Guadalupe, Higienópolis, Honório Gurgel, Inhaúma, Irajá, Madureira, Manguinhos, Maria da Graça, Maré, Olaria, Osvaldo Cruz, Parque Anchieta, Parque Colúmbia, Pavuna, Penha, Penha Circular, Quintino Bocaiúva, Ramos, Ricardo de Albuquerque, Rio Comprido, Rocha Miranda, Tomás Coelho, Turiaçú, Vaz Lobo, Vicente de Carvalho, Vila da Penha, Vila Kosmos, Vista Alegre

</details>

<details><summary>Cluster 3 - Centro: roubo de rua extremo (6 bairros)</summary>

Centro, Gamboa, Lapa, Paquetá, Santo Cristo, Saúde

</details>

