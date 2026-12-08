# MetasBot - Agente Financeiro Inteligente com IA Generativa

Agente financeiro com IA Generativa focado em antecipar necessidades, personalizar objetivos financeiros, realizar cálculos precisos e monitorar orçamentos. Todo o processamento de linguagem é feito **localmente**, usando o [Ollama](https://ollama.com), sem necessidade de chave de API ou conexão com serviços pagos.

## 🎯 Contexto e Estrutura

O projeto simula um assistente proativo que usa IA para planejar metas de curto, médio e longo prazo, como casa própria, reserva de emergência e quitação de dívidas.

**Estrutura de pastas:**

```
projetoIA/
├── assets/          # Imagens da aplicação e evidências dos testes
├── data/            # Dados simulados (histórico, perfil, produtos e transações)
├── docs/            # Documentação detalhada (agente, base de conhecimento, prompts, métricas e pitch)
├── examples/        # Exemplos de referência da DIO
├── src/             # Código-fonte da aplicação
│   ├── app.py           # Interface Streamlit
│   └── requirements.txt # Dependências
└── README.md
```

## ✅ Pré-requisitos

- **Python 3.10 ou superior** (verifique com `python --version`)
- **Git** (para clonar o repositório)
- **Ollama** instalado e em execução (veja a seção abaixo)
- **Memória RAM**: recomendado 8 GB ou mais para o modelo `llama3.2`
- **Espaço em disco**: cerca de 2 GB livres para o modelo

## 🧠 Instalando o Ollama e o Modelo (o "cérebro")

O MetasBot depende de dois componentes separados:

| Componente | O que é | Onde fica |
|---|---|---|
| **Servidor Ollama** | Programa que roda em segundo plano e responde requisições em `http://localhost:11434` | Pasta de instalação do programa |
| **Modelo (`llama3.2`)** | Os arquivos de pesos da IA, que são o "cérebro" que de fato gera as respostas | `~/.ollama/models` (Linux/macOS) ou `C:\Users\<seu_usuario>\.ollama\models` (Windows) |

### Passo 1: Instalar o servidor Ollama

**Windows:** baixe o instalador em [ollama.com/download](https://ollama.com/download), execute-o e siga as instruções.

**macOS:** baixe o aplicativo em [ollama.com/download](https://ollama.com/download) ou use o Homebrew:
```bash
brew install ollama
```

**Linux:** execute o script oficial:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Confirme a instalação:
```bash
ollama --version
```

### Passo 2: Iniciar o servidor (se necessário)

Em geral, o Ollama já inicia em segundo plano após a instalação. Para iniciá-lo manualmente:
```bash
ollama serve
```

> Se aparecer a mensagem `address already in use`, o servidor já está em execução. Isso não é um erro.

### Passo 3: Baixar o modelo (o "cérebro")

```bash
ollama pull llama3.2
```

O download tem cerca de 2 GB e pode levar alguns minutos. Ao terminar, verifique se o modelo está disponível:
```bash
ollama list
```

Você deve ver `llama3.2` na lista. Para testar se o modelo responde, execute:
```bash
ollama run llama3.2 "Olá, você está funcionando?"
```

Para sair do chat de teste, digite `/bye`.

## 🚀 Como Executar

### 1. Clonar o repositório

```bash
git clone https://github.com/gustavofhryz/projetoIA.git
cd projetoIA
```

### 2. Criar e ativar o ambiente virtual

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar as dependências

```bash
python -m pip install streamlit pandas requests
```

### 4. Executar a aplicação

Com o Ollama em execução e o modelo baixado, a partir da raiz do projeto:

```bash
python -m streamlit run src/app.py
```

Acesse `http://localhost:8501` no navegador.

> **Nota:** a aplicação se conecta ao Ollama em `http://localhost:11434`, endereço padrão do servidor. Se você alterar o modelo ou a porta, ajuste também o código de conexão em `src/app.py`.

### Usar APIs em nuvem (opcional)

Também é possível usar provedores em nuvem, como OpenAI ou Groq, editando as variáveis de ambiente e o código de conexão. Nesse caso, crie um arquivo `.env` na raiz do projeto com a chave correspondente e **nunca o envie ao GitHub**. Adicione `.env` e `.venv/` ao `.gitignore`.

## 📚 Documentação e Testes

- **Documentação:** guias detalhados sobre o agente, base de conhecimento, prompts, métricas e pitch estão em `docs/`.
- **Testes:** as evidências visuais de execução ficam em `assets/`.

## 🛡️ Avisos e Limitações

- O MetasBot é um **auxílio ao planejamento financeiro** e **não substitui a consultoria** de um profissional certificado.
- Os dados em `data/` são **simulados**. Não utilize informações financeiras reais sem revisar antes a privacidade.
- Respostas geradas por IA podem conter imprecisões. Confira os cálculos antes de tomar decisões importantes.
- Modelos menores, como o `llama3.2`, podem ser menos precisos que modelos em nuvem em cálculos complexos.

## 🛠️ Solução de Problemas

- **`connection refused` ou erro ao conectar em `localhost:11434`:** o servidor Ollama não está em execução. Inicie-o com `ollama serve` ou abra o aplicativo Ollama.
- **`model 'llama3.2' not found`:** o modelo não foi baixado. Execute `ollama pull llama3.2` e confira com `ollama list`.
- **`ollama: command not found`:** reinicie o terminal após a instalação. No Windows, verifique se o Ollama está no PATH.
- **Respostas muito lentas:** o modelo exige memória RAM. Feche outros programas pesados ou use um computador com mais memória.
- **`ModuleNotFoundError`:** confirme que o ambiente virtual está ativado e que as dependências foram instaladas.
- **`streamlit: command not found`:** use `python -m streamlit run src/app.py`.
- **Porta 8501 em uso:** execute `python -m streamlit run src/app.py --server.port 8502`.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

<img width="856" height="934" alt="MetasBot" src="https://github.com/user-attachments/assets/0f3d3124-32dd-417e-8fdc-599b6b4ba53a" />

<img width="797" height="922" alt="Teste 1" src="https://github.com/user-attachments/assets/566b547a-e26d-4f40-8bee-8fa96269e7ac" />

<img width="788" height="944" alt="Teste 2" src="https://github.com/user-attachments/assets/d58c15ea-f80a-4d8c-a554-072de092959f" />

<img width="919" height="898" alt="Teste 3" src="https://github.com/user-attachments/assets/cedc6674-caec-40ed-8368-025390cff9eb" />

<img width="868" height="898" alt="Teste 4" src="https://github.com/user-attachments/assets/cb8927a0-2016-48e8-bf27-cf521601dedd" />

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 📄 Licença

Desenvolvido por Gustavo como projeto prático para o bootcamp de Inteligência Artificial da DIO (Digital Innovation One).

