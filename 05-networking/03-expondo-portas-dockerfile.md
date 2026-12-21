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

**Para não confundir EXPOSE (no Dockerfile) com -p / -P (no docker run), pense na diferença entre documentação e abertura real de passagem:**

- EXPOSE 5000 (no Dockerfile): É como colocar uma placa na porta da sala dizendo "Esta sala atende pelo ramal 5000".
Ela não abre a porta para a rua sozinha! Serve apenas como um contrato/documentação entre quem criou a imagem (Dev) e quem vai rodar o contêiner (Ops), além de servir de referência caso alguém use a flag -P.

- docker run sem -p nem -P: Se você olhar o docker ps, vai ver 5000/tcp na coluna PORTS (sem a setinha ->). Isso significa que a porta está exposta apenas internamente (outros contêineres na mesma rede Docker até enxergam, mas o seu navegador no Ubuntu não consegue acessar).

- docker run -P (P maiúsculo — Publish All): O Docker lê todas as linhas EXPOSE do Dockerfile e sorteia automaticamente portas altas livres no Ubuntu (ex: 0.0.0.0:32768->5000/tcp ou 55001->8000/tcp). É ótimo para testes rápidos sem se preocupar em escolher portas livres, mas ruim para produção porque a porta muda a cada reinício.

- docker run -p 8080:5000 (p minúsculo — Publish): Você trava manualmente qual porta do Ubuntu (8080) vai apontar para qual porta do contêiner (5000). É o padrão usado em produção e no nosso laboratório Supermarket Stock API.

---
## Mapeando uma porta do contêiner

Depois de avançar em um projeto com contêineres, sua gerente pede que você torne uma imagem de contêiner 
acessível a partir de um sistema host específico. Ela quer que você consulte a pessoa de TI do departamento de 
marketing para descobrir qual porta precisa estar disponível para o aplicativo deles.



Instruções


Use o comando apropriado para disponibilizar a porta 7000 da instância do contêiner na porta 9898 do host, usando a imagem de contêiner nginx:1.27-alpine. Lembre-se de incluir a opção -d para voltar ao prompt de comando. 

```
docker run -d -p 9898:7000 nginx:1.27-alpine
```

**Entendendo cada parte do comando:**

- Cria e inicia um novo contêiner.

docker run

-d (detached): Roda o contêiner em segundo plano e devolve o prompt do terminal imediatamente.

-p 9898:7000: Publica a porta seguindo a ordem <PORTA_DO_HOST>:<PORTA_DO_CONTÊINER> — ou seja, quem acessar a porta 9898 do host será redirecionado para a porta 7000 interna do contêiner.

nginx:1.27-alpine: A imagem de contêiner especificada para subir o serviço.

Como verificar se funcionou:
Execute docker ps no terminal. Na coluna PORTS, você deve ver o mapeamento:
```
0.0.0.0:9898->7000/tcp, :::9898->7000/tcp
```

**Mapeamento efemero**

Depois de configurar algumas instâncias de contêiner com mapeamentos de porta específicos,
a pessoa de QA do seu time quer saber como mapear automaticamente uma porta efêmera para um contêiner durante os testes.
Ela quer garantir que várias instâncias de contêiner possam ser mapeadas sem precisar modificar o comando do Docker que está sendo usado.

Instruções

Atualize o Dockerfile para expor a porta 8000, substituindo os caracteres ____.

Reconstrua a imagem com a tag qaserver.

Execute o comando docker adequado para mapear automaticamente o contêiner para uma porta efêmera. Você também pode usar a flag -d para desacoplar o Docker do terminal.

Use o comando docker ps para verificar as portas em uso.

```
FROM python:3.12-alpine3.19

ENTRYPOINT ["python"]



# Modify to allow automatic port mapping

____

CMD ["-mhttp.server"] 

```` 
