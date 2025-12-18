
# PROVA DE ESTATÍSTICA

## 📂 Estrutura do Repositório

```text
├── notebooks/             
│   ├── Questao1.ipynb
│   ├── Questao2.ipynb
│   ├── Questao3.ipynb
│   └── Questao4.ipynb
├── requirements.txt       # Dependências do projeto
└── README.md              # Documentação do projeto

```

----------

## 🚀 Como Executar o Projeto

### Pré-requisitos

Certifique-se de ter o **Python 3.8+** instalado. Recomenda-se o uso de um ambiente virtual (venv ou conda).

### 1. Instalação das Dependências

Clone este repositório e instale as bibliotecas necessárias:


```Bash
git clone URL_REPOSITORIO
cd REPOSITORIO-CLONADO-LOCAL
pip install -r requirements.txt

```

### 2. Executando os Notebooks

Como os arquivos são do formato `.ipynb`, há opções principais para executá-los:

#### Opção A: Via Visual Studio Code (Recomendado)

1.  Instale a extensão **"Jupyter"** no VS Code.
    
2.  Abra o arquivo desejado (ex: `Questao1.ipynb`).
    
3.  Clique no botão **"Run All"** (ou "Executar Tudo") no topo do editor.
    

#### Opção B: Via Jupyter Lab / Notebook (Browser)

No terminal, execute:


```Bash
jupyter notebook
```

#### Opção C: Via Google Colab

Acesse o Google Colab e abra os notebooks para execução no ambiente remoto do google

### 3. Sobre Reprodutibilidade (Seeds)

Os códigos foram configurados com uma semente aleatória (`np.random.seed(42)` ou `random_state=42`) para garantir que os gráficos e estatísticas apresentados neste relatório sejam reproduzíveis.

----------

## 🧪 Abordagem Adotada e Resultados

O trabalho foi dividido em quatro experimentos principais:

### Questão 1: Lei dos Grandes Números (Dado Honesto)

-   **Abordagem:** Utilizou-se `numpy.random.randint` para simular uma Distribuição Uniforme Discreta.
    
-   **Resultados:** A simulação de $10^6$ lançamentos apresentou erro marginal ($< 0.1\%$) em relação à probabilidade teórica ($1/6$), validando a Lei dos Grandes Números.
    

### Questão 2: Probabilidade Não-Uniforme (Dado Viciado)

-   **Abordagem:** Utilizou-se `numpy.random.choice` com pesos ponderados (viés na Face 4).
    
-   **Análise:** A soma dos desvios absolutos resultou em zero, confirmando a consistência matemática do simulador.
    

### Questão 3: Distribuição Normal Truncada (Manutenção)

-   **Cenário:** Custos de manutenção limitados entre R$ 500 e R$ 5.000.
    
-   **Resultados:** A simulação comprovou que o truncamento desloca a média teórica de R$ 2.500 para **R$ 2.511,69** devido à assimetria dos limites. A média empírica seguiu este comportamento com alta precisão.
    

### Questão 4: Monte Carlo (Risco de Liquidez)

-   **Cenário:** Esgotamento de um fundo de R$ 50 Milhões via empréstimos aleatórios.
    
-   **Resultados:**
    
    -   **Média Simulada:** 1.204,53 clientes atendidos.
        
    -   **Risco:** O baixo desvio padrão (13,8) indica alta previsibilidade operacional.
        

----------

## 📊 Discussão de Limitações

A análise crítica identificou:

1.  **Erro de Amostragem:** Flutuações naturais esperadas em amostras finitas ($N=10.000$), mitigadas pelo tamanho robusto da amostra.
    
2.  **Limitações do Modelo:** O uso de distribuição uniforme na Questão 4 é uma simplificação teórica; dados reais de crédito tenderiam a distribuições assimétricas (cauda longa).
    

----------

**Autor:** João Paulo Vieira da Rosa

