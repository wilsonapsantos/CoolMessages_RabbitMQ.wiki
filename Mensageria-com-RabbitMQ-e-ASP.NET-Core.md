## Seguindo o artigo do Luid Felipe:
https://www.luisdev.com.br/2021/01/17/mensageria-com-rabbitmq-e-asp-net-core-parte-1/


##Introdução
Alguns conceitos a respeito de mensageira são essenciais para que se possa entender o RabbitMQ, e como ocorre o processamento de mensagens.

Mensagem: são um bloco de dados, em formato binário. Uma mensagem pode conter dados em diferentes formatos, como texto, JSON, XML, etc.
Fila: armazena diversas mensagens enquanto o cliente ou consumidor delas não as retira dela. Em uma fila, uma mensagem não pode ser processada mais de uma vez. Imagine como se fosse uma carta normal, indo para sua caixa de correio.
Tópico: semelhante a uma fila, porém permite envio de cópias de mensagens a diferentes clientes (ou assinantes). 
O fluxo, de maneira resumida, é o seguinte:

Uma mensagem é publicada em uma fila, sendo armazenada ali até que algum cliente a consuma;
Um cliente da fila solicita a próxima mensagem dela, a retirando da fila e processando;
Em caso de erro no processamento (e dependendo da configuração sobre reconhecimento, ou acknowledgement), a mensagem deve ser devolvida.


##RabbitMQ
O RabbitMQ é o servidor de mensageria open-source mais famoso atualmente, sendo utilizado por empresas de todos os tamanhos.

Ele é desenvolvido em Erlang, e utiliza o protocolo AMQP para suporte a mensagens. Assim como o conceito de mensageria no geral, ele ajuda aplicações escalarem seu processamento através do processamento assíncrono das mensagens que são publicadas nele. Dentre as suas características e funcionalidades, encontra-se:

Tópicos;
Dead-letter queues
Agendamento de entregas
Envio em batch (ou lotes)
Transações
Deduplicação