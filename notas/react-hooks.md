# React Hooks

Hooks permitem usar estado e efeitos em componentes de função.

- `useState` guarda um valor e devolve um atualizador; nunca altere o estado diretamente.
- `useEffect` sincroniza com algo externo (rede, título, assinatura) e pode retornar uma limpeza.
- Declare sempre todas as dependências do efeito; se uma muda, o efeito roda de novo.
- `useMemo` memoriza um cálculo caro; `useCallback` memoriza a identidade de uma função.
- Não otimize por reflexo: primeiro meça onde está a lentidão.
- Hooks só no topo do componente, nunca dentro de `if`, laços ou funções aninhadas.
- Um hook personalizado (`useBusca`, `useLocalStorage`) reaproveita lógica com estado.
- Para estado compartilhado simples, contexto basta; para muito estado, considere uma biblioteca.

Regra prática: derive valores durante a renderização em vez de guardá-los em estado.
