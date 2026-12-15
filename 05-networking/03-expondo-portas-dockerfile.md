## 11. Expondo Portas com `Dockerfile` (`EXPOSE` vs. `-P` e `-p`)

### 1. O Papel da Instrução `EXPOSE`
Dentro do `Dockerfile`, a instrução `EXPOSE` informa quais portas e protocolos o processo dentro do contêiner utilizará em tempo de execução.

* **Sintaxe:** `EXPOSE <porta>[/<protocolo>]` (ex: `EXPOSE 5000` ou `EXPOSE 8000/tcp` ou `EXPOSE 161/udp`).
* **Protocolo Padrão:** Se omitido, o Docker assume **TCP** automaticamente. É possível declarar múltiplas linhas `EXPOSE` no mesmo `Dockerfile`.
* **Comportamento Real:** O `EXPOSE` atua primariamente como **documentação** e metadado da imagem. **Ele NÃO publica a porta no host por conta própria.** Se você rodar o contêiner apenas com `docker run <imagem>`, a porta aparecerá como `5000/tcp` (sem redirecionamento `->`) e ficará inacessível pelo navegador do host.

### 2. Comparativo: `EXPOSE` vs. `-p` vs. `-P`

| Mecanismo | Onde é definido | O que faz na prática? | Quando usar? |
| :--- | :--- | :--- | :--- |
| **`EXPOSE 5000`** | No `Dockerfile` | Documenta a porta interna da aplicação e prepara metadados para `-P`. | Sempre, como boa prática de documentação em qualquer `Dockerfile`. |
| **`-p 8080:5000`** *(minúsculo)* | No `docker run` | Mapeia manualmente uma porta fixa do host (`8080`) para a porta do contêiner (`5000`). | **Produção e desenvolvimento previsível** (ex: `Supermarket Stock API`). |
| **`-P`** *(maiúsculo)* | No `docker run` | Publica **todas** as portas declaradas com `EXPOSE`, sorteando portas efêmeras (altas/não-privilegiadas) no host. | Testes automatizados ou ambientes efêmeros onde várias instâncias sobem sem conflito. |

### 3. Como Descobrir Portas Mapeadas Automaticamente (`-P`)
Quando subimos um contêiner com `-P` (ex: `docker run -d -P supermarket-api:v1`), o Docker atribui uma porta aleatória alta (como `32768` ou `55001`). 
Podemos descobri-la de três formas:

1. **Visão Rápida (`docker ps -a`):**
   Na coluna `PORTS`, veremos o redirecionamento dinâmico:
   `0.0.0.0:55001->5000/tcp, :::55001->5000/tcp`
2. **Direto na Porta Específica (`docker port`):**
   ```bash
   docker port stock_app 5000
   # Saída: 0.0.0.0:55001
   ```
3. Inspeção Profunda / Troubleshooting (docker inspect):
Retorna toda a configuração de rede do contêiner em formato JSON, incluindo o objeto NetworkSettings.Ports:
```
docker inspect stock_app
# Ou filtrando apenas o bloco de portas:
docker inspect --format='{{json .NetworkSettings.Ports}}' stock_app
```
