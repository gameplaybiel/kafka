# Kafka Producer + Consumer com Spring Boot

## Descrição:
Este projeto demonstra a utilização do Apache Kafka como sistema de mensageria distribuído, utilizando Spring Boot para implementar um Producer e um Consumer.

O Producer envia mensagens para um tópico Kafka, enquanto o Consumer consome essas mensagens em tempo real.

## Arquitetura:
Explicação do fluxo: 
- API → Producer → Kafka → Consumer

## Tecnologias utilizadas:
- Java 17
- Spring Boot
- Apache Kafka
- Kafka UI
- Docker

## Como rodar o projeto:
1. ### Subir o Kafka
```bash
docker-compose up -d
```

2. ### Rodar as aplicações:
- Producer
- Consumer

3. ### Endpoint
**POST** `/kafka`

Exemplo de requisição:
```json
{
  "route": "rota-recebimento-produtos",
  "content": "Queijo"
}
```

## Kafka UI
- http://localhost:8081

## Fluxo da aplicação
- API recebe requisição
- Producer envia mensagem
- Kafka armazena
- Consumer consome

## Demonstração da aplicação:
- ### Kafka UI
![img.png](img/img.png)

- ### Postman
![img_1.png](img/img_1.png) 

- ### Consumindo a mensagem de um tópico do Kafka
![img_3.png](img/img_3.png)

- ### Docker
![img_2.png](img/img_2.png)

## O que eu aprendi:
- Criação de aplicações Producer e Consumer utilizando Spring Boot
- Integração com Apache Kafka para comunicação assíncrona
- Utilização do Docker para orquestração de serviços
- Monitoramento de mensagens com Kafka UI

## Referência:
- Parte 1: [Spring Boot com KAFKA: Filas de Mensagens na Prática](https://youtu.be/OBZHkDhAIm8?si=TW3cD3dRMYRZRZYQ)
- Parte 2: [Spring Boot com KAFKA: Interligando Consumidor e Producer](https://youtu.be/rBqS1XHZyaQ?si=6lg6iX5otT6WmHlK)

## Autor do projeto:
Gabriel Conceição