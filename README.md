# Docker e Docker Compose
## O que é Docker?
O Docker é uma plataforma que permite criar, distribuir e executar aplicações dentro de containers,que consistem em unidades leves e portateis que empacotam os códigos,
dependências e configurações que são necessárias para rodar uma aplicação de forma isolada, isso resolve o problema conhecido, o 
"na minha máquina roda", pois garante que o ambiente seja idêntico em qualquer lugar.
Docker possui um antecessor, as máquinas virtuais, tendo a diferença de que as VMs simulam sistemas
operacionais completos, enquanto containers compartilham o kernel do host, sendo mais leves e rápidos.
---
## Imagem vs Container
Imagem
Uma imagem pode ser descrita como um molde, que contém instruções e dependências para criar um container
Container
O container é a instância em execução da imagem
---
## O que é um Dockerfile?
O Dockerfile é um arquivo de texto que descreve passo a passo como construir uma imagem, onde será definido qual sistema base usar, quais pacotes instalar e qual comando executar ao iniciar
---
## O que é Docker Compose
O Docker Compose é uma ferramenta que permite orquestrar múltiplos containers de forma simples, em vez de iniciar cada container manualmente, usamos um arquivo docker-compose.yml para definir serviços,redes e volumes, ele resolve o problema de aplicações que dependem de vários componentes
---
## Exemplo Prático
Quando o docker compose up é executado
1. O Compose lê o arquivo docker-compose.yml
2. Cria uma rede interna para os serviços se comunicarem
3. Constrói imagens e baixa imagens do Docker Hub quando necessário
4. Inicializa os containers na ordem correta
5. Mantém os logs unificados, permitindo acompanhar todos os serviços em tempo real.
---
## Referencias
https://docs.docker.com,
https://www.youtube.com/watch?v=W5fK8BmgBow,
https://www.youtube.com/watch?v=DQdB7wFEygo
