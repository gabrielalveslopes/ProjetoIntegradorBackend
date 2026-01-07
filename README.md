# Sistema de Diagnóstico Termográfico — Projeto Integrador

Este repositório contém o **projeto integrador completo**, desenvolvido em **Python/Django**, 
com foco em diagnóstico termográfico, segurança, auditoria e integração de Inteligência Artificial.
O sistema opera sob uma arquitetura **Monolítica Modular**, garantindo a comunicação fluida entre o Núcleo
(Backend), o Simulador de Exames e o Motor de IA (Weka), utilizando padrões de projeto avançados como o **Adapter**.

---

## 📌 Objetivo Geral do Sistema

Criar um **sistema completo de apoio ao diagnóstico** composto por:
* ✅ **Cadastro e gerenciamento seguro** de pacientes (Base Sólida).
* ✅ **Simulação Avançada:** Geração de dados clínicos e vínculo com imagens termográficas reais.
* ✅ **Integração IA:** Comunicação estruturada com módulo WEKA via **Padrão Adapter**.
* ✅ **Padronização:** Formatação automática de dados sensíveis (CPF) e conformidade com requisitos da ANVISA.
* ✅ **Automação:** Ferramentas para geração de lotes de exames para testes de carga.

---

## 🛡 Tecnologias e Arquitetura

* **Linguagem:** Python 3.x
* **Framework:** Django & Django REST Framework
* **Banco de Dados:** SQLite (Desenvolvimento)
* **Design Pattern:** Adapter Pattern (Para desacoplamento do módulo de IA)
* **Segurança:** Sanitização de dados, Hash de senhas e proteção contra CSRF.

---

## 👥 Status das Entregas 

### 🔹 Aluno 1 — ANVISA & Compliance
* **Regulamentação:** Estudo aprofundado e mapeamento da norma **RDC 330/2019**.
* **Requisitos:** Definição dos requisitos mínimos de segurança, auditoria e criação do checklist de conformidade.
* **Avaliação:** Análise de critérios para rastreabilidade, integridade, versionamento e registro de IPs.

### 🔹 Aluno 2 — Sistema de Auditoria (Logs)
* **Logs Estruturados:** Implementação de registros de auditoria detalhados.
* **Rastreabilidade:** Registro obrigatório no Banco de Dados para eventos de: Login/Logout, operações de escrita/leitura e acesso a dados sensíveis.
* **Laudos:** Definição dos parâmetros para geração e impressão de laudos auditáveis.

### 🔹 Aluno 3 — Segurança e Criptografia
* **Proteção de Dados:** Implementação de Criptografia AES para campos sensíveis.
* **Controle de Acesso (RBAC):** Definição de papéis e permissões (Administrador, Médico, Auditor).
* **Blindagem:** Implementação de validações de segurança contra SQL Injection e tratamento de entradas malformadas.

### 🔹 Aluno 4 — Arquitetura Base & Integração (Tech Lead)
* **Definição da Arquitetura:** Estruturação inicial do projeto Django, configurações de segurança (`settings.py`) e rotas principais (`urls.py`).
* **Modelagem de Dados:** Criação da estrutura do Paciente (Núcleo) e regras de negócio.
* **Sanitização:** Implementação da formatação automática de CPF (`000.000.000-00`) em todo o sistema.
* **Integração Final:** Conexão dos módulos do Aluno 6 (Simulador) e Aluno 7/8 (IA) ao sistema central.

### 🔹 Aluno 5 — CRUD & Interface
* Endpoints para cadastro, edição e consulta de pacientes.
* Validação de campos obrigatórios conforme regras de negócio da base criada pelo Aluno 4.

### 🔹 Aluno 6 — Simulador de Dados
* Geração de dados demográficos e clínicos fictícios (biblioteca `Faker`).
* **Vínculo com Imagens Reais:** O simulador seleciona termografias reais de um repositório controlado (`media/`) para garantir fidelidade visual.
* API interna para fornecimento de dados de teste.

### 🔹 Aluno 7 — WEKA (Módulo IA)
* Estruturação do módulo de Inteligência Artificial.
* Definição das regras de classificação e endpoints de monitoramento de status do motor.

### 🔹 Aluno 8 — Adaptador WEKA (Integração)
* **Implementação do Adapter Pattern:** Criação de uma camada de tradução que isola o Django da complexidade do motor Weka (Java).
* **Simulação de Diagnóstico:** O adaptador recebe os dados do simulador e retorna classificações (Benigno/Maligno/Cisto) via JSON, permitindo testes de front-end rápidos e desacoplados.

---

## 🗂 Estrutura do Projeto (Atualizada)

```text
projeto_sad/
│
├── manage.py             # Gerenciador do Django
├── db.sqlite3            # Banco de Dados (Pré-configurado)
│
├── projeto_sad/          # Configurações Globais 
│   ├── settings.py
│   └── urls.py           # Roteamento Central
│
├── nucleo/               # App Base: Pacientes e Segurança 
│   ├── models.py
│   └── views.py
│
├── simulador/            # App Gerador de Exames 
│   ├── services.py       # Lógica de geração e busca de imagens reais
│   └── admin.py          # Automação de lotes
│
├── weka/                 # App Motor IA 
│   └── views.py          # Monitoramento de status
│
├── weka_adapter/         # App Adaptador 
│   └── adapters.py       # Padrão Adapter (Lógica de Classificação)
│
└── media/                # Repositório de Arquivos
    └── simulador_imagens/ # Imagens termográficas reais 

```
## 📥 Como Rodar o Projeto

Este projeto já inclui o banco de dados pré-populado e as dependências configuradas para facilitar a apresentação.

### 1. Pré-requisitos
* Python 3.8 ou superior instalado.

### 2. Instalação
Clone o repositório e entre na pasta:
```bash
git clone <https://github.com/limaamorim/ProjetoIntegradorBackend.git>
cd projeto_sad
```
Crie e ative um ambiente virtual (Recomendado):
```bash
python -m venv venv

# Windows:
venv\Scripts\activate

# Linux/Mac:
source venv/bin/activate
```
Instale as dependências:
```bash
pip install django djangorestframework faker
```
### 3. Execução
Inicie o servidor de desenvolvimento:
```bash
python manage.py runserver
```
### 4. Testando a Integração
* **Acesso ao Painel Admin:** Abra http://127.0.0.1:8000/admin/
    * **Usuário:** `Admsad`
    * **Senha:** `Admsad123`
* **API Simulador:** http://127.0.0.1:8000/simulador/gerar/
* **API Adaptador IA:** http://127.0.0.1:8000/weka-adapter/classificar/

## 🧪 Funcionalidade de Automação (Destaque)

Para facilitar a auditoria e os testes de carga, foi implementada uma **Action no Django Admin**:

1.  Acesse a aba **Simulações** no Admin.
2.  Selecione a ação **"Gerar lote (10 simulações)"** no menu superior.
3.  Clique em **Go (Ir)**.

**O sistema irá automaticamente:**
* Gerar 10 pacientes via módulo do Aluno 6.
* Buscar imagens reais na pasta local.
* Classificar cada caso via Adaptador do Aluno 8.
* Salvar tudo no banco de dados com formatação correta.

------------------------------------------------------------------------

# 📄 Licença

Projeto acadêmico desenvolvido para fins educacionais.

------------------------------------------------------------------------
