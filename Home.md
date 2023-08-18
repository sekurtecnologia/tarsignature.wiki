![GLPI](https://www.google.com/url?sa=i&url=https%3A%2F%2Fglpi-project.org%2Fpt-br%2F&psig=AOvVaw2TlT0XPo1PXJuA7J4HWF1Y&ust=1692464775133000&source=images&cd=vfe&opi=89978449&ved=0CBEQjhxqFwoTCNDPw_PY5oADFQAAAAAdAAAAABAE)
# Compatível com GLPI 10
# Assinatura eletrônica para chamados
Este plugin tem por objetivo fornecer suporte à assinatura eletrônica do cliente, por meio de dispositivos móveis, nos casos de atendimentos locais. Desta forma para cada atendimento realizado de forma presencial no seu cliente, você poderá coletar a assinatura dele validando sa informações inseridas no chamado, dispensando papel e demonstrando evolução tecnológica do seu suporte técnico.

O plugin funciona de forma simples e objetiva:

-> Gera um QRCODE a partir do chamado técnico aberto;
-> A leitura é feita pelo smartphone do cliente;
-> A autenticação é transparente e segura, pois utiliza os tokens da API do GLPI;
-> O cliente assina na tela do próprio smartphone e ao confirmar o processo a assinatura é adicionada como follow-up no chamado;
-> As informações inseridas no follow-up são:
---> Data e horário da assinatura;
---> Localização (latitude e longitude);
---> Link para visualização pelo Google Maps;
---> Sistema operacional do smartphone;
---> Navegador utilizado para assinatura;
---> IP do cliente.