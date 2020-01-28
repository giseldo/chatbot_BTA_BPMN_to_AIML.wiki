

Os componentes BPMN  utilizados foram: 

- o evento de início 
- o gateway de decisão 
- a atividade 
- o evento de fim.

# Evento de início

![start_event](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/start_event.png)

Quando o usuário entrar com o texto “quero comprar uma pizza” o bot ­irá iniciar o fluxo e seguir para o próximo símbolo.
Pode ser utilizado o caractere especial * para fazer um casamento de padrão mais abrangente.

# Gateway de decisão

## Gateway de decisão simples

![gateway_decisao](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/gateway.png)

Quando chegar nesse símbolo o bot imprime na tela o conteúdo do componente e aguarda uma resposta do usuário e salva na varável informada no comentário para ser utilizada em outra atividade ou 

## Gateway de decisão com variável

![gateway_decisao](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/gateway_variavel.png)

Quando chegar nesse símbolo o bot imprime na tela o conteúdo do componente e aguarda uma resposta do usuário.

## Gateway de decisão para bypass

![gateway_decisao](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/gateway_bypass.png)

Quando chegar nesse símbolo o bot segue o fluxo na tela a partir do valor da variável conteúdo do componente e aguarda uma resposta do usuário.

# Atividade 

## Atividade Simples

![Atividade](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/task.png)

Quando chegar nesse símbolo o bot responde ao usuário o que estiver dentro da task.

## Atividade com variavel

![Atividade](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/task_variavel.png)

Quando chegar nesse símbolo o bot responde ao usuário o que estiver dentro da task e transforma exibe o valor da variavel.

# Evento de Fim

![End Event](https://github.com/giseldo/chatbot_ari_bpmn_to_aiml/blob/master/simbolos/end_event.png)

