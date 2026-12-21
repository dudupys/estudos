# TypeScript: tipos

Tipos descrevem o formato dos dados e pegam erros antes de rodar.

- `type` e `interface` modelam objetos; `interface` pode ser estendida e reaberta.
- Uniões (`string | number`) dizem que um valor pode ser um de vários tipos.
- Tipos literais (`"aberto" | "fechado"`) limitam os valores possíveis de um campo.
- `unknown` exige verificação antes do uso; evite `any`, que desliga a checagem.
- Genéricos (`Array<T>`, `Promise<T>`) reaproveitam código mantendo o tipo.
- `Partial<T>` torna tudo opcional; `Pick` e `Omit` recortam campos de um tipo.
- Estreitamento: testar com `typeof` ou `in` refina o tipo dentro do bloco.
- Deixe a inferência trabalhar; anote tipos nas fronteiras (props, APIs, retornos).

Regra prática: modele estados impossíveis fora do tipo, em vez de checá-los depois.
