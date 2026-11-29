| ID | Regra de negócio | Relacionada a |
|----|------------------|---------------|
| RN01 | O serviço só pode ser iniciado depois que o cliente aceitar o orçamento pelo WhatsApp (ou o mecânico registrar a aprovação manualmente), e a ordem só pode passar para "em execução" após essa aprovação. | RF08, RF09, RF11 |
| RN02 | A baixa no estoque ocorre quando a peça é adicionada à ordem e só é permitida se houver quantidade suficiente. Sem estoque, deve ser possível registrar uma encomenda, e a ordem fica "aguardando peça" até sua chegada; a ordem só pode passar para "em execução" depois que as peças encomendadas chegarem. Se a ordem for cancelada, ou uma peça for removida dela, as peças baixadas retornam ao estoque. | RF03, RF06, RF10, RF11 |
| RN03 | Ao adicionar uma peça incompatível com o modelo do veículo, o sistema deve avisar, mas a decisão final é do mecânico. | RF04, RF10 |
| RN04 | As mensagens de uma ordem de serviço, como o orçamento e o pedido de aprovação, são enviadas apenas ao WhatsApp do cliente dono da ordem. | RF09 |
| RN05 | O CPF do cliente deve ser único no sistema, não pode haver dois clientes com o mesmo número. | RF01 |
| RN06 | A placa do veículo deve ser única no sistema, não pode haver dois veículos cadastrados com a mesma placa. | RF02 |
| RN07 | Depois que o orçamento é aprovado, a ordem não pode ser cancelada nem receber novas peças, ter peças removidas ou ter valores alterados; um acréscimo exige uma nova ordem de serviço. O cancelamento só é possível antes da aprovação. | RF08, RF09, RF10, RF11 |
| RN08 | Se o cliente recusar o orçamento, a ordem é cancelada e um novo atendimento exige uma nova ordem de serviço. | RF09, RF11 |
| RN09 | O status "paga" só pode ser registrado após o mecânico confirmar que o cliente realizou o pagamento fora do sistema. | RF11, RF12 |
| RN10 | Ao substituir um orçamento por outro, o orçamento anterior fica com a situação "substituído" e deixa de aceitar aprovação ou recusa. | RF08, RF09 |