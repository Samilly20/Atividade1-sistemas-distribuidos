# Atividade RabbitMQ - Hello World
Este projeto é a atividade prática do exemplo *Hello World* do RabbitMQ usando Python. O objetivo é mostrar de forma simples a comunicação entre um produtor e um consumidor utilizando filas.

## Ferramentas utilizadas
- Python 3
- RabbitMQ
- Biblioteca pika
- IDE: PyCharm

## Como executar
1. Instale a dependência:
   pip install pika

2. Inicie o servidor RabbitMQ (certifique-se de que está rodando).

3. No terminal (ou no PyCharm):
   - Primeiro execute o produtor:
     python send.py
   - Depois execute o consumidor:
     python receive.py

## Resultado esperado
- Ao rodar send.py:
  [x] Sent 'Hello World!'

- Ao rodar receive.py:
  [x] Received b'Hello World!'

## Resumo
- send.py → envia a mensagem "Hello World!" para a fila chamada hello.
- receive.py → fica escutando a fila hello e imprime a mensagem recebida.
- A atividade foi feita no PyCharm, com RabbitMQ rodando localmente e usando a biblioteca pika.
