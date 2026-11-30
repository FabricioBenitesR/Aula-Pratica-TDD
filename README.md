# Aula Prática de TDD

Exercício prático de **Test-Driven Development (TDD)** em Java, baseado no exemplo clássico do livro *Test-Driven Development: By Example*, de Kent Beck (Capítulos 1 a 11), seguindo o [roteiro](https://github.com/mtov/AulaPraticaTDD) do Prof. Marco Tulio Valente.

**Autor:** Carlos Fabricio Benites Rodríguez ([@FabricioBenitesR](https://github.com/FabricioBenitesR))

## Objetivo

Reproduzir uma sessão de desenvolvimento orientada por testes, seguindo o ciclo:

1. **Vermelho:** escrever um teste que falha.
2. **Verde:** escrever o código mínimo para o teste passar.
3. **Refactor:** eliminar duplicação e melhorar o design, mantendo os testes verdes.

## Ferramentas

- Java
- JUnit 5
- Eclipse IDE
- Git e GitHub

## Estrutura do projeto

```
src/
└── tdd/
    ├── Money.java
    └── MoneyTest.java
```

## Evolução do design

O exercício parte de uma classe `Dollar` simples e chega a uma única classe `Money`:

1. `Dollar` com multiplicação (`times`).
2. `Dollar` imutável: `times` passa a retornar um novo objeto.
3. Implementação de `equals` e atributo `amount` privado.
4. Criação da classe `Franc`.
5. Criação da superclasse `Money`, com `amount` e `equals` compartilhados.
6. `equals` passa a comparar também a classe dos objetos.
7. Métodos fábrica `Money.dollar()` e `Money.franc()`.
8. Introdução do conceito de moeda (`currency()`).
9. Construtor movido para `Money`.
10. Eliminação das subclasses `Dollar` e `Franc`.

## Código final

```java
class Money {
    protected int amount;
    private String currency;

    Money(int amount, String currency) {
        this.amount = amount;
        this.currency = currency;
    }

    static Money dollar(int amount) {
        return new Money(amount, "USD");
    }

    static Money franc(int amount) {
        return new Money(amount, "CHF");
    }

    String currency() {
        return currency;
    }

    Money times(int multiplier) {
        return new Money(amount * multiplier, currency);
    }

    public boolean equals(Object object) {
        Money money = (Money) object;
        return amount == money.amount && currency().equals(money.currency());
    }
}
```

## Testes

```java
@Test
public void testMultiplication() {
    Money five = Money.dollar(5);
    assertEquals(Money.dollar(10), five.times(2));
    assertEquals(Money.dollar(15), five.times(3));
}

@Test
public void testEquality() {
    assertTrue(Money.dollar(5).equals(Money.dollar(5)));
    assertFalse(Money.dollar(5).equals(Money.dollar(6)));
    assertFalse(Money.franc(5).equals(Money.dollar(5)));
}

@Test
public void testCurrency() {
    assertEquals("USD", Money.dollar(1).currency());
    assertEquals("CHF", Money.franc(1).currency());
}
```

## Como executar os testes

No Eclipse:

1. Clique com o botão direito em `MoneyTest.java`.
2. Escolha **Run As → JUnit Test**.
3. Os 3 testes devem passar (barra verde).

## Reflexões sobre TDD

- Escrever o teste primeiro obriga a pensar na interface da classe antes da implementação.
- Os passos pequenos dão segurança para refatorar: a cada mudança, os testes dizem se algo quebrou.
- O passo de refactor é o momento de remover duplicação, como aconteceu entre `Dollar` e `Franc`.
- Com o tempo, os testes funcionam como documentação do comportamento esperado do código.

## Referências

- Beck, Kent. *Test-Driven Development: By Example*. Addison-Wesley, 2002.
- Valente, Marco Tulio. [Engenharia de Software Moderna](https://engsoftmoderna.info).
- [Roteiro original da aula prática](https://github.com/mtov/AulaPraticaTDD).
