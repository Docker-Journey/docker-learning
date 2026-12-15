## 10. Mapeamento de Portas (*Port Mapping / Publishing*)

Como disponibilizar serviços de rede de dentro do Docker.

Imagine um prédio comercial (o seu Host Ubuntu) com um único endereço na rua (o IP do Host), onde funcionam várias empresas diferentes (os Contêineres):

- O Problema sem Contêiner: Se duas empresas tentarem atender na mesma recepção (ex: porta 80), dá conflito - apenas um programa pode ocupar a mesma combinação `IP:Porta`.

- A Solução com Contêineres: Como cada contêiner ganha o seu próprio IP interno isolado (ex: 172.17.0.2, 172.17.0.3), você pode subir 3 versões da sua API ou 3 servidores
Nginx diferentes, todos escutando na porta 5000 (ou 80) internamente sem conflito!

- O Mapeamento (-p / Publish): É a portaria do prédio. Você cria ramais externos livres no Ubuntu (8080, 8081, 8082) e instrui a portaria do Docker:

"Quem ligar no ramal 8080 do Ubuntu, transfira para a sala 5000 do stock_app."

"Quem ligar no ramal 8081 do Ubuntu, transfira para a sala 5000 do stock_app_v2."

- O que significa `0.0.0.0:8080->5000/tcp` no `docker ps`?

0.0.0.0:8080: O Ubuntu está aceitando conexões na porta 8080 vindas de qualquer placa de rede 
(seja via localhost, pelo IP da rede Wi-Fi/cabo da loja ou pela rede do VirtualBox).

- ->5000/tcp: O Docker redireciona esse tráfego diretamente para a porta 5000 interna do contêiner usando o protocolo TCP.

- :::8080->5000/tcp: Faz exatamente a mesma tradução para endereços IPv6.

