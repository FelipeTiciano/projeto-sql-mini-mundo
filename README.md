# 🏢 Projeto SQL – Mini-mundo "empresa_db"

Este projeto consiste na **criação e manipulação de um banco de dados relacional** utilizando **MySQL**, aplicado em um cenário de exemplo para uma empresa.  
Ele abrange **criação de database e tabelas, inserção de dados, consultas, atualizações e exclusões**, seguindo boas práticas de SQL.

---

## 📁 Estrutura dos Arquivos

Os arquivos estão numerados para execução na ordem correta:

| Nº | Arquivo | Descrição |
|----|---------|-----------|
| 01 | `01_create_database.sql` | Cria o database `empresa_db`. |
| 02 | `02_create_tables.sql` | Criação das tabelas `Cliente`, `Produto`, `Pedido` e `ItemPedido`.<br>Inclui `DROP TABLE IF EXISTS` para evitar erros. |
| 03 | `03_insert_data.sql` | Insere dados iniciais nas tabelas (`INSERT INTO`). |
| 04 | `04_select_queries.sql` | Consultas de teste (`SELECT`) com condições, ordenações e `JOIN`s. |
| 05 | `05_update_data.sql` | Atualiza dados existentes nas tabelas (`UPDATE`) com condições específicas. |
| 06 | `06_delete_data.sql` | Remove dados das tabelas (`DELETE`) com condições específicas. |

---

## ⚡ Como Executar

1. Abra o **MySQL Workbench**.  
2. Crie uma conexão com o servidor local:  
   - **Host:** localhost  
   - **Porta:** 3306  
   - **Usuário:** root  
   - **Senha:** sua senha definida na instalação  
3. Abra cada arquivo SQL na **ordem numérica** e clique em **raio (Execute)**.  
4. Verifique as mensagens de execução para garantir que os comandos rodaram corretamente.

> 💡 Dica: os arquivos já incluem `DROP DATABASE` e `DROP TABLE IF EXISTS`, garantindo que podem ser executados do zero sem erros.

---

## 📝 Observações

- Todos os scripts utilizam **aspas simples `'`** corretas para SQL.  
- O projeto segue **boa prática de versionamento**: arquivos separados por funcionalidade.  
- As consultas (`SELECT`) são apenas para testes e visualização de dados inseridos.  
- Esse projeto é ideal para **estudo de manipulação de dados com SQL (DML)**.

---

## 🎯 Objetivo do Projeto

- Aplicar comandos SQL para manipulação de dados reais.  
- Desenvolver scripts completos e funcionais.  
- Integrar conhecimentos de **modelagem, normalização, integridade e DML**.  
- Exercitar **aprendizado autônomo** lidando com erros e mensagens do sistema.
