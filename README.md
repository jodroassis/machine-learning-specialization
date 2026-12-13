# 🤖 Machine Learning Specialization: anotações, labs e projetos

Repositório de estudos da **[Machine Learning Specialization](https://www.deeplearning.ai/courses/machine-learning-specialization/)** da DeepLearning.AI e Stanford Online, ministrada por **Andrew Ng**.

Aqui reúno minhas anotações, os laboratórios e exercícios do curso, e projetos próprios que aplicam o que aprendi em dados reais.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## 📚 Progresso

| Curso | Tema | Semanas | Status |
|---|---|---|---|
| [Curso 1](curso-1-regressao-e-classificacao/) | Supervised Machine Learning: Regression and Classification | 3 | ⬜ |
| [Curso 2](curso-2-algoritmos-avancados/) | Advanced Learning Algorithms | 4 | ⬜ |
| [Curso 3](curso-3-nao-supervisionado-recomendacao-rl/) | Unsupervised Learning, Recommenders, Reinforcement Learning | 3 | ⬜ |

Legenda: ⬜ não iniciado · 🟨 em andamento · ✅ concluído

## 🚀 Projetos de portfólio

Projetos próprios, feitos fora do curso, para praticar com dados reais. Detalhes em [`projetos/`](projetos/).

| Projeto | Técnica | Status |
|---|---|---|
| _Em breve_ | | |

## 🧠 O que estou aprendendo

**Curso 1: Regressão e classificação**
- Regressão linear (simples e múltipla), função de custo e gradiente descendente
- Feature scaling, feature engineering e regressão polinomial
- Regressão logística, overfitting e regularização

**Curso 2: Algoritmos avançados**
- Redes neurais com TensorFlow e em NumPy puro
- Ativações (ReLU, sigmoide, softmax), classificação multiclasse e otimizador Adam
- Viés e variância, curvas de aprendizado, análise de erros e métricas
- Árvores de decisão, Random Forest e XGBoost

**Curso 3: Não supervisionado, recomendação e aprendizado por reforço**
- K-means e detecção de anomalias
- Sistemas de recomendação (filtragem colaborativa e baseada em conteúdo) e PCA
- Aprendizado por reforço: equação de Bellman e Deep Q-Network

## 🗂️ Estrutura do repositório

```
.
├── curso-1-regressao-e-classificacao/
│   └── semana-N/
│       ├── README.md        # tópicos, labs e dúvidas da semana
│       ├── anotacoes.md     # resumo com minhas palavras
│       └── labs/            # notebooks
├── curso-2-algoritmos-avancados/
├── curso-3-nao-supervisionado-recomendacao-rl/
├── projetos/                # projetos de portfólio
├── recursos/                # glossário e links úteis
└── requirements.txt
```

## ⚙️ Como rodar os notebooks (VS Code)

**Pré-requisitos:** [Python 3.12](https://www.python.org/downloads/) (versão estável compatível com TensorFlow e as demais bibliotecas; qualquer 3.10+ serve), [Git](https://git-scm.com/downloads) e [VS Code](https://code.visualstudio.com/). No Windows, marque **"Add python.exe to PATH"** no instalador do Python.

**1. Clonar e criar o ambiente virtual**

```bash
git clone https://github.com/jodroassis/machine-learning-specialization.git
cd machine-learning-specialization
python -m venv .venv          # no macOS/Linux pode ser python3
```

**2. Ativar o ambiente e instalar as dependências**

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

> No Windows, se o PowerShell bloquear o script de ativação, rode uma vez:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

**3. Abrir no VS Code**

```bash
code .
```

- Aceite instalar as **extensões recomendadas** (Python, Pylance e Jupyter), listadas em `.vscode/extensions.json`.
- Abra um `.ipynb`, clique em **Select Kernel** (canto superior direito) → **Python Environments** → `.venv`.
- Rode uma célula com `Shift+Enter`.

**Teste rápido** (numa célula):

```python
import numpy as np, matplotlib, sklearn, tensorflow as tf
print(np.__version__, sklearn.__version__, tf.__version__)
```

Prefere o navegador? Com o ambiente ativado, `jupyter lab` também funciona.

## 📝 Sobre os exercícios avaliados

Seguindo o [código de honra do Coursera](https://www.coursera.support/s/article/209818863-Coursera-Honor-Code), este repositório não publica as soluções dos exercícios avaliados (graded labs). Aqui ficam anotações, labs opcionais e implementações próprias.

## 🙏 Créditos

Conteúdo do curso © [DeepLearning.AI](https://www.deeplearning.ai/) e Stanford Online. As anotações e os projetos deste repositório são de minha autoria.
