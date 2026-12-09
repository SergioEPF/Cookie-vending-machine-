# Etapa 4

A etapa 4 do projeto apresenta os testes finais e a avaliação do funcionamento da máquina de venda de cookies. As atividades contemplam a realização de vendas consecutivas, a verificação da confiabilidade do dispensador, o monitoramento de falhas e travamentos e a avaliação do controle de estoque. Também fazem parte desta etapa os testes de entrega de um ou mais cookies por pedido, a definição da fonte de alimentação e a confecção de um case para acomodar a placa de circuito impresso.

## 1. Testes de vendas consecutivas

Os testes de vendas consecutivas têm como objetivo avaliar o comportamento da máquina durante a realização de diferentes pedidos em sequência. A verificação contempla o recebimento da solicitação pela interface, o acionamento do motor correspondente, a detecção da passagem do cookie e a atualização do estoque e do histórico de vendas.

Também é avaliado o retorno do sistema à condição de espera após a conclusão de cada pedido, permitindo que uma nova compra seja iniciada. Conforme implementado na etapa anterior, a liberação de novos pedidos depende da conclusão da entrega e da sincronização dos registros com o servidor.

**Resultados obtidos:** [Informar quantas vendas foram realizadas em sequência e se houve interrupções ou necessidade de intervenção.]

## 2. Confiabilidade do dispensador e monitoramento de falhas

A avaliação do dispensador considera o funcionamento dos seis compartimentos, observando o alinhamento das espirais, o posicionamento das embalagens e a movimentação dos cookies até a saída. O objetivo é verificar se o mecanismo libera a quantidade solicitada e identificar situações em que os produtos possam ficar presos ou ser liberados de forma incorreta.

Durante os testes, são observadas possíveis falhas no acionamento dos motores, travamentos das embalagens e diferenças entre a entrega física do produto e a confirmação registrada pelo sensor infravermelho.

Na etapa 3, foram identificadas falhas na detecção da queda dos cookies nos compartimentos centrais. Por esse motivo, a avaliação final também contempla a resposta dos sensores nesses compartimentos, verificando o efeito dos ajustes realizados.

**Ajustes e resultados:** [Descrever os ajustes efetivamente realizados e informar se as falhas de detecção e os travamentos foram resolvidos ou permanecem como limitações.]

## 3. Verificação do estoque mínimo e aviso de produto acabando

A verificação do controle de estoque contempla a atualização da quantidade disponível em cada compartimento após a confirmação da entrega. Também é avaliada a indicação de estoque baixo, permitindo identificar a necessidade de reposição antes que os produtos se esgotem.

Para essa avaliação, são considerados pedidos que reduzem o estoque até o limite mínimo definido e situações em que o compartimento fica sem produtos. Nessas condições, verifica-se a apresentação do aviso e o bloqueio de pedidos com quantidades superiores às disponíveis.

**Resultados obtidos:** [Informar o limite mínimo definido, onde o aviso é exibido e o comportamento observado nos testes.]

## 4. Testes de liberação de um e de múltiplos cookies

Os testes de entrega individual verificam se um pedido de uma unidade resulta na liberação de apenas um cookie, com a confirmação da passagem pelo sensor e a baixa correspondente no estoque.

Para os pedidos de múltiplas unidades, a avaliação considera compras de dois e três cookies, conforme o limite definido no sistema. São contemplados pedidos de um mesmo sabor e combinações de sabores de diferentes compartimentos, verificando a sequência de acionamento dos motores e a confirmação individual das entregas.

**Resultados obtidos:** [Registrar se as quantidades entregues corresponderam aos pedidos e se o estoque e o histórico foram atualizados corretamente.]

## 5. Definição da fonte de alimentação

A definição da fonte de alimentação considera as necessidades dos motores, da placa eletrônica e dos demais componentes alimentados pelo sistema. A escolha deve atender à tensão de operação e fornecer corrente suficiente durante o acionamento do mecanismo.

A avaliação também contempla a estabilidade da alimentação durante as vendas, observando possíveis reinicializações do ESP32 ou alterações no funcionamento dos sensores e motores.

**Fonte utilizada e verificação:** [Informar modelo, tensão de saída, corrente nominal e resultado do teste com a máquina em funcionamento.]

## 6. Desenvolvimento dos suportes da placa eletrônica e da IHM

Foram desenvolvidos os modelos CAD de uma caixa para acomodar a placa de circuito impresso e de um suporte para o celular utilizado como interface homem-máquina (IHM). As peças foram projetadas considerando o espaço disponível no gabinete e o acesso aos componentes para manutenção e uso.

A caixa foi projetada para acomodar e fixar a placa eletrônica desenvolvida na etapa anterior, contribuindo para a organização dos componentes e reduzindo a exposição a contatos acidentais. Após a modelagem, foi realizada a confecção da caixa para instalação no gabinete da máquina.

O suporte do celular foi projetado para manter o aparelho posicionado durante a utilização da interface de compra, permitindo que o usuário visualize as informações e selecione os produtos na tela. Seu formato considera as dimensões do aparelho e o posicionamento da IHM na estrutura da máquina.


## Conclusão

A etapa 4 reúne a avaliação final do sistema e a conclusão da montagem da máquina de venda de cookies. Os testes permitem verificar a integração entre o mecanismo de dispensação, os sensores, o controle de estoque e o registro das vendas. A definição da fonte de alimentação e a confecção do case complementam a instalação dos componentes eletrônicos.

Com base nos resultados apresentados, [registrar quais funções foram validadas e quais limitações ainda permanecem], documentando as condições de funcionamento do protótipo ao encerramento do projeto.
