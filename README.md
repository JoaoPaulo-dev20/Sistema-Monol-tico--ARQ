# Sistema Monolítico — Gestão de Clínica Odontológica

## Autor

João Paulo de Albuquerque Alves
## Apresentação

Este projeto foi desenvolvido no contexto da disciplina de Arquitetura de Sistemas, com o propósito de demonstrar a modelagem e implementação de uma solução **monolítica** para gestão de clínica odontológica.

A proposta prioriza simplicidade, clareza e aplicabilidade prática: em uma única aplicação web, o usuário consegue organizar pacientes, equipe clínica, agenda, prontuários e fluxo financeiro.

## Objetivo acadêmico

O sistema atende ao exercício de levantamento e consolidação de requisitos, contemplando:

- definição de funcionalidades centrais de negócio;
- estruturação em camadas (apresentação, lógica e dados);
- identificação de perfis de usuário e controle de acesso;
- visão inicial de evolução arquitetural.

## Funcionalidades implementadas

- Autenticação local com perfis:
  - Administrador
  - Dentista
  - Secretaria
- Cadastro de pacientes com dados essenciais:
  - nome, CPF, telefone, endereço, data de nascimento, alergias e observações
- Cadastro de dentistas
- Cadastro de procedimentos
- Agendamento de consultas com validação de conflito de horário
- Registro de prontuário básico por paciente:
  - histórico de tratamento
  - evolução clínica
  - referência de anexos por URL
- Controle financeiro:
  - forma de pagamento
  - tipo (à vista ou parcelado)
  - número de parcelas
  - status (pago/pendente)
- Dashboard com indicadores operacionais e gerenciais:
  - total de pacientes e dentistas
  - agendamentos em aberto
  - faturamento pago
  - valor a receber
  - pacientes atendidos no mês
  - tratamento mais realizado
- Persistência local em `localStorage`

## Arquitetura adotada

O sistema segue o modelo **monolítico**, com toda a solução concentrada em [index.html](index.html), reunindo:

- Camada de apresentação (HTML + CSS)
- Camada de lógica de negócio (JavaScript)
- Camada de dados local (`localStorage`)

Essa abordagem é adequada para um MVP acadêmico, por reduzir complexidade de infraestrutura e facilitar a análise das decisões de projeto.

## Perfis e acesso

- Usuários padrão: `admin`, `dentista`, `secretaria`
- Senha padrão: `123456`

## Execução

Por ser uma aplicação web estática, basta abrir [index.html](index.html) no navegador.

No VS Code, opcionalmente:

1. Clique com botão direito em [index.html](index.html)
2. Selecione **Open with Live Server**

## Dados de demonstração

O botão **Carregar dados de exemplo** insere registros iniciais para validação rápida das funcionalidades em sala de aula ou apresentação.

## Considerações finais e evolução

Como continuidade natural do trabalho acadêmico, recomenda-se:

- migração para banco relacional (ex.: PostgreSQL);
- backend monolítico (ex.: Node.js + Express);
- autenticação segura com hash de senha;
- suporte a anexos reais no prontuário;
- integração com notificações (e-mail/WhatsApp).
