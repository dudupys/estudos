# Testes

Teste bom protege comportamento, não detalhe de implementação.

- Unitário: uma função ou componente isolado, rápido e sem rede.
- Integração: peças juntas, como rota + banco de teste.
- Ponta a ponta: o fluxo do usuário no navegador, poucos e valiosos.
- Estruture em preparar, agir e verificar (arrange, act, assert).
- Nome do teste diz o cenário e o resultado esperado.
- Teste o caso feliz, o erro e a borda (vazio, limite, duplicado).
- Mocks só nas fronteiras (rede, relógio); mock demais esconde defeito.
- Um teste que falha às vezes (flaky) deve ser corrigido ou removido.

Regra prática: corrija um bug escrevendo primeiro o teste que o reproduz.
