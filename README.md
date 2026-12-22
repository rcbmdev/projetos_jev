# Projetos Jev + Claude

Quatro notebooks em Python que combinam dois tipos de modelo, ambos acessados pelo [OpenRouter](https://openrouter.ai):

- **Jev** (`typesafe/jev-1.13`) **decide**: classifica, verifica e devolve respostas tipadas com probabilidades.
- **Claude** (Haiku, Sonnet e Opus) **escreve**: responde, extrai dados e explica.

A regra final, como publicar, revisar ou escalar, fica sempre no código Python, com limiares fáceis de ajustar.

## Notebooks

| # | Notebook | O que faz |
|---|---|---|
| 1 | [Roteador inteligente de modelos](01_roteador_inteligente_de_modelos.ipynb) | Envia cada pergunta ao modelo Claude adequado à complexidade |
| 2 | [Extração verificada de contratos](02_extracao_verificada_de_contratos.ipynb) | Extrai campos de contratos e confere cada um com o texto original |
| 3 | [Corretor automático](03-corretor_automatico_jev_claude.ipynb) | Dá nota a exercícios de programação e escreve o feedback |
| 4 | [Chatbot com memória seletiva](04_chatbot_com_memoria_seletiva.ipynb) | Guarda só o que vale lembrar e descarta dados sensíveis |

Os notebooks são independentes e podem ser executados em qualquer ordem. Cada um traz um fluxograma e termina com desafios para praticar.

### 1. Roteador inteligente de modelos

O Jev classifica a pergunta como simples (Haiku), moderada (Sonnet) ou complexa (Opus). Se a confiança for menor que 0,65, o roteador sobe um nível por precaução. Depois, o Jev avalia a resposta e, se ela não for adequada, a pergunta passa para o modelo seguinte. No fim, o notebook compara o custo com o de enviar tudo ao Opus.

### 2. Extração verificada de contratos

O Claude extrai 11 campos em JSON, e o Jev verifica se cada valor está escrito no contrato. Campos com probabilidade abaixo de 0,85 são marcados para revisão humana. O notebook também insere erros de propósito para testar a verificação.

Gera `relatorio_contratos.csv`.

### 3. Corretor automático de exercícios

O Jev aplica uma rubrica e calcula a nota, o Claude escreve o feedback, e o Jev confere se o texto tem tom adequado e não entrega a solução. Se a confiança for menor que 0,75 ou o feedback for reprovado, a correção vai para revisão manual.

Gera `feedbacks_publicados.csv` e `fila_revisao_manual.csv`.

### 4. Chatbot com memória seletiva

O Jev avalia cada mensagem: é uma preferência, um fato duradouro, um compromisso ou nada que valha guardar? É um dado sensível? Só o que passa por esse filtro é resumido pelo Haiku e salvo. O Sonnet responde usando essas memórias, inclusive em uma nova sessão. As memórias ficam apenas em RAM, enquanto o notebook estiver aberto.

## Como executar

Você precisa do Python 3.11 ou superior e de uma [chave do OpenRouter](https://openrouter.ai/keys) com créditos.

**1. Clone o repositório**

```bash
git clone https://github.com/rcbmdev/projetos_jev.git
cd projetos_jev
```

**2. Crie o ambiente e instale as dependências**

macOS e Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

O arquivo [`ambiente.txt`](ambiente.txt) traz o passo a passo detalhado.

**3. Configure a chave**

Copie `.env.example` para `.env` e coloque a sua chave:

```bash
cp .env.example .env
```

```
OPENROUTER_API_KEY=sk-or-...
```

O `.env` está no `.gitignore`. Nunca envie a sua chave para o repositório.

**4. Abra os notebooks**

```bash
jupyter lab
```

## Custos

Executar os notebooks faz chamadas pagas ao OpenRouter. Cada um mostra quanto gastou. No notebook 1, use `COMPARAR_COM_OPUS = False` para pular a comparação, que faz chamadas extras ao Opus.

## Sobre os dados

Os contratos, alunos e conversas são fictícios, criados para demonstração. Os CSVs do repositório são exemplos de resultados e são sobrescritos quando você executa os notebooks.
