# Fundamentos de Redes e Redes em Docker

Guia de estudos conectando conceitos clássicos de arquitetura de redes à prática de
isolamento e comunicação entre containers Docker.

---

## 1. O que é Networking (Redes de Computadores)?

Uma rede de computadores é formada por sistemas que se comunicam por meio de métodos e regras definidas (protocolos) para compartilhar informações e recursos.

A estrutura de uma rede é dividida em **camadas (ou níveis)**, e o conjunto integrado desses componentes é chamado de **Pilha de Rede (*Network Stack*)**.

### 🔌 Redes Físicas vs. Redes Lógicas

* **Redes Físicas (Meio de Transmissão):** É a infraestrutura tangível por onde os sinais trafegam.
  * *Exemplos:* Cabos Ethernet (par trançado, fibra óptica) e ondas de rádio (Wi-Fi).
* **Redes Lógicas (Protocolos e Endereçamento):** São as regras de software que permitem que os sistemas se encontrem, conversem e entendam os dados enviados, independentemente do cabo ou Wi-Fi usado.
  * *Exemplos de Transporte/Rede:* **TCP/IP** (define endereços IP e garante a entrega dos pacotes).
  * *Exemplos de Aplicação:* **HTTP/HTTPS** (comunicação web e APIs REST) e **SMTP** (envio de e-mails).

---

## 2. Como isso funciona na prática com Docker?

Quando subimos um container, o Docker cria uma **rede virtual (lógica)** dentro do Linux para isolar 
e conectar as aplicações:

| Camada / Conceito | Equivalente no nosso Laboratório (`Supermarket Stock API`) |
| :--- | :--- |
| **Rede Física** | Interface de rede do Host Ubuntu (VirtualBox). |
| **Rede Lógica (IP)** | Rede virtual `bridge` padrão do Docker (ex: faixa `172.17.0.0/16`). |
| **Portas (TCP)** | Mapeamento `-p 8080:5000` (liga a porta `8080` do Ubuntu à porta `5000` do container). |
| **Aplicação (HTTP)** | API Python/Flask recebendo requisições `GET /products` e `POST /products`. |

---

---

## 3. Termos Essenciais de Redes (*Networking Terms*)

Para dominar como os containers se comunicam e se isolam, é fundamental conhecer o vocabulário 
base de redes e como ele se traduz no ambiente Docker:

| Termo | Significado Clássico | Analogia Simples | Como aparece no Docker / Linux |
| :--- | :--- | :--- | :--- |
| **Host** | Qualquer computador, servidor ou dispositivo conectado a uma rede. | Uma casa ou prédio no mapa. | Sua máquina **Ubuntu** (ou cada container, que funciona como um mini-host isolado). |
| **Rede (*Network*)** | Um grupo de *hosts* interconectados que podem trocar dados entre si. | As ruas que conectam as casas de um bairro. | A rede virtual padrão `bridge` criada pelo Docker para conectar containers. |
| **Interface** | O ponto de conexão entre um *host* e uma rede (pode ser física ou virtual/software). | O portão de entrada ou a porta da casa. | Placas físicas (`eth0`, `wlan0`) ou virtuais criadas pelo Docker (`docker0`, `veth...`). |
| **LAN** (*Local Area Network*) | Rede local que conecta computadores em um mesmo espaço físico (casa, escritório, loja). | Um condomínio fechado onde todos os vizinhos se falam localmente. | A rede local do seu computador Ubuntu + VirtualBox. |
| **VLAN** (*Virtual LAN*) | Uma rede local segmentada via software, isolando grupos de *hosts* mesmo usando a mesma estrutura física. | Dividir um prédio em andares com acesso restrito por crachá. | Redes customizadas do Docker (`docker network create`), que isolam containers de projetos diferentes. |


<p align="center">
  <img
    src="https://github.com/user-attachments/assets/42e2ebe6-6b9c-4e15-a901-8782e171b9e3"
    alt="Imagem"
    width="500"
  />
</p>

### 🔍 Observação Importante: Interfaces Virtuais no Docker
Diferente de um cabo Ethernet que você toca com a mão, no Docker quase tudo acontece via **software**:
* Quando você executa `ip a` no terminal do Ubuntu, verá uma interface chamada **`docker0`**. Ela é uma placa de rede **100% virtual** criada pelo Docker para servir de ponte entre o seu Ubuntu (Host) e o container `stock_app`.
* Cada container que sobe ganha sua própria interface virtual interna (geralmente `eth0`), conectada à rede do Docker como se houvesse um cabo virtual ligado entre eles.

> Dica prática para testar no seu terminal agora:
Se quiser ver isso acontecendo na prática no seu Ubuntu, rode:
```Bash
ip a | grep docker0
```

