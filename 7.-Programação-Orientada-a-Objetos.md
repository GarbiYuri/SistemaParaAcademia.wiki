# 🐍 Documentação de Arquitetura Orientada a Objetos (Backend Python)

Este documento descreve o mapeamento estrutural do sistema de gestão de academia para a camada de aplicação backend (utilizando Python e FastAPI). 

A arquitetura foi desenhada não apenas para refletir as tabelas do banco de dados, mas para aplicar os  pilares da **Programação Orientada a Objetos (POO)**. Abaixo, detalhamos como as classes se relacionam e onde cada conceito foi implementado.

---

## Diagrama De Classes
<a href="https://github.com/user-attachments/assets/d4a45ea6-9e66-4cf7-adfe-3a0d2e190b7e" target="_blank">
  <img alt="Academia" src="https://github.com/user-attachments/assets/1ceb32e6-3dd7-4008-aa47-4e7afb70f6d0" />
</a>

---

## 1. Encapsulamento (Proteção de Estado)

O encapsulamento consiste em ocultar os detalhes de implementação e proteger o estado interno de um objeto contra acessos diretos indesejados.

**Onde está aplicado no código?**
* **Atributos Privados:** Na classe `Usuario`, atributos sensíveis estão definidos com duplo *underscore* (`__cpf` e `__senha`), tornando-os privados em Python. O mesmo ocorre com a lista `__exercicios` na classe `Treino`.
* **Getters Seguros (LGPD):** O CPF não pode ser lido cruamente. Criamos um método decorado com `@property def cpf(self)` que atua como um *getter*. Quando a API pede o CPF do aluno, este método retorna a string mascarada (`***.123.***-45`).
* **Setters Controlados:** A senha não é alterada diretamente (`usuario.senha = "123"`). Ela passa pelo método `set_nova_senha()`, garantindo que regras de negócio (como a aplicação de um algoritmo de *hashing*) sejam executadas antes de modificar o estado interno.

---

## 2. Herança (Especialização e Reuso)

A herança define uma relação do tipo **"É UM"** (*is-a*), permitindo que classes filhas herdem características de uma classe pai, promovendo o reuso de código.

**Onde está aplicado no código?**
* **Classe Pai (`Usuario`):** Concentra tudo o que é comum a um ser humano no sistema (ID, Nome, CPF, E-mail, Senha, Data de Nascimento).
* **Classes Filhas (`Aluno` e `Funcionario`):** Ambas herdam de `Usuario`. 
  * O código `class Aluno(Usuario):` indica que o Aluno **é um** Usuário. Ele recebe o construtor da classe pai através de `super().__init__(...)` e adiciona apenas o que é exclusivo do seu escopo comercial (ex: `id_aluno`, `status_matricula`, `plano_adquirido`).
  * Da mesma forma, o `Funcionario` herda os dados pessoais, mas implementa regras corporativas (ex: `valor_hora`).

---

## 3. Polimorfismo (Comportamentos Dinâmicos)

Polimorfismo permite que objetos de diferentes classes derivadas sejam tratados de maneira uniforme através da mesma interface (método), mas respondendo de formas diferentes conforme a sua implementação específica.

**Onde está aplicado no código?**
* **Método `obter_perfil_acesso()`:** 
  * A classe base `Usuario` define esse método retornando `"USUARIO_BASE"`.
  * A classe `Aluno` **sobrescreve** (Override) esse método para retornar `"ALUNO"`.
  * A classe `Funcionario` **sobrescreve** esse método mesclando seu tipo com o seu cargo (ex: retornando `"FUNCIONARIO_PROFESSOR"` ou `"FUNCIONARIO_RECEPCIONISTA"`).
* **Vantagem:** O middleware de segurança da API pode chamar `objeto_logado.obter_perfil_acesso()` sem precisar saber se a pessoa logada é um aluno ou um funcionário; a própria instância sabe como se identificar corretamente.

---

## 4. Associações e Composição (Relação entre Entidades)

Enquanto a herança define "É UM", as associações definem relações do tipo **"TEM UM"** (*has-a*), ligando objetos que colaboram entre si.

**Onde está aplicado no código?**
* **Associação Simples:**
  * **Funcionario e Cargo:** O `Funcionario` recebe um objeto `Cargo` no seu construtor. Ele "tem um" cargo com nome e salário base.
  * **Aluno e Plano:** O `Aluno` recebe um objeto `Plano`, associando a pessoa à sua assinatura financeira.
* **Composição e Classes Associativas (Módulo de Treino):**
  * A relação entre `Treino` e `Exercicio` é de muitos-para-muitos. Para resolver isso via POO, usamos a classe **`ExercicioTreino`** (uma classe associativa ou "pivot").
  * O `ExercicioTreino` junta um `Exercicio` genérico (ex: "Supino") com as métricas do momento (ex: 3 séries de 10 repetições com 20kg).
  * A classe `Treino` atua como agregadora: ela mantém uma lista (`__exercicios: List[ExercicioTreino]`) e expõe métodos controlados (`adicionar_exercicio()`) para manipular essa lista de forma coesa.

