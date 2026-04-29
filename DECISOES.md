# Memorial Descritivo: Decisões de Arquitetura

Este documento descreve o racional técnico utilizado para a modelagem do sistema SIM-Agro, justificando as escolhas feitas para garantir que o sistema atenda às necessidades de um ambiente agrícola real.

## 1. Escolha do C4 Model

A utilização do Nível 1 do C4 Model (Diagrama de Contexto) foi definida como o ponto de partida para estabelecer os limites do sistema. Segundo Simon Brown (criador da metodologia), o objetivo deste nível não é mostrar detalhes técnicos internos, mas sim como o software se encaixa no mundo exterior. Isso foi fundamental para identificar que o sistema depende de um Middleware para falar com as máquinas e de APIs externas para os dados de clima.

## 2. Tratamento de Conectividade (Store and Forward)

Considerando que o sinal de internet no campo é frequentemente instável, a arquitetura prevê o uso de um Middleware. A decisão foi baseada no padrão *Store and Forward* (Armazenar e Encaminhar). 

Dessa forma, se uma máquina perder a conexão enquanto estiver trabalhando, o Middleware ou o Gateway local retém os dados da telemetria e os envia automaticamente assim que o sinal retornar. Isso evita a perda de dados históricos e garante que as configurações enviadas pelo administrador cheguem ao destino final, mesmo com latência alta.

## 3. Ocultação do Banco de Dados no Nível 1

Uma decisão importante foi não desenhar o Banco de Dados Central como um sistema externo no diagrama de contexto. 

Como o banco de dados é uma parte integrante da infraestrutura do SIM-Agro e nenhum outro ator externo acessa ele diretamente (apenas o próprio sistema), ele foi tratado como um detalhe interno. Essa prática segue o princípio de encapsulamento proposto por David Parnas, onde escondemos detalhes de implementação para manter o diagrama de alto nível focado nas interações de negócio.

## 4. Interoperabilidade com ISOBUS

Para que o sistema pudesse gerenciar frotas de diferentes marcas, o projeto foca no suporte ao padrão ISO 11783 (ISOBUS). Isso permite que o SIM-Agro seja agnóstico em relação ao fabricante do hardware, facilitando a escalabilidade do sistema para diferentes tipos de implementos e tratores sem a necessidade de customizações específicas para cada sensor.

---
**Referências:**
- Brown, S. (2018). Software Architecture for Developers.
- ISO 11783-1:2017 Standard.
- Fowler, M. (2002). Patterns of Enterprise Application Architecture.
