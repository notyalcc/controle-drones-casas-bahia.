# 🚁 Controle de Drones - Casas Bahia

Sistema de gestão operacional e dashboard analítico para o controle de voos de drones no Centro de Distribuição (CD 1401). A aplicação permite o registro de voos, acompanhamento de metas, visualização de mapas e geração de relatórios gerenciais.

---

## 🚀 Funcionalidades

### 📊 Dashboard Interativo
- **KPIs em Tempo Real:** Visualização de total de voos, rotas e operadores ativos.
- **Filtros Dinâmicos:** Filtragem por operador, período (diário/mensal) e ano.
- **Metas e Projeções:** Acompanhamento visual do progresso da equipe em relação à meta mensal e projeção de fechamento.
- **Gráficos:** Análise de produtividade diária, mensal e ranking de operadores.

### 📝 Gestão de Registros
- **Registro de Voos:** Formulário para inserção de novos voos (Data, Operador, Tipo, Rotas, Voos, Obs).
- **Edição (CRUD):** Interface estilo planilha para editar ou excluir registros existentes diretamente no banco de dados.

### 💾 Banco de Dados e Arquivos
- **Importação:** Suporte para upload de planilhas Excel (`.xlsx`) para alimentar o sistema.
- **Exportação:** Download dos dados em CSV, Excel ou backup completo do banco SQLite (`.db`).
- **Persistência:** Utiliza SQLite para armazenamento leve e local.

### 🗺️ Extras
- **Mapa:** Visualização via satélite da localização do CD 1401 utilizando Folium.
- **Relatórios:** Geração automática de relatórios em PDF prontos para impressão.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi desenvolvido utilizando **Python** e as seguintes bibliotecas:

- **Streamlit:** Framework principal para a interface web.
- **Pandas:** Manipulação e análise de dados.
- **Plotly Express:** Criação de gráficos interativos.
- **Folium:** Renderização de mapas.
- **FPDF:** Geração de arquivos PDF.
- **SQLite3:** Banco de dados relacional embutido.

---

## 📦 Instalação e Configuração

### 1. Pré-requisitos
Certifique-se de ter o Python instalado em sua máquina.

### 2. Instalação das Dependências
Crie um arquivo `requirements.txt` ou instale as bibliotecas manualmente:

```bash
pip install streamlit pandas plotly folium streamlit-folium fpdf openpyxl
```

### 3. Executando a Aplicação
No terminal, navegue até a pasta do projeto e execute:

```bash
streamlit run app.py
```

---

## 🔐 Acesso ao Sistema

O sistema possui uma autenticação simples baseada em arquivo JSON.

- **Primeiro Acesso:**
  Caso o arquivo `usuarios.json` não exista, o sistema criará um usuário padrão automaticamente:
  - **Usuário:** `admin`
  - **Senha:** `admin123`

> **Nota:** Para adicionar novos usuários, edite o arquivo `usuarios.json` gerado na raiz do projeto ou configure via `st.secrets` para deploy em nuvem.

---

## 📂 Estrutura do Projeto

```text
DDRONE/
│
├── app.py              # Código principal da aplicação
├── voos.db             # Banco de dados SQLite (gerado automaticamente)
├── usuarios.json       # Arquivo de credenciais (gerado automaticamente)
├── logo.png            # (Opcional) Logo da empresa para o cabeçalho
├── logo.gif            # (Opcional) Animação para o dashboard
└── README.md           # Documentação do projeto
```

---

## 👤 Autor

**Clayton S. Silva**

---

*Desenvolvido para otimizar a logística e segurança operacional das Casas Bahia.*