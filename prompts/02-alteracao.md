# Prompt 2: Alteração (depois de aprovar a análise)

Use um prompt por caminho. Escolha o bloco A ou B e copie a partir da linha.

---

## Bloco A: chamadas diretas

Leia o `AGENTS.md` e siga as regras dele.

Com base no relatório de análise aprovado, aplique o **Caminho A (chamada direta)** somente nestas chamadas:

<COLE AQUI as linhas aprovadas da tabela "Chamadas que esta aplicação FAZ">

Para cada uma:
1. Troque a URL do CA Gateway pela URL direta da aplicação provedora. Coloque a URL em configuração por ambiente, seguindo o padrão do projeto. URL de DSV: `<URL apps TI>`.
2. Remova a geração de token e o header `Authorization: Bearer` usados só para o CA Gateway. Se o código de token ficar sem uso, remova-o também.
3. **Não mude o método HTTP.**
4. Não altere nada além disso.

Ao final, liste: arquivos alterados, o que foi removido, e o que preciso testar.

---

## Bloco B: via Axway

Leia o `AGENTS.md` e siga as regras dele.

Com base no relatório de análise aprovado, aplique o **Caminho B (Axway)** somente nestas chamadas/endpoints:

<COLE AQUI as linhas aprovadas>

Lado **consumidor** (esta aplicação chama):
1. Troque a URL do CA Gateway pela URL do Axway em configuração por ambiente: DSV `<api1.dsv...>`, HML `<api1.hml...>`.
2. Remova a geração de token e o header `Authorization: Bearer`.
3. Adicione o header `KeyId`, lendo o valor de configuração/secret (nome da propriedade: `<NOME-DA-PROPRIEDADE>`). **Nunca** escreva o valor no código.
4. Se o endpoint chamado era GET com parâmetros na URL, passe a enviar **POST** com os parâmetros no **body** (JSON), com os mesmos nomes de campo.

Lado **provedor** (esta aplicação expõe), só para os endpoints listados:
5. GET com parâmetros na URL vira **POST** recebendo um objeto no body com os mesmos campos. Mantenha validações e regras de negócio iguais.
6. Atualize o Swagger/OpenAPI com o método e o body novos.

Não altere nada além disso. Ao final, liste: arquivos alterados, contratos que mudaram (método/body), consumidores que precisam ser avisados e o que preciso testar.
