# Roteiro do vídeo do P0 (máximo 5 minutos)

**Formato:** gravação de tela com narração (não precisa mostrar o rosto).
Ferramenta sugerida no Windows: **Win + Alt + R** (Xbox Game Bar) ou OBS Studio.
**Publicação:** YouTube como **não listado**, com **legendas automáticas revisadas**.

## Antes de gravar
- Feche programas pesados (o modelo local precisa de RAM).
- Abra o Ollama e rode uma vez `python main.py exemplos/email_04_informativo.txt`
  para "aquecer" o modelo (a primeira chamada é mais lenta).
- Terminal com fonte grande (Ctrl + roda do mouse) e janela maximizada.
- Deixe abertos: o README no GitHub, o VS Code (ou editor) com `main.py`, o terminal.
- **Não mostre o `.env`** nem nenhuma senha.

## Roteiro

| Tempo | Tópico exigido | O que mostrar | Narração sugerida |
|---|---|---|---|
| 0:00–0:40 | **1. Problema** | README no GitHub (seções Problema e Por que usar um LLM) | "Trabalho numa consultoria de fundos FIDC e CRI. Recebemos dezenas de e-mails de construtoras e da gestora, e é preciso ler um por um para achar o que exige ação. A aplicação lê um e-mail e lista as solicitações, com solicitante e prazo. Uso um LLM porque os pedidos vêm em linguagem livre, muitas vezes implícita, e regras por palavra-chave erram. Os e-mails dos testes são fictícios." |
| 0:40–1:20 | **2. Solução** | Estrutura do repositório; no editor, a lista das seis funções no topo do `main.py` | "O projeto é uma aplicação Python de terminal. O fluxo tem seis etapas, cada uma numa função: ler a entrada, carregar a configuração do `.env`, montar a requisição, chamar o modelo, extrair o texto e mostrar o resultado. Uso o Ollama local com o modelo qwen3.5 de 4 bilhões de parâmetros." |
| 1:20–2:30 | **3. Execução normal** | Mostrar rapidamente o e-mail 03 (`exemplos/email_03_varios_pedidos.txt`) e rodar `python main.py exemplos/email_03_varios_pedidos.txt` | "Este e-mail fictício da gestora tem três pedidos. Vou rodar a aplicação… (aguardar) O modelo respondeu que é uma solicitação, identificou o jurídico da gestora como solicitante e listou os três pedidos com os prazos 10/11 e 5 dias úteis." |
| 2:30–3:15 | **4. Tratamento de falha** | Fechar o Ollama (bandeja → Quit Ollama) e rodar `python main.py exemplos/email_04_informativo.txt`; depois mostrar `python main.py` com arquivo vazio, se der tempo | "Agora desliguei o servidor do modelo. Em vez de um erro técnico, a aplicação explica o que aconteceu e o que verificar. O mesmo vale para entrada vazia, configuração ausente, timeout e credencial recusada, todos cobertos por testes." |
| 3:15–4:15 | **5. Decisão técnica** | `chamar_modelo()` no editor; depois rodar `python -m pytest` (57 passed) | "Uma decisão importante foi tratar cada falha de comunicação separadamente, sem expor a chave. Os testes automatizados simulam as respostas do servidor e rodam sem o modelo: são 57, e rodam também no GitHub a cada envio. Outra decisão: meu computador tem 7,8 GB de RAM e não roda o modelo de 9B do ambiente institucional, por isso uso o de 4B da mesma família, como o mentor orientou." |
| 4:15–5:00 | **6. Reflexão** | Seção de limitações no README ou no relatório | "Uma limitação conhecida: o modelo pequeno às vezes não preenche o campo de prazo quando o prazo está no meio da frase, por isso o resultado deve ser conferido pelo analista. No LLM institucional do Devel, o certificado do servidor está mal configurado; em vez de desligar a verificação, fixei o certificado pela impressão digital e consegui comparar: o modelo de 9B acertou mais prazos que o de 4B, mas os dois classificaram os seis e-mails corretamente. Usei IA (Claude) para gerar e revisar código, testes e documentação; revisei, testei e aprovei cada mudança por pull request." |

## Depois de gravar
1. Confira se o vídeo tem no máximo 5:00.
2. Envie ao YouTube como **Não listado**.
3. Aguarde as legendas automáticas, revise-as em **YouTube Studio → Legendas** e publique a versão corrigida.
4. Me passe o link para eu incluir no README e no relatório.
