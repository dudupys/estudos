# CSS responsivo

Layout responsivo se adapta à largura da tela sem quebrar o conteúdo.

- Comece pelo celular (mobile-first) e amplie com `@media (min-width: ...)`.
- Use unidades relativas: `rem` para texto, `%` e `fr` para larguras.
- Flexbox alinha em uma direção; Grid organiza linhas e colunas ao mesmo tempo.
- `minmax()` e `auto-fit` criam grades que se reorganizam sozinhas.
- Imagens com `max-width: 100%` e `height: auto` nunca estouram o contêiner.
- Evite larguras fixas em pixels para caixas de conteúdo.
- Teste em larguras reais (360, 768, 1280) e com zoom de 200%.
- `clamp()` ajusta tamanho de fonte entre um mínimo e um máximo.

Regra prática: se precisa de rolagem horizontal, o layout ainda não está responsivo.
