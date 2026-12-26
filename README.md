# Caixa e Estoque

Aplicação web para gestão de caixa, produtos, vendas e estoque de uma loja de acessórios.

O projeto é uma página HTML única, sem processo de build. Todo o funcionamento é feito no navegador, com dados salvos no `localStorage`.

## Recursos

- Caixa com busca de produtos por nome ou SKU.
- Leitura de código de barras pela câmera.
- Carrinho com quantidade, desconto e formas de pagamento.
- Cálculo automático de troco.
- Impressão ou visualização de comprovante não fiscal.
- Cadastro, edição e exclusão de produtos.
- Controle de custo, preço, margem, quantidade e estoque mínimo.
- Exportação do estoque em CSV.
- Histórico de vendas com filtros por data e pagamento.
- Cancelamento de vendas.
- Resumo financeiro diário, semanal, mensal, anual ou completo.
- Controle de abertura, suprimento e sangria do caixa.
- Sugestão de compras para repor o estoque mínimo.
- Múltiplas lojas com dados separados.
- Tema claro e escuro.
- Backup e restauração em JSON.
- Interface responsiva para computador, tablet e celular.

## Executar

Não é necessário instalar dependências. Para evitar limitações de câmera e arquivos locais, execute um servidor HTTP:

```powershell
python -m http.server 8000
```

Depois abra:

```text
http://localhost:8000/supabase/Sitema%20de%20caixa.html
```

Também é possível abrir o arquivo HTML diretamente, mas o acesso à câmera pode ser bloqueado pelo navegador.

## Como usar

### Caixa

1. Procure um produto pelo nome, SKU ou código de barras.
2. Clique no produto para adicioná-lo ao carrinho.
3. Ajuste as quantidades, o desconto e a forma de pagamento.
4. Para pagamento em dinheiro, informe o valor recebido.
5. Finalize a venda.

Atalhos:

- `F2`: abrir o caixa e focar na busca.
- `F9`: finalizar a venda atual.
- `Esc`: fechar o modal aberto.

### Produtos

Cadastre produtos com:

- SKU;
- nome;
- categoria;
- custo;
- preço de venda;
- quantidade em estoque;
- estoque mínimo.

A tela de produtos também mostra margem, valor total em estoque e itens que estão abaixo do mínimo.

### Vendas

O histórico permite filtrar vendas por período e forma de pagamento. Vendas ativas podem ser canceladas; o cancelamento registra a venda como cancelada sem apagar o histórico.

### Resumo

O resumo apresenta:

- faturamento;
- custos;
- lucro;
- vendas por forma de pagamento;
- produtos mais vendidos;
- movimentações do caixa;
- produtos que precisam ser comprados.

### Lojas

Use o seletor no cabeçalho para trocar de loja. É possível criar uma loja nova, copiando ou não os produtos da loja atual, renomear ou excluir lojas.

Cada loja possui produtos, vendas e movimentações separados.

## Dados e backup

Os dados ficam somente no navegador, nas seguintes chaves do `localStorage`:

- `loja_acessorios_stores_v1`;
- `loja_acessorios_active_store_v1`;
- `loja_acessorios_store_<id>_v1`;
- `loja_acessorios_theme_v1`;
- `loja_acessorios_sidebar_hidden_v1`.

Limpar os dados do navegador remove o cadastro, o histórico e as configurações.

Na tela **Resumo**, use **Baixar backup (JSON)** para exportar os dados da loja atual. O arquivo pode ser restaurado com **Restaurar backup**.

> O arquivo contém uma interface de conexão com Supabase, mas esta versão não executa sincronização com o banco. Os dados são armazenados apenas localmente.

## Estrutura

```text
.
├── README.md
└── supabase/
    └── Sitema de caixa.html
```

O arquivo HTML reúne:

- estrutura da interface;
- estilos CSS;
- dados iniciais;
- lógica do caixa;
- controle de estoque;
- relatórios;
- backup;
- gerenciamento de lojas.

## Dependências externas

A página carrega pelo CDN:

- `html5-qrcode` — leitura de código de barras pela câmera;
- `@supabase/supabase-js` — biblioteca carregada pela página, mas não utilizada para sincronização nesta versão.

É necessária conexão com a internet para carregar essas bibliotecas.

## Configuração

O nome exibido no comprovante pode ser alterado na constante `STORE_NAME`, dentro do arquivo HTML:

```js
const STORE_NAME = 'LOJA DE ACESSÓRIOS';
```

Os produtos iniciais são criados pela função `seed()` e podem ser ajustados diretamente no código.

## Limitações

- Os dados não são compartilhados entre navegadores ou dispositivos.
- Backups devem ser feitos manualmente.
- A leitura por câmera depende de navegador compatível e permissões de câmera.
- A aplicação não possui autenticação.
- A conexão com Supabase exibida pela interface não sincroniza dados nesta versão.
