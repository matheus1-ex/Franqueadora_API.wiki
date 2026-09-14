Gerencia o catálogo central de itens comercializados na rede franqueada.

### Endpoints
| Método | Rota | Parâmetros | Descrição |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/produto` | `nome?`, `categoria?`, `busca?`, `status?` (Query) | Consulta dinâmica com filtros opcionais |
| `GET` | `/api/produto/{id}` | `id` (Route) | Busca produto específico por ID |
| `POST` | `/api/produto` | `[FromBody] List<ProdutoRequestDto>` | Cadastra um ou múltiplos produtos em lote |
| `PUT` | `/api/produto/{id}` | `id` (Route), `[FromBody] ProdutoRequestDto` | Atualiza completamente os dados de um produto |
| `PATCH` | `/api/produto/{id}/status` | `id` (Route), `status` (Query) | Alterna/atualiza o status (`StatusAtivo`) do produto |
| `DELETE` | `/api/produto/{id}` | `id` (Route) | Remove o produto pelo ID |