# Fluxo de telas da oficina

Use o índice para ir diretamente até a seção da tela. Todas as imagens desta documentação estão incluídas neste mesmo arquivo.

## Navegação

<pre>
<a href="#painel">Painel</a>
├── <a href="#clientes">Clientes</a>
│   ├── <a href="#novo-cliente">Novo cliente</a>
│   ├── <a href="#editar-cliente">Editar cliente</a>
│   ├── <a href="#editar-veiculo">Editar veículo</a>
│   └── <a href="#novo-veiculo">Novo veículo</a>
│       ├── <a href="#novo-modelo">Novo modelo</a>
│       └── <a href="#editar-modelo">Editar modelo</a>
│
├── <a href="#pecas-e-estoque">Peças e estoque</a>
│   ├── <a href="#nova-peca">Nova peça</a>
│   │   └── <a href="#novo-modelo">Novo modelo</a>
│   ├── <a href="#editar-peca">Editar peça</a>
│   └── Entrada e saída
│       ├── <a href="#entrada-por-compra">Entrada por compra</a>
│       └── <a href="#entrada-por-chegada-de-encomenda">Entrada por chegada de encomenda</a>
│
└── <a href="#ordens-de-servico">Ordens de serviço</a>
    ├── <a href="#nova-ordem">Nova ordem</a>
    │   ├── <a href="#novo-cliente">Novo cliente</a>
    │   └── <a href="#novo-veiculo">Novo veículo</a>
    └── <a href="#ordem">Ordem</a>
        ├── <a href="#adicionar-peca">Adicionar peça</a>
        │   ├── <a href="#adicionar-peca-menu-compativeis">Peças compatíveis</a>
        │   ├── <a href="#adicionar-peca-estoque-insuficiente">Estoque insuficiente</a>
        │   │   └── <a href="#ordem-aguardando-peca">Ordem aguardando peça</a>
        │   └── <a href="#adicionar-peca-incompativel">Peça incompatível</a>
        ├── Enviar orçamento
        │   └── <a href="#ordem-aguardando-aprovacao">Ordem aguardando aprovação</a>
        │       ├── <a href="#ordem-falha-envio">Falha de envio</a>
        │       └── <a href="#ordem-aprovada">Ordem aprovada</a>
        └── <a href="#atualizar-status">Atualizar status</a>
</pre>

## Status da ordem

```
aberta
├── aguardando peça ── (peça chega) ──► aberta
│   └── cancelada (desistência)
├── aguardando aprovação
│   ├── aprovada ── em execução ── concluída ── entregue ── paga
│   │                                                  └── não paga ── paga
│   ├── aberta (ao adicionar ou remover peça, ou alterar valores)
│   └── cancelada (cliente recusa ou desiste)
└── cancelada (desistência)
```

## Painel

Tela inicial do sistema, com acesso rápido às principais áreas e informações gerais da oficina.

![Painel](telas/painel.png)

