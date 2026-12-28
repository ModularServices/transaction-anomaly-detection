# 🛡️ Detecção de Anomalias em Transações Financeiras (Cartão de Crédito)

Projeto desenvolvido em Python no **Google Colab** para detecção de fraudes em transações de cartão de crédito utilizando algoritmos de Machine Learning e técnicas para dados desbalanceados.

---

## 📌 1. O Problema de Negócio e o Desafio do Desbalanceamento

Em problemas de detecção de fraude, a classe de interesse (fraude) é extremamente rara. Neste dataset:
* **Transações Normais (0):** 99.83% (~284.315 transações)
* **Transações Fraudulentas (1):** 0.17% (492 transações)

### Por que a Acurácia Engana?
Um modelo ingênuo que classifique todas as transações como "não fraude" obteve uma acurácia de **99,83%**. No entanto, ele falharia em detectar **100% das fraudes reais**, sendo inútil para o negócio.

Por isso, as métricas prioritárias para avaliação neste projeto são:
* **Recall (Sensibilidade):** Percentual de fraudes reais capturadas pelo modelo (métrica principal).
* **Precision (Precisão):** Percentual de acertos dentre as transações marcadas como fraude.
* **F1-Score:** Média harmônica equilibrando Precisão e Recall.
* **Curva Precision-Recall:** Avaliação gráfica prioritária em relação à curva ROC devido ao desbalanceamento severo.

---

## 🛠️ 2. Preparação e Pré-processamento dos Dados

1. **Transformação Logarítmica (`np.log1p`):** Aplicada sobre a variável `Amount` para suavizar a assimetria da distribuição dos valores das transações.
2. **Padronização (`StandardScaler`):** Escalonamento das variáveis `Amount_log` e `Time` para manter média 0 e desvio padrão 1, equiparando-as às variáveis de PCA (`V1` a `V28`).
3. **Divisão Estratificada (`stratify=y`):** Separação dos dados em 80% treino e 20% teste, preservando rigorosamente a proporção de 0,17% de fraudes em ambos os conjuntos.

---

## 📊 3. Comparação entre os Modelos (Classe de Fraude - 1)

| Modelo | Recall (Fraude) | Precision (Fraude) | F1-Score (Fraude) | Técnica de Balanceamento |
| :--- | :---: | :---: | :---: | :--- |
| **Regressão Logística (Baseline)** | ~91.84% | ~6.03% | ~11.32% | `class_weight='balanced'` |
| **Random Forest** | ~77.55% | ~85.39% | ~81.28% | `class_weight='balanced'` |
| **XGBoost** | ~81.63% | ~86.96% | ~84.21% | `scale_pos_weight` |

---

## ⚙️ 4. Otimização, Pipeline e Ajuste do Limiar de Decisão

* **Pipeline Integrado:** Unificação do pré-processamento (`StandardScaler`) e do modelo para evitar vazamento de dados (*data leakage*).
* **Ajuste do Limiar de Decisão (*Threshold Tuning*):** Redução do limiar padrão de **0.5 para 0.3**. Essa alteração torna o modelo mais sensível, aumentando o **Recall** para capturar um volume maior de fraudes.
* **GridSearchCV:** Busca exaustiva de hiperparâmetros (ajuste do parâmetro de regularização `C`) configurada estritamente com foco na otimização do **Recall**.

---

## 🔍 5. Explicabilidade do Modelo (SHAP & Importância de Variáveis)

Para compreender o raciocínio por trás das classificações do modelo:
* **Variáveis de Maior Impacto:** Os componentes de PCA **`V14`**, **`V10`**, **`V12`** e **`V4`** apresentaram a maior influência na pontuação de risco.
* **Análise SHAP:** Demonstrou que valores fortemente reduzidos (pontos azuis à direita no summary plot) em variáveis como `V14` elevam drasticamente a probabilidade de a transação ser marcada como fraude.

---

## 🚀 6. Diferenciais e Evoluções Implementadas

* Estruturação de `Pipeline` limpo e reprodutivo no `scikit-learn`.
* Alteração intencional do limiar de decisão para priorizar o **Recall** de fraudes em ambiente de produção.
* Aplicação da biblioteca **SHAP** para auditoria e explicabilidade do modelo (*Explainable AI*).

---

## 💻 7. Como Executar o Projeto

1. Acesse o arquivo do notebook no **Google Colab**.
2. Execute as células em ordem sequencial.
3. A base de dados é lida diretamente da URL pública (`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`), sem necessidade de download manual.
