# ☕ Sistema de Cadastro de Funcionários

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

- Sistema desktop desenvolvido em Java para gerenciamento e cadastro de funcionários, aplicando os pilares da Programação Orientada a Objetos (POO) e o padrão de projeto DAO. **NÃO HÁ UTILIZAÇÃO DE NENHUM BANCO DE DADOS NESSA APLICAÇÃO, COM SALVAMENTO ESTRITAMENTE LOCAL E PASSAGEIRO**
> ⚠️ **AVISO IMPORTANTE:** Este é um sistema estritamente acadêmico. 
---

## 🛠️ Funcionalidades

- **C**reate: Cadastro de novos funcionários.
- **R**ead: Listagem e consulta de dados.
- **U**pdate: Atualização de informações cadastradas.
- **D**elete: Remoção de registros do sistema.

---

## 💻 Tecnologias e Conceitos

- **Linguagem:** Java
- **Paradigmas:** Programação Orientada a Objetos (*POO*)
- **Padrão de Arquitetura:** DAO (*Data Access Object*)
- **Dados:** Pré-carregamento de dados para facilitar testes rápidos.

---

## 📂 Estrutura do Projeto

- `CadastroDeFuncionario.java`: Interface/Tela principal e ponto de entrada (`main`).
- `Funcionario.java`: Classe de modelo (entidade e atributos).
- `FuncionarioDAO.java`: Classe responsável pela regra de negócio e operações CRUD.

---

## 🚀 Como executar o projeto

### Pré-requisitos
- **JDK (Java Development Kit)** instalado na máquina (versão 8 ou superior).
- Uma IDE de sua preferência (NetBeans, Eclipse, IntelliJ IDEA, VS Code).

### Passo a passo
1. Clone este repositório:
   ```bash
   git clone https://github.com/fernandotcordova/Cadastro-Funcionario.git
   ```
