Responsável pelo registro de transações comerciais entre a unidade e o cliente final.

**Entidades**: Venda, ItemVenda.

**Relação**: Uma venda está associada a uma Unidade, contendo N registros de ItemVenda.

**Regra de Negócio**: Dispara atualização de saldo no EstoqueService e gera registros de movimentação financeira.