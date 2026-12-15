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

### 1. A Regra de Exclusividade (`IP:Porta`)
Em qualquer sistema operacional, **apenas um único processo pode escutar em uma mesma combinação de `IP:Porta` ao mesmo tempo** (ex: `10.1.2.3:80`). Se tentarmos rodar duas instâncias da mesma aplicação diretamente no host usando a mesma porta, ocorrerá um erro de conflito (*Address already in use*).

### 2. Como os Contêineres Resolvem Isso?
Como cada contêiner Docker recebe seu próprio **endereço IP interno exclusivo** na rede virtual, podemos executar múltiplas cópias ou versões diferentes da mesma aplicação simultaneamente, todas escutando na mesma porta interna (ex: porta `5000` ou `80`), sem conflito entre elas.

### 3. Conectando o Mundo Externo com a Flag `-p`
Para acessar esses serviços a partir do host Ubuntu ou de outros computadores da rede sem precisar decorar o IP interno de cada contêiner, usamos o **Mapeamento de Portas** (também chamado de *Port Forwarding* ou publicação de porta) com a flag **`-p`** no comando `docker run`:

* **Sintaxe:** `-p <PORTA_DO_HOST>:<PORTA_DO_CONTÊINER>`

```bash
# Exemplo: Mapeando 3 instâncias isoladas para portas livres no Ubuntu
docker run -d --name stock_v1 -p 8080:5000 supermarket-api:v1
docker run -d --name stock_v2 -p 8081:5000 supermarket-api:v1
docker run -d --name stock_v3 -p 8082:5000 supermarket-api:v1
```
> É possível passar múltiplas flags -p no mesmo comando docker run caso o contêiner exponha mais de um serviço).

### 4. Interpretando a Coluna PORTS no docker ps
Ao listar os contêineres com `docker ps -a`, a coluna `PORTS` exibe a tradução ativa criada pelo Docker Engine:

```
0.0.0.0:8080->5000/tcp, :::8080->5000/tcp
```
| Trecho | Significado Técnico |
|---|---|
| `0.0.0.0:8080` | O host escuta na porta `8080` em todas as interfaces IPv4 disponíveis (localhost, LAN, Wi-Fi). |
| `->5000/tcp` | Encaminha o tráfego recebido para a porta `5000` do contêiner via protocolo TCP. |
| `:::8080->5000/tcp` | Realiza o mesmo redirecionamento de portas para conexões IPv6. |

---
## Mapeando uma porta - Docker

## Questão

Agora que você aprendeu sobre mapeamento de portas no Docker, 
seu gerente quer ver se você consegue simplificar os testes de contêiner para a sua equipe.

Como normalmente é preciso manter várias versões do aplicativo, hoje você precisa iniciá-las e encerrá-las individualmente.

Seu gerente pede que você utilize o contêiner `nginx` para os testes.

## Respostas

### 1. Criar o primeiro contêiner – Porta 61000

```bash
docker run -d -p 61000:80 nginx:1.27-alpine
```
2. Criar o segundo contêiner – Porta 61001

```
docker run -d -p 61001:80 nginx:1.27-alpine
```

3. Criar o terceiro contêiner - Porta 61002

```
docker run -d -p 61002:80 nginx:1.27-alpine
```

4. Verificar se os contêineres estão em execução
```
docker ps
```

Verificar as portas em escuta:
```
ss -lnt
```

Testar o acesso aos contêineres
```
curl http://localhost:61000
curl http://localhost:61001
curl http://localhost:61002
```

**Parâmetro e	Significado**
- docker run:	Cria e inicia um contêiner.
- -d	Executa o contêiner em segundo plano (detached).
- -p	Realiza o mapeamento de portas.
- 61000:80	Porta 61000 do host direcionada à porta 80 do contêiner.
- nginx:1.27-alpine	Imagem utilizada para criar o contêiner.

Resultado esperado
| Contêiner | Porta do host | Porta do contêiner |
|---|---|---|
| Nginx 1 | 61000 | 80 |
| Nginx 2 | 61001 | 80 |
| Nginx 3 | 61002 | 80 |

**Conclusão:** é possível executar três instâncias da mesma imagem Docker simultaneamente, utilizando portas diferentes no host para acessar cada contêiner.
