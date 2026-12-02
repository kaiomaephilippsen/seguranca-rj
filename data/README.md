# Dados

Os arquivos brutos **não são versionados** neste repositório (as fontes são atualizadas periodicamente e o shapefile é pesado). Baixe e coloque aqui, ou envie ao Colab, com **exatamente estes nomes**:

| Arquivo | Fonte | Conteúdo |
|---|---|---|
| `BaseDPEvolucaoMensalCisp.csv` | ISP-RJ | Indicadores mensais por CISP (latin1, separador `;`) |
| `PopulacaoEvolucaoAnualCisp.csv` | ISP-RJ | População anual por CISP (`circ;ano;pop`, decimal `,`) |
| `Relacao_RISPxAISPxCISP.csv` | ISP-RJ | Território de cada CISP (bairros atendidos) |
| `Limite_de_Bairros.zip` | Data.Rio / Prefeitura do Rio | Shapefile dos bairros (SIRGAS 2000 UTM 23S) |

Portais: <https://www.ispdados.rj.gov.br/> e <https://www.data.rio/>.

A análise usa o ano de 2022, último com população por CISP. Se a base do ISP for atualizada, os números podem diferir levemente dos publicados no README.
