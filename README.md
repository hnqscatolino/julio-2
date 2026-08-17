# julio-2

# Plataforma de Logística Verde

## Descrição do Projeto

Este projeto consiste em uma **Plataforma de Logística Verde** para rastrear entregas e ajudar empresas a utilizar formas de transporte mais sustentáveis.

O sistema permite acompanhar entregas, visualizar rotas, calcular uma estimativa de emissão de CO₂ e consultar o histórico das entregas realizadas.

---

# Parte 1 — Engenharia de Requisitos

## Requisitos Funcionais

**RF01 — Cadastro de usuários**
O sistema deverá permitir o cadastro e login de usuários.

**RF02 — Cadastro de entregas**
O usuário poderá cadastrar uma nova entrega informando origem, destino e informações do pedido.

**RF03 — Rastreamento de entregas**
O sistema deverá permitir acompanhar a localização e o status da entrega.

**RF04 — Cálculo de emissão de CO₂**
O sistema deverá calcular uma estimativa da quantidade de CO₂ emitida durante o transporte.

**RF05 — Histórico de entregas**
O usuário poderá consultar as entregas já realizadas e seus resultados.

**RF06 — Escolha de rota sustentável**
O sistema poderá sugerir rotas com menor distância ou menor impacto ambiental.

---

## Requisitos Não Funcionais

**Desempenho:**
As principais páginas devem carregar em até 3 segundos em condições normais.

**Segurança:**
As senhas deverão ser armazenadas de forma criptografada e o sistema deverá possuir controle de acesso.

**Confiabilidade:**
Os dados deverão ser armazenados em banco de dados e deverão existir rotinas de backup.

**Portabilidade:**
O sistema deverá funcionar em computadores, tablets e celulares através de navegador.

---

## Interpretação dos Requisitos

A plataforma busca solucionar problemas relacionados ao acompanhamento das entregas e ao impacto ambiental do transporte.

Com o rastreamento, cálculo de emissões e análise das rotas, as empresas poderão organizar melhor suas entregas e buscar alternativas mais sustentáveis.

---

# Parte 2 — Modelagem e Linguagem de Projeto

Para representar o funcionamento do sistema será utilizado um **Diagrama UML de Casos de Uso**.

Os principais atores serão:

* Cliente
* Entregador
* Administrador

As principais funções serão:

* Fazer login;
* Cadastrar entrega;
* Rastrear entrega;
* Atualizar status;
* Consultar histórico;
* Visualizar emissão de CO₂;
* Gerenciar usuários.

---

# Parte 3 — Qualidade, UX e Segurança

## Qualidade e Segurança

A integridade e segurança das informações serão garantidas através de:

* Criptografia de senhas;
* Uso de HTTPS;
* Controle de acesso através de login;
* Diferentes permissões para cliente, entregador e administrador;
* Validação dos dados enviados;
* Backup periódico do banco de dados.

Essas medidas ajudam a evitar perda, alteração e acesso não autorizado aos dados.

---

## Interface do Usuário — UX

A interface será simples e responsiva.

A tela principal apresentará:

* Menu de navegação;
* Lista das entregas;
* Status de cada entrega;
* Botão para cadastrar uma nova entrega;
* Mapa para acompanhamento;
* Informações sobre emissão de CO₂.

A escolha de uma interface simples facilita a utilização do sistema e permite que as principais informações sejam encontradas rapidamente.

### Wireframe da Tela Principal

```text
+------------------------------------------------+
|              LOGÍSTICA VERDE                   |
+------------------------------------------------+
| Início | Entregas | Histórico | Perfil         |
+------------------------------------------------+
|                                                |
|          MINHAS ENTREGAS                       |
|                                                |
|  Pedido #001                                   |
|  Status: Em transporte                         |
|  CO₂ estimado: 2,4 kg                          |
|                                                |
|  [ VER NO MAPA ]                               |
|                                                |
+------------------------------------------------+
|                                                |
|         + NOVA ENTREGA                         |
|                                                |
+------------------------------------------------+
```

### Wireframe de Rastreamento

```text
+------------------------------------------------+
|          RASTREAMENTO DA ENTREGA               |
+------------------------------------------------+
|                                                |
|               [ MAPA ]                         |
|                                                |
|           Origem -------- Destino              |
|                                                |
+------------------------------------------------+
| Pedido: #001                                   |
| Status: Em transporte                          |
| Distância: 20 km                               |
| Emissão estimada: 2,4 kg CO₂                   |
+------------------------------------------------+
```

---

# Parte 4 — Arquitetura, Conectividade e Tecnologias

## Tecnologias

### Front-end

* HTML
* CSS
* JavaScript

Essas tecnologias serão utilizadas para desenvolver as telas e a interação com o usuário.

### Back-end

* Node.js
* Express

O Node.js será responsável pelo processamento das informações e pela comunicação entre o sistema e o banco de dados.

### Banco de Dados

* PostgreSQL

O PostgreSQL será utilizado para armazenar usuários, entregas, rotas e históricos.

---

## Arquitetura

O sistema seguirá uma arquitetura simples dividida em três partes:

**Front-end → Back-end → Banco de Dados**

O front-end envia as solicitações do usuário para o back-end.

O back-end processa as informações e realiza operações no banco de dados.

O banco de dados armazena todas as informações do sistema.

---

## Interoperabilidade

A plataforma poderá utilizar APIs externas para aumentar suas funcionalidades.

### API de Mapas

Será utilizada para:

* Mostrar a localização das entregas;
* Calcular rotas;
* Calcular distâncias;
* Exibir origem e destino.

### API de Geolocalização

Será utilizada para obter a posição do entregador durante o transporte.

### API de Emissões

Poderá ser utilizada para realizar estimativas da emissão de CO₂ de acordo com a distância e o tipo de transporte utilizado.

A comunicação entre o sistema e essas plataformas será realizada através de **APIs REST utilizando JSON**.

---

# Conclusão

A Plataforma de Logística Verde busca melhorar o acompanhamento das entregas e reduzir os impactos ambientais relacionados ao transporte.

O sistema utiliza rastreamento, cálculo de emissões e análise de rotas para auxiliar empresas e usuários na realização de entregas mais eficientes e sustentáveis.
