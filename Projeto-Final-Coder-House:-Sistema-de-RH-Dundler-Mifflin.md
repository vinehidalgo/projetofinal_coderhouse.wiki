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

### 2.3 Regras de Negócio

As regras apresentadas a seguir definem as condições e restrições que o banco de dados deve respeitar para garantir a integridade dos dados e o cumprimento das políticas da empresa. Essas regras ajudarão a manter a consistência e a integridade dos dados no banco de dados, assegurando que todas as informações sejam registradas linhadas às necessidades organizacionais. Para o sistema de RH a ser desenvolvido, as principais regras de negócio são:

* **Obrigatoriedade de atribuição de departamento e cargo:** cada funcionário deve estar obrigatoriamente associado a um departamento e a um cargo. Isso garante que nenhum funcionário fique sem estar alocado em um setor e sem uma posição definida.

* **Gerente único por Departamento:** cada departamento deve ter apenas um gerente. Um funcionário que será gerente de um departamento não poderá estar gerenciando outro departamento simultaneamente.

* **Obrigatoriedade de contato:** cada funcionário deve ter pelo menos uma forma de contato registrada, seja um e-mail ou um telefone, para garantir que ele possa ser contactado pela empresa.

* **Exclusão em cascata para contatos:** ao excluir um funcionário, todos os contatos associados a ele também deverão ser excluídos automaticamente para evitar dados órfãos.

* **Localização única por funcionários:** cada funcionário deve ser designado a uma única localização física (escritório). Funcionários não poderão ser registrados em múltiplas localizações simultaneamente. 

## **3.0  Estrutura de Dados**

### 3.1 Modelo de Dados lógico

O modelo lógico de dados define as entidades, atributos e relacionamentos do sistema de RH que será desenvolvido para a Dunder Mifflin. Este modelo organiza as entidades e seus relacionamentos de forma que seja possível entender a estrutura e a lógica dos dados a serem armazenados no sistema.

### Entidades e Atributos

#### Funcionário

##### Atributos:

`id_funcionario:` Identificador único do funcionário.

`nome:` Nome completo do funcionário.

`data_nascimento:` Data de nascimento do funcionário.

`id_departamento:` Identificador do departamento ao qual o funcionário pertence.

`id_cargo:` Identificador do cargo que o funcionário ocupa.

`id_localizacao:` Identificador da localização onde o funcionário trabalha.


##### Relacionamentos:

Cada funcionário pertence a um único departamento, ocupa um único cargo e está alocado em uma única localização.
Um funcionário pode ter vários contatos.

#### Departamento

##### Atributos:

`id_departamento:` Identificador único do departamento.

`nome_departamento:` Nome do departamento.

`id_gerente:` Identificador do gerente do departamento (referência a um funcionário).

##### Relacionamentos:

Um departamento pode ter vários funcionários, mas possui um único gerente (funcionário).

#### Cargo

##### Atributos:

`id_cargo:` Identificador único do cargo.

`titulo_cargo:` Título do cargo (ex.: Vendedor, Gerente Regional).

`salario:` Salário associado ao cargo.

##### Relacionamentos:

Um cargo pode ser ocupado por vários funcionários, mas cada funcionário ocupa apenas um cargo.

#### Localização

##### Atributos:

`id_localizacao:` Identificador único da localização.

`cidade:` Nome da cidade onde está localizado o escritório.

`endereco:` Endereço completo do escritório.

##### Relacionamentos:

Uma localização pode ter vários funcionários alocados, mas cada funcionário está em uma única localização.

#### Contato

##### Atributos:

`id_contato:` Identificador único do contato.

`id_funcionario:` Identificador do funcionário ao qual o contato pertence.

`tipo_contato:` Tipo do contato (ex.: Telefone, E-mail).

`valor_contato:` Valor específico do contato (ex.: número de telefone, endereço de e-mail).

##### Relacionamentos:

Cada contato está associado a um único funcionário, mas um funcionário pode ter vários contatos.

### 3.2 Modelo de Dados Físico

O modelo de dados físico define a estrutura de armazenamento do banco de dados, incluindo os tipos de dados e indexações para otimizar o desempenho do sistema, ele está representado graficamente abaixo:

<img width="808" alt="Screenshot 2024-11-09 at 8 56 44 PM" src="https://github.com/user-attachments/assets/8a3ba64a-4666-4dd9-a71e-432822a63bec">

__Diagrama de Entidade e Relacionamento desenvolvida no drawSQL__
Consulta na íntegra através do link: [acesse aqui](https://bit.ly/der_coderhouseviniciushidalgo)

Diagrama de Entidade e Relacionamento desenvolvida no MySQL através do Workbench após a criação do banco de dados e das tabelas correlacionadas:

![Screenshot 2024-11-09 at 9 54 33 PM](https://github.com/user-attachments/assets/f09c315a-a981-41f3-bd1a-a4344f49744c)

#### Tipos de Dados

**INT:** Utilizado para chaves primárias e estrangeiras (`id_funcionario`, `id_departamento`, `id_cargo`, `id_localizacao`, `id_contato`), pois os identificadores são valores inteiros únicos.

**VARCHAR:** Usado para armazenar textos curtos como nomes (`nome`, `nome_departamento`, `titulo_cargo`, `cidade`, `endereco`, `tipo_contato`, `valor_contato`).

**DATE:** Usado para armazenar datas, como `data_nascimento`.

**DECIMAL(10, 2):** Utilizado para o campo `salario` em cargos, permitindo o armazenamento de valores monetários com precisão.

#### Indexações

**Chaves Primárias:** Cada tabela possui uma chave primária (`id_funcionario`, `id_departamento`, `id_cargo`, `id_localizacao`, `id_contato`), o qual é automaticamente indexada para otimizar o acesso aos registros.

**Chaves Estrangeiras:** As chaves estrangeiras (`id_departamento`, `id_cargo`, `id_localizacao`, `id_gerente`, `id_funcionario` em contatos) garantem a integridade referencial entre as tabelas, permitindo ações como exclusão em cascata ou definição de valores como `NULL` ao excluir registros referenciados.

