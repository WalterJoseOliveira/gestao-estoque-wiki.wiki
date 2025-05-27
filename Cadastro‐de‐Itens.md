# 📋 Cadastro de Itens

O cadastro de itens é uma etapa essencial para o controle do estoque. Pode incluir medicamentos, materiais médico-hospitalares, itens de almoxarifado, entre outros.

### Acessando o cadastro

**Caminho:** `Tabelas > Itens > Gerenciamento`

### Como cadastrar um novo item

1. Clique em **Novo**
2. Preencha os campos obrigatórios:
   - Código
   - Descrição
   - Grupo e Subgrupo
   - Unidade de consumo
   - Tipo de movimentação (Paciente, Setor ou Ambos)
3. Marque as opções de movimentação permitidas:
   - Entradas (NF)
   - Devoluções
   - Transferências
4. Preencha as abas adicionais:
   - **Acompanhamento:** apenas consulta
   - **Preço:** visualização de custo
   - **Validade:** exigido se for rastreável
   - **Quant. por local:** onde o item está armazenado
   - **Dados para compra:** unidade de compra, fator de conversão
   - **Dados para prescrição:** usado no PEP (se aplicável)
   - **Endereçamento:** prateleiras e fileiras

### Tipos de itens e observações

- **Medicamentos individuais:** unidade = CMP, uso paciente
- **Medicamentos fracionados:** unidade = gotas, uso paciente, fator de conversão
- **Materiais de escritório:** unidade = pacote, uso CDC
- **Antimicrobianos:** marcar opção "Antimicrobiano CCIH"

### Inativar ou excluir itens

- **Inativar:** desmarcar todas opções de movimentação/faturamento
- **Excluir:** `Utilitários > Itens > Exclusão`