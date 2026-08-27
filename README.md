# Dashboard Financeiro

Dashboard web para **análise exploratória de receitas e despesas** a partir de arquivos CSV, desenvolvido com Python, Pandas, Matplotlib e Streamlit.

A aplicação transforma movimentações financeiras em indicadores, filtros e visualizações interativas, permite analisar uma base própria e exportar os dados processados.

**[Acessar aplicação online](https://dashboard-financeiro-murilloalvz.streamlit.app/)**

## O que este projeto demonstra

- Manipulação e transformação de dados com Pandas
- Validação e tratamento de arquivos CSV
- Agregações e análise por categoria
- Construção de indicadores financeiros
- Visualização de dados com Matplotlib
- Desenvolvimento e deploy de dashboard com Streamlit
- Modularização de código Python

## Visão geral

![Visão geral do dashboard](<images/Captura de tela_20-7-2026_12610_localhost.jpeg>)

## Funcionalidades

- Upload de arquivos CSV
- Base de exemplo para demonstração
- Validação de arquivo vazio, estrutura e valores numéricos
- Cálculo de receitas, despesas e saldo
- Filtro por categoria
- Análise de gastos por categoria
- Gráficos de barras e distribuição percentual
- Tabelas separadas de receitas e gastos
- Exportação dos dados filtrados em CSV

## Stack

**Python • Pandas • Streamlit • Matplotlib • Git/GitHub**

## Fluxo da aplicação

```text
Arquivo CSV
    ↓
Validação e leitura com Pandas
    ↓
Filtro e transformação dos dados
    ↓
Indicadores + agregações
    ↓
Tabelas e visualizações
    ↓
Exportação CSV
```

## Formato dos dados

O arquivo precisa conter, no mínimo, as colunas `Categoria` e `Valor`. Valores positivos são tratados como receitas e valores negativos como despesas.

```csv
Data,Categoria,Descricao,Valor
2026-06-01,Salário,Pagamento,2500
2026-06-02,Alimentação,Almoço,-35
```

`Data` e `Descricao` são opcionais para os cálculos atuais, mas contextualizam as movimentações exibidas.

## Estrutura

```text
dashboard-financeiro/
├── data/
│   └── gastos.csv
├── images/
├── src/
│   └── main.py
├── .gitignore
├── app.py
├── README.md
└── requirements.txt
```

## Executando localmente

```bash
git clone https://github.com/murilloalvz/dashboard-financeiro.git
cd dashboard-financeiro
python -m venv venv
```

Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source venv/bin/activate
```

Depois:

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Mais telas

![Gráficos da análise](<images/Captura de tela_20-7-2026_12641_localhost-1.jpeg>)

![Filtros interativos](<images/Captura de tela_20-7-2026_12713_localhost.jpeg>)

## Principais aprendizados

Este projeto consolidou conceitos de DataFrames e Series, máscaras booleanas, `groupby`, modularização, validação de dados, tratamento de estados vazios, visualização e desenvolvimento de aplicações de dados.

## Possíveis evoluções

- Filtro por período
- Testes automatizados
- Visualizações temporais
- Exportação de relatório

## Autor

**Murillo Lourenço**  
ADS — FATEC Sorocaba

Foco em Dados, Inteligência Artificial e Automação.
