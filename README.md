# Extrator de Nota Fiscal — N2 Etapa 2

Sistema para extração de dados de notas fiscais em PDF e persistência em banco de dados PostgreSQL.

## Estrutura do Projeto

```
projeto/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── .env.example
├── database/
│   └── schema.sql
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   └── main.jsx
    ├── index.html
    ├── package.json
    └── vite.config.js
```

---

## Pré-requisitos

### 1. Python 3.10+
### 2. Node.js 18+
### 3. Docker Desktop com Compose
### 4. Conta da API Groq ou ambiente configurado para usar Groq

---

## Configuração e Execução

### Backend

```bash
cd "C:\Users\Juan4\OneDrive\Área de Trabalho\projeto"

# Ativar ambiente virtual
& ".\.venv\Scripts\Activate.ps1"

# Instalar dependências (se ainda não instalou)
python -m pip install -r requirements.txt
```

Copie o arquivo de exemplo e ajuste as variáveis de ambiente:

```bash
copy .env.example .env
```

Edite `.env` com a sua chave Groq e URL do banco:

```ini
GROQ_API_KEY=seu_token_groq_aqui
DATABASE_URL=postgresql://financeiro:financeiro123@localhost:5432/financeiro
```

### Banco de Dados

```bash
docker compose up -d
```

### Iniciar o backend

```bash
& ".\.venv\Scripts\python.exe" -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

O backend estará disponível em: http://127.0.0.1:8000

### Frontend

```bash
cd frontend
npm install
npm run dev
```

O frontend estará disponível em: http://127.0.0.1:5173

---

## Como Usar

1. Abra http://127.0.0.1:5173 no navegador
2. Clique em **Escolher arquivo** e selecione uma nota fiscal em PDF
3. Clique em **EXTRAIR DADOS**
4. Clique em **Salvar no banco** para persistir a nota fiscal no PostgreSQL
5. Clique em **Ver contas salvas** para visualizar os registros já salvos

---

## Endpoints da API

| Método | Rota             | Descrição                                                                 |
|--------|------------------|---------------------------------------------------------------------------|
| POST   | /extrair         | Envia PDF e retorna JSON extraído                                          |
| POST   | /salvar          | Persiste os dados extraídos no banco de dados                             |
| GET    | /contas-a-pagar  | Lista as contas a pagar salvas no banco                                   |
| GET    | /db-status       | Verifica disponibilidade do banco de dados                               |
| GET    | /test            | Verifica a conexão com a API Groq e lista os modelos disponíveis          |
| GET    | /health          | Status do servidor e disponibilidade da IA                               |

---

## Dados Extraídos (JSON)

```json
{
  "fornecedor": {
    "razaoSocial": "string",
    "fantasia": "string | null",
    "cnpj": "string"
  },
  "faturado": {
    "nomeCompleto": "string",
    "cpf": "string | null"
  },
  "numeroNotaFiscal": "string",
  "serieNotaFiscal": "string | null",
  "dataEmissao": "YYYY-MM-DD",
  "descricaoProdutos": "string",
  "parcelas": [
    { "numero": 1, "dataVencimento": "YYYY-MM-DD", "valor": 0.00 }
  ],
  "valorTotal": 0.00,
  "classificacoesDespesa": ["CATEGORIA"]
}
```

## Categorias de Despesa

- INSUMOS AGRÍCOLAS
- MANUTENÇÃO E OPERAÇÃO
- RECURSOS HUMANOS
- SERVIÇOS OPERACIONAIS
- INFRAESTRUTURA E UTILIDADES
- ADMINISTRATIVAS
- SEGUROS E PROTEÇÃO
- IMPOSTOS E TAXAS
- INVESTIMENTOS
