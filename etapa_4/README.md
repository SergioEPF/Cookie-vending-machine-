# Etapa 4

A etapa 4 do projeto apresenta os testes finais e a avaliação do funcionamento da máquina de venda de cookies. As atividades contemplam a realização de vendas consecutivas, a verificação da confiabilidade do dispensador, o monitoramento de falhas e travamentos e a avaliação do controle de estoque. Também fazem parte desta etapa os testes de entrega de um ou mais cookies por pedido, a definição da fonte de alimentação e a confecção de um case para acomodar a placa de circuito impresso.

## 1. Testes de vendas consecutivas

Os testes de vendas consecutivas têm como objetivo avaliar o comportamento da máquina durante a realização de diferentes pedidos em sequência. A verificação contempla o recebimento da solicitação pela interface, o acionamento do motor correspondente, a detecção da passagem do cookie e a atualização do estoque e do histórico de vendas.

Também é avaliado o retorno do sistema à condição de espera após a conclusão de cada pedido, permitindo que uma nova compra seja iniciada. Conforme implementado na etapa anterior, a liberação de novos pedidos depende da conclusão da entrega e da sincronização dos registros com o servidor.

<p align="center">
  <img width="300" height="500" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/1781f7c5-0e7b-4030-a75d-fe9271dd0d97" />
  <br>
  <em>Figura 2 — Fluxograma de funcionamento.</em>
</p>

## 2. Confiabilidade do dispensador e monitoramento de falhas

Na etapa 3, foram identificadas falhas na detecção da queda dos cookies nos compartimentos centrais. Para investigar a causa, foi colocado um LED no lugar do emissor fotoelétrico, permitindo visualizar como a luz se espalhava no interior da máquina.

Durante essa análise, observou-se que a luz refletia na estrutura e nas molas, em vez de ficar concentrada na direção do receptor. A Figura 1 apresenta a dispersão da luz sem o tubo, evidenciando as reflexões no interior da máquina. Esse comportamento ajudou a explicar as falhas de detecção, pois a passagem dos cookies nem sempre interrompia suficientemente o sinal recebido.

Para corrigir o problema, foi confeccionado um tubo por impressão 3D, posicionado junto ao emissor para limitar a dispersão da luz e direcionar o feixe ao receptor. A Figura 2 apresenta o tubo com o LED posicionado, enquanto a Figura 3 mostra o foco da luz após a implementação do tubo. Com esse ajuste, foi possível centralizar o feixe na direção do receptor e reduzir as reflexões no interior da máquina.

Também foi ajustada a frequência de operação do sinal transmitido, adequando-a à frequência de recepção do sensor. Após esses ajustes e a instalação do tubo, os testes demonstraram a detecção da passagem dos cookies nos compartimentos centrais, corrigindo a falha observada na etapa anterior.

<table>
  <!-- Linha das imagens -->
  <tr>
    <td align="center" width="33%">
    <img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/c68187f1-19db-4ea6-bffa-8ac0e55b7c02"
           width="350" alt="Vista frontal da estrutura">
    </td>
    <td align="center" width="33%">
      <img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/b3c8448b-806b-4da4-ba14-389939612268" 
           width="350" alt="Vista posterior da estrutura">
    </td>
    <td align="center" width="33%">
     <img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/d56223f5-6fa9-4428-a9fe-37df9ae20c17" 
           width="350" alt="Máquina de corte">
  </tr>
  <!-- Linha das legendas -->
  <tr>
    <td align="center">
      <em>Figura 1 - Dispersão da luz sem o tubo.</em>
    </td>
    <td align="center">
      <em>Figura 2 - Tubo implementado.</em>
    </td>
    <td align="center">
      <em>Figura 3 - Dispersão da luz com o tubo.</em>
    </td>
  </tr>
</table>

Também foram realizados ajustes no passo de algumas molas, isto é, na distância entre suas espiras, conforme os resultados dos testes de dispensação. Esses ajustes tiveram como objetivo padronizar o espaçamento e o comprimento das molas, deixando todas com o mesmo tamanho e proporcionando maior uniformidade no posicionamento e na liberação dos cookies.

<p align="center">
  <img width="300" height="500" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/1781f7c5-0e7b-4030-a75d-fe9271dd0d97" />
  <br>
  <em>Figura 2 — Fluxograma de funcionamento.</em>
</p>

## 3. Verificação do estoque mínimo e aviso de produto acabando

A verificação do controle de estoque contempla a atualização da quantidade disponível em cada compartimento após a confirmação da entrega. Também é avaliada a indicação de estoque baixo, permitindo identificar a necessidade de reposição antes que os produtos se esgotem.

Para essa avaliação, são considerados pedidos que reduzem o estoque até o limite mínimo definido e situações em que o compartimento fica sem produtos. Nessas condições, verifica-se a apresentação do aviso e o bloqueio de pedidos com quantidades superiores às disponíveis.

**Resultados obtidos:** [Informar o limite mínimo definido, onde o aviso é exibido e o comportamento observado nos testes.]

<p align="center">
  <img width="300" height="500" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/1781f7c5-0e7b-4030-a75d-fe9271dd0d97" />
  <br>
  <em>Figura 2 — Fluxograma de funcionamento.</em>
