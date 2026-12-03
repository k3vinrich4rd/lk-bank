# LkBank
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

LkBank é um projeto colaborativo desenvolvido por **dois estudantes**, Kevin Richard (Desenvolvedor Júnior) e Lucy (Desenvolvedora Júnior), como parte de sua jornada de aprendizado em programação. O projeto é escrito em **Java** e segue os princípios do paradigma de **Orientação a Objetos (OO)**.

O principal objetivo deste projeto é consolidar e aplicar conhecimentos adquiridos em cursos das plataformas [Alura](https://www.alura.com.br/) e [Udemy](https://www.udemy.com/), servindo como base de estudos, prática e experimentação.

## 🎓 Sobre os Autores

- **Kevin Richard** – Estudante de Desenvolvimento de Software
- **Lucy** – Estudante de Desenvolvimento de Software

## 📚 Cursos Utilizados como Referência

- **Java OO:** Entendendo a Orientação a Objetos
- **Java Polimorfismo:** Entenda Herança e Interfaces
- **Java Exceções:** Aprenda a Criar, Lançar e Controlar Exceções
- **Java e java.lang:** Programe com as classes Object e String
- **Java e java.util:** Coleções, Wrappers e Lambda Expressions

## 🚀 Funcionalidades

- Depósito em conta
- Saque de valores
- Transferência entre contas

```mermaid
classDiagram
direction TB
    class ContaService {
	    +Sacar(double Saldo, double ValorSaque)
	    +Depositar(double Saldo, double ValorDeposito))
	    +Transferir(double Saldo, double ValorTransferencia))
    }

    class ContaServiceImpl {
	    -int numeroConta
	    -String nomeTitular
	    -double saldo
	    -String CPF
    }

    class ContaCorrente {
    }

	<<Interface>> ContaService
	<<Abstract>> ContaServiceImpl

    ContaServiceImpl <|-- ContaService
    ContaCorrente -- ContaServiceImpl
```


## 👨‍💻 Como Contribuir

. Faça um fork deste repositório: [LkBank](https://github.com/k3vinrich4rd/lk-bank)
. Crie uma branch para sua feature: `git checkout -b minha-feature`
. Faça commit das suas alterações: `git commit -m 'Adiciona nova feature'`
. Faça push para a branch: `git push origin minha-feature`
. Abra um Pull Request

## 📎 Links Úteis

- [Repositório no GitHub](https://github.com/k3vinrich4rd/lk-bank)

## O que pratiquei aqui
- Interface `ContaService` e implementação `ContaServiceImpl` (depósito, saque e transferência)
- Exceção própria `SaldoInsuficienteException` e enum de mensagens
- Teste da conta em `service/ContaTeste.java`

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/Application.java`.

## Por onde começar a ler
- [`src/service/ContaService.java`](src/service/ContaService.java) — contrato
- [`src/service/ContaServiceImpl.java`](src/service/ContaServiceImpl.java) — implementação
- [`src/Application.java`](src/Application.java) — exemplo executável

## O que eu faria diferente hoje
- Testes JUnit 5 para saque, depósito e transferência, e `BigDecimal` para dinheiro.
- Maven e Java moderno com `record`.
