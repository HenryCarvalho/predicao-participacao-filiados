# Análise Preditiva de Engajamento de Filiados

Este projeto utiliza técnicas de Ciência de Dados e Machine Learning para realizar uma análise aprofundada sobre o engajamento dos filiados aposentados de um sindicato. O objetivo é transformar dados brutos em insights estratégicos para aumentar a participação em assembleias sindicais.

## 🎯 Objetivo Principal

O notebook `analise_preditiva_sindicato.ipynb` foi desenhado para:

1.  Identificar os principais fatores que influenciam a participação dos filiados.
2.  Segmentar os filiados em perfis comportamentais (personas).
3.  Fornecer uma base para a criação de um plano de ação focado em aumentar o engajamento.

---

## 🛠️ Metodologia Aplicada no Notebook

O projeto foi estruturado nas seguintes fases, todas contidas no notebook principal:

1.  **Engenharia de Features:** Criação de variáveis comportamentais a partir dos dados brutos, como `Taxa_Participacao`, `Recencia_Voto`, `Tempo_Aposentadoria` e `Engajamento_Inicial`.
2.  **Análise de Pareto:** Identificação das delegacias que concentram a maior parte dos filiados não engajados, permitindo focar os esforços.
3.  **Modelagem Preditiva (Regressão Logística):** Desenvolvimento de um modelo para prever a probabilidade de não participação e identificar os fatores de maior influência.
4.  **Clusterização (K-Means):** Segmentação dos filiados em grupos homogêneos para a criação de personas e facilitar estratégias de comunicação personalizadas.
5.  **Síntese Estratégica:** Consolidação de todos os insights em um plano de ação com metas e KPIs mensuráveis.

---

## 📁 Estrutura do Projeto

```
.
├── 📄 analise_preditiva_sindicato.ipynb  # Notebook principal com toda a análise.
├── 📄 filiados.csv                       # Dados brutos dos filiados.
├── 📄 assembleias.csv                    # Dados brutos da participação em assembleias.
├── 📄 requirements.txt                   # Dependências do Python para o projeto.
└── 📄 README.md                          # Este arquivo.
```

---

## 🚀 Como Executar o Projeto

Para replicar a análise, siga os passos abaixo:

1.  **Clone o repositório (se aplicável):**

    ```bash
    git clone <https://github.com/HenryCarvalho/predicao-participacao-filiados.git>
    cd <predicao-participacao-filiados>
    ```

2.  **Crie e ative um ambiente virtual:**

    ```bash
    python -m venv venv
    # Windows
    .\venv\Scripts\activate
    # macOS/Linux
    source venv/bin/activate
    ```

3.  **Instale as dependências:**

    ```bash
    pip install -r requirements.txt
    ```

4.  **Execute o Jupyter Notebook:**
    - Abra o arquivo `analise_preditiva_sindicato.ipynb` em um ambiente como Jupyter Lab ou VS Code.
    - Execute todas as células do notebook para gerar as análises, gráficos e resultados.
