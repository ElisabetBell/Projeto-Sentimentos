Projeto-Sentimentos — Bora Conversar

Classificador de Sentimentos com Machine Learning
Projeto de Extensão em Sistemas Inteligentes — UNINOVE

Integrante: Elisabet Melgaço Dantas da Silva
Turma: Unidade Santo Amaro
Disciplina: PROJETO DE EXTENSAO EM SISTEMAS INTELIGENTES
RA: 2224101314

🎯 Objetivo do Projeto

O objetivo deste projeto é desenvolver um classificador de sentimentos capaz de identificar se um texto curto expressa:

positivo

negativo

neutro

A solução utiliza Machine Learning tradicional, técnicas de Processamento de Linguagem Natural (PLN) e visualização de dados.

🧠 Tecnologias Utilizadas

Python

Pandas

Scikit-Learn

Matplotlib / Seaborn

Streamlit (para interface)

Joblib / Pickle

🗂 Estrutura do Projeto
Projeto-Sentimentos/
├── app.py                 # Interface Streamlit
├── train_model.py         # Treina o modelo e gera gráficos
├── gerar_graficos.py      # Gera gráficos adicionais
├── requirements.txt       # Bibliotecas necessárias
├── README.md              # Este arquivo
│
├── data/
│   ├── dataset_sentimentos.csv
│   └── plots/
│       ├── distribuicao_sentimentos.png
│       ├── matriz_confusao.png
│       ├── frequencia_palavras.png
│       └── outros...
│
├── model/
│   └── modelo_sentimentos.pkl
│
└── results/
    ├── grafico_barras.png
    ├── grafico_pizza.png
    └── outros gráficos finais...

🔧 Como Executar o Projeto
1️⃣ Criar ambiente virtual
python -m venv venv

2️⃣ Ativar ambiente

Windows:

venv\Scripts\activate

3️⃣ Instalar dependências
pip install -r requirements.txt

4️⃣ Treinar o modelo
python train_model.py

5️⃣ Gerar gráficos extras
python gerar_graficos.py

6️⃣ Rodar o app Streamlit
streamlit run app.py

📊 Gráficos incluídos

O projeto apresenta os gráficos obrigatórios:

Distribuição de sentimentos

Matriz de confusão

Frequência de palavras

Gráficos de barras

Gráfico de pizza

✔️ Métrica Principal

O modelo apresenta:

Acurácia: 0.66
(Métrica obtida com dataset original fornecido)

🎥 Vídeo de Apresentação

O vídeo demonstrará:

Estrutura do projeto

Explicação do modelo

Como treinar e rodar

Demonstração no Streamlit

Explicação dos gráficos

Resultados e conclusão

📌 Observação Importante para o Professor

Este projeto foi desenvolvido individualmente, atendendo ao padrão:

1 integrante

Projeto de Machine Learning simples

3+ gráficos

1 métrica

Documentação

GitHub organizado

📬 Contato

Elisabet Melgaço
Aluno da UNINOVE — PROJETO DE EXTENSAO EM SISTEMAS INTELIGENTES