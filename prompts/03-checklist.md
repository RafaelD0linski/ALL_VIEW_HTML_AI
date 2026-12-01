# Prompt 3: Checklist de revisão (antes do PR)

Copie a partir da linha abaixo.

---

Leia o `AGENTS.md`. Revise as alterações desta branch em relação à `<BRANCH-BASE>` (use `git diff`) e responda cada item com **OK**, **FALTA** ou **N/A**, citando arquivo e linha quando houver problema.

**Escopo**
- [ ] Só foram alteradas chamadas que passavam pelo CA Gateway.
- [ ] Nenhuma chamada do DataPower ou do CA Gateway do banco foi alterada.
- [ ] Nenhuma regra de negócio, refatoração ou formatação fora do escopo.

**Chamadas diretas**
- [ ] URL do CA Gateway trocada pela URL direta, em configuração por ambiente.
- [ ] Geração de token e `Authorization: Bearer` removidos (e código morto removido).
- [ ] Método HTTP mantido.

**Chamadas via Axway**
- [ ] URL do Axway em configuração por ambiente (DSV e HML).
- [ ] Bearer removido e header `KeyId` adicionado.
- [ ] Valor do `KeyId` vem de configuração/secret, **nunca** escrito no código, teste ou log.
- [ ] GET com parâmetros na URL virou POST com body, **no consumidor e no provedor**.
- [ ] Swagger/OpenAPI atualizado.

**Segurança e riscos**
- [ ] Endpoints que ficaram sem autenticação estão listados para o time.
- [ ] Decisões que dependem de item [A CONFIRMAR] estão sinalizadas.

**Testes**
- [ ] Testes existentes ajustados para o novo método/URL/header.
- [ ] Lista do que testar em DSV e HML, de ponta a ponta, pelo fluxo de negócio.
- [ ] Consumidores que precisam ser avisados da mudança de contrato.

No fim, um resumo de 3 linhas: pronto para PR ou não, e por quê.
