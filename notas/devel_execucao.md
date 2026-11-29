# Execução no portal Devel (LLM institucional)

## Contexto

- O LLM institucional (`https://llm-internal.softex:9001`, `qwen3.5:9b-q4_K_M`) só
  é acessível de dentro de um container no portal Devel.
- A imagem Docker é gerada pelo **GitHub Actions** (sem Docker local, por limite
  de hardware) e baixada como artefato `.tar`.
- A configuração vai em variáveis de ambiente no portal; nenhum segredo na imagem.
- O mentor (Frederic Ferreira, 17/11) orientou: seguir com o 4B local e, se
  testar o 9B, usar o mesmo e-mail fictício e indicar modelo e ambiente.

## 1ª execução — 23/11/2026 (container `72-andersonoliveira890-0`)

Variáveis: `LLM_BASE_URL=https://llm-internal.softex:9001`,
`LLM_MODEL=qwen3.5:9b-q4_K_M`, `LLM_TIMEOUT=300`, `LLM_TEMPERATURE=0.2`,
`LLM_MAX_TOKENS=512`.

Logs (trecho; os 6 e-mails tiveram o mesmo resultado):

```
2026-11-24T00:02:59Z ##### exemplos/email_01_pedido_explicito.txt
2026-11-24T00:02:59Z [Erro] Não foi possível validar o certificado HTTPS do servidor do LLM. Se o servidor usa uma autoridade certificadora interna, informe o arquivo do certificado na variável REQUESTS_CA_BUNDLE.
...
2026-11-24T00:03:00Z ##### exemplos/email_06_prazo_relativo.txt
2026-11-24T00:03:00Z [Erro] Não foi possível validar o certificado HTTPS do servidor do LLM. ...
```

**Análise**

- O certificado do servidor é emitido por uma autoridade certificadora (CA)
  interna, ausente na imagem `python:3.12-slim`.
- O tratamento de `SSLError` adicionado no mesmo dia funcionou: sem ele, a
  mensagem seria um enganoso "não foi possível conectar".
- **Decisão:** não desligar a verificação (`verify=False`), conforme o manual e a
  orientação do mentor Pedro Andrade no fórum; obter o certificado da CA.

**Ações**

- Ticket **IT-9** no Jira pedindo o `.pem` da CA interna.
- Modo de diagnóstico (`MODO=diagnostico_certificado`) para ler a cadeia de
  certificados apresentada pelo servidor.
- O portal permite 1 container por conta: o container `-0` foi excluído para
  enviar a imagem de diagnóstico.

## 2ª execução — diagnóstico do certificado (23/11/2026, container ID 228)

Variáveis: `MODO=diagnostico_certificado`, `LLM_BASE_URL=https://llm-internal.softex:9001`.

```
O servidor apresentou 1 certificado(s).
--- Certificado 0 (autoassinado: provável CA raiz)
Assunto : organizationName=Acme Co, commonName=Kubernetes Ingress Controller Fake Certificate
Emissor : organizationName=Acme Co, commonName=Kubernetes Ingress Controller Fake Certificate
Válido até: Nov  9 06:51:32 2027 GMT
SHA-256 : FC4A8F631A3D6874F2AE72DA16DF09A272AEDFA8253299BEE923365628F2F891
Teste: mesmo confiando no último certificado, a verificação FALHA:
[SSL: CERTIFICATE_VERIFY_FAILED] Hostname mismatch, certificate is not valid for 'llm-internal.softex'.
```

**Conclusão**

- O servidor **não** usa uma CA interna: apresenta o certificado autoassinado
  padrão do NGINX Ingress Controller do Kubernetes ("Fake Certificate"), emitido
  para `ingress.local`.
- Por isso não existe um `.pem` de CA que resolva: mesmo confiando nesse
  certificado, o nome do host não confere.
- A correção adequada é na infraestrutura (configurar no ingress um certificado
  válido para `llm-internal.softex`). Achado relatado no ticket IT-9.

## 3ª execução — teste real com o 9B usando fixação de certificado (29/11/2026, container ID 279)

Sem resposta no IT-9, foi implementada a variável opcional `LLM_CERT_SHA256`
(*certificate pinning*): a conexão só é aceita se o certificado do servidor
tiver exatamente aquela impressão digital. Antes, o cenário foi reproduzido
localmente com um servidor HTTPS e certificado autoassinado para
`ingress.local`: sem fixação → recusa; impressão correta → conecta; impressão
errada → recusa.

