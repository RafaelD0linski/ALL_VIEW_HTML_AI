# Constituição do projeto: Migração CA Gateway → Axway

> Arquivo de contexto para qualquer assistente de IA (Kiro, Cursor, Claude Code, Copilot, Codex…).
> Leia este arquivo inteiro antes de analisar ou alterar código neste repositório.
> Itens marcados **[A CONFIRMAR]** ainda não foram validados com o cliente: não decida sozinho sobre eles, pergunte.

---

## 1. Objetivo

A Bradesco Seguros vai desativar o **CA Gateway**. Toda chamada de API que hoje passa por ele deve sair dele e seguir **um de dois caminhos**:

- **Chamada direta** entre aplicações, ou
- **Passagem pelo Axway** (o novo gateway).

O objetivo é **trocar a forma de chamada**, não reescrever a aplicação. Nenhuma funcionalidade nova entra neste projeto.

## 2. Fora do escopo (NÃO ALTERAR)

- Qualquer chamada que passe pelo **DataPower**. Continua como está.
- Chamadas para o **CA Gateway do Bradesco Banco**. A migração é do banco; eles avisarão quando a URL mudar.
- Regras de negócio, refatorações, atualização de bibliotecas, formatação de código não relacionada.
- Criar mecanismo de autenticação novo para chamadas diretas (ver seção 7: apenas **registrar**, não implementar).

## 3. Glossário

| Termo | Significado |
|---|---|
| CA Gateway (também: CI/CIA/Sec Gateway, "Seagate") | Gateway que está sendo desativado |
| Axway | Gateway novo |
| DataPower | Outro gateway, fora do escopo |
| ROSA | OpenShift na AWS, onde as aplicações já rodam |
| Namespace | Agrupamento de aplicações. As BSAD5 `sise-srv` e `sise-bff` estão no mesmo namespace |
| BSAD3 / BSAD5 | Gerações das aplicações. BSAD3 (mais antigas) e BSAD5 ficam em namespaces diferentes |
| FED | Front-end. A comunicação FED → BFF é externa |
| `apps TI` | URL direta da aplicação em desenvolvimento (DSV) |
| `apps HML` | URL direta em homologação. **Não funciona mais sem gateway** |
| `api1.dsv.bradseg…` / `api1.hml…` | URLs do Axway em DSV / HML |
| `KeyId` | Header de credencial exigido pelo Axway (uma por aplicação consumidora) |
| Consumidor | Aplicação que **chama** a API |
| Provedor | Aplicação que **expõe** a API |

## 4. A regra de decisão (a mais importante)

Para **cada chamada** que hoje passa pelo CA Gateway, pergunte: **consumidor e provedor estão no mesmo namespace?**

Regras confirmadas pela arquitetura:

| Consumidor → Provedor | Mesmo namespace? | Caminho |
|---|---|---|
| BSAD5 `sise-srv` ↔ BSAD5 `sise-srv` | Sim | **CHAMADA DIRETA** |
| BSAD5 `sise-bff` ↔ BSAD5 `sise-srv` (em qualquer sentido) | Sim | **CHAMADA DIRETA** |
| BSAD3 ↔ BSAD5 (em qualquer sentido) | Não | **AXWAY** |
| FED (front-end) → BFF | Não (comunicação externa) | **AXWAY** |
| Pega, parceiros, banco ou qualquer sistema fora do BSAD5 `sise-srv`/`sise-bff` | Não | **AXWAY** |

Exemplos de aplicações BSAD3 no escopo: `SISE-ComunicadoSinistro` e `SISE-CotacaoPrest` (já expostas no Axway). Toda aplicação BSAD5 que chama uma delas passa a chamar pelo Axway.

Se não for possível identificar se uma aplicação é BSAD3 ou BSAD5, **sinalize** no relatório e pergunte.

Atenção: se **um** consumidor de fora do namespace chama a API, ela **precisa** ir para o Axway, mesmo que os outros consumidores sejam internos. Nunca deixe um consumidor sem caminho.

