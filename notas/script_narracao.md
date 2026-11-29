# Script de narração do vídeo do P0 (versão final)

Gravar em 6 arquivos separados (`parte1` … `parte6`), em local silencioso.
Duração estimada: ~4 min 50 s (limite: 5:00).

## Parte 1 – Problema (~40 s)
Olá, eu sou o Anderson Oliveira Alves, e este é o meu projeto P0 da capacitação
TrendsIA. Eu trabalho numa consultoria que acompanha fundos imobiliários, como
FIDC e CRI. Todos os dias chegam dezenas de e-mails de construtoras e da gestora,
e muitos são só informativos. Hoje é preciso ler um por um para descobrir quais
pedem alguma ação e qual é o prazo. A minha aplicação lê um e-mail e mostra se
ele contém solicitações, quem pediu, quais são os pedidos e os prazos. Todos os
e-mails usados aqui são fictícios.

*Tela: README no GitHub (Problema e Por que usar um LLM).*

## Parte 2 – Solução (~40 s)
Eu uso um modelo de linguagem porque os pedidos vêm em linguagem livre e muitas
vezes implícita, como "seria possível nos posicionar". Regras por palavra-chave
erram. A aplicação é um programa Python de terminal, e o fluxo tem seis etapas,
cada uma numa função: ler a entrada, carregar a configuração do arquivo ponto
env, montar a requisição, chamar o modelo, extrair o texto da resposta e mostrar
o resultado. Ela funciona com o Ollama no meu computador e com o modelo
institucional no portal Devel.

*Tela: estrutura do repositório e o topo do `main.py` com as seis funções.*

## Parte 3 – Execução normal (~55 s)
Agora, a execução real. Este é um e-mail fictício do jurídico da gestora, com
três pedidos. Vou rodar o programa com esse arquivo. Como o modelo roda no meu
processador, leva alguns segundos. Pronto: a aplicação identificou que é uma
solicitação, que quem pediu foi o Jurídico da Gestora Beta, e listou os três
pedidos: encaminhar a carteira de recebíveis até 10 de novembro, confirmar a
verificação de lastro e revisar a minuta do aditamento em cinco dias úteis. Já
um e-mail apenas informativo, como um comprovante de pagamento, é classificado
como "não", sem pedidos.

*Tela: `email_03_varios_pedidos.txt`, execução real, depois `email_04_informativo.txt`.*

## Parte 4 – Tratamento de falha (~40 s)
Agora, uma falha. Eu desliguei o servidor do Ollama e vou rodar de novo. Em vez
de um erro técnico do Python, a aplicação explica que não conseguiu conectar ao
servidor do modelo e o que verificar. Com um arquivo vazio, o envio é bloqueado e
o usuário recebe uma orientação. Configuração ausente, tempo esgotado, credencial
recusada e resposta inesperada também são tratados, sem expor a chave de acesso.

*Tela: execução com o Ollama desligado; execução com arquivo vazio.*

## Parte 5 – Decisão técnica (~60 s)
A decisão técnica que mais me ensinou foi sobre o acesso ao modelo institucional.
A mesma aplicação roda em dois ambientes, trocando só a configuração: no meu
computador, com o modelo de 4 bilhões, que cabe nos meus 7,8 gigas de RAM e serve
para desenvolver e testar; e no portal Devel, com o modelo de 9 bilhões da
instituição. No Devel, a conexão falhava na validação do certificado. Investiguei
e descobri que o servidor usa um certificado padrão, emitido para outro nome.
Muitos exemplos simplesmente desligam a verificação, mas isso aceita qualquer
servidor. Em vez disso, fixei o certificado pela impressão digital: a conexão só
é aceita com aquele certificado específico. Com isso, rodei os seis e-mails no
modelo de 9 bilhões. Aqui estão os logs no portal. Todo esse tratamento é coberto
por cinquenta e sete testes automatizados, que rodam também no GitHub a cada
envio.

*Tela: `.env.example` (opções local e institucional); diagnóstico do certificado
e logs dos 6 e-mails no Devel (sem o e-mail do topo); `python -m pytest` (57 passed).*

## Parte 6 – Reflexão (~55 s)
Olhando para trás, o que mais me surpreendeu foi que a chamada ao modelo
funcionou logo na primeira semana, e o trabalho de verdade veio depois: tratar
falhas, testar, documentar e fazer funcionar fora do meu computador. Na
comparação, os dois modelos classificaram corretamente os seis e-mails, e o de 9
bilhões acertou mais prazos. Mas os dois ainda erram quando a data aparece no
meio da frase. Por isso, a aplicação sugere e o analista confere. Sobre o uso de
IA: o Claude gerou boa parte do código, e eu revisei, testei e aprovei cada
mudança. Foi revisando, e não digitando, que eu entendi o porquê de cada decisão.
Para mim, esse foi o maior aprendizado do P0: com IA, o papel de quem desenvolve
passa a ser decidir o que precisa ser feito e garantir que está certo. O próximo
passo já está encaminhado: recebi autorização da empresa para testar a aplicação
com e-mails reais. Esses testes ainda não fazem parte do escopo deste projeto nem
da documentação do repositório, que usa apenas e-mails fictícios. O código, os
testes e o relatório estão no repositório. Obrigado.

*Tela: comparação 4B × 9B (relatório, seção 3.4) e página do repositório.*
