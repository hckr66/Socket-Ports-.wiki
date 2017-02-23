O programa em si trabalha com o Socket, tem a afinidade de checar a porta para saber se ela esta fechada ou não, caso esteja aberta ela está ativamente aceitando conexões TCP ou pacotes UDP nesta porta, no caso, você não estaria seguro, entre processos num protocolo de rede de computadores, esses processos são relacionados a TCP ou UDP, o Socket é definido com a combinação de:
*Endereço IP
IP é a identificação um dispositivo em uma rede Local ou Publica.
*Porta (TCP/UDP)
A Porta é um protocolo de transporte (TCP/UDP) 

*UDP
O protocolo UDP é voltado para a não conexão. 
Quando uma máquina X envia pacotes (Dados) para uma máquina Y, a transmissão é feita sem prevenir o destinatário (Máquina Y), e o destinatário recebe os dados sem avisar o transmissor (Máquina X).
O protocolo UDP não permite transmitir informações sobre o emissor. 
Portanto, o destinatário não conhece o emissor dos dados, exceto o seu IP. 
*TCP
O protocolo TCP é voltado para a conexão.
Quando a máquina X envia dados para a máquina Y, a máquina Y é notificada da chegada dos dados e confirma a boa recepção de dados, esse controle se em uma equação matemática, para verificar a integridade dos dados transmitidos. Assim, se os dados recebidos estiverem corrompidos, o TCP permite que os destinatários peçam ao emissor para reenviar os dados corrompidos.