## 5. Caminho A: chamada direta

1. Substituir a URL do CA Gateway pela URL direta da aplicação (`apps TI` em DSV).
2. Remover a geração de token usada só para passar pelo CA Gateway (chamada ao endpoint de token + header `Authorization: Bearer`).
3. **Manter o método HTTP.** GET continua GET, mesmo com parâmetros na URL.
4. Não publicar Swagger no Axway.
5. Registrar se o endpoint provedor fica **sem nenhuma autenticação** depois da mudança (ver seção 7).

## 6. Caminho B: via Axway

1. Substituir a URL do CA Gateway pela URL do Axway (`api1.dsv.bradseg…` / `api1.hml…`).
2. Remover a chamada ao endpoint de token e o header `Authorization: Bearer`.
3. Adicionar o header **`KeyId`** com a credencial da aplicação consumidora.
   - A credencial é gerada pelo Jackson (arquitetura). **Nunca** coloque o valor no código: leia de configuração/variável de ambiente/secret, seguindo o padrão já usado no projeto.
   - Sem `KeyId`, o Axway responde **401**.
4. **GET com parâmetros na URL (query string ou path variável de filtro) vira POST com os parâmetros no body.**
   - Alterar **os dois lados**: o consumidor passa a enviar POST com body; o provedor passa a aceitar POST com body.
   - GET sem parâmetros não precisa mudar.
   - Só se aplica a APIs **expostas no Axway**.
5. Publicar/atualizar o **Swagger (OpenAPI)** da API no Axway, refletindo o método e o body novos.

## 7. Segurança das chamadas diretas

Muitas APIs `sise-srv` não têm autenticação própria; dependiam do gateway.
Neste projeto **não implementamos** autenticação nova. Apenas **registramos** no relatório:

- endpoint provedor;
- se tinha autenticação antes (via gateway) e se terá depois;
- observação para o time levar ao cliente.

## 8. Regras para o assistente de IA

- **Analise antes de alterar.** Sempre gere o relatório de análise primeiro e espere aprovação humana.
- **Uma aplicação por vez**, e dentro dela **um caminho por vez** (direta ou Axway).
- **Alterações mínimas.** Não reformate arquivos, não renomeie, não "aproveite para melhorar".
- **Não invente** URLs, nomes de namespace, valores de `KeyId` ou consumidores. Se não encontrou no código ou na documentação, escreva "não encontrado" e pergunte.
- **Nunca** coloque credenciais, tokens ou senhas em código, testes, logs ou commits.
- Sempre que a decisão depender de um item **[A CONFIRMAR]**, diga isso explicitamente.
- Ao terminar, liste os arquivos alterados e o que falta testar.
- Responda em português.

## 9. Testes e desligamento

1. Testar em DSV e em HML, **de ponta a ponta, por fluxo de negócio** (ex.: todo o fluxo de emissão do seguro viagem), não só o endpoint isolado.
2. Implantar em produção.
3. Antes de desligar, verificar no **Dynatrace** se ainda chegam chamadas ao endpoint no CA Gateway.
4. Pedir a desativação do endpoint no CA Gateway (DSV e HML primeiro, depois produção).
5. Se algum consumidor não mapeado quebrar: reativar, mapear, corrigir e repetir.

## 10. Prioridade

Começar pelas aplicações **menores e mais conhecidas**, com entregas parciais rápidas. Agrupar aplicações do mesmo fluxo/grupo no Bitbucket para testar juntas.

## 11. Fontes de verdade

- Pasta **“Migração Axway”** (Sistransferência): planilha de consumidores, escopo macro e a pasta **MA** (modelagem de arquitetura, PDFs com quem chama quem).
- **Dynatrace** de produção: quem realmente chama cada endpoint.
- **Jackson** (arquitetura): namespaces, credenciais `KeyId`, dúvidas de exposição.
- Collection do Postman de exemplo (Gera PAC) com uso do `KeyId`.
