---

## 12. Redes Docker (`docker network`)

Além de expor portas individualmente, o Docker permite criar **redes virtuais gerenciadas por software** 
para controlar como os contêineres se comunicam entre si, com o host e com a internet.

### 1. Principais Drivers de Rede

| Driver | Comportamento / Isolamento | Caso de Uso Ideal |
| :--- | :--- | :--- |
| **`bridge`** *(Padrão)* | Isola os contêineres em uma rede virtual privada. Permite comunicação entre contêineres na mesma `bridge`, acesso à internet e portas mapeadas (`-p`). | Maioria das aplicações web/APIs (ex: `stock_app` conversando com um banco de dados na mesma rede). |
| **`host`** | Remove o isolamento de rede; o contêiner compartilha diretamente a pilha de rede e as portas do host Ubuntu. | Casos de altíssima performance de rede (exige cuidado redobrado com segurança e conflito de portas). |
| **`none`** | Isola completamente o contêiner (desativa interfaces de rede externas). | Testes de segurança, *sandboxes* e execução de imagens/aplicativos não confiáveis. |

### 2. Comandos Essenciais de Gerenciamento (`docker network`)

* **Listar todas as redes existentes no host:**
```bash
  docker network ls
```
Criar uma nova rede (usa o driver bridge por padrão):

```
docker network create mynetwork
# Ou especificando o driver explicitamente com -d:
docker network create -d bridge mynetwork

```
> Nota: Ao criar, o Docker retorna um ID longo; no docker network ls, ele aparece de forma abreviada — comportamento normal

Remover uma rede específica:
```
docker network rm mynetwork
```
## 3. Conectando Contêineres a uma Rede

Existem duas formas de adicionar um contêiner a uma rede Docker:

1. Na criação do contêiner (--network):

```Bash
docker run -d --name stock_app --network mynetwork supermarket-api:v1
```

2. Em um contêiner que já existe (docker network connect):

```Bash
docker network connect mynetwork ubuntu-B
(Você pode usar tanto o nome quanto o ID do contêiner).
```
## 4. Inspecionando Detalhes e IPs (docker network inspect)
Para visualizar a configuração completa de uma rede (driver, faixa de IP/sub-rede e 
quais contêineres estão conectados com seus respectivos IPs):

```Bash
docker network inspect mynetwork
```
## Arquitetura
Esse conteúdo fecha a arquitetura de rede: sair da rede bridge padrão (docker0)
e criar redes isoladas por projeto para que os contêineres conversem entre si com segurança.

Imagine a sua Supermarket Stock API (stock_app) precisando conversar com um banco de dados Oracle (oracle23ai) no mesmo servidor Ubuntu:

Os 3 Drivers Principais:

- bridge (Padrão e Recomendado): Cria uma "sala virtual" isolada. Os contêineres dentro da mesma rede bridge se enxergam e podem acessar a internet/portas publicadas, mas ficam isolados de contêineres em outras redes. (Dica de ouro de entrevista: em uma rede bridge customizada criada por você com docker network create, o Docker ativa um DNS interno automático, permitindo que o stock_app encontre o banco pelo nome oracle23ai em vez de decorar IPs!)

- host: Remove o isolamento de rede — o contêiner usa diretamente a placa de rede do Ubuntu. Mais rápido em casos específicos,
mas arriscado para segurança e sujeito a conflitos de porta.

none: Modo "caixa fechada sem fio" — isola 100% o contêiner da rede (sem IP, sem acesso externo). Excelente para rodar scripts ou imagens desconhecidas/não confiáveis em segurança.

<p align="center">
  <img src="https://github.com/user-attachments/assets/19f833e4-4188-407c-b6a8-3eb4ef770437" width="400" alt="Arquitetura de Redes Docker" />
</p>

Pense nesses 3 drivers de rede como 3 jeitos diferentes de conectar a sua casa (o contêiner) à rua (o servidor Ubuntu):

**1. bridge (O Padrão e Recomendado) — Condomínio Fechado**

É como colocar a API (stock_app) e o  banco (oracle23ai) dentro de um condomínio fechado chamado `supermarket_net`.

**Quem vê quem:** Os moradores do mesmo condomínio conversam entre si o tempo todo. 
Quem está de fora (outros projetos ou a internet) só entra se você abrir uma portaria (-p 8080:5000).

*O pulo do gato (DNS interno):* Em uma rede bridge que você criou com `docker network create`, os contêineres funcionam como se tivessem a agenda do condomínio. O `stock_app` não precisa saber o número do IP do banco — basta chamar pelo nome oracle23ai. Mesmo que o IP mude quando o contêiner reiniciar, o nome continua funcionando.

**2. host — Sem Muro, Direto na Rua**
Aqui não existe parede nem rede virtual separada. O contêiner usa diretamente a placa de rede do seu Ubuntu, como se o programa estivesse instalado direto no computador.

Vantagem: Não tem tradução de portas, então pode ser um pouquinho mais rápido em cenários muito específicos.

**Risco:** Como divide tudo com o Ubuntu, você perde o isolamento de segurança. 
E se dois contêineres tentarem usar a mesma porta (ex: 5000), vai dar erro de conflito.

**3. none — Quarto Trancado Sem Janela**
O contêiner fica 100% desconectado da rede. Sem IP, sem internet e sem conversar com nenhum outro contêiner.

Para que serve: Ideal para rodar scripts ou imagens desconhecidas/não confiáveis em segurança total, sem risco de vazar dados ou acessar a rede da empresa.

**Resumo rápido:**

- bridge customizada: Conversa segura por nome (é o que você vai usar no dia a dia).

- host: Divide a placa de rede do Ubuntu (sem isolamento).

- none: Zero rede (totalmente isolado).
