# UC06 – Adicionar peças à ordem

## Caso de uso
UC06 – Adicionar peças à ordem

## Ator principal
Mecânico (por meio do UC03)

## Atores secundários
-

## Resumo
Adicionar à ordem de serviço as peças necessárias, verificando o estoque e a compatibilidade, dando baixa no estoque ou registrando a encomenda das que faltam. Também permite remover uma peça da ordem antes da aprovação. É incluído pelo UC03 Gerenciar ordem de serviço e inclui o UC04 Verificar estoque.

## Pré-condições
Existe uma ordem de serviço com status "aberta" ou "aguardando aprovação" (UC03). Ordens "aguardando peça", aprovadas, em estágios posteriores ou canceladas não aceitam novas peças.

## Pós-condições
Peças registradas na ordem, com a baixa no estoque e a saída registrada com data, quantidade e motivo, ou encomenda registrada para as peças sem estoque suficiente.

## FLUXO PRINCIPAL
### Fluxo principal
1. O mecânico seleciona a peça e informa a quantidade necessária.
2. O sistema verifica a quantidade em estoque e a compatibilidade da peça com o modelo do veículo. (include UC04)
3. O sistema registra a peça na ordem, dá baixa no estoque e registra a saída com data, quantidade e motivo. (RN02)
4. O mecânico repete os passos 1 a 3 para as demais peças ou conclui a adição de peças.

## FLUXOS ALTERNATIVOS
### FA01
2. Peça sem estoque suficiente (RN02)
   2.1 O sistema informa que a quantidade em estoque é insuficiente.
   2.2 O mecânico registra a encomenda da peça, vinculada à ordem, para a quantidade que falta. A peça só é registrada na ordem, com baixa, quando houver quantidade suficiente.
   2.3 O sistema altera o status da ordem para "aguardando peça".
   2.4 Quando a peça chega, o mecânico registra a entrada no estoque com o motivo "chegada de encomenda" (UC02, FA01); o sistema conclui a encomenda e, quando todas as encomendas da ordem estiverem concluídas, volta a ordem para "aberta". O mecânico então retoma o fluxo no passo 2.
   2.5 Se a ordem for cancelada antes da chegada, a encomenda pendente é cancelada com ela (UC03, FA02).

### FA02
2. Peça incompatível com o modelo do veículo (RN03)
   2.1 O sistema avisa que a peça não é compatível com o modelo do veículo.
   2.2 Se também houver estoque insuficiente, trata-se primeiro o FA01 (RN02). O mecânico decide: se mantiver a peça, o fluxo segue no passo 3 (somente com estoque suficiente); se não, escolhe outra peça no passo 1.

### FA03
1. Adicionar peça com orçamento já gerado (RF08)
   1.1 A ordem está "aguardando aprovação" e o mecânico precisa adicionar uma peça.
   1.2 O fluxo segue no passo 1. Concluído o passo 3, o sistema volta a ordem para "aberta" e o orçamento anterior perde a validade; respostas do cliente a ele são tratadas pelo UC05 (FE02).
   1.3 Ao gerar o novo orçamento (UC03, passo 6), ele é enviado ao cliente para nova decisão (UC05).
   1.4 Se faltar estoque, trata-se o FA01: a ordem vai direto para "aguardando peça" e o orçamento anterior perde a validade.

### FA04
1. Remover peça da ordem (RN02, RN07)
   1.1 O mecânico remove uma peça da ordem "aberta" ou "aguardando aprovação".
   1.2 O sistema devolve a quantidade ao estoque e registra a entrada, com data, quantidade e motivo.
   1.3 Se a ordem estava "aguardando aprovação", o sistema volta a ordem para "aberta" e o orçamento anterior perde a validade (FA03).

## FLUXOS DE EXCEÇÃO
### FE01
1. Ordem já aprovada (RN07)
   1.1 O mecânico tenta adicionar ou remover uma peça de uma ordem cujo orçamento já foi aprovado ou que está cancelada.
   1.2 O sistema recusa, informa que um acréscimo exige uma nova ordem de serviço e mantém o status atual.
