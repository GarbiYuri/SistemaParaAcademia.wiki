# 📖 Racional Técnico: Como as Views Serão Utilizadas no Sistema

Esta documentação detalha a estratégia de arquitetura adotada para a consumo das **Views (Visões Relacionais)** na aplicação de gestão da academia. O objetivo principal é servir de guia para o desenvolvimento do backend (**FastAPI**) e do frontend (**HTML/JS/Mobile**), garantindo um padrão claro de integração entre o Banco de Dados Relacional e as Regras de Negócio.

---

## 🎯 1. Objetivos da Arquitetura baseada em Views

O uso de Views nesta aplicação foi projetado para resolver três desafios principais de engenharia de software:

1. **🔒 Segurança por Design e Conformidade com a LGPD (RNF03):**
   * Evita o envio de colunas contendo *hashes* de biometria facial, impressões digitais, senhas criptografadas e CPFs para a camada de frontend.
   * Ouve a necessidade de mascaramento de dados críticos (ex: números de cartão de crédito) diretamente no SGBD antes de chegar à API.

2. **⚡ Alta Performance e Redução de Latência (RNF01):**
   * Centraliza comandos `JOIN` complexos de 4 a 7 tabelas diretamente no motor da base de dados.
   * Otimiza a execução de consultas frequentes no aplicativo móvel do aluno (como a busca de fichas de treino), mantendo a latência da API abaixo do limite estipulado de 500ms.

3. **🧱 Desacoplamento e Clean Architecture:**
   * A API consulta a View como se fosse uma tabela simples (`SELECT * FROM vw_... WHERE id = ...`), eliminando a necessidade de construir *queries* extensas via ORM ou SQL puro no código Python.

---

## 🛠️ 2. Mapeamento Funcional e Fluxo de Uso por Módulo

---

### 👨‍💼 Módulo 1: Gestão de Funcionários & RH

#### 📌 `VIEW_FUNC_01` (`vw_funcionarios_publico`)
* **Como pretendo utilizar:** Quando o aluno navega pelo app para escolher um personal trainer ou visualizar quem elaborou sua ficha de treino, a API faz a leitura dessa View.
* **Fluxo da Aplicação:** `App Aluno` ➔ `GET /api/v1/instrutores/publico` ➔ `vw_funcionarios_publico`.
* **Justificativa de Uso:** Exibe apenas nome, e-mail institucional e cargo, protegendo o salário por hora, CPF e biometrias do colaborador de acessos indevidos.

#### 📌 `VIEW_FUNC_02` (`vw_funcionarios_ponto_cargo`)
* **Como pretendo utilizar:** Utilizada no módulo de Recursos Humanos do painel administrativo para fechamento de folha de pagamento e monitoramento do cumprimento de carga horária.
* **Fluxo da Aplicação:** `Painel Gerencial` ➔ `GET /api/v1/gerencia/pontos` ➔ `vw_funcionarios_ponto_cargo`.
* **Justificativa de Uso:** Calcula o tempo trabalhado por entrada/saída (`TIMEDIFF`) já integrado ao salário base e valor por hora, poupando processamento do servidor backend.

#### 📌 `VIEW_FUNC_03` (`vw_professores_treinos_exercicios`)
* **Como pretendo utilizar:** No painel da coordenação de educação física, para auditar a qualidade, variedade e quantidade de fichas montadas pelos professores ativos.
* **Fluxo da Aplicação:** `Painel Coordenação` ➔ `GET /api/v1/professores/{id}/treinos-prescritos` ➔ `vw_professores_treinos_exercicios`.
* **Justificativa de Uso:** Conecta o professor responsável até o detalhe do exercício (séries, repetições e cargas) em um único ponto de consulta.

#### 📌 `VIEW_FUNC_04` (`vw_funcionarios_responsaveis`)
* **Como pretendo utilizar:** Utilizada no cadastro de RH para listar colaboradores menores de idade (como aprendizes/estagiários) e seus respectivos tutores legais.
* **Fluxo da Aplicação:** `Painel RH` ➔ `GET /api/v1/gerencia/funcionarios/menores-idade` ➔ `vw_funcionarios_responsaveis`.
* **Justificativa de Uso:** Agiliza a busca de contatos de emergência e validação jurídica de contratos de menor de idade.

---

### 🎓 Módulo 2: Portal e Aplicativo do Aluno

