# malvo-api-docs

Documentação pública da API Malvo em Markdown, indexada pelo [Context7](https://context7.com).

A documentação completa, com guias e referência interativa, fica em https://docs.malvo.io.

## Conteúdo

- `docs/overview.md`: base URL, autenticação, paginação, erros (inclusive os `402` de cobrança), rate limit e webhooks.
- `docs/quickstart.md`: primeira integração, do `POST /auth` à leitura dos dados.
- `docs/sdks.md`: SDKs publicados (Node, React, React Native, Flutter).
- `docs/webhooks.md`: assinatura `Malvo-Signature`, eventos e reentregas.
- `docs/contadores.md`: resumo da API do Contadores para escritórios contábeis (leitura e escrita), com links para o guia completo.
- `docs/en/*.md`: os mesmos guias em inglês. É a pasta que o Context7 indexa, porque ele só indexa documentação em inglês e pula as páginas em outro idioma. Ao mudar um guia em `docs/`, mude também o par em `docs/en/`.
- `docs/endpoints/<grupo>.md`: referência de cada endpoint, com requisição `curl` e resposta JSON. Gerado a partir de `openapi/`; não edite à mão.
- `docs/en/endpoints/<grupo>.md`: a mesma referência em inglês, para o Context7. Gerada das mesmas specs com as traduções de `scripts/reference_en.json`; ao mudar um texto das specs, atualize a tradução ali.
- `openapi/*.json`: specs OpenAPI públicas da API.
- `context7.json`: configuração do Context7.

## Regerar a referência

Requer Python 3, sem dependências.

```bash
python3 scripts/generate_reference.py          # regrava docs/endpoints/ e docs/en/endpoints/
python3 scripts/generate_reference.py --check  # falha se docs/endpoints/ ou docs/en/endpoints/ estiver desatualizado ou faltar tradução
```

Os dois comandos também falham se algum exemplo JSON (requisição ou resposta) violar o schema da operação: campos obrigatórios, tipos, enums, `const`, limites numéricos e `oneOf`/`anyOf`/`allOf`/`not`, com resolução dos `$ref` locais.

## Testes

```bash
python3 -m unittest discover -s tests
```