---

## 5. Implementação de Referência (Modelos Python)

Abaixo, a representação em código demonstrando as relações explicadas acima:

```python
from datetime import date
from typing import List, Optional

# ==========================================
# 1. CLASSES DE ASSOCIAÇÃO (TEM UM)
# ==========================================

class Cargo:
    def __init__(self, id_cargo: int, nome_cargo: str, salario_base: float):
        self.id_cargo = id_cargo
        self.nome_cargo = nome_cargo
        self.salario_base = salario_base

class Plano:
    def __init__(self, nome: str, descricao: str, preco: float):
        self.nome = nome
        self.descricao = descricao
        self.preco = preco

# ==========================================
# 2. HERANÇA, ENCAPSULAMENTO E POLIMORFISMO
# ==========================================

class Usuario:
    def __init__(self, id_usuario: int, nome: str, cpf: str, email: str, senha: str, data_nascimento: date):
        self.id_usuario = id_usuario
        self.nome = nome
        # ENCAPSULAMENTO: Atributos protegidos para segurança LGPD
        self.__cpf = cpf          
        self.__senha = senha      
        self.email = email
        self.data_nascimento = data_nascimento

    # ENCAPSULAMENTO: Getter que devolve o CPF mascarado
    @property
    def cpf(self) -> str:
        if self.__cpf and len(self.__cpf) == 11:
            return f"***.{self.__cpf[3:6]}.***-{self.__cpf[9:]}"
        return "***.***.***-**"

    # ENCAPSULAMENTO: Setter para manipulação segura da senha
    def set_nova_senha(self, nova_senha: str) -> None:
        self.__senha = nova_senha

    # POLIMORFISMO: Método base que será sobrescrito
    def obter_perfil_acesso(self) -> str:
        return "USUARIO_BASE"


class Aluno(Usuario): # HERANÇA: Aluno 'é um' Usuário
    def __init__(self, id_usuario: int, nome: str, cpf: str, email: str, senha: str, data_nascimento: date, id_aluno: int, plano: Plano, status_matricula: str = "Ativo"):
        super().__init__(id_usuario, nome, cpf, email, senha, data_nascimento)
        self.id_aluno = id_aluno
        self.status_matricula = status_matricula
        self.plano_adquirido = plano # ASSOCIAÇÃO: Aluno 'tem um' Plano

    # POLIMORFISMO: Sobrescrita do método da classe pai
    def obter_perfil_acesso(self) -> str:
        return "ALUNO"


class Funcionario(Usuario): # HERANÇA: Funcionario 'é um' Usuário
    def __init__(self, id_usuario: int, nome: str, cpf: str, email: str, senha: str, data_nascimento: date, id_funcionario: int, cargo: Cargo, valor_hora: float):
        super().__init__(id_usuario, nome, cpf, email, senha, data_nascimento)
        self.id_funcionario = id_funcionario
        self.cargo = cargo # ASSOCIAÇÃO: Funcionario 'tem um' Cargo
        self.valor_hora = valor_hora

    # POLIMORFISMO: Sobrescrita mesclando dados da Associação
    def obter_perfil_acesso(self) -> str:
        return f"FUNCIONARIO_{self.cargo.nome_cargo.upper()}"

# ==========================================
# 3. DOMÍNIO DE TREINOS (COMPOSIÇÃO / AGREGAÇÃO)
# ==========================================

class Exercicio:
    def __init__(self, id_exercicio: int, nome_exercicio: str, grupo_muscular: str):
        self.id_exercicio = id_exercicio
        self.nome_exercicio = nome_exercicio
        self.grupo_muscular = grupo_muscular

# CLASSE ASSOCIATIVA (PIVOT)
class ExercicioTreino:
    def __init__(self, exercicio: Exercicio, series: int, repeticoes: int, carga: float, unidade_carga: str, observacao: str = ""):
        self.exercicio = exercicio # ASSOCIAÇÃO com o domínio de Exercício
        self.series = series
        self.repeticoes = repeticoes
        self.carga = carga
        self.unidade_carga = unidade_carga
        self.observacao = observacao


class Treino:
    def __init__(self, id_treino: int, aluno: Aluno, nome_treino: str, data_criacao: date):
        self.id_treino = id_treino
        self.aluno = aluno # ASSOCIAÇÃO com o Aluno
        self.nome_treino = nome_treino
        self.data_criacao = data_criacao
        self.status = "Ativo"
        
        # COMPOSIÇÃO ENCAPSULADA: A ficha controla os seus itens
        self.__exercicios: List[ExercicioTreino] = [] 

    def adicionar_exercicio(self, exercicio_treino: ExercicioTreino) -> None:
        self.__exercicios.append(exercicio_treino)

    def obter_exercicios(self) -> List[ExercicioTreino]:
        return self.__exercicios