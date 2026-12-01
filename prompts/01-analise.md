# Prompt 1: Análise da aplicação (não altera nada)

Use este prompt na raiz do repositório da aplicação. Copie a partir da linha abaixo.

---

Leia o arquivo `AGENTS.md` (constituição do projeto de migração CA Gateway → Axway) e siga as regras dele.

Esta é a aplicação **<NOME-DA-APLICACAO>**, do namespace **<NAMESPACE>**.

**Não altere nenhum arquivo.** Faça só a análise e me devolva um relatório em Markdown com as seções abaixo.

### 1. Chamadas que esta aplicação FAZ (ela como consumidora)
Procure no código e nas configurações (properties, yaml, env, clients HTTP, Feign, RestTemplate, WebClient, constantes):
- URLs que apontam para o CA Gateway;
- chamadas a endpoint de geração de token e uso de `Authorization: Bearer`;
- URLs do DataPower (apenas liste; estão fora do escopo).

Para cada chamada, uma linha de tabela:

| Arquivo:linha | Método | URL/endpoint chamado | Aplicação provedora | Namespace provedor | Usa token? | Caminho sugerido (direta/Axway/fora de escopo) | Depende de [A CONFIRMAR]? |

### 2. Endpoints que esta aplicação EXPÕE (ela como provedora)
Liste todos os endpoints (controllers/rotas):

| Arquivo:linha | Método | Rota | Tem parâmetros na URL? | Tem autenticação própria? | Consumidores conhecidos |

Para "Consumidores conhecidos", use só o que estiver no código, na documentação do repositório ou no que eu informar abaixo. Se não souber, escreva "não encontrado".

### 3. Impacto previsto
- Endpoints que, se forem para o Axway, terão de mudar de **GET para POST** (GET com parâmetros na URL).
- Lugares onde o header `KeyId` terá de entrar.
- Onde está o Swagger/OpenAPI (ou se não existe).
- Endpoints que ficarão **sem autenticação** se a chamada virar direta.

### 4. Dúvidas e riscos
Tudo o que você não conseguiu determinar, e toda decisão que depende de item [A CONFIRMAR].

Consumidores que eu já conheço (pode estar vazio):
<COLE AQUI: planilha de consumidores, resultado do Dynatrace, PDFs de arquitetura>
