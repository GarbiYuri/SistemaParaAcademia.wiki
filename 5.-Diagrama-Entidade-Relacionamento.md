# 5. Diagrama Entidade-Relacionamento (DER)

Este espaço apresenta a representação gráfica e o detalhamento completo de todos os fluxos e conexões do banco de dados do **Fatec Acadêmicos**. A modelagem foi desenhada para garantir a integridade das regras de negócio da academia, incluindo o tratamento de menoridade para Alunos e Funcionários.

---

## 🗺️ Modelo Conceitual / Lógico

> ⚠️ **Equipe (Francisco e Miguel):** Utilizem a representação visual abaixo como base para desenhar o diagrama no brModelo ou Draw.io, exportem a imagem, salvem no repositório comum e substituam o link temporário de placeholder abaixo.

![Diagrama Entidade Relacionamento Completo](https://via.placeholder.com/900x500.png?text=Insira+o+Link+da+Imagem+do+seu+DER+Aqui)

---

## 📊 Estrutura Geral de Conexões (Fluxo de Dados)

```text
                                +-----------------------+
                                |      Responsavel      |
                                +-----------------------+
                                   | (1)         (1) |
                                   |                 |
                   é responsável por                 é responsável por
                                   |                 |
                                   v (0,N)           v (0,N)
  +------------------+          +-------+         +-------------+
  |     Usuario      | <== (1)  | Aluno |         | Funcionario |  (N)      +----------------+
  +------------------+          +-------+         +-------------+ <-------- | Registro_Ponto |
    | (1)                         | (1)             | (1)                   +----------------+
    |                             |                 |
    | é                           | realiza         | prescreve
    v                             v                 v
  +------------------+          +-------+         +-------------+
  |   Funcionario    |          | Pagam.| (N)     |   Treino    | (1)
  +------------------+          +-------+         +-------------+
    | (N)                                           | (N)
    |                                               |
    | possui                                        | possui
    v                                               v
  +------------------+                            +-------------+
  |      Cargo       | (1)                        | Exer_Treino | (N)
  +------------------+                            +-------------+
                                                    | (N)
                                                    |
                                                    | contém
                                                    v
                                                  +-------------+
                                                  |  Exercicio  | (1)
                                                  +-------------+

```
## 🔗 Detalhes e Justificativas de Relacionamentos do DER

Para garantir a consistência do banco de dados e o correto funcionamento das regras de negócio do **Fatec Acadêmicos**, cada relacionamento mapeado no diagrama foi estruturado sob as seguintes justificativas de modelagem:

### 1. Herança e Especialização de Usuário

* **`Usuario (1)` <─── é ───> `(1) Aluno`**
  * **Tipo de Relacionamento:** Especialização (1:1 / Opcional para Usuario, Obrigatório para Aluno)
  * **Justificativa:** Adotamos o conceito de herança para centralizar dados comuns (como e-mail, CPF, senha criptografada, nome e data de nascimento). Isso evita que dados cadastrais e de login sejam duplicados caso um usuário possua múltiplos papéis, além de unificar e simplificar o microsserviço de autenticação e controle de sessões.

* **`Usuario (1)` <─── é ───> `(1) Funcionario`**
  * **Tipo de Relacionamento:** Especialização (1:1 / Opcional para Usuario, Obrigatório para Funcionario)
  * **Justificativa:** Semelhante à relação com Aluno. O funcionário é uma especialização da entidade `Usuario`, herdando toda a lógica de login e dados básicos, mantendo apenas informações exclusivas de trabalho (cargo e valor hora) na tabela `Funcionario`.

### 2. Controle de Menoridade e Responsabilidade Legal

* **`Responsavel (1)` <─── é responsável por ───> `(0,N) Aluno`**
  * **Tipo de Relacionamento:** 1:N (Opcional para Aluno, Opcional para Responsavel)
  * **Justificativa:** Um responsável legal pode matricular e responder por mais de um aluno menor de idade na academia (ex: pais com múltiplos filhos matriculados). Para alunos maiores de 18 anos, este relacionamento não é criado, deixando a chave estrangeira `id_responsavel` na tabela `Aluno` como nula (`NULL`).

* **`Responsavel (1)` <─── é responsável por ───> `(0,N) Funcionario`**
  * **Tipo de Relacionamento:** 1:N (Opcional para Funcionario, Opcional para Responsavel)
  * **Justificativa:** Como determinamos que funcionários também podem ser menores de idade (como Jovens Aprendizes na recepção), a mesma tabela `Responsavel` é reaproveitada. O vínculo na tabela `Funcionario` só existe e é obrigatório para colaboradores com menos de 18 anos.

### 3. Operacional Administrativo, Financeiro e Ponto

* **`Cargo (1)` <─── possui ───> `(N) Funcionario`**
  * **Tipo de Relacionamento:** 1:N (Obrigatório para Funcionario, Opcional para Cargo)
  * **Justificativa:** Um cargo específico cadastrado no sistema (ex: "Recepcionista") pode ser associado a muitos funcionários contratados pela academia. Cada funcionário ativo deve possuir exatamente um cargo atribuído para que o sistema saiba quais são suas permissões salariais e de tela.

* **`Funcionario (1)` <─── registram ───> `(N) Registro_Ponto`**
  * **Tipo de Relacionamento:** 1:N (Obrigatório para Registro_Ponto, Opcional para Funcionario)
  * **Justificativa:** Para manter um histórico detalhado e o controle de banco de horas (exigido na Tela de Funcionário), cada colaborador registrará múltiplos pontos de entrada e saída ao longo do mês, mas cada ponto inserido pertence estritamente a um único funcionário.

* **`Aluno (1)` <─── realiza ───> `(N) Pagamento`**
  * **Tipo de Relacionamento:** 1:N (Obrigatório para Pagamento, Opcional para Aluno)
  * **Justificativa:** O aluno gera transações periódicas (mensalidades, taxas ou check-ins de parceiros como Gympass). Cada transação financeira registrada na tabela `Pagamento` deve estar associada estritamente a um único aluno para que a recepção consiga validar o acesso na catraca.

### 4. Prescrição e Estruturação de Treinos

* **`Aluno (1)` <─── recebe ───> `(N) Treino`**
  * **Tipo de Relacionamento:** 1:N (Obrigatório para Treino, Opcional para Aluno)
  * **Justificativa:** Um aluno pode acumular um histórico de fichas de treino passadas no sistema (evolução física), mas cada ficha de treino ativa ou arquivada é personalizada e pertence estritamente a um único aluno por vez.

* **`Funcionario [Professor] (1)` <─── prescreve ───> `(N) Treino`**
  * **Tipo de Relacionamento:** 1:N (Obrigatório para Treino, Opcional para Funcionario)
  * **Justificativa:** Apenas colaboradores com atribuições de professor/instrutor podem prescrever treinos. Cada ficha de treino gerada armazena o ID do funcionário que a criou, permitindo que o aluno saiba qual profissional montou sua rotina física.

* **`Treino (1)` <─── possui ───> `(N) Exercicio_Treino`** e **`Exercicio (1)` <─── contém em ───> `(N) Exercicio_Treino`**
  * **Tipo de Relacionamento:** N:N (Muitos para Muitos, resolvido pela tabela associativa `Exercicio_Treino`)
  * **Justificativa:** Um treino possui vários exercícios e um exercício genérico (ex: "Agachamento Livre") pode fazer parte do treino de múltiplos alunos. Para evitar campos com dados misturados e manter a Primeira Forma Normal (1FN), a tabela intermediária `Exercicio_Treino` gerencia essa associação, guardando as séries, repetições e cargas exclusivas de cada exercício dentro daquele treino.