# Relatório de execução — P0: Triagem de solicitações em e-mails (FIDC / CRI)

Autor: Anderson Oliveira Alves · Repositório:
<https://github.com/andersonoliveira890/p0-triagem-solicitacoes-email> ·
Vídeo: <https://youtu.be/XcjQTJF2rCU>

> Todos os testes usam **e-mails fictícios** ([`exemplos/`](exemplos/)), escritos
> para imitar o estilo dos e-mails reais da consultoria. Nenhum e-mail real foi
> enviado ao LLM nem publicado. Os resultados abaixo foram obtidos com essas
> amostras.

## 1. Evolução por nível

| Nível | Tag | O que foi construído |
|---|---|---|
| Básico | `p0-basico` | Programa em Python que lê um e-mail (arquivo ou terminal), envia ao LLM pela API de chat do Ollama com uma instrução de formato e mostra a resposta. Configuração em `.env`, dependências em `requirements.txt`, repositório público. |
| Intermediário | `p0-intermediario` | Código separado em seis funções (entrada, configuração, requisição, chamada, resposta, saída). Tratamento de entrada vazia, configuração ausente/inválida, servidor desligado, timeout, falha de comunicação, credencial ausente/inválida, modelo inexistente, erro 500 e resposta vazia/inesperada, sempre com mensagem compreensível. README completo. Integração por pull request (#1). |
| Avançado | `p0-avancado` | Temperatura e limite de tokens configuráveis no `.env`; registros de execução sem dados sensíveis; 45 testes automatizados sem chamada real ao LLM; versões documentadas; validação em ambiente limpo; pull request (#2). |
| Após o Avançado | — | GitHub Actions (testes a cada envio e geração da imagem Docker), Dockerfile para o portal Devel, tratamento específico de erro de certificado HTTPS, modo de diagnóstico do certificado e fixação opcional do certificado por impressão digital (`LLM_CERT_SHA256`), que permitiu o primeiro teste com o LLM institucional (57 testes). |

## 2. Decisões principais

| # | Decisão | Alternativa considerada | Justificativa |
|---|---|---|---|
| 1 | Desenvolver e testar com **Ollama local e `qwen3.5:4b-q4_K_M`** | Usar só o LLM institucional (`qwen3.5:9b`) no Devel | O 9B ocupa 6,6 GB e não cabe na máquina (7,8 GB de RAM, sem GPU). O 4B é da mesma família, roda localmente sem reserva de horário e permite que outra pessoa reproduza o projeto. O mentor (Frederic Ferreira, 17/11) confirmou a escolha, desde que documentada. |
| 2 | Pedir a resposta em **texto com rótulos fixos** (`SOLICITACAO:`, `PEDIDOS:`) e validar o formato | Pedir JSON | A oferta institucional não garante JSON nem saída estruturada. Com rótulos simples, o programa confere o formato e avisa quando o modelo foge dele. |
| 3 | **Um e-mail por execução**, lido de arquivo ou do terminal | Ler a caixa de entrada inteira (Outlook/Gmail) | Mantém o P0 pequeno, como pede o enunciado, e evita credenciais de e-mail e dados reais. Processar vários e-mails fica como melhoria futura. |
| 4 | Chamar a API do Ollama com **`requests`** | Biblioteca compatível com OpenAI | Deixa visível cada parte da chamada HTTP (URL, cabeçalhos, corpo, status), o que facilitou tratar cada erro separadamente e testar sem rede. |
| 5 | **Não desligar a verificação TLS** no Devel: investigar o certificado e, sem resposta da equipe, **fixar o certificado pela impressão digital** | `verify=False`, usado em exemplos do fórum | O manual só aceita desligar a verificação temporariamente. A investigação mostrou que o servidor usa o certificado padrão do Kubernetes Ingress, emitido para outro nome (relatado no ticket IT-9). A fixação aceita somente aquele certificado e recusa qualquer outro, ao contrário de `verify=False`. |

## 3. Testes e resultados

### 3.1 Evidências mínimas do enunciado

| Teste | Entrada ou situação | Resultado esperado | Resultado obtido | Tipo |
|---|---|---|---|---|
| Entrada válida | `email_03_varios_pedidos.txt` | Resposta útil do modelo | SIM, 3 pedidos, solicitante "Jurídico - Gestora Beta", prazos 10/11, "não informado" e "5 dias úteis" | Real |
| Entrada vazia | Arquivo vazio / só espaços | Envio impedido, orientação | "O e-mail está vazio. Informe o texto do e-mail…" | Real |
| Credencial ausente | Servidor responde 401 sem chave | Informa sem expor segredo | "Credencial ausente: o servidor exige uma chave de acesso…" | Simulado |
| Credencial inválida | Servidor responde 401 com chave falsa | Encerra de forma controlada | "Credencial inválida…"; a chave não aparece na mensagem (verificado em teste automatizado) | Simulado |
| Falha de comunicação | Ollama desligado (Quit na bandeja) | Mensagem compreensível | "Não foi possível conectar ao servidor do LLM…" | Real |
| Teste sem chamada real | `python -m pytest` | Lógica validada sem LLM | 57 passed na versão final, também no GitHub Actions (45 passed na validação em clone limpo de 21/11) | Automatizado |
| Ambiente limpo | Clone novo + venv novo, seguindo só o README | Instala e executa | Funcionou; revelou que faltava o passo `git clone` no README (corrigido) | Real |
| Proteção de segredo | Histórico do Git | Nenhuma credencial | Nenhum commit tocou `.env`; busca por chaves/tokens no histórico sem resultados | Verificação |

### 3.2 Outros cenários de falha

| Teste | Situação | Resultado obtido | Tipo |
|---|---|---|---|
| Timeout | Servidor demora 5 s, limite 2 s | "O servidor do LLM não respondeu em 2 segundos…" | Simulado |
| LLM indisponível | Erro 500 | "O servidor do LLM está indisponível no momento (erro 500)…" | Simulado e real (ver 4.2) |
| Modelo inexistente | `LLM_MODEL=modelo-que-nao-existe` | "O servidor não encontrou o modelo…" | Real |
| Configuração inválida | URL sem `http://`, temperatura 5, tokens "abc" | Mensagem indicando a variável | Real |
| Resposta inesperada | HTML no lugar de JSON / JSON sem o campo | "…resposta em formato inesperado" | Simulado |
| Texto fora do formato | Modelo responde texto livre | Aviso "[Atenção] …fora do formato esperado" | Simulado |
| Certificado HTTPS | Execução no Devel sem fixação | "Não foi possível validar o certificado HTTPS…" | Real (ver 4.3) |
| Certificado trocado | Fixação com impressão digital errada | "O certificado do servidor do LLM não corresponde à impressão digital…" | Simulado (servidor HTTPS local) |
| LLM acordando | Chamada 5 s após iniciar o container no Devel | "…indisponível no momento (erro 502)…" | Real |

### 3.3 Qualidade das respostas (6 e-mails fictícios, `qwen3.5:4b`)

| E-mail | Esperado | Básico, 07/11 (temperatura padrão) | Versão final, 29/11 (temperatura 0.2) |
|---|---|---|---|
| 01 pedido explícito | SIM, prazo 14/11 | SIM, **prazo "não informado"** | SIM, "até 14/11" na descrição, mas **campo de prazo "não informado"** |
| 02 pedido implícito | SIM | SIM, prazo "esta semana (até segunda-feira)" | SIM, prazo "ainda esta semana" |
| 03 vários pedidos | SIM, 3 pedidos | SIM, 3 pedidos, **solicitante não identificado** | SIM, 3 pedidos, prazos corretos, solicitante identificado |
| 04 informativo | NAO | NAO | NAO |
| 05 agradecimento | NAO | NAO | NAO |
| 06 prazo relativo | SIM, 2 pedidos | SIM, 2 pedidos, "próxima semana" fora do campo de prazo | Igual ao Básico |

- A classificação SIM/NAO acertou **6 de 6** nas duas versões.
- O solicitante do e-mail 03 passou a ser identificado, e o modelo não copia mais
  os sinais `< >`.
- O **campo de prazo continua falho** quando o prazo é escrito dentro da frase
  (e-mails 01 e 06).
- Tempo por e-mail na versão final: 21 a 68 s (CPU, sem GPU).

### 3.4 Comparação com o LLM institucional (`qwen3.5:9b` no Devel, 29/11)

Mesmos e-mails e parâmetros (temperatura 0.2, 512 tokens), como orientado pelo
mentor.

| E-mail | 4B local | 9B institucional |
|---|---|---|
| 01 pedido explícito | SIM, campo de prazo "não informado" | SIM, `prazo: 14/11` ✅ |
| 02 pedido implícito | SIM, "ainda esta semana" | SIM, "ainda esta semana" |
| 03 vários pedidos | SIM, 3 pedidos, prazos certos ✅ | SIM, 3 pedidos, prazo 10/11 fora do campo |
| 04 informativo | NAO | NAO (formato completo) |
| 05 agradecimento | NAO | NAO (formato completo) |
| 06 prazo relativo | SIM, "próxima semana" fora do campo | SIM, `prazo: próxima semana` ✅ |
| Tempo por e-mail | 21–68 s (CPU local) | 1–3 s (servidor aquecido); 103 s na primeira chamada |

Os dois classificaram 6 de 6 e identificaram os mesmos solicitantes e pedidos.
No campo de prazo, o 9B acertou 2 dos 3 casos difíceis, e o 4B, 1. Com seis
amostras, a diferença é indicativa, não conclusiva. Detalhes em
[`notas/devel_execucao.md`](notas/devel_execucao.md).

Registros detalhados: [`notas/`](notas/).

## 4. Falhas e limitações

### 4.1 O modelo de 4B erra detalhes da extração
- **O que aconteceu:** no Básico, o modelo perdeu o prazo do e-mail 01, não identificou o solicitante do e-mail 03 e copiou os sinais `< >` do modelo de resposta.
- **Como foi identificado:** comparando a saída com o conteúdo de cada e-mail fictício.
- **Como foi tratado:** temperatura reduzida para 0.2 (respostas mais estáveis) e validação do formato com aviso ao usuário. Na reavaliação de 29/11, o solicitante e o formato melhoraram, mas o campo de prazo ainda falha quando o prazo aparece no meio da frase.
- **Por que permanece:** é limite do modelo pequeno e da instrução atual. Uma melhoria possível é incluir no prompt um exemplo de e-mail com prazo no meio da frase. O programa tem papel informativo, e o analista confere o resultado.

### 4.2 Erro 500 por falta de memória
- **O que aconteceu:** na primeira execução de 21/11, o Ollama respondeu HTTP 500 após 10,9 s.
- **Como foi identificado:** mensagem tratada + log com o tempo da chamada; a RAM livre estava em 0,5 GB.
- **Como foi tratado:** o programa encerrou de forma controlada; a execução seguinte funcionou. O README orienta fechar programas pesados.
- **Por que permanece:** limitação de hardware.

### 4.3 Certificado HTTPS do LLM institucional
- **O que aconteceu:** no Devel, as 6 chamadas falharam na validação do certificado.
- **Como foi identificado:** a mensagem específica de `SSLError` nos Logs do portal; depois, um modo de diagnóstico mostrou que o servidor apresenta o certificado autoassinado padrão do Kubernetes Ingress, emitido para `ingress.local`.
- **Como foi tratado:** decisão de não usar `verify=False`; diagnóstico relatado no ticket IT-9; sem resposta, implementada a fixação opcional do certificado pela impressão digital, testada localmente e depois no Devel, onde permitiu a comparação 4B × 9B.
- **Por que permanece:** a correção definitiva (um certificado válido para `llm-internal.softex`) depende da infraestrutura. Se o servidor gerar outro certificado, a impressão digital muda e a conexão é recusada até o valor ser atualizado com o diagnóstico.

### 4.4 Outras limitações
- Um e-mail por execução.
- A validação em ambiente limpo foi feita no mesmo computador, com o Ollama já instalado.
- No Windows, o PowerShell pode bloquear o `Activate.ps1`; o README explica como liberar.

## 5. Uso de IA no desenvolvimento

> _Rascunho a revisar pelo autor: confirmar, corrigir ou completar._

| Ferramenta | Tarefa delegada | Resultado aproveitado | Correções / alterações | Verificação |
|---|---|---|---|---|
| Claude (Claude Code, Anthropic) | Ler o enunciado no Moodle e ajudar a delimitar o problema | Formulação do problema, escolha de entrada/saída, justificativa do LLM | Problema escolhido pelo autor a partir do próprio trabalho | Conferência com o enunciado |
| Claude | Gerar o código de cada nível, os testes e o README | `main.py`, `tests/test_main.py`, README, Dockerfile, GitHub Actions | Exemplo do README trocado pela saída real do modelo; registrador de log duplicado corrigido após os testes; passo de clonagem incluído após a validação em ambiente limpo | Execuções reais com Ollama, 46 testes, CI, clone limpo, revisão dos pull requests pelo autor |
| Claude | Investigar o erro de certificado no Devel e propor um contorno seguro | Script de diagnóstico, comentário no IT-9, fixação de certificado (`LLM_CERT_SHA256`) | Hipótese inicial (CA interna) descartada pela evidência; contorno aprovado pelo autor depois de comparar com `verify=False` | Logs do portal, servidor HTTPS local simulando o Devel, testes automatizados, execução real no 9B |

O autor revisou e mesclou os pull requests, executou os testes de falha
manualmente (por exemplo, desligando o Ollama) e tomou as decisões de escopo e de
segurança.

## 6. Reflexão final

**Principal aprendizado.** Aprendi que um projeto com LLM vai muito além da
chamada ao modelo. O primeiro fluxo funcionou já na primeira semana, mas a maior
parte do trabalho veio depois: tratar cada falha previsível com uma mensagem
clara, escrever testes que rodam sem o modelo, documentar para outra pessoa
conseguir instalar e validar tudo num ambiente limpo. Essa validação, por
exemplo, mostrou que faltava o passo de clonar o repositório no README, algo que
eu não tinha percebido usando o projeto no meu próprio computador.

**Competência mais desenvolvida.** A C01, desenvolvimento em Python, mas de um
jeito diferente do que eu esperava: aprendi muito mais revisando o código do que
escrevendo. Com a IA gerando a primeira versão, ganhei tempo para me concentrar
no que precisava ser feito e no que precisava ser conferido, em vez de ficar
preso à digitação. Foi nas revisões de cada pull request que entendi por que o
programa saiu de um único bloco para seis funções, cada uma com uma
responsabilidade e com o próprio tratamento de erros, e como essa separação
permitiu testar partes como a montagem da requisição e a leitura da resposta sem
chamar o LLM, ou trocar a forma de executar (terminal ou container no Devel) sem
mexer no resto.

**O que precisa melhorar.** A precisão dos prazos. Os dois modelos
classificaram corretamente os seis e-mails, mas o campo de prazo ainda falha
quando a data aparece no meio da frase (no 4B, nos e-mails 01 e 06; no 9B, no
e-mail 03). Como próximo passo, eu incluiria no prompt exemplos desse tipo de
prazo e montaria um conjunto maior de e-mails fictícios para medir a melhora de
forma mais confiável do que com seis amostras.
