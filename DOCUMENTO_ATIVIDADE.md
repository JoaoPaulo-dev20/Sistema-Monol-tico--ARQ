# Documento Técnico — Atividade 1

## 1) Requisitos Funcionais (RF)

### RF01 — Autenticação de usuários
O sistema deve permitir login por usuário e senha para acesso às funcionalidades.

### RF02 — Gestão de perfis de acesso
O sistema deve diferenciar permissões por perfil (Administrador, Dentista, Secretária).

### RF03 — Cadastro de pacientes
O sistema deve cadastrar, listar e excluir pacientes com os campos:
- nome
- telefone
- endereço
- data de nascimento
- CPF
- observações
- alergias

### RF04 — Prontuário digital
O sistema deve permitir registrar histórico clínico do paciente:
- evoluções
- tratamentos
- observações clínicas
- anexos (fotos/radiografias — inicialmente como referência textual/URL)

### RF05 — Cadastro de dentistas
O sistema deve cadastrar e manter dados dos dentistas (nome, CRO, especialidade, contato).

### RF06 — Cadastro de procedimentos
O sistema deve cadastrar procedimentos odontológicos (nome, valor, duração, descrição).

### RF07 — Agenda e agendamentos
O sistema deve permitir:
- agendar consulta
- visualizar agenda por data
- atualizar status do atendimento (Agendado, Concluído, Cancelado)
- validar conflito de horário de paciente e dentista

### RF08 — Controle financeiro
O sistema deve registrar:
- valor da consulta/procedimento
- forma de pagamento (à vista/parcelado, pix, cartão etc.)
- status (Pago/Pendente)
- valores recebidos no mês e valores a receber

### RF09 — Relatórios gerenciais
O sistema deve gerar indicadores de:
- pacientes atendidos no mês
- tipos de tratamento mais realizados
- faturamento recebido e pendente

### RF10 — Painel visual (dashboard)
O sistema deve exibir visão resumida com métricas e informações de agenda.

### RF11 — Acesso web
O sistema deve funcionar via navegador, sem necessidade de instalação local.

### RF12 — Módulo futuro (estoque)
O sistema deve prever evolução para módulo de estoque de materiais e insumos.

---

## 2) Requisitos Não Funcionais (RNF)

### RNF01 — Segurança
- autenticação obrigatória
- controle de autorização por perfil
- proteção de dados sensíveis dos pacientes

### RNF02 — Usabilidade
- interface simples e intuitiva
- baixa curva de aprendizado para usuários não técnicos

### RNF03 — Responsividade
- layout adaptável para desktop e tablets

### RNF04 — Disponibilidade
- sistema acessível via navegador com boa estabilidade

### RNF05 — Desempenho
- carregamento rápido das telas principais (cadastros, agenda e dashboard)

### RNF06 — Manutenibilidade
- organização por camadas (apresentação, lógica e dados)
- código modular para facilitar evolução

---

## 3) Módulos Principais

1. **Autenticação e Controle de Acesso**
2. **Pacientes e Prontuários**
3. **Dentistas e Equipe**
4. **Agenda e Atendimentos**
5. **Procedimentos**
6. **Financeiro**
7. **Relatórios e Dashboard**
8. **Estoque (fase futura)**

---

## 4) Usuários do Sistema

### Administrador
- acesso total
- gestão de usuários e relatórios estratégicos

### Dentista
- consulta agenda
- atualiza prontuário
- registra evoluções e conclusão de atendimentos

### Secretária
- cadastro de pacientes
- agendamentos
- lançamentos financeiros básicos

---

## 5) Design e Arquitetura de Software (Monolítica)

## 5.1 Modelo de arquitetura
Arquitetura **Monolítica**: front-end, regras de negócio e persistência reunidos em um único sistema.

## 5.2 Tecnologias possíveis
- Front-end: HTML, CSS, JavaScript
- Back-end (evolução): Node.js + Express
- Banco de dados (evolução): PostgreSQL ou MySQL

## 5.3 Divisão em camadas
1. **Apresentação**: telas, formulários e tabelas
2. **Lógica**: validações, regras de agenda, cálculos financeiros
3. **Dados**: `localStorage` (MVP) e banco relacional (futuro)

## 5.4 Organização do código em classes (proposta)

### Classe `Paciente`
- **Atributos**: `id`, `nome`, `telefone`, `endereco`, `dataNascimento`, `cpf`, `alergias`, `observacoes`
- **Métodos**: `validar()`, `atualizarDados()`, `adicionarEvolucao()`

### Classe `Prontuario`
- **Atributos**: `id`, `pacienteId`, `historicoTratamentos`, `evolucoes`, `anexos`, `ultimaAtualizacao`
- **Métodos**: `registrarEvolucao()`, `adicionarAnexo()`, `listarHistorico()`

### Classe `Dentista`
- **Atributos**: `id`, `nome`, `cro`, `especialidade`, `telefone`
- **Métodos**: `validarCRO()`, `atualizarPerfil()`

### Classe `Procedimento`
- **Atributos**: `id`, `nome`, `valor`, `duracaoMin`, `descricao`
- **Métodos**: `calcularValor()`, `atualizarProcedimento()`

### Classe `Agendamento`
- **Atributos**: `id`, `pacienteId`, `dentistaId`, `procedimentoId`, `data`, `hora`, `status`
- **Métodos**: `validarConflito()`, `confirmar()`, `cancelar()`, `concluir()`

### Classe `Pagamento`
- **Atributos**: `id`, `agendamentoId`, `formaPagamento`, `valor`, `status`, `dataPagamento`, `parcelas`
- **Métodos**: `registrar()`, `marcarComoPago()`, `calcularSaldo()`

### Classe `Usuario`
- **Atributos**: `id`, `nome`, `email`, `senhaHash`, `perfil`, `ativo`
- **Métodos**: `autenticar()`, `temPermissao()`, `alterarSenha()`

### Classe `RelatorioService`
- **Atributos**: `periodoInicial`, `periodoFinal`
- **Métodos**: `gerarFaturamento()`, `gerarAtendimentosMes()`, `gerarProcedimentosMaisRealizados()`

## 5.5 Relacionamentos principais
- `Paciente 1..1 Prontuario`
- `Paciente 1..N Agendamento`
- `Dentista 1..N Agendamento`
- `Procedimento 1..N Agendamento`
- `Agendamento 1..N Pagamento`
- `Usuario` controla permissões de acesso aos módulos

---

## 6) Comparação com o sistema atual (`index.html`)

## Já implementado no MVP
- cadastro de pacientes
- cadastro de dentistas
- cadastro de procedimentos
- agendamentos com validação de conflito
- controle financeiro básico
- dashboard com métricas
- execução 100% via navegador
- arquitetura monolítica em arquivo único

## Pendências para aderir totalmente à atividade
- login e perfis de usuário
- prontuário clínico completo (evolução, histórico, anexos)
- campo de endereço no paciente
- relatórios mensais mais detalhados
- lembretes por WhatsApp/e-mail (integração externa)
- versão online com backend e banco para acesso remoto real

---

## 7) Próxima etapa recomendada (mantendo no mesmo index)

1. Adicionar módulo de **login local** (simulado) com perfis.
2. Criar aba de **Prontuário** vinculada ao paciente.
3. Incluir campo **endereço** no cadastro de paciente.
4. Criar seção de **relatórios mensais** no dashboard.
5. Manter tudo no mesmo `index.html` nesta fase da disciplina.
