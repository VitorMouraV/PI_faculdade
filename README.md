# Sistema de agendamentos por profissional

Projeto acadêmico em equipe. O sistema permite que o cliente escolha um profissional, um serviço e um horário disponível. A área administrativa reúne os agendamentos, o cadastro dos profissionais e um relatório de volume por data.

## Como o projeto usa dados

O banco MySQL relaciona clientes, profissionais, serviços e agendamentos. No relatório administrativo, a consulta filtra os registros com o status `scheduled`, agrupa por data e conta os agendamentos. O painel apresenta as 30 datas mais recentes encontradas pela consulta. [Consultar a implementação do relatório](projetoSenac/app.py#L573)

## Explore o projeto

- **Começar.** A documentação da equipe descreve como instalar as dependências, preparar o banco e iniciar o Flask. [Abrir o guia de instalação e uso](projetoSenac/README.md)
- **Banco de dados.** O script SQL cria as tabelas e os relacionamentos usados pela aplicação. [Abrir o esquema MySQL](projetoSenac/db_schema.sql)
- **Interface.** Os modelos HTML incluem a página de agendamento e o relatório administrativo. [Ver os modelos HTML](projetoSenac/templates)
- **Autoria.** A documentação original identifica os integrantes do projeto acadêmico. [Conhecer a equipe](projetoSenac/README.md#integrantes)
