![GLPI](https://glpi-project.org/wp-content/uploads/small-20-years-glpi.png)

# TARSIGNATURE - Assinatura eletrônica para chamados

Este plugin tem por objetivo fornecer suporte à assinatura eletrônica do cliente, por meio de dispositivos móveis, nos casos de atendimentos locais. Desta forma para cada atendimento realizado de forma presencial no seu cliente, você poderá coletar a assinatura dele validando sa informações inseridas no chamado, dispensando papel e demonstrando evolução tecnológica do seu suporte técnico.

![GLPI - TarSignature](https://monitoramento.sekur.com.br/GLPI_1.png)
![GLPI - TarSignature](https://monitoramento.sekur.com.br/GLPI_2.png)

O plugin funciona de forma simples e objetiva:

* -> É compatível com GLPI 10
* -> Gera um QRCODE a partir do chamado técnico aberto;
* -> A leitura é feita pelo smartphone do cliente;
* -> A autenticação é transparente e segura, pois utiliza os tokens da API do GLPI;
* -> O cliente assina na tela do próprio smartphone e ao confirmar o processo a assinatura é adicionada como follow-up no chamado;
* -> As informações inseridas no follow-up são:

> * ---> Data e horário da assinatura;
> * ---> Localização (latitude e longitude);
> * ---> Link para visualização pelo Google Maps;
> * ---> Sistema operacional do smartphone;
> * ---> Navegador utilizado para assinatura;
> * ---> IP do cliente.


***

This plugin aims to provide support for the customer's electronic signature, through mobile devices, in cases of local assistance. This way, for each face-to-face service provided to your customer, you will be able to collect his signature, validating the information entered in the call, eliminating paper and demonstrating the technological evolution of your technical support.

The plugin works simply and objectively:

* -> It is compatible with GLPI 10
* -> Generates a QRCODE from the open technical call;
* -> The reading is done by the client's smartphone;
* -> Authentication is transparent and secure, as it uses GLPI API tokens;
* -> The customer signs on the smartphone screen and when confirming the process, the signature is added as a follow-up in the call;
* -> The information entered in the follow-up is:

> * ---> Date and time of signature;
> * ---> Location (latitude and longitude);
> * ---> Link to view on Google Maps;
> * ---> Smartphone operating system;
> * ---> Browser used for signature;
> * ---> Client IP.