# 🏎️ ANÁLISE DE DADOS EM F1 2026

Projeto de análise exploratória e comparativa de dados da Fórmula 1 2026, desenvolvido com Python, Pandas, NumPy e Matplotlib.

## 🎯 Objetivo

Organizar, tratar e analisar dados de corridas, pilotos, equipes, classificações, Sprints e treinos livres para investigar o desempenho individual e coletivo ao longo da temporada.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- API Jolpica

## 📊 Análises desenvolvidas

- Classificação geral dos pilotos — pontos de Grandes Prêmios e Sprint.
- Desempenho e pontuação das equipes.
- Vitórias, pódios e pole positions.
- Voltas mais rápidas.
- Evolução dos pilotos nas fases da qualificação.
- Comparação de largadas e posições de chegada.
- Ganho médio de posições.
- Análise dos tempos dos treinos livres.
- Calendário visual da temporada.

## 🖼️ Visualizações do projeto

### Classificação dos pilotos
![Classificação dos pilotos](imagens/classificacao_pilotos.png)

### Média de pontos por equipe e piloto
![Média de pontos](imagens/media_pontos_equipes_pilotos.png)

### Poles, vitórias e pódios
![Poles, vitórias e pódios](imagens/top5_poles_vitorias_podios.png)

### Melhores voltas e evolução na qualificação
![Melhores voltas e evolução](imagens/melhores_voltas_e_evolucao_pessoal.png)

### Tempos dos treinos livres
![Matriz de tempos](imagens/matriz_tempos_treinos_livres.png)

### Calendário da temporada
![Calendário visual](imagens/calendario_visual.png)

## 📁 Estrutura do repositório

```text
analise-de-dados-f1-2026/
├── dados/
│   └── README.md
├── imagens/
│   ├── calendario_visual.png
│   ├── classificacao_pilotos.png
│   ├── matriz_tempos_treinos_livres.png
│   ├── media_pontos_equipes_pilotos.png
│   ├── melhores_voltas_e_evolucao_pessoal.png
│   └── top5_poles_vitorias_podios.png
├── notebooks/
│   └── analise_de_dados_f1_2026.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## ▶️ Como reproduzir

1. Abra o notebook disponível na pasta `notebooks/`.
2. Abra o arquivo no Google Colab.
3. Execute as células na ordem apresentada.
4. Quando solicitado, selecione o arquivo ZIP de dados utilizado no projeto.
5. Execute as análises e visualize os resultados.

## 🔎 Cuidados metodológicos

- Pontos de Grandes Prêmios e Sprint são separados ou combinados conforme indicado em cada análise.
- A equipe apresentada em algumas tabelas corresponde à última equipe registrada para o piloto nos dados disponíveis.
- Registros de treinos livres sem tempo oficial não são automaticamente considerados falhas de coleta.
- As métricas e os filtros utilizados são explicados nas respectivas seções do notebook.
- Os resultados dependem dos arquivos de dados utilizados.

## 👨‍💻 Autor

Projeto desenvolvido como iniciativa de aprendizado e construção de portfólio na área de Análise de Dados.

**Área de interesse:** Análise de Dados | Python | Ciência de Dados
