### 1. Para criar a nova rede Docker chamada test_network, execute o comando abaixo no terminal:

```Bash
docker network create test_network
```

Ele criará a rede usando o driver bridge por padrão e retornará o ID único dela.

Para já conferir se ela foi criada (que geralmente é a etapa 2/2!), basta listar as redes com:

```Bash
docker network ls
```
Você verá test_network aparecendo na lista!

### 2.Adicionando contêineres a uma rede

Agora que você criou uma nova rede com sucesso, 
quer configurar alguns contêineres para usá-la e verificar a conectividade entre eles. 
Já existe uma rede docker criada para você com o nome test_network.

***1. Conectar o contêiner em execução (alpine_prime) à rede test_network**
```Bash
docker network connect test_network alpine_prime
```
Esse comando conecta um contêiner que já está rodando a uma rede existente sem precisar reiniciá-lo.

**2. Criar um novo contêiner interativo na test_network e testar o ping**
```Bash
docker run -it --network test_network alpine:3.19.2 ping -c 3 alpine_prime
```
-it: abre o contêiner em modo interativo com terminal acoplado.

--network test_network: já sobe o novo contêiner conectado à mesma rede do alpine_prime.

alpine:3.19.2: imagem especificada.

ping -c 3 alpine_prime: envia 3 pacotes ICMP usando o DNS interno automático da rede bridge customizada (ele resolve o nome alpine_prime para o IP interno dele sem você precisar saber o número do IP) e finaliza logo em seguida.

Você deve ver as 3 respostas bem-sucedidas (3 packets transmitted, 3 packets received, 0% packet loss).