</p>

## 4. Testes de liberação de um e de múltiplos cookies

Os testes de entrega individual verificam se um pedido de uma unidade resulta na liberação de apenas um cookie, com a confirmação da passagem pelo sensor e a baixa correspondente no estoque.

Para os pedidos de múltiplas unidades, a avaliação considera compras de dois e três cookies, conforme o limite definido no sistema. São contemplados pedidos de um mesmo sabor e combinações de sabores de diferentes compartimentos, verificando a sequência de acionamento dos motores e a confirmação individual das entregas.

<table>
  <!-- Linha das imagens -->
  <tr>
    <td align="center" width="33%">
      <img width="320" height="180" alt="image" src="https://github.com/user-attachments/assets/8646e0b7-5152-4899-9d4a-32c2fbb12520" />
    </td>
    <td align="center" width="33%">
           width="350" alt="Vista posterior da estrutura">
    </td>
    <td align="center" width="33%">
           width="350" alt="Máquina de corte">
  </tr>
  <!-- Linha das legendas -->
  <tr>
    <td align="center">
      <em>Figura 1 -</em>
    </td>
    <td align="center">
      <em>Figura 2 -</em>
    </td>
    <td align="center">
      <em>Figura 3 -</em>
    </td>
  </tr>
</table>

## 5. Definição da fonte de alimentação

Para a alimentação da máquina, será utilizada uma fonte chaveada do tipo colmeia, com saída de 12 V, corrente nominal de 10 A e proteção contra curto-circuito. A fonte será responsável por fornecer energia aos circuitos que operam em 12 V, enquanto os componentes que utilizam outras tensões dependerão da adequação da alimentação.

<p align="center">
  <img width="412" height="279" alt="image" src="https://github.com/user-attachments/assets/713fb377-fbce-4e8a-b0d7-7b5bc809821f" />
  <br>
  <em>Figura 2 — Fonte colmeia 12V</em>
</p>

## 6. Desenvolvimento dos suportes da placa eletrônica, da IHM e do Receptor

Foram desenvolvidos os modelos CAD de uma caixa para acomodar a placa de circuito impresso e de um suporte para o celular utilizado como interface homem-máquina (IHM). As peças foram projetadas considerando o espaço disponível no gabinete e o acesso aos componentes para manutenção e uso.

A caixa foi projetada para acomodar e fixar a placa eletrônica desenvolvida na etapa anterior, contribuindo para a organização dos componentes e reduzindo a exposição a contatos acidentais. Após a modelagem, foi realizada a confecção da caixa para instalação no gabinete da máquina.
<table align="center">
  <tr>
    <td align="center">
      <img width="355" height="300" alt="Captura de tela 2026-12-09 142240" src="https://github.com/user-attachments/assets/2103dc1b-377f-4d5b-a9a5-edf39a703b3a" />
    </td>
    <td align="center">
     <img width="355" height="300" alt="image" src="https://github.com/user-attachments/assets/f62c2766-7638-48e4-a5eb-6a43996156ff" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 7 — CAD da caixa.</em>
    </td>
    <td align="center">
      <em>Figura 8 — Caixa implementada.</em>
</p></em>
    </td>
  </tr>
</table>

O suporte do celular foi projetado para manter o aparelho posicionado durante a utilização da interface de compra, permitindo que o usuário visualize as informações e selecione os produtos na tela. Seu formato considera as dimensões do aparelho e o posicionamento da IHM na estrutura da máquina.

<table align="center">
  <tr>
    <td align="center">
     <img width="300" height="350" alt="Captura de tela 2026-12-09 142317" src="https://github.com/user-attachments/assets/9859f564-6bbb-4334-9dca-1c3ec95834f6" />
    </td>
    <td align="center">
      <img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/7d734e1f-b9e2-4b8b-9dbd-b8a521f8563a" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 7 — CAD do suporte da IHM.</em>
    </td>
    <td align="center">
      <em>Figura 8 — Suporte da IHM implementado.</em>
</p></em>
    </td>
  </tr>
</table>

Também foi confeccionado um suporte para fixar o receptor à caixa da máquina, mantendo-o alinhado com o emissor. Essa fixação contribuiu para preservar o posicionamento do receptor e evitar deslocamentos que pudessem comprometer a detecção da passagem dos cookies.

<table align="center">
  <tr>
    <td align="center">
    </td>
    <td align="center">
      <img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/74ebceb0-2449-4ef8-8246-a83238d07c34" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 7 — CAD do suporte do receptor.</em>
    </td>
    <td align="center">
      <em>Figura 8 — Suporte do receptor implementado.</em>
</p></em>
    </td>
  </tr>
</table>

## Conclusão

A etapa 4 reúne a avaliação final do sistema e a conclusão da montagem da máquina de venda de cookies. Os testes permitem verificar a integração entre o mecanismo de dispensação, os sensores, o controle de estoque e o registro das vendas. A definição da fonte de alimentação e a confecção do case complementam a instalação dos componentes eletrônicos.

Com base nos resultados apresentados, [registrar quais funções foram validadas e quais limitações ainda permanecem], documentando as condições de funcionamento do protótipo ao encerramento do projeto.
