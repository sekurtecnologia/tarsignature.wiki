![GLPI](https://glpi-project.org/wp-content/uploads/small-20-years-glpi.png)

# Assinatura eletrônica para chamados

Este plugin tem por objetivo fornecer suporte à assinatura eletrônica do cliente, por meio de dispositivos móveis, nos casos de atendimentos locais. Desta forma para cada atendimento realizado de forma presencial no seu cliente, você poderá coletar a assinatura dele validando sa informações inseridas no chamado, dispensando papel e demonstrando evolução tecnológica do seu suporte técnico.

O plugin funciona de forma simples e objetiva:

* 1. > -> É compatível com GLPI 10
* 1. > -> Gera um QRCODE a partir do chamado técnico aberto;
* 1. > -> A leitura é feita pelo smartphone do cliente;
* 1. > -> A autenticação é transparente e segura, pois utiliza os tokens da API do GLPI;
* 1. > -> O cliente assina na tela do próprio smartphone e ao confirmar o processo a assinatura é adicionada como follow-up no chamado;
* 1. > -> As informações inseridas no follow-up são:

> * ---> Data e horário da assinatura;
> * ---> Localização (latitude e longitude);
> * ---> Link para visualização pelo Google Maps;
> * ---> Sistema operacional do smartphone;
> * ---> Navegador utilizado para assinatura;
> * ---> IP do cliente.