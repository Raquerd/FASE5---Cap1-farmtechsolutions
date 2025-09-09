# Nome do projeto
## GRUPO 23
### Integrantes:
- Lais Kurahashi
- Lucas Martinelli
- Davi DaviFerreira

## Estrutura de pastas
Dentre os arquivos e pastas presentes na raiz do projeto, definem-se:

- assets: aqui estão os arquivos relacionados a elementos não-estruturados deste repositório, como imagens.

- config: Posicione aqui arquivos de configuração que são usados para definir parâmetros e ajustes do projeto.

- scripts: Posicione aqui scripts auxiliares para tarefas específicas do seu projeto. Exemplo: deploy, migrações de banco de dados, backups.

- README.md: arquivo que serve como guia e explicação geral sobre o projeto (o mesmo que você está lendo agora).

### Link Video
Link video projeto full: https://youtu.be/PtDoeBidi-8
Link video AWS: https://youtu.be/-YgrTDsR07Q

# Análise Preditiva do Rendimento de Safras Agrícolas

## 1. Descrição do Projeto
Este projeto, desenvolvido como parte da Fase 5 - Capitulo 1 (FarmTech Solutions), foca na aplicação de técnicas de Machine Learning para prever o rendimento de safras agrícolas (Yield). Utilizando um dataset com informações sobre diferentes culturas e condições climáticas, foram treinados e avaliados múltiplos modelos de regressão supervisionada para identificar qual algoritmo oferece a melhor performance preditiva para este problema.

## 2. Tecnologias Utilizadas
- **Linguagem**: Python 3

### Bibliotecas Principais:

- **Pandas:** Para manipulação e análise dos dados.

- **Scikit-learn:** Para pré-processamento, treinamento e avaliação dos modelos de Machine Learning.

- **Matplotlib & Seaborn:** Para visualização de dados e resultados.

- **Ambiente de Desenvolvimento:** Jupyter Notebook

## 3. Dataset
### estudo utilizou dois datasets principais durante seu desenvolvimento

- **crop_yield.csv:** O dataset original contendo dados brutos sobre culturas, condições climáticas e rendimento.

- **dataset_tratado.csv:** Uma versão pré-processada do dataset original, utilizada para a modelagem final.

### As características (features) utilizadas para a previsão foram

- Crop (Cultura)

- Precipitation_mm_day-1 (Precipitação)

- Specific_Humidity_at_2_Meters_g/kg (Umidade Específica)

- Relative_Humidity_at_2_Meters_% (Umidade Relativa)

- Temperature_at_2_Meters_C (Temperatura)

- A variável alvo (o que se deseja prever) é a Yield (Rendimento).

## 4. Modelagem e Previsão
Seguindo as boas práticas de Machine Learning, os dados foram divididos em conjuntos de treino (70%) e teste (30%). Foi construído um pipeline de pré-processamento para padronizar as variáveis numéricas (StandardScaler) e converter as variáveis categóricas em um formato numérico (OneHotEncoder).

### Foram treinados e avaliados cinco modelos de regressão diferentes:

- **Regressão Linear (LinearRegression):** Como modelo base para entender a relação linear nos dados.

- **Regressão Ridge (Ridge):** Uma variação da Regressão Linear com regularização para evitar overfitting.

- **Random Forest Regressor:** Um modelo de ensemble robusto baseado em árvores de decisão.

- **KNN Regressor:** Um modelo que faz previsões com base na média dos "k" vizinhos mais próximos nos dados de treino.

- **Lasso Regression:** Outra variação da Regressão Linear com regularização, que pode zerar o impacto de features menos importantes (seleção de características).

## 5. Resultados e Conclusões
Os modelos foram avaliados com base na métrica R² (Coeficiente de Determinação), que indica o quão bem o modelo explica a variação nos dados. Quanto mais próximo de 1, melhor.

- Linear Regression	0.9860
- Ridge Regression 0.9835
- Random Forest Regressor 0.9843
- KNN Regressor 0.9821
- Lasso Regression	0.9859

### Conclusões da Análise

**Alta Previsibilidade dos Dados:** A conclusão mais evidente é que o rendimento da safra neste dataset é altamente previsível a partir das características fornecidas. Quatro dos cinco modelos testados alcançaram um score R² (Coeficiente de Determinação) superior a 0.98, o que indica que eles conseguiram explicar mais de 98% da variação no rendimento da safra.

**Modelos Lineares São Extremamente Eficazes:** O modelo de Regressão Linear foi o que apresentou o melhor desempenho geral, com o maior R² de 0.9850. Isso sugere fortemente que a relação entre as características climáticas (temperatura, umidade, precipitação) e o rendimento da safra é predominantemente linear.

**Random Forest é Competitivo e Robusto:** O modelo Random Forest Regressor alcançou o menor Erro Médio Absoluto (MAE), o que significa que, em média, suas previsões individuais foram as mais próximas dos valores reais. Embora seu R² tenha sido marginalmente menor que o da Regressão Linear, sua performance confirma que modelos baseados em árvores também são uma excelente escolha para este problema.

**Regularização Teve Pouco Impacto:** O modelo Ridge Regression, que é uma Regressão Linear com regularização para evitar overfitting, teve um desempenho quase idêntico ao da Regressão Linear simples. Isso indica que o dataset tem sinais fortes e claros, com baixo risco de superajuste para os modelos lineares.

## 6. AWS
**Amazon EC2:** 
- Instância do tipo t3.micro: Esta instância oferece 2 vCPUs e 1 GiB de memória atendendo exatamente ao solicitado. A família t3 é de uso geral e ideal para cargas de trabalho como uma API simples.
- Rede: A instância t3.micro já inclui uma performance de rede de "até 5 Gigabit", atendendo ao requisito.
- Custos:
São Paulo - 12.26 USD

Virginia do norte - 7.59 USD

**Amazon EBS:** 
- volume do tipo gp3 (SSD de uso geral): Escolhi gp3 porque é a opção moderna e com melhor custo-benefício para volumes de inicialização.
- Duração media de volume: 360 horas mensais (12 horas diarias durante 30 dias) para treinamento dos modelos
- Custos:
São Paulo - 6.22 USD

Virginia do norte - 4.11 USD

## 7. Como Executar o Projeto
### Pré-requisitos:

- Ter Python 3 e as bibliotecas listadas na seção 2 instaladas.
  
### Execução:
**Instalação das libs**
- pip install pandas scikit-learn matplotlib seaborn

**Scripts**

- Certifique-se de que os arquivos .ipynb e .csv estejam na mesma pasta.

- Abra a script **LaisKurahashi_rm562155_pbl_fase4.ipynb**.
- Certifique-se de que os diretórios estão devidamente configurados, pois as scripts possuem padrões utilizados na maquina local dos colaboradores.

- Execute a script **LaisKurahashi_rm562155_pbl_fase4.ipynb** em um ambiente Jupyter.

- Após executar a script **LaisKurahashi_rm562155_pbl_fase4.ipynb**, será gerado um arquivo nomeado como "Dataset_tratado.csv" na pasta assets (importante configurar os diretórios)

- Abra e execute as células do notebook DaviFerreira_rm562274_ml_fase4.ipynb em um ambiente Jupyter.