[Voltar ao índice](#navegacao)

## Clientes

Lista os clientes cadastrados e os veículos do cliente selecionado, e permite localizar, cadastrar ou editar seus dados.

![Clientes](telas/clientes.png)

[Voltar ao índice](#navegacao)

## Novo cliente

Formulário para registrar um novo cliente na oficina.

![Novo cliente](telas/novo-cliente.png)

[Voltar ao índice](#navegacao)

## Editar cliente

Permite alterar as informações cadastrais de um cliente existente.

![Editar cliente](telas/editar-cliente.png)

[Voltar ao índice](#navegacao)

<a id="novo-veiculo"></a>
## Novo veículo

Cadastro de veículo vinculado ao cliente selecionado.

![Novo veículo](telas/novo-veiculo.png)

[Voltar ao índice](#navegacao)

<a id="editar-veiculo"></a>
## Editar veículo

Permite alterar os dados de um veículo existente. O cliente dono do veículo não pode ser trocado.

![Editar veículo](telas/editar-veiculo.png)

[Voltar ao índice](#navegacao)

<a id="novo-modelo"></a>
## Novo modelo

Formulário para cadastrar um modelo de veículo quando ele ainda não existe no sistema.

![Novo modelo](telas/novo-modelo.png)

[Voltar ao índice](#navegacao)

<a id="editar-modelo"></a>
## Editar modelo

Permite alterar a marca, o modelo ou o ano de um modelo de veículo. A alteração vale para todos os veículos e peças ligados a ele.

![Editar modelo](telas/editar-modelo.png)

[Voltar ao índice](#navegacao)

<a id="pecas-e-estoque"></a>
## Peças e estoque

Exibe as peças disponíveis e permite acompanhar o estoque da oficina, editar os dados das peças e registrar entradas e saídas.

![Peças e estoque](telas/pecas-e-estoque.png)

[Voltar ao índice](#navegacao)

<a id="nova-peca"></a>
## Nova peça

Cadastro de uma nova peça no estoque, incluindo seus dados e compatibilidade.

![Nova peça](telas/nova-peca.png)

[Voltar ao índice](#navegacao)

<a id="editar-peca"></a>
## Editar peça

Permite alterar os dados e a compatibilidade de uma peça. A quantidade em estoque só muda por entrada ou saída.

![Editar peça](telas/editar-peca.png)

[Voltar ao índice](#navegacao)

<a id="entrada-por-compra"></a>
## Entrada por compra

Registra a entrada de peças adquiridas por uma compra.

![Entrada por compra](telas/entrada-compra.png)

[Voltar ao índice](#navegacao)

<a id="entrada-por-chegada-de-encomenda"></a>
## Entrada por chegada de encomenda

Confirma a chegada de peças previamente encomendadas e atualiza o estoque.

![Entrada por chegada de encomenda](telas/entrada-chegada-encomenda.png)

[Voltar ao índice](#navegacao)

<a id="ordens-de-servico"></a>
## Ordens de serviço

Lista as ordens de serviço e permite acompanhar seus clientes, veículos e status.

![Ordens de serviço](telas/ordens-de-servico.png)

[Voltar ao índice](#navegacao)

<a id="nova-ordem"></a>
## Nova ordem

Abre o formulário para registrar uma nova ordem de serviço. Se o cliente ou o veículo ainda não estiver cadastrado, é possível cadastrá-lo por aqui.

![Nova ordem](telas/nova-ordem.png)

[Voltar ao índice](#navegacao)

<a id="ordem"></a>
## Ordem

Apresenta os dados da ordem de serviço, suas peças, serviços e ações disponíveis, como adicionar ou remover peças, enviar o orçamento e cancelar a ordem.

![Ordem](telas/ordem-aberta.png)

[Voltar ao índice](#navegacao)

<a id="adicionar-peca"></a>
<a id="adicionar-peca-menu-compativeis"></a>
## Adicionar peça - peças compatíveis

Permite selecionar uma peça compatível com o modelo do veículo da ordem e adicionar a quantidade disponível ao serviço.

![Adicionar peça - peças compatíveis](telas/adicionar-peca-menu-compativeis.png)

[Voltar ao índice](#navegacao)

<a id="adicionar-peca-estoque-insuficiente"></a>
## Adicionar peça - estoque insuficiente

Aviso exibido quando não há quantidade suficiente da peça no estoque para adicioná-la à ordem.

![Estoque insuficiente](telas/adicionar-peca-estoque-insuficiente.png)

[Voltar ao índice](#navegacao)

<a id="adicionar-peca-incompativel"></a>
## Adicionar peça - incompatível

Aviso exibido quando a peça selecionada não é compatível com o veículo da ordem.

![Peça incompatível](telas/adicionar-peca-incompativel.png)

[Voltar ao índice](#navegacao)

<a id="ordem-aguardando-peca"></a>
## Ordem aguardando peça

Mostra a ordem com a encomenda pendente, à espera da chegada da peça. Nesse status a ordem pode ser cancelada.

![Ordem aguardando peça](telas/ordem-aguardando-peca.png)

[Voltar ao índice](#navegacao)

<a id="ordem-aguardando-aprovacao"></a>
## Ordem aguardando aprovação

Indica que o orçamento foi enviado e aguarda a aprovação do cliente. O mecânico pode registrar a aprovação ou a recusa, alterar as peças ou o valor do serviço (o que volta a ordem para aberta) ou cancelar a ordem.

![Ordem aguardando aprovação](telas/ordem-aguardando-aprovacao.png)

[Voltar ao índice](#navegacao)

<a id="ordem-falha-envio"></a>
## Ordem falha de envio

Informa que o orçamento não pôde ser enviado (ou que a resposta não foi reconhecida) e que o mecânico deve registrar a decisão do cliente.

![Falha de envio](telas/ordem-falha-envio.png)

[Voltar ao índice](#navegacao)

<a id="ordem-aprovada"></a>
## Ordem aprovada

Confirma que o cliente aprovou o orçamento e autoriza o início da execução dos serviços.

![Ordem aprovada](telas/ordem-aprovada.png)

[Voltar ao índice](#navegacao)

<a id="atualizar-status"></a>
## Atualizar status

Permite alterar o status da ordem conforme o andamento do atendimento.

![Atualizar status](telas/atualizar-status.png)

[Voltar ao índice](#navegacao)
 