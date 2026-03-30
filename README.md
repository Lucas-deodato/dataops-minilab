# DataOps Mini Lab

Projeto inicial de uma pipeline de dados simples para ingestão de pedidos em CSV e carga em um banco analítico local utilizando DuckDB.

Este laboratório representa a primeira versão de uma solução mínima que poderá evoluir com práticas de DataOps como rastreabilidade, rollback, contratos de dados e governança.


## Tecnologias

- Python 3.11+
- pandas
- DuckDB
- Git


## Setup

### Criar virtual env

```
python3 -m venv .venv
```
**Linux/Mac:**
```
source .venv/bin/activate
```

**Windows:**
```
.venv\Scripts\activate
```
**Atualizar pip:**
```
python3 -m pip install --upgrade pip
```
### Instalar dependências
```
pip install -r requirements.txt
```

### Executar a Pipeline
```
python3 ingestion/load_orders.py
```