A gente  verá a interface virtual do Docker ativa e o endereço IP interno dela

---

## 4. Internet Protocol (IPv4 vs. IPv6)

O **IP (*Internet Protocol*)** é o protocolo responsável por identificar dispositivos na rede e rotear pacotes de dados entre diferentes redes.

| Versão | Formato / Capacidade | Situação Atual |
| :--- | :--- | :--- |
| **IPv4** | Números de 32 bits (ex: `172.17.0.2`). Suporta ~4,2 bilhões de endereços. | Amplamente usado em redes internas e no Docker, mas com endereços públicos esgotados. |
| **IPv6** | Hexadecimal de 128 bits (ex: `fe80::42:acff...`). Capacidade praticamente ilimitada. | Criado para resolver o esgotamento do IPv4; em constante implantação. |

---

## 5. Protocolos de Transporte: TCP vs. UDP

Para que os dados viajem sobre uma rede IP, utilizamos dois protocolos principais de transporte:

* **TCP (*Transmission Control Protocol*):** Orientado à conexão e **confiável**. Verifica se todos os pacotes chegaram ao destino, na ordem correta, e reenvia caso algo se perca.
  * *Onde usamos:* APIs REST (Flask), bancos de dados (Oracle), navegação web, transferências de arquivos.
* **UDP (*User Datagram Protocol*):** Sem conexão e **ultrarrápido**, mas não garante entrega nem ordem dos pacotes. Ideal quando velocidade importa mais que perfeição.
  * *Onde usamos:* Streaming de vídeo/áudio, jogos online, consultas DNS e monitoramento de rede.

## 6. Portas (*Ports*) e Segurança

Enquanto o **IP** identifica o computador (*host*), a **Porta** identifica qual **serviço ou aplicação** específica dentro daquele computador deve receber os dados.

* **Intervalo total:** `0` a `65535`.
* **Portas Privilegiadas (`0` a `1023`):** Reservadas ao sistema operacional e exigem usuário administrador (`root`) para serem abertas.
* **Portas Efêmeras / Não-Privilegiadas (`1024` a `65535`):** Podem ser abertas por usuários comuns sem `root`.
  * *Conexão com o Laboratório:* No projeto `Supermarket Stock API`, usamos as portas `5000` (contêiner) e `8080` (Ubuntu). Por estarem acima de `1024`, conseguimos rodar o contêiner com o usuário sem privilégios **`totvs_user`**, seguindo boas práticas de segurança DevOps.
* **Conceito de *Listening* ("Ouvir"):** Quando uma aplicação inicia (como o comando `app.run(port=5000)` no Python), ela fica aguardando conexões ativamente naquela porta.

---

## 7. Protocolos de Aplicação e Portas Padrão

Na camada de aplicação, serviços conhecidos utilizam portas padrão definidas:

| Protocolo | Função | Transporte | Porta Padrão |
| :--- | :--- | :--- | :--- |
| **HTTP** | Comunicação Web e APIs (texto plano). | TCP | `80` |
| **HTTPS** | Comunicação Web segura (criptografada). | TCP | `443` |
| **SMTP** | Envio e transferência de e-mails. | TCP | `25` |
| **SNMP** | Monitoramento e gerenciamento de dispositivos de rede. | UDP | `161` |

---

## 8. Docker e Redes (*Port Mapping*)

Por padrão, os contêineres Docker nascem isolados da rede externa.
Para que um usuário ou sistema externo acesse uma aplicação dentro do contêiner, fazemos o **mapeamento (publicação) de portas** com a flag `-p`:

```bash
docker run -d --name stock_app -p 8080:5000 supermarket-api:v1
```

- 8080 (Host Ubuntu): Porta aberta na máquina física/VM.

- 5000 (Contêiner): Porta onde o Flask está escutando internamente.

O Docker atua como um tradutor: o tráfego que chega em localhost:8080 é encaminhado para a porta 5000 do contêiner.

## 9. Inspecionando IPs e Testando Conectividade no Docker

Cada contêiner recebe seu próprio endereço IP interno em uma interface de rede virtual.

Comandos Úteis no Terminal Linux / Docker

- Ver interfaces de rede e IPs (comando moderno):
```Bash
ip addr show
# Ou filtrado para a interface virtual do Docker:
ip addr show docker0
```

- Ver interfaces (comando legado — requer pacote net-tools):
```
ifconfig
```

- Descobrir o IP interno de um contêiner específico:
```
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' stock_app
```

- Testar conectividade entre hosts/contêineres (ping):
```
# Envia exatamente 4 pacotes ICMP (-c 4) para testar resposta:
ping -c 4 172.17.0.2
```
