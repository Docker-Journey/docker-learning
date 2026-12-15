# Fundamentos de Redes e Redes em Docker

Guia de estudos conectando conceitos clássicos de arquitetura de redes à prática de isolamento e comunicação entre containers Docker.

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

Quando subimos um container, o Docker cria uma **rede virtual (lógica)** dentro do Linux para isolar e conectar as aplicações:

| Camada / Conceito | Equivalente no nosso Laboratório (`Supermarket Stock API`) |
| :--- | :--- |
| **Rede Física** | Interface de rede do Host Ubuntu (VirtualBox). |
| **Rede Lógica (IP)** | Rede virtual `bridge` padrão do Docker (ex: faixa `172.17.0.0/16`). |
| **Portas (TCP)** | Mapeamento `-p 8080:5000` (liga a porta `8080` do Ubuntu à porta `5000` do container). |
| **Aplicação (HTTP)** | API Python/Flask recebendo requisições `GET /products` e `POST /products`. |

---

