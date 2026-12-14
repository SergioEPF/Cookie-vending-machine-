# Etapa 4

A quarta etapa do projeto foi dedicada aos testes de funcionamento e à finalização da máquina de venda de cookies. Foram avaliados a confiabilidade do dispensador, a realização de vendas consecutivas, a liberação de um ou mais cookies por pedido e o controle de estoque. Também foram desenvolvidos suportes para os componentes da máquina e definida a fonte de alimentação.

## 1. Testes de vendas consecutivas

Foram realizados testes de vendas consecutivas para avaliar o funcionamento da máquina durante a realização de diferentes pedidos em sequência. Os testes contemplaram o acionamento dos motores, a detecção da passagem dos cookies e o retorno do sistema à condição de espera para uma nova compra.

As Figuras 1, 2 e 3 apresentam os registros dos testes realizados na máquina.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/cfdf0a03-d223-468c-9f6a-498460c7a1cd" width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/42940e3f-a3fa-4db4-90d9-2ce156e874b4" width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5f1f73f1-b31c-433e-8f1c-74ff5a2824eb" width="300">
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 1 — Teste de venda 1.</em>
    </td>
    <td align="center">
      <em>Figura 2 — Teste de venda 2.</em>
    </td>
    <td align="center">
      <em>Figura 3 — Teste de venda 3.</em>
    </td>
  </tr>
</table>

### 1.1. Testes de liberação de múltiplos cookies por venda

Foram considerados pedidos de dois e três cookies, de um mesmo sabor ou de sabores diferentes. Os testes tiveram como objetivo verificar a sequência de acionamento dos motores e a liberação dos produtos de acordo com a quantidade solicitada pelo usuário.

## 2. Confiabilidade do dispensador

Durante os testes de dispensação, foram identificadas dificuldades na detecção da passagem dos cookies nos compartimentos centrais da máquina.

Para identificar a causa do problema, foram utilizados LEDs no lugar do emissor fotoelétrico, permitindo visualizar a dispersão da luz no interior da estrutura. Observou-se que a luz refletia nas molas e nas superfícies internas da máquina, comprometendo a detecção dos produtos.

Para solucionar esse problema, foi confeccionado um tubo por impressão 3D, responsável por limitar a dispersão da luz e direcionar o feixe luminoso ao receptor.

Também foi ajustada a frequência do sinal transmitido, adequando-a à frequência de recepção do sensor. Após esses ajustes, foi possível detectar a passagem dos cookies nos compartimentos centrais.

A Figura 4 apresenta a dispersão da luz antes da implementação do tubo. A Figura 5 apresenta o tubo instalado junto ao emissor, enquanto a Figura 6 demonstra o direcionamento da luz após a modificação.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/d47ee023-3fd9-4f9a-bea0-31f801169396" width="250">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/0cf7a06c-fa62-4758-afe6-033c9c77525c" width="250">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/359aa37a-77f7-450e-84c6-922e43e56ca8" width="250">
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 4 — Dispersão da luz sem o tubo.</em>
    </td>
    <td align="center">
      <em>Figura 5 — Tubo instalado junto ao emissor.</em>
    </td>
    <td align="center">
      <em>Figura 6 — Direcionamento da luz após a implementação do tubo.</em>
    </td>
  </tr>
</table>

## 3. Monitoramento de falhas e travamentos

Durante os testes de funcionamento, foram monitoradas possíveis falhas na detecção e na liberação dos cookies.

Caso a passagem do cookie não seja detectada pelo sensor infravermelho, o sistema realiza novas tentativas de acionamento do motor, limitadas a três acionamentos no total. Se o cookie não for detectado após as três tentativas, o sistema interrompe os acionamentos e exibe uma mensagem na IHM, orientando o usuário a entrar em contato com o responsável pela máquina.

Além das melhorias realizadas no sistema fotoelétrico, foram efetuados ajustes no passo de algumas molas, padronizando seu comprimento e o espaçamento entre as espiras.

Essas modificações tiveram como objetivo reduzir a possibilidade de travamentos e proporcionar maior uniformidade no posicionamento e na liberação dos cookies durante as vendas.

## 4. Desenvolvimento dos suportes

Para a finalização da montagem da máquina, foram desenvolvidos três suportes destinados à acomodação e à fixação dos componentes eletrônicos, da interface homem-máquina (IHM) e do receptor fotoelétrico.

### 4.1. Caixa da placa eletrônica

Foi desenvolvida uma caixa para acomodar e fixar a placa de circuito impresso no interior da máquina. A estrutura proporciona maior organização dos componentes eletrônicos e reduz sua exposição a contatos acidentais.

As Figuras 7 e 8 apresentam, respectivamente, o modelo CAD da caixa e a estrutura confeccionada com a placa eletrônica instalada.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/2103dc1b-377f-4d5b-a9a5-edf39a703b3a" width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f62c2766-7638-48e4-a5eb-6a43996156ff" width="300">
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 7 — Modelo CAD da caixa da placa eletrônica.</em>
    </td>
    <td align="center">
      <em>Figura 8 — Caixa confeccionada com a placa eletrônica instalada.</em>
    </td>
  </tr>
</table>

### 4.2. Suporte da IHM

Foi desenvolvido um suporte para fixar o celular utilizado como interface homem-máquina no painel frontal. O suporte foi projetado considerando as dimensões do aparelho, seu posicionamento na estrutura e a utilização da interface pelo usuário.

As Figuras 9 e 10 apresentam o modelo CAD e o suporte implementado na máquina.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/9859f564-6bbb-4334-9dca-1c3ec95834f6" width="270">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/7d734e1f-b9e2-4b8b-9dbd-b8a521f8563a" width="270">
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 9 — Modelo CAD do suporte da IHM.</em>
    </td>
    <td align="center">
      <em>Figura 10 — Suporte da IHM implementado.</em>
    </td>
  </tr>
