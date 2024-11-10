### Nome do Projeto: **Sistema de Recursos Humanos** 
##### **Nome do Dono do Projeto:** Vinícius Hidalgo de Oliveira
##### **Data:** 09 de novembro, 2024
##### **Empresa/Organização:** Dunder Mifflin / Coderhouse 
##### **Departamento:** Administração de Banco de Dados (DBA)
##### **Versão do Documento:** 1.0

***

## **1. Visão Geral do Projeto**

### 1.1 Objetivo

O objetivo do banco de dados a ser desenvolvido refere-se a criação de um sistema de recursos humanos para a empresa Dunder Mifflin localizada em Scraton | Pensilvânia. Ele terá como foco a migração do modelo atual de inserção e consulta manual dos dados dos funcionários para um sistema informacional e escalável de fácil consulta e manutenção.

### 1.2 Escopo

O escopo deste projeto visa abarcar apenas a inserção e consulta de informações básicas dos funcionários baseadas nas necessidades levantadas com a empresa, não contemplará informações específicas e situacionais. 
1.3 Público-Alvo
O público-alvo deste projeto será o departamento de Recursos Humanos e a diretoria da empresa Dunder Mifflin. 

## **2. Requisitos Funcionais**

### 2.1 Estrutura de Dados

O sistema de banco de dados que será desenvolvido irá modelar um sistema de RH, visando armazenar e gerenciar informações dos funcionários, cargos, departamentos e outras características relacionadas. As principais entidades e tabelas necessárias são descritas abaixo:

* **Funcionários:** Armazena informações sobre os funcionários da empresa, incluindo dados como nome, data de nascimento, departamento, cargo e localização do escritório. 

* **Departamento:** Traz os dados sobre os departamentos da empresa, como vendas e contabilidade, incluindo o gerente responsável por cada departamento.

* **Cargo:** Define os distintos cargos ocupados pelos funcionários, como Vendedor ou Gerente Regional, além de registrar o salário de cada cargo.

* **Localização:** Representa as diferentes localizações físicas dos escritórios, como a filial de Scraton, incluindo a cidade e o endereço completo. 

* **Contato:** Armazena informações de contato dos funcionários, incluindo o tipo de contato (telefone ou e-mail) e o valor específico de cada contato (número de telefone e o endereço de e-mail). 

### 2.2 Relacionamentos

Os relacionamentos entre as entidades traduzem a estrutura organizacional e de informações do sistema de RH a ser implementado. Descrevo abaixo os principais relacionamentos entre as entidades:

* **Funcionário - Departamentos:** Cada funcionário está associado a um único departamento, enquanto cada departamento pode ter vários funcionários. Um departamento também possui um gerente, a qual é um funcionário específico do departamento.

* **Funcionário - Cargo:** Cada funcionário possui um único cargo na empresa, enquanto um cargo pode ser atribuído a múltiplos funcionários. Por exemplo, vários funcionários, poderão ocupar o cargo de “Vendedor”.

* **Funcionário - Localização:** Cada funcionário trabalha em uma única localização (escritório), mas uma localização pode ter vários funcionários inseridos nela. 

* **Funcionário - Contato:** Um funcionário pode ter vários contatos (por exemplo, um telefone e um e-mail), enquanto cada registro de contato pertence a um funcionário.



![Screenshot 2024-11-09 at 9 54 33 PM](https://github.com/user-attachments/assets/f09c315a-a981-41f3-bd1a-a4344f49744c)