Variáveis: `LLM_BASE_URL=https://llm-internal.softex:9001`,
`LLM_MODEL=qwen3.5:9b-q4_K_M`, `LLM_TIMEOUT=300`, `LLM_TEMPERATURE=0.2`,
`LLM_MAX_TOKENS=512`, `LLM_CERT_SHA256=FC4A8F63…28F2F891`,
`EMAILS=exemplos/email_03_varios_pedidos.txt`.

**Tentativa 1 (17:31):** o TLS passou, e o servidor respondeu **HTTP 502** 5 s
após o container iniciar, porque o LLM ainda saía do modo de espera. Tratado
como "servidor indisponível (erro 502)".

**Tentativa 2 (17:33), com o portal indicando "LLM disponível":**

```
2026-11-29T17:33:14Z ##### exemplos/email_03_varios_pedidos.txt
2026-11-29T17:34:57Z ===== Resultado da triagem =====
SOLICITACAO: SIM
SOLICITANTE: Jurídico - Gestora Beta
PEDIDOS:
- Encaminhar carteira de recebíveis atualizada até 10/11 | prazo: não informado (data alvo: 10/11)
- Confirmar a verificação de lastro por amostragem | prazo: não informado
- Revisar minuta do aditamento anexa e enviar comentários | prazo: 5 dias úteis
```

Tempo: 103 s.

### Comparação no mesmo e-mail (03) e mesmos parâmetros (temperatura 0.2, 512 tokens)

| Item | 4B local (Ollama, CPU, 29/11) | 9B institucional (Devel, 29/11) |
|---|---|---|
| Classificação | SIM | SIM |
| Solicitante | Jurídico - Gestora Beta | Jurídico - Gestora Beta |
| Pedidos encontrados | 3 | 3 |
| Prazo do pedido 1 (10/11) | `prazo: 10/11` ✅ | "até 10/11" na descrição, `prazo: não informado (data alvo: 10/11)` ⚠️ |
| Prazo do pedido 3 (5 dias úteis) | `prazo: 5 dias úteis` ✅ | `prazo: 5 dias úteis` ✅ |
| Formato | Seguido | Seguido, com texto extra no campo de prazo |
| Tempo | 41 s | 103 s (inclui fila e servidor compartilhado) |

**Leitura:** neste e-mail, o modelo maior não foi melhor; ambos acertaram a
classificação, o solicitante e os pedidos, e o 9B foi pior no campo de prazo.
Uma única amostra não permite generalizar.

## 4ª execução — os 6 e-mails no 9B (29/11/2026, container ID 279, sem `EMAILS`)

Mesmos parâmetros. LLM já aquecido: **1 a 3 s por e-mail** (os 103 s anteriores
incluíam a carga do modelo).

| E-mail | Esperado | 4B local (29/11) | 9B institucional (29/11) |
|---|---|---|---|
| 01 pedido explícito | SIM, prazo 14/11 | SIM, **campo de prazo "não informado"** | SIM, `prazo: 14/11` ✅ |
| 02 pedido implícito | SIM | SIM, "ainda esta semana" | SIM, "ainda esta semana" |
| 03 vários pedidos | SIM, 3 pedidos | SIM, 3 pedidos, prazos certos ✅ | SIM, 3 pedidos, **prazo 10/11 fora do campo** |
| 04 informativo | NAO | NAO (sem linha SOLICITANTE) | NAO (formato completo) |
| 05 agradecimento | NAO | NAO (sem linha SOLICITANTE) | NAO (formato completo) |
| 06 prazo relativo | SIM, 2 pedidos | SIM, 2 pedidos, **"próxima semana" fora do campo** | SIM, 2 pedidos, `prazo: próxima semana` ✅ |
| Tempo por e-mail | — | 21–68 s (CPU) | 1–3 s (servidor aquecido) |

**Conclusão:** os dois modelos classificaram 6 de 6 corretamente e identificaram
os mesmos solicitantes e pedidos. No campo de prazo, o 9B acertou 2 dos 3 casos
difíceis (e-mails 01 e 06) e o 4B, 1 (e-mail 03). O 9B seguiu o formato completo
também nos e-mails sem solicitação. Com 6 amostras, a diferença é indicativa,
não conclusiva.
