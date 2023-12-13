<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<img src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/BRASAO_UNO_AZUL.png align=right
width="70"
height="85"/>
</td>
</tr>
<tr>
</tbody>


# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
## ESCOLA POLITÉCNICA

Título:
### Sistema para auxiliar no faturamento de pedidos.

Ygor Finger Kappaun.
### Unochapecó | 04/10/2023

## 1. Introdução
### 1.1 Resumo do Projeto (Descrição textual)
Visão geral:
* O sistema será uma forma de ERP onde o mesmo terá 3 principais funções:<br>
1. - Controle de estoque: Será possível cadastrar os produtos que você quer vender, seja eles roupas, acessórios, etc.. Os mesmos terão cadastros por código de produto (1 - Calça feminina umbro... 2 - Bermuda masculina.. etc). Esses produtos estarão interligados com o site feito para o seu negocio onde os clientes irão fazer os pedidos e assim reservando, removendo o saldo do item, etc...<br>
2. - Controle financeiro : O mesmo também estará integrado com a conta bancária onde você recebe os pagamentos feitos pelo site da sua loja, por lá vai ser possível conferir os lucros, gastos, gerar relatórios, etc...<br>
3. - Site: Será feito um site para o seu negócio onde nele pode ser cadastrado produtos novos, tirar produtos sem estoque, os clientes irão poder se cadastrar (Essas informações do cadastro irão ficar salvas no mesmo banco onde o cadastro dos produtos é feito).<br>
Clientes:
* Empresas que querem ter um melhor controle de estoque e que esteja interessada em vender seus produtos online.

Objetivos:
* Facilitar o processo de faturamento.
* Melhor controle de estoque.
* Mais praticidade e agilidade.
### 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
Front-end: O site onde os clientes/empresas poderão fazer os pedidos será feito usando HTML, CSS e JavaScript e que estará integrado junto ao banco de dados da empresa para que quando o cliente faça o pedido o mesmo já deixa reservado as peças dentro do sistema.<br>
Back-end: O Back-end da empresa será usando Oracle Database e SQL com as telas criadas usando Delphi 11.<br>
Hardware: Para o/os funcionários o mesmo ira apenas precisar ter um computador com acesso a internet para que possa estar entrando no ERP.
### 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
O cliente vai ser tanto pessoas quando lojas, os mesmos vão poder estar fazendo o pedido das peças pelo site da empresa.
Para os funcionários os mesmos vão ter funções e telas especificas no sistema, como por exemplo uma tela para conferir o estoque, tela para faturamento do pedido, tela para emissão da nota fiscal, etc...
### 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
------------------------------------------------------------------------------
### 1.5 Perspectiva do produto
### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Web: A WEB será utilizada apenas pelos usuários onde os mesmos irão poder consultar os itens em estoque e fazer os pedidos.<br>
Funcionário/os: Os mesmos terão um ERP com telas especificas para cada função e processo necessário.
### 1.5.2 Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria, automação, protocolos de comunicação específicos)
------------------------------------------------------------------------------
### 1.6 Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
Funções Básicas do sistema:<br>
* R1.1 Cadastro de cliente;<br>
* R1.2 Reserva do estoque;<br>
* R1.3 Conferência do pedido;<br>
* R1.4 Emissão da nota fiscal.<br>
* R1.4 Controle de estoque.
### 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
Funcionários: Os mesmos terão acesso as telas que ajudarão no dia a dia, telas essas para conferencia de pedidos, controle de estoque, impressão de pedidos, emissão de nota fiscal, etc...<br>
Clientes: Os mesmos terão acesso ao site da empresa que será por onde eles poderão comprar o produto e acompanhar o envio.
## 2 Requisitos específicos
## 2.1 Interfaces externas
### 2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)
* Entradas: As roupas chegarão prontas da produção em forma de OPs, 
* Saídas: As mesmas vão sair somente quando for feito pedidos.
* Controle: Para o controle do estoque o auxiliar vai cuidar de contar e deixar o mesmo em dia. Também vai existir relatórios de entrada entrada de itens, saída, lucros, despesas, etc...
### 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
O processo inicia no momento que o cliente faz o pedido, nisso a pessoa responsável pelos menos imprime e leva até o líde, o líder separa os pedidos para os faturadores onde os mesmos pegam as peças necessárias e levam até os scanners que irão fazer a conferência do pedidos, após isso será emitido nota fiscal dos pedidos e as caixas fechadas e após isso carregando as mesmas no caminhão da transportadora.

