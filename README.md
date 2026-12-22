# Análise de Campanha de Marketing

Classificação de conversões em campanhas de marketing digital com modelos de machine learning. O projeto foi desenvolvido para a disciplina ECOM08A.

A partir do perfil do cliente e do seu engajamento com a campanha, o objetivo é prever a coluna `Conversion`:

- `1`: o cliente realizou a ação desejada, como uma compra ou inscrição;
- `0`: a conversão não ocorreu.

## Resultados

Avaliação em 1.600 registros de teste (20% da base):

| Modelo | Acurácia | AUC | Recall (classe 0) | F1 (classe 0) | F1 macro |
|---|---:|---:|---:|---:|---:|
| **SVM (RBF)** | **89,31%** | **0,79** | 0,21 | 0,32 | 0,63 |
| Regressão logística | 88,81% | **0,79** | 0,18 | 0,28 | 0,61 |
| Rede neural (MLP) | 84,94% | 0,72 | **0,41** | **0,40** | **0,65** |
| Árvore de decisão | 83,75% | 0,65 | 0,39 | 0,37 | 0,64 |

**Como interpretar:** a base é desbalanceada, com 87,65% de conversões. No conjunto de teste, prever sempre `1` já daria 87,88% de acurácia. Por isso, a acurácia isolada engana:

- O SVM e a regressão logística superam essa referência por pouco e têm os melhores AUCs, mas identificam só cerca de 20% dos casos de não conversão.
- A rede neural e a árvore de decisão ficam abaixo da referência em acurácia, mas identificam cerca de 40% dos casos de não conversão.

![Curvas ROC dos quatro modelos](reports/figures/curva_roc.png)

<details>
<summary>Matrizes de confusão</summary>

![Matrizes de confusão dos quatro modelos](reports/figures/matrizes_confusao.png)

</details>

## Estrutura do repositório

```text
.
├── data/
│   └── digital_marketing_campaign_dataset.csv   # base de dados
├── notebooks/
│   └── classification.ipynb                     # análise completa
├── reports/
│   ├── classification.pdf                       # notebook exportado em PDF
│   └── figures/                                 # gráficos usados neste README
├── requirements.txt
├── LICENSE
└── README.md
```

## Como executar

É necessário ter Python 3.11 ou superior (o notebook foi desenvolvido na versão 3.13).

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/FabioStolf25/ECOM08A-Analise_Campanha_Marketing.git
   cd ECOM08A-Analise_Campanha_Marketing
   ```

2. Crie e ative um ambiente virtual:

   ```bash
   python -m venv venv
   source venv/bin/activate   # no Windows: venv\Scripts\activate
   ```

3. Instale as dependências e abra o notebook:

   ```bash
   pip install -r requirements.txt
   jupyter notebook notebooks/classification.ipynb
   ```

O notebook lê a base pelo caminho relativo `../data/`, portanto deve ser executado a partir da pasta `notebooks/` (o padrão do Jupyter). Para só ler a análise, abra o [PDF](reports/classification.pdf).

## Dados

São 8.000 registros e 20 colunas, sem valores ausentes nem linhas duplicadas.

| Grupo | Colunas |
|---|---|
| Cliente | `CustomerID`, `Age`, `Gender`, `Income` |
| Campanha | `CampaignChannel`, `CampaignType`, `AdSpend`, `AdvertisingPlatform`, `AdvertisingTool` |
| Engajamento | `ClickThroughRate`, `ConversionRate`, `WebsiteVisits`, `PagesPerVisit`, `TimeOnSite`, `SocialShares`, `EmailOpens`, `EmailClicks` |
| Histórico | `PreviousPurchases`, `LoyaltyPoints` |
| Alvo | `Conversion` |

## Metodologia

1. **Análise exploratória:** estatísticas descritivas, verificação de duplicatas e valores ausentes e matriz de correlação.
2. **Seleção de colunas:** remoção de `CustomerID` (identificador) e de `AdvertisingPlatform` e `AdvertisingTool` (valor único em toda a base).
3. **Pré-processamento:** `StandardScaler` nas variáveis numéricas e `OneHotEncoder` nas categóricas, dentro de um `Pipeline`.
4. **Divisão:** 80% para treino e 20% para teste, com `random_state=42`.
5. **Avaliação:** acurácia, precisão, recall, F1, matriz de confusão e curva ROC/AUC.

## Limitações e próximos passos

- Tratar o desbalanceamento, por exemplo com `class_weight`, reamostragem ou ajuste do limiar de decisão.
- Usar divisão estratificada e validação cruzada, já que os resultados vêm de uma única divisão.
- Ajustar os hiperparâmetros, que estão em sua maioria nos valores padrão.

## Autores

- Fábio Pereira da Silva Stolf
- Felipe Haik Puccinelli

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
