# Banco de dados

Modelar bem os dados evita retrabalho em todas as camadas acima.

- Cada tabela representa uma entidade; cada linha, um registro com chave primária.
- Chaves estrangeiras ligam tabelas e o banco garante a integridade.
- Normalize para não repetir o mesmo fato em vários lugares.
- Índice acelera leitura em coluna filtrada, mas pesa na escrita.
- Transação agrupa operações que só fazem sentido juntas: tudo ou nada.
- Migrações versionam mudanças de esquema junto com o código.
- Nunca monte SQL concatenando entrada do usuário; use parâmetros.
- `EXPLAIN` mostra onde uma consulta lenta está gastando tempo.

Regra prática: restrição no banco (único, não nulo) vale mais que validação só no app.
