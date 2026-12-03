# Sistema de Identificação e Priorização de Transações Financeiras Potencialmente Fraudulentas

Trabalho de Conclusão de Curso (TCC) de Ciência da Computação do Centro Universitário FEI.

## Sobre o projeto

O trabalho tem como objetivo avaliar comparativamente modelos supervisionados de Machine Learning para identificar e priorizar transações financeiras potencialmente fraudulentas, considerando desempenho preditivo, capacidade de priorização e custo computacional.

A partir dos resultados experimentais, pretende-se selecionar um pipeline para cada conjunto de dados e integrá-lo a uma aplicação web desenvolvida em Django, destinada ao apoio à revisão humana de transações potencialmente fraudulentas.

Nesta primeira etapa (TCC I), o projeto concentra-se na fundamentação teórica, definição da metodologia, caracterização dos conjuntos de dados e realização de experimentos iniciais com Random Forest.

## Estrutura do repositório

- `experimentos/preliminares/`: experimentos exploratórios realizados antes do feedback da orientadora.
- `experimentos/revisão/`: análises de diagnóstico realizadas após o feedback, destinadas à identificação de limitações e à revisão do protocolo experimental.
- `experimentos/correção/`: experimentos realizados após as correções metodológicas.
- `reprodutibilidade/`: arquivos de resultados, métricas, caracterização dos conjuntos de dados, índices de particionamento, configurações dos modelos e registros do ambiente experimental.
- `requirements.txt`: dependências utilizadas nos experimentos.

## Evolução dos experimentos

Os experimentos foram organizados em três etapas:

| Notebook | Descrição |
|---|---|
| `RF_preliminar.ipynb` | Experimentos exploratórios anteriores ao feedback da orientadora. |
| `RF_revisao.ipynb` | Análises de diagnóstico e revisão do protocolo experimental após o feedback. |
| `RF_corrigido.ipynb` | Experimentos realizados com o protocolo experimental corrigido. |

Os experimentos preliminares foram preservados para documentar a evolução metodológica do trabalho.

Os resultados experimentais de desempenho apresentados na versão final do artigo do TCC I correspondem aos experimentos corrigidos, realizados após o feedback da orientadora.

## Conjuntos de dados

O trabalho considera dois conjuntos de dados rotulados, analisados de maneira independente:

- [ULB Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- [IEEE-CIS Fraud Detection](https://www.kaggle.com/competitions/ieee-fraud-detection/data)

Os conjuntos de dados originais não estão incluídos neste repositório e devem ser obtidos por meio dos links acima.

## Execução dos experimentos

Os notebooks foram desenvolvidos e executados utilizando Python no ambiente Google Colab.

Para reproduzir os experimentos:

1. Clone o repositório na branch experimental:

   ```bash
   git clone -b experimental https://github.com/MorganaZanetti/Fraud-Detection-System.git
   ```

2. Realize o download dos conjuntos de dados necessários.

3. Abra o notebook desejado no [Google Colab](https://colab.research.google.com/).

4. Caso necessário, instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

5. Disponibilize os arquivos dos conjuntos de dados no ambiente de execução e ajuste seus caminhos no notebook, se necessário.

6. Execute as células sequencialmente.

Os arquivos presentes na pasta `Reprodutibilidade/` permitem consultar os resultados obtidos e verificar as configurações e partições utilizadas nos experimentos.

## Tecnologias utilizadas

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- Imbalanced-learn
- Matplotlib

## Integrantes

- Orlando Nagrockis Bertholdo
- Lorenzo Colonnese Chiganças
- Morgana Rodrigues Zanetti
- Paulo Gabriel Gonçalves Leme

**Orientadora:** Profa. Dra. Gabriela Oliveira Biondi

## Status do projeto

TCC I — 2º semestre de 2026.

O desenvolvimento da aplicação Django, a comparação completa dos modelos supervisionados e a validação da integração estão previstos para o TCC II.