</table>

### 4.3. Suporte do receptor fotoelétrico

Foi desenvolvido um suporte para fixar o receptor fotoelétrico à estrutura da máquina, mantendo seu posicionamento e alinhamento com o emissor.

A utilização do suporte reduz a possibilidade de deslocamentos do receptor que possam comprometer a detecção da passagem dos cookies.

As Figuras 11 e 12 apresentam, respectivamente, o modelo CAD e o suporte confeccionado com o receptor instalado.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/04434bef-a559-4990-9de1-3de2123dd1f8" width="350">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b956a114-6c21-4b6e-b806-83239e76a08a" width="300">
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>Figura 11 — Modelo CAD do suporte do receptor.</em>
    </td>
    <td align="center">
      <em>Figura 12 — Suporte com o receptor instalado.</em>
    </td>
  </tr>
</table>

## 5. Definição da fonte de alimentação

Para a alimentação da máquina, foi definida uma fonte chaveada do tipo colmeia, responsável pelo fornecimento de energia aos circuitos que operam em 12 V.

A fonte selecionada possui as seguintes características:

- Tensão de saída: 12 V;
- Corrente nominal: 10 A;
- Potência nominal: 120 W;
- Proteção contra curto-circuito.

A Figura 13 apresenta a fonte de alimentação selecionada para o projeto.

<p align="center">
  <img src="https://github.com/user-attachments/assets/713fb377-fbce-4e8a-b0d7-7b5bc809821f" width="400">
  <br>
  <em>Figura 13 — Fonte de alimentação do tipo colmeia de 12 V e 10 A.</em>
</p>

## 6. Verificação do estoque mínimo e aviso de produto acabando

Foi verificado o funcionamento das indicações de disponibilidade dos produtos no sistema de gerenciamento de estoque.

O sistema apresenta a quantidade disponível de cada sabor, a capacidade dos compartimentos e a situação do estoque, permitindo identificar a necessidade de reposição dos produtos.

Conforme apresentado na Figura 14, o sistema possui três indicações:

- **Disponível:** produto com quantidade suficiente em estoque;
- **Estoque baixo:** indicação da necessidade de reposição;
- **Esgotado:** produto sem unidades disponíveis.

Na situação apresentada, os sabores Caramelo Salgado, Creme Bueno, Nutella e Ninho com Nutella possuem três unidades disponíveis. O sabor M&M's possui apenas uma unidade, apresentando o aviso de estoque baixo, enquanto o sabor Integral está esgotado.

<p align="center">
  <img src="https://github.com/user-attachments/assets/de23fe60-124b-4768-8293-0599407efd8a" width="900">
  <br>
  <em>Figura 14 — Tela de gerenciamento de estoque e indicação de disponibilidade dos produtos.</em>
</p>

## 7. Interface homem-máquina (IHM)

A interface homem-máquina permite que o usuário visualize os sabores disponíveis, os respectivos preços e a quantidade de cookies em estoque, além de selecionar os produtos desejados.

Os sabores sem unidades disponíveis são identificados como esgotados na interface de compra.

A Figura 15 apresenta a tela de seleção dos cookies utilizada na versão final da máquina.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1d04b0a2-2ed1-4bcd-8037-bdf026787750" width="300">
  <br>
  <em>Figura 15 — Tela de seleção dos cookies da IHM.</em>
</p>

## 8. Produto final

Após a montagem dos componentes, o desenvolvimento dos suportes e a realização dos testes de funcionamento, foi obtida a versão final do protótipo da máquina de venda de cookies.

A máquina possui seis compartimentos de dispensação, mecanismos de liberação por molas, sistema de detecção fotoelétrico, iluminação interna, interface homem-máquina e compartimento para retirada dos produtos.

A Figura 16 apresenta o resultado final do projeto.

<p align="center">
  <img src="https://github.com/user-attachments/assets/24199211-73c3-4eb7-9b16-d8122cb9e480" width="750">
  <br>
  <em>Figura 16 — Protótipo final da máquina de venda de cookies.</em>
</p>

## Conclusão

A quarta etapa do projeto contemplou os testes de funcionamento e a finalização da máquina de venda de cookies.

Os ajustes no sistema fotoelétrico e nas molas foram realizados com o objetivo de melhorar a confiabilidade do dispensador e reduzir a possibilidade de falhas durante as vendas.

O sistema de tratamento de falhas permite realizar até três tentativas de acionamento do motor quando a passagem do cookie não é detectada pelo sensor infravermelho. Caso nenhuma das tentativas seja bem-sucedida, uma mensagem é exibida na IHM, orientando o usuário a entrar em contato com o responsável pela máquina.

A verificação do controle de estoque permitiu identificar as condições de disponibilidade, estoque baixo e produto esgotado.

O desenvolvimento dos suportes e a definição da fonte de alimentação complementaram a montagem dos componentes, resultando na versão final do protótipo da máquina.

## Referências


ESPRESSIF SYSTEMS. **ESP32 Series: Technical Documentation.** Disponível em: https://www.espressif.com/en/products/socs/esp32/documentation. Acesso em: 13 dez. 2026.

ALFAJAR, M. M. **Design and Build a Vending Machine Prototype Using RFID Based on IoT.** Journal of Artificial Intelligence and Engineering Applications, 2025. Disponível em: https://doi.org/10.59934/jaiea.v5i1.1661. Acesso em: 13 dez. 2026.

OMRON INDUSTRIAL AUTOMATION. **Photoelectric Sensors: Technical Guide.** Disponível em: https://www.ia.omron.com/support/guide/43/introduction.html. Acesso em: 13 dez. 2026.
