# 🔗 Databricks Delta Sharing — Exemplo de Uso

Este repositório apresenta um exemplo simples de **como consumir tabelas compartilhadas via Delta Sharing do Databricks utilizando Python**.

O código demonstra como instalar a biblioteca, conectar a um share e carregar dados em um **DataFrame pandas**.

---

## 🚀 O que o código demonstra

- Instalação da biblioteca `delta-sharing`
- Conexão a um **profile `.share`**
- Listagem de tabelas disponíveis em um share
- Leitura de dados compartilhados
- Carregamento dos dados em **pandas DataFrame**
- Uso de leitura otimizada em formato Delta

---

## 🛠 Tecnologias utilizadas

- Python
- Databricks Delta Sharing
- Pandas

Biblioteca principal:
- delta-sharing


---

## 📂 Estrutura do projeto
databricks-delta-sharing-example/
``` bach
│
├── Delta_Sharing.ipynb
└── config.share
```

---

## ▶️ Como usar

### 1️⃣ Instalar a biblioteca

```bash
pip install delta-sharing
```

## 🎯 Objetivo

Demonstrar de forma prática como consumir dados compartilhados via Delta Sharing, uma funcionalidade do Databricks Lakehouse para compartilhamento seguro de dados entre organizações.

## 👩‍💻 Autora

Juliana Ferreira