![Untitled](https://github.com/YgorKapp/EngSoft/assets/147007735/d499d332-04bd-4325-b7c0-5907f4e91fe6)

### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
------------------------------------------------------------------------------
### 2.2.2.1 Caso de uso expandido "Processo do pedido":
Procedimento geral:<br>
Caso de Uso: processo do pedido.<br>
Atores: Cliente e Funcionários.<br>
Propósito: Processo que o pedido passa dês de a reserva até a entrega.<br>
Descrição: Cliente faz o pedido no site onde o pessoa da expedição recebe o mesmo, fatura, confere, gera a nota e carrega para a transportadora.<br>
Tipo: Primário, essencial.<br>
Referência (as funções básicas): R1.1, R1.2, R1.3, R1.4, R1.5, R1.6, R1.8

![image](https://github.com/YgorKapp/EngSoft/assets/147007735/7a10fe6d-f64f-4f6c-b315-d6cbe9783dd2)

### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Processo do pedido, Item 2.2.2.1:
![image](https://github.com/YgorKapp/EngSoft/assets/147007735/8a326a1b-35bb-410b-a5a3-fda03fb08530)

### [2.2.2.3 Caso de uso expandido "Criação de conta no site":
Procedimento geral:<br>
Caso de Uso: Criação de conta no site.<br>
Atores: Cliente.<br>
Propósito: Criar a conta no site da empresa.<br>
Descrição: O cliente precisa criar a conta no site para poder fazer os pedidos.<br>
Referência (as funções básicas): R1.1, R1.2, R1.3, R1.4

![image](https://github.com/YgorKapp/EngSoft/assets/147007735/8ac6b934-b4d4-4848-a3bc-3ecb92c7073c)

### [2.2.2.4 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Criação de conta no site, Item 2.2.2.3:
![Untitled](https://github.com/YgorKapp/EngSoft/assets/147007735/288911c9-6895-4d7c-8b83-f3370177f7bb)

### [2.2.2.5 Caso de uso expandido "Pagamento do pedido":
Procedimento geral:<br>
Caso de Uso: Pagamento do pedido.<br>
Atores: Cliente.<br>
Propósito: Pagar o pedido feito no site da empresa.<br>
Descrição: O cliente escolhe o que vai comprar e o sistema já compromete o saldo desses itens mas só libera o mesmo para faturamento após o pagamento.<br>
Referência (as funções básicas): R1.1, R1.2, R1.3, R1.4, R1.5, R1.6

![image](https://github.com/YgorKapp/EngSoft/assets/147007735/f8e362e8-f6eb-4b32-8a5c-72e4dd268f0b)

### [2.2.2.6 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Pagamento do pedido, Item 2.2.2.5:
![aaaa](https://github.com/YgorKapp/EngSoft/assets/147007735/476ed3df-d88c-4557-8860-bba16446780f)

## 2.3 Requisitos não-funcionais
### 2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios)
------------------------------------------------------------------------------
### 2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)
------------------------------------------------------------------------------
### 2.3.3 Restrições ao desenho
------------------------------------------------------------------------------
### 2.3.4 Atributos de Qualidade
------------------------------------------------------------------------------
## 2.4 Objetos/Classes
------------------------------------------------------------------------------
### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)
<table style="border-collapse: collapse; width: 100%; color: #000080;">
<tr>
<td style"width: 10%; border: 2px solid black; align=left">
<img src=https://github.com/YgorKapp/EngSoft/blob/main/diagrama%20de%20classes.png?raw=true>
</td>
</tr>
<tr>
<td style"width: 25%; border: 2px solid black; align=right">
@startuml<br>
!theme plain<br>
skin rose<br>
title Diagrama de Classes<br>
<br>
skinparam componentStyle uml2<br>
<br>
class Clientes{<br>
  int id<br>
  String nome<br>
  String endereço<br>
  int CEP<br>
  ..private..<br>
  int CPF/CNPJ<br>
  String e-mail<br>
  int telefône<br>
  -- crypted --<br>
  String password<br>
  ==<br>
  realizarCadastro()<br>
  consultarProduto()<br>
  criarPedido()<br>
  pagarPedido()<br>
}<br>
<br>
class Funcionários{<br>
  String nome<br>
  Int id<br>
  String cargo<br>
  String privilégios<br>
  ..private..<br>
  int CPF<br>
  -- crypted --<br>
  String password<br>
  ==<br>
  ajustarEstoque()<br>
  conferirPedidos()<br>
  emitirNF()<br>
  gerarEtiquetas()<br>
}<br>
<br>
class Produtos{<br>
  String nome<br>
  Int id<br>
  String tipo de Produto<br>
  int ano<br>
  String linha<br>
  ==<br>
  endereçarItem()<br>
  cadastrarItem()<br>
  excluirItem()<br>
}<br>
<br>
class Sistema{<br>
  Acervo<br>
  Lista Clientes<br>
  Lista Funcionários<br>
  Lista Porodutos<br>
  ==<br>
  ajustarEstoque()<br>
  conferirPedidos()<br>
  emitirNF()<br>
  gerarEtiquetas()<br>
  endereçarItem()<br>
  cadastrarItem()v
  excluirItem()<br>
}<br>
Produtos "1..*" -left- "1" Sistema<br>
Clientes "1..*" --- "1" Sistema<br>
Funcionários "1..*" -- "1" Sistema<br>
Clientes "1" --- "1..*" Produtos<br>
Funcionários "1..*" --- "1..*" Produtos<br>
@enduml<br>
</td>
</tr>
</table>
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso)<br>
------------------------------------------------------------------------------<br>
### 2.4.3 Contratos (das Operações do DSS)<br>
------------------------------------------------------------------------------<br>
### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos)<br>
------------------------------------------------------------------------------<br>
## 3 Análise de UCP<br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/ea3d227f-a487-4895-b4a2-b73448261be3><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/456eeb01-7d58-4b26-bc33-e3b17124f7df><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/757ccc80-03a1-49d4-a4c9-69c9d298a163><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/b8bdbcb8-6ea8-4cd8-894c-ceee9efb72fc><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/ee663337-2aac-4e50-bf77-0afb728fc894><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/c52d223c-3353-45ed-b817-ac0a81942488><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/bc90c1af-f7cf-4dbf-8b66-8e12517a8b96><br>
<img src=https://github.com/YgorKapp/EngSoft/assets/147007735/9f76dfa7-fe4d-4c3b-93b9-548c12c149cd><br>
------------------------------------------------------------------------------<br>
## Referências:<br>
## IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.<br>
## IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes — Requirements engineering<br>