#### 📌 `VIEW_ALUNO_01` (`vw_aluno_financeiro_limitado`)
* **Como pretendo utilizar:** Alimentar a aba de histórico de pagamentos e mensalidades no aplicativo móvel do aluno.
* **Fluxo da Aplicação:** `App Aluno` ➔ `GET /api/v1/alunos/meus-pagamentos` ➔ `vw_aluno_financeiro_limitado`.
* **Justificativa de Uso:** Retorna o histórico de cobranças e o titular do cartão exibindo apenas os 4 últimos dígitos do cartão (`****-****-****-1234`), em total conformidade com os padrões de segurança de meios de pagamento (PCI-DSS).

#### 📌 `VIEW_ALUNO_02` (`vw_aluno_fichas_treino`)
* **Como pretendo utilizar:** É a View mais requisitada da aplicação. Serve a tela principal de execução do treino, onde o aluno consulta a lista de exercícios do dia (Treino A, B, C), séries, repetições e carga recomendada.
* **Fluxo da Aplicação:** `App Aluno (Execução de Treino)` ➔ `GET /api/v1/alunos/meu-treino` ➔ `vw_aluno_fichas_treino`.
* **Justificativa de Uso:** Consolida a relação N:M entre Treino, Exercícios e o Professor em um formato tabular otimizado para renderização rápida em tela *mobile*.

#### 📌 `VIEW_ALUNO_03` (`vw_alunos_responsaveis`)
* **Como pretendo utilizar:** Utilizada na recepção e no sistema de matrículas para checar o responsável legal de alunos menores de 18 anos.
* **Fluxo da Aplicação:** `Sistema Recepção` ➔ `GET /api/v1/recepcao/alunos/menores-idade` ➔ `vw_alunos_responsaveis`.
* **Justificativa de Uso:** Permite rápida consulta a dados de autorização contratual, verificação de pendências ou contatos de emergência no balcão da academia.

---

### 🏢 Módulo 3: Painel Gerencial & Recepção

#### 📌 `VIEW_ACAD_01` (`vw_dashboard_gerencial_completo`)
* **Como pretendo utilizar:** Alimenta os gráficos e indicadores (KPIs) financeiros do painel do Gerente, mostrando o fluxo de entradas e as contas bancárias ativas cadastradas para recebimento.
* **Fluxo da Aplicação:** `Dashboard Gerente` ➔ `GET /api/v1/gerencia/dashboard-completo` ➔ `vw_dashboard_gerencial_completo`.
* **Justificativa de Uso:** Restrita estritamente ao perfil administrativo (RF08), entregando uma visão holística consolidada entre caixa operante, pagamentos e dados das instituições bancárias.

#### 📌 `VIEW_ACAD_02` (`vw_busca_usuarios_ordenados`)
* **Como pretendo utilizar:** Alimenta o campo de pesquisa global (autocomplete/lookup) na recepção ou catraca de entrada para localização ágil de cadastros por Nome ou E-mail.
* **Fluxo da Aplicação:** `Campo de Busca Recepção` ➔ `GET /api/v1/recepcao/usuarios/buscar?q={termo}` ➔ `vw_busca_usuarios_ordenados`.
* **Justificativa de Uso:** Padroniza a ordenação alfabética e unifica a busca entre Alunos e Funcionários em uma única requisição, identificando o tipo de perfil e o status da matrícula.

---

## 🔒 3. Políticas de Acesso e Segurança Aplicadas no Backend

Para assegurar que o uso das Views respeite o requisito **RF08 (Níveis de Permissão)**, a API em **FastAPI** implementará middlewares de verificação de escopo (*OAuth2 / JWT Token*):

| Nível de Acesso (Role) | Identificadores de Views Autorizadas para Consulta |
| :--- | :--- |
| **Aluno** | `VIEW_FUNC_01`, `VIEW_ALUNO_01`, `VIEW_ALUNO_02` |
| **Professor** | `VIEW_FUNC_01`, `VIEW_FUNC_03`, `VIEW_ALUNO_02` |
| **Recepcionista** | `VIEW_FUNC_01`, `VIEW_ALUNO_01`, `VIEW_ALUNO_03`, `VIEW_ACAD_02` |
| **Gerente / Admin** | **Todas as Views** (`VIEW_FUNC_01` até `VIEW_ACAD_02`) |