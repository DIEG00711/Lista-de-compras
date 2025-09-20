# Lista de Compras

Uma aplicação web simples para gerenciar listas de compras, permitindo adicionar itens, marcar como comprados, remover e acompanhar produtos frequentes com valores pagos. Os dados são armazenados localmente no navegador (localStorage).

## Funcionalidades

- Login simples (usuário: `Diego`, senha: `7777`)
- Adicionar itens à lista de compras
- Selecionar um item para marcar como comprado, remover ou editar
- Marcar itens como comprados e registrar o valor pago
- Exibir histórico de produtos frequentes com últimos valores pagos
- Armazenamento automático dos dados no navegador
- Interface responsiva e moderna com destaque de itens selecionados

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript puro
- Armazenamento local (localStorage)

## Como Usar

1. Abra o arquivo `index.html` no seu navegador.
2. Faça login com:
   - Usuário: `Diego`
   - Senha: `7777`
3. Na aba **Lista de Compras**, adicione itens no campo de texto e clique em **Adicionar**.
4. Clique em um item para selecioná-lo e utilize os botões:
   - **Marcar como Comprado** — registrar o valor pago e adicionar ao histórico
   - **Remover** — excluir o item da lista
   - **Sair** — fazer logout
5. Na aba **Produtos Frequentes**, veja os itens comprados recentemente com os valores pagos.

## Estrutura do Projeto

```
/projeto-lista-compras
│
├── index.html      # Página principal da aplicação
├── style.css       # Estilos da interface (separado opcionalmente)
└── README.md       # Este arquivo
```

## Observações

- Todos os dados são salvos localmente no navegador e não são enviados para servidor externo.
- Para limpar a lista e o histórico, basta limpar os dados do localStorage do navegador.
