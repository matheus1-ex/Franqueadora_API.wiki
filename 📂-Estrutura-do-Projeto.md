```
Franqueada.API/
├── .github/
├── Configurations/
├── Controllers/
│   ├── AuthController.cs
│   ├── ChamadosController.cs
│   ├── EstoquesController.cs
│   ├── FinanceiroController.cs
│   ├── FornecedoresController.cs
│   ├── ProdutoController.cs
│   ├── RelatoriosController.cs
│   ├── UnidadeController.cs
│   └── VendasController.cs
├── Data/
│   └── AppContext.cs
├── DTOs/
│   ├── ChamadoDto.cs
│   ├── EstoqueResponseDto.cs
│   ├── Financeiro.cs
│   ├── Fornecedor.cs
│   ├── LoginRequestDto.cs
│   ├── LoginResponseDto.cs
│   ├── ProdutoRequestDto.cs
│   ├── ProdutoResponseDto.cs
│   ├── ResumoRoyaltiesDto.cs
│   ├── UnidadeRequestDto.cs
│   ├── UnidadeResponseDto.cs
│   ├── UsuarioCadastroDto.cs
│   └── VendaDto.cs
├── Middleware/
│   └── RequestLoggingMiddleware.cs
├── Migrations/
│   ├── [Arquivos_de_Migration].cs
│   └── AppDbContextModelSnapshot.cs
├── Models/
│   ├── CategoriaChamado.cs
│   ├── Chamado.cs
│   ├── ConfiguracaoRoyalty.cs
│   ├── Estoque.cs
│   ├── Fornecedor.cs
│   ├── Franqueadores.cs
│   ├── Franquia.cs
│   ├── ItemVenda.cs
│   ├── LancamentoRoyalty.cs
│   ├── MovimentoEstoque.cs
│   ├── Perfil.cs
│   ├── PrioridadeChamado.cs
│   ├── Produto.cs
│   ├── StatusAtivo.cs
│   ├── Statuschamado.cs
│   ├── StatusPagamento.cs
│   ├── TipoMovimentacao.cs
│   ├── Unidade.cs
│   ├── Usuario.cs
│   └── Venda.cs
├── Properties/
│   └── launchSettings.json
├── Repositories/
├── Services/
│   ├── AuthService.cs
│   ├── ChamadoService.cs
│   ├── EstoqueService.cs
│   ├── FinanceiroService.cs
│   ├── FonecedorService.cs
│   ├── IAuthService.cs
│   ├── IChamadoService.cs
│   ├── IEstoqueService.cs
│   ├── IFinanceiroService.cs
│   ├── IFornecedorService.cs
│   ├── IProdutoService.cs
│   ├── IRelatorioService.cs
│   ├── IUnidadeService.cs
│   ├── IVendaService.cs
│   ├── ProdutoService.cs
│   ├── RelatorioService.cs
│   ├── UnidadeService.cs
│   └── VendaService.cs
├── .gitignore
├── appsettings.Development.json
├── appsettings.json
├── Franqueada.API.csproj
├── Franqueada.API.http
├── franqueadora.db
└── Program.cs
```