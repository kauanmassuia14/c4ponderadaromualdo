# SIM-Agro: Monitoramento e Gestão de Máquinas Agrícolas

## 1. Introdução

O SIM-Agro é um sistema projetado para centralizar o monitoramento e a configuração de frotas de máquinas agrícolas modernas. O foco do projeto é integrar a telemetria em tempo real com a gestão remota de hardware, utilizando dados meteorológicos externos para otimizar as operações no campo (Agricultura 4.0).

Este repositório contém a modelagem de **Nível 1 (Diagrama de Contexto)** utilizando o padrão C4 Model, detalhando como o sistema interage com operadores, administradores e os ativos de hardware.

## 2. Atores e Sistemas Relacionados

O ecossistema do sistema é composto pelos seguintes atores e integrações:

- **Operador Agrícola**: Usuário em campo que acompanha os indicadores de telemetria (taxas de aplicação, velocidade e saúde do motor) via terminais de bordo.
- **Administrador de Configuração**: Técnico responsável por gerenciar calibrações de sensores e realizar atualizações de parâmetros via OTA (Over-the-Air).
- **Máquinas Agrícolas (IoT)**: Equipamentos (tratores, colheitadeiras e implementos) que utilizam redes CAN Bus e protocolo ISOBUS (ISO 11783) para enviar dados e receber comandos.
- **Middleware / IoT Gateway**: Camada de comunicação responsável por gerenciar a fila de mensagens (MQTT) e garantir a persistência dos dados em locais com sinal de rede instável.
- **Serviço de Clima (API)**: Integração com serviços meteorológicos para coletar dados ambientais que influenciam as decisões de manutenção e operação.

## 3. Limites do Sistema (Boundary Check)

### Escopo do Projeto
- Processamento e exibição de telemetria.
- Gestão centralizada de versões de configuração.
- Lógica de alertas baseada em sensores e clima.
- Interface de monitoramento analítico.

### Fora de Escopo
- Manutenção física das máquinas.
- Infraestrutura de rede celular/satélite (fornecida por terceiros).
- Lógica de controle de baixo nível das ECUs (Electronic Control Units).

## 4. Diagrama de Contexto (C4 - Nível 1)

O diagrama abaixo apresenta a visão macro das interações do sistema:

![Diagrama de Contexto C4 - SIM-Agro](./diagrama.png)

## 5. Referências
- ISO 11783 (ISOBUS) Standard.
- C4 Model (simonbrown.com).
- MQTT 5.0 Protocol Specification.
