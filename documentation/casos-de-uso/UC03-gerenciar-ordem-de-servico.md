# UC03 – Gerenciar ordem de serviço

## Caso de uso
UC03 – Gerenciar ordem de serviço

## Ator principal
Mecânico

## Atores secundários
Cliente (decide sobre o orçamento por meio do UC05)

## Resumo
Abrir a ordem de serviço de um veículo, gerar o orçamento com serviços e peças e acompanhar o status da ordem até a entrega do veículo e o pagamento. As peças são adicionadas pelo UC06 Adicionar peças à ordem, que é incluído por este caso de uso, e a decisão do cliente sobre o orçamento é tratada pelo UC05 Aprovar orçamento, também incluído por este caso de uso.

## Pré-condições
Cliente e veículo são localizados ou cadastrados no passo 2 (FA01).

## Pós-condições
Ordem de serviço registrada, com orçamento e status atualizados.

## FLUXO PRINCIPAL
### Fluxo principal
1. O mecânico solicita a abertura de uma ordem de serviço.
2. O mecânico localiza o cliente, por nome ou CPF, e seleciona um dos veículos dele. O sistema exibe o veículo e o seu modelo.
3. O mecânico descreve os serviços a executar.
4. O sistema registra a ordem de serviço com o status "aberta".
5. O mecânico adiciona à ordem as peças necessárias. (include UC06)
6. O mecânico informa os valores dos serviços e confere os preços das peças (preenchidos com o preço do cadastro), e o sistema gera o orçamento da ordem, alterando o status para "aguardando aprovação".
7. O sistema envia o orçamento ao cliente, que o analisa e informa sua decisão. (include UC05)
8. Com a ordem "aprovada" (UC05), o mecânico atualiza o status para "em execução". (RN01)
9. Concluídos os serviços, o mecânico atualiza o status para "concluída".
10. Ao devolver o veículo ao cliente, o mecânico atualiza o status para "entregue".
11. Se o cliente pagou na entrega, o mecânico atualiza o status para "paga". Caso contrário, atualiza para "não paga" e, ao receber o pagamento (feito fora do sistema), para "paga".

## FLUXOS ALTERNATIVOS
### FA01
2. Cliente ou veículo não localizado
   2.1 O cliente ou o veículo não é localizado.
   2.2 O mecânico cadastra o cliente e/ou o veículo faltante (UC01), sem perder os dados já informados, e o fluxo retorna ao passo 2.

### FA02
7. Orçamento recusado ou ordem cancelada antes da aprovação (RN07, RN08)
   7.1 O cliente recusa o orçamento (UC05) ou desiste do serviço antes da aprovação.
   7.2 Na recusa, o sistema cancela a ordem automaticamente; na desistência, o mecânico cancela a ordem.
   7.3 O sistema altera o status para "cancelada", devolve ao estoque as peças já baixadas, registra a entrada de cada uma e cancela as encomendas pendentes da ordem. (RN02)
   7.4 Para retomar o atendimento, o mecânico abre uma nova ordem de serviço. (RN08)

### FA03
1. Consultar e atualizar o status
   1.1 O mecânico localiza a ordem por número, cliente ou veículo.
   1.2 O sistema exibe os dados da ordem e o status atual.
   1.3 O mecânico altera o status para uma das transições manuais permitidas (1.4) e o sistema registra a mudança.
   1.4 Transições manuais permitidas: aberta, aguardando peça ou aguardando aprovação → cancelada; aprovada → em execução; em execução → concluída; concluída → entregue; entregue → não paga ou paga; não paga → paga. Transições feitas só pelo sistema: aberta → aguardando aprovação (geração do orçamento, passo 6); aberta → aguardando peça e aguardando peça → aberta (encomenda e chegada da peça, UC06 FA01); aguardando aprovação → aprovada (UC05); aguardando aprovação → aberta (alteração de peças ou valores, FA04 e UC06 FA03, FA04); aguardando aprovação → aguardando peça (adição de peça sem estoque, UC06 FA03 e FA01). As ordens "paga" e "cancelada" não mudam mais. (RF11, RN01, RN07)

### FA04
7. Alterar a ordem com orçamento já gerado (RF08, RN10)
   7.1 A ordem está "aguardando aprovação" e o mecânico altera os valores ou remove uma peça (UC06, FA04). Para adicionar peça, vale o UC06, FA03.
   7.2 O sistema volta a ordem para "aberta" e o orçamento anterior perde a validade.
   7.3 O fluxo retorna ao passo 6, e o novo orçamento substitui o anterior e é enviado ao cliente.

## FLUXOS DE EXCEÇÃO
### FE01
8. Início da execução não permitido (RN01, RN02)
   8.1 O mecânico tenta passar a ordem para "em execução" sem o orçamento aprovado ou com peças encomendadas ainda não recebidas.
   8.2 O sistema não permite a alteração e mantém o status atual.

### FE02
1. Transição inválida ou ordem encerrada (FA03)
   1.1 O status escolhido não é uma transição permitida, ou a ordem já está "paga" ou "cancelada" e não pode ser alterada.
   1.2 O sistema recusa a alteração e mantém o status atual.

### FE03
6. Cancelamento ou alteração de valores em ordem já aprovada (RN07)
   6.1 O mecânico tenta cancelar uma ordem, alterar valores ou remover peças de uma ordem cujo orçamento já foi aprovado.
   6.2 O sistema recusa a alteração, informa que um acréscimo exige uma nova ordem de serviço e mantém o status atual.
