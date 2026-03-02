# Segunda-Feira - 02/03/2026

> # Encapsulamento (UML)

Encapsulamento é o princípio que **protege os dados de uma classe**, permitindo acesso a eles apenas de forma controlada.

Ou seja, os atributos não devem ser acessados diretamente, mas sim por meio de métodos.

## Modificadores no Diagrama de Classes

- `-` private → acesso apenas dentro da classe  
- `+` public → acesso por qualquer classe  
- `#` protected → acesso pela classe e subclasses  

## Exemplo

```
-------------------------
|        Pessoa         |
-------------------------
| - nome: String        |
| - idade: int          |
-------------------------
| + getNome(): String   |
| + setNome(n: String)  |
-------------------------
```

**Resumo:** Encapsulamento é esconder os dados e permitir acesso controlado.

> # Abstração (UML)

Abstração é o princípio de **representar apenas as características essenciais** de um objeto, escondendo detalhes desnecessários.

O foco é mostrar *o que o objeto faz*, e não *como ele faz*.

## No Diagrama de Classes

A abstração pode aparecer como:

- Classes abstratas (nome em itálico)
- Métodos abstratos (também em itálico)
- Uso da palavra-chave `abstract`

## Exemplo

```
-------------------------
|      Animal           |
-------------------------
| - nome: String        |
-------------------------
| + emitirSom(): void   |
-------------------------
```

Se `Animal` for abstrata, ela define comportamentos que as subclasses devem implementar.

**Resumo:** Abstração é mostrar apenas o essencial e ocultar os detalhes internos.


> # Herança (UML)

Herança é o princípio que permite que uma classe **herde atributos e métodos** de outra classe.

Ela promove **reutilização de código** e organização hierárquica.

## No Diagrama de Classes

A herança é representada por uma **seta com triângulo vazio**, apontando para a classe pai (superclasse).

## Exemplo

```
        -------------------------
        |        Animal        |
        -------------------------
        | - nome: String       |
        -------------------------
        | + emitirSom(): void  |
        -------------------------
                 ▲
                 |
        -------------------------
        |        Cachorro      |
        -------------------------
        | + latir(): void      |
        -------------------------
```

`Cachorro` herda as características de `Animal`.

**Resumo:** Herança permite que uma classe reutilize e estenda comportamentos de outra.

# Polimorfismo (UML)

Polimorfismo é o princípio que permite que **um mesmo método tenha comportamentos diferentes**, dependendo da classe que o implementa.

Ele geralmente ocorre por meio de **herança** e **sobrescrita de métodos (override)**.

## No Diagrama de Classes

O polimorfismo aparece quando subclasses implementam ou sobrescrevem métodos definidos na superclasse.

## Exemplo

```
        -------------------------
        |        Animal        |
        -------------------------
        | + emitirSom(): void  |
        -------------------------
                 ▲
                 |
        -------------------------
        |        Cachorro      |
        -------------------------
        | + emitirSom(): void  |
        -------------------------
```

Cada classe pode implementar `emitirSom()` de forma diferente.

**Resumo:** Polimorfismo é a capacidade de um mesmo método se comportar de maneiras diferentes.