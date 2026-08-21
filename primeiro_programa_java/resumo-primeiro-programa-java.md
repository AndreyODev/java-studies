# Primeiro programa em Java — Hello World

Este documento resume o primeiro programa Java estudado e explica cada parte da estrutura, incluindo `public`, `class`, `static`, `void`, `main`, `String[] args`, `System`, `out`, `println`, além da relação entre classe, campo, objeto e método.

---

## 1. O programa

O primeiro programa criado foi:

```java
public class Program {

    public static void main(String[] args) {

        System.out.println("Ola Mundo");

    }

}
```

O resultado no console é:

```text
Ola Mundo
```

Apesar de ser um programa muito pequeno, ele já apresenta vários conceitos fundamentais da linguagem Java.

---

# 2. `public class Program`

```java
public class Program {
```

Essa linha declara uma classe chamada `Program`.

## `class`

`class` é uma palavra-chave usada para declarar uma classe.

Uma classe é uma estrutura usada para definir características e comportamentos que podem existir em objetos.

Neste primeiro programa:

```java
class Program
```

estamos criando a classe `Program`.

## `public`

`public` é um modificador de acesso.

Ele indica que aquilo que foi declarado como `public` pode ser acessado de outros lugares, respeitando as regras de acesso da linguagem.

Aqui:

```java
public class Program
```

significa que a classe `Program` possui acesso público.

---

# 3. `public static void main(String[] args)`

Essa é a parte mais importante da estrutura inicial de um programa Java:

```java
public static void main(String[] args) {
```

Ela declara o método `main`.

Podemos separar assim:

```text
public
static
void
main
(String[] args)
```

Cada parte possui uma função diferente.

---

## 3.1 `public`

```java
public
```

É o modificador de acesso.

O método `main` precisa ser acessível para que a JVM possa encontrá-lo e iniciar a execução do programa.

---

## 3.2 `static`

```java
static
```

Indica que o método pertence à classe, e não a uma instância específica da classe.

Normalmente, para chamar um método de instância, precisamos de um objeto:

```java
Pessoa pessoa = new Pessoa();
pessoa.falar();
```

Mas um método `static` pode ser chamado usando a própria classe:

```java
MinhaClasse.metodo();
```

No caso do `main`, isso permite que a JVM execute o método sem precisar criar primeiro um objeto `Program`.

Uma forma simples de pensar:

```text
Método de instância
    ↓
precisa de um objeto

Método static
    ↓
pode ser usado pela própria classe
```

---

## 3.3 `void`

```java
void
```

Indica que o método **não retorna um valor**.

Por exemplo:

```java
int somar() {
    return 10;
}
```

Esse método retorna um `int`.

Já:

```java
void mostrarMensagem() {
    System.out.println("Olá");
}
```

não retorna um valor.

Portanto, `void` não significa que a função "não tem tipo". Ele indica que **o método não possui valor de retorno**.

---

## 3.4 `main`

```java
main
```

É o nome do método que serve como ponto de entrada tradicional de uma aplicação Java.

Quando a aplicação é iniciada, a JVM procura a assinatura apropriada do método `main` para começar a execução.

Neste programa, a execução começa aqui:

```java
public static void main(String[] args) {
```

E continua de cima para baixo dentro desse método.

---

# 4. `String[] args`

```java
String[] args
```

É o parâmetro do método `main`.

Podemos dividir:

```text
String[]   → tipo
args       → nome do parâmetro
```

## `String`

`String` representa uma sequência de caracteres.

Exemplos:

```java
"Olá"
"Java"
"Andrey"
```

## `[]`

Os colchetes indicam um array.

Portanto:

```java
String[]
```

significa:

> um array de `String`.

## `args`

`args` é simplesmente o nome dado ao parâmetro.

O nome poderia ser diferente:

```java
String[] argumentos
```

Mas `args` é uma convenção muito comum.

O parâmetro é usado para receber argumentos passados para o programa na inicialização.

Por exemplo, conceitualmente:

```text
java Program argumento1 argumento2
```

Esses argumentos podem ser recebidos pelo array `args`.

Neste primeiro programa, porém, `args` não está sendo utilizado.

---

# 5. `System.out.println("Ola Mundo");`

Agora chegamos à linha que imprime a mensagem:

```java
System.out.println("Ola Mundo");
```

Essa expressão é formada por várias partes.

Não devemos enxergá-la como se `System.out.println` fosse uma única coisa.

Podemos pensar assim:

```text
System
  ↓
out
  ↓
println()
```

Ou:

```text
classe → campo → objeto → método
```

---

# 6. `System`

`System` é uma classe da biblioteca padrão do Java.

Seu nome completo é:

```java
java.lang.System
```

O pacote `java.lang` é disponibilizado automaticamente, por isso normalmente não precisamos escrever:

```java
import java.lang.System;
```

A classe `System` fornece acesso a diversos recursos relacionados ao ambiente em que o programa está sendo executado.

Por exemplo:

```java
System.in
System.out
System.err
```

Também existem outros recursos, como métodos relacionados ao ambiente, tempo, propriedades e encerramento da aplicação.

Uma definição simples:

> `System` é uma classe da biblioteca padrão do Java que fornece acesso a recursos e informações do ambiente de execução.

---

# 7. `out`

```java
System.out
```

`out` é um campo da classe `System`.

Ele representa a saída padrão (*standard output*) do programa.

Normalmente, essa saída está conectada ao console/terminal.

Por isso, quando fazemos:

```java
System.out
```

estamos acessando o objeto usado para enviar informações para a saída padrão.

---

# 8. `out` não é um objeto simples

É importante entender uma coisa:

`out` é um campo que contém uma referência para um objeto.

Esse objeto é do tipo:

```java
PrintStream
```

Podemos visualizar conceitualmente:

```text
System
   │
   └── out
        │
        ↓
   objeto PrintStream
```

O objeto `PrintStream` possui métodos como:

```java
print()
println()
printf()
```

Por isso podemos fazer:

```java
System.out.println();
```

---

# 9. `println`

`println()` é um método de `PrintStream`.

Ele não é um método da classe `System`.

A estrutura é:

```text
System
  ↓
out
  ↓
objeto PrintStream
  ↓
println()
```

Portanto:

```java
System.out.println("Ola Mundo");
```

pode ser entendido como:

> Acesse o campo `out` da classe `System`, obtenha o objeto `PrintStream` referenciado por ele e chame o método `println()` desse objeto.

---

# 10. `print`, `println` e `printf`

Os três são métodos de `PrintStream`.

## `print()`

Imprime sem pular para a próxima linha:

```java
System.out.print("Olá");
System.out.print("Mundo");
```

Resultado:

```text
OláMundo
```

---

## `println()`

Imprime e depois pula para a próxima linha:

```java
System.out.println("Olá");
System.out.println("Mundo");
```

Resultado:

```text
Olá
Mundo
```

O nome pode ser entendido como:

```text
print + line
```

---

## `printf()`

É usado para impressão formatada:

```java
String nome = "Andrey";
int idade = 20;

System.out.printf("Nome: %s, idade: %d%n", nome, idade);
```

Resultado:

```text
Nome: Andrey, idade: 20
```

---

# 11. E `System.in`?

A classe `System` também possui `in`.

```java
System.in
```

Enquanto:

```java
System.out
```

representa a saída padrão,

```java
System.in
```

representa a entrada padrão.

Por exemplo, ele pode ser usado para receber informações digitadas no terminal:

```java
Scanner scanner = new Scanner(System.in);
```

Conceitualmente:

```text
System.in
    ↓
entrada padrão
    ↓
teclado/terminal
```

Também existe:

```java
System.err
```

que representa a saída padrão de erro.

Assim:

```text
System
├── in   → entrada padrão
├── out  → saída padrão
└── err  → saída de erro
```

---

# 12. Classe, campo, objeto e método

O `System.out.println()` é um ótimo exemplo para entender esses conceitos.

## Classe

`System` é uma classe:

```java
System
```

## Campo

`out` é um campo da classe `System`:

```java
System.out
```

## Objeto

O campo `out` referencia um objeto do tipo `PrintStream`.

```text
out
 ↓
objeto PrintStream
```

## Método

Esse objeto possui métodos como:

```java
println()
print()
printf()
```

Então:

```java
System.out.println("Ola Mundo");
```

é uma cadeia de acesso:

```text
System
  ↓
out
  ↓
PrintStream
  ↓
println()
```

---

# 13. Comparação com JavaScript

Como já existe conhecimento de JavaScript, uma comparação ajuda.

Em JavaScript podemos ter:

```javascript
const pessoa = {
    nome: "Andrey",

    falar() {
        console.log("Olá");
    }
};

pessoa.falar();
```

A ideia de acessar algo através de pontos é semelhante.

Em Java:

```java
System.out.println("Olá");
```

temos:

```text
System
  ↓
out
  ↓
println()
```

A diferença é que em Java estamos vendo explicitamente vários níveis:

```text
classe → campo → objeto → método
```

---

# 14. `System.out.println()` não é uma única palavra

É importante não decorar isso como:

```java
System.out.println()
```

como se fosse um único comando indivisível.

Entenda a estrutura:

```text
System
  ↓
classe

out
  ↓
campo da classe System
  ↓
referência para um objeto PrintStream

println()
  ↓
método desse objeto
```

Essa forma de pensar será útil em muitos outros códigos Java.

---

# 15. O programa completo explicado

```java
public class Program {

    public static void main(String[] args) {

        System.out.println("Ola Mundo");

    }

}
```

Podemos interpretar cada parte:

```text
public
    → modificador de acesso

class
    → declara uma classe

Program
    → nome da classe

public
    → modificador de acesso do método

static
    → método pertence à classe e pode ser executado sem criar uma instância

void
    → método não retorna um valor

main
    → ponto de entrada da aplicação

String[]
    → array de Strings

args
    → nome do parâmetro

System
    → classe da biblioteca padrão do Java

out
    → campo que representa a saída padrão

println()
    → método de PrintStream que imprime e pula uma linha

"Ola Mundo"
    → String passada como argumento para println()
```

---

# 16. Fluxo de execução

Quando o programa é executado, podemos imaginar o fluxo assim:

```text
JVM inicia o programa
        ↓
procura o método main
        ↓
public static void main(String[] args)
        ↓
executa:
System.out.println("Ola Mundo");
        ↓
acessa System
        ↓
acessa o campo out
        ↓
obtém o objeto PrintStream
        ↓
chama println()
        ↓
"Ola Mundo" é enviado para a saída padrão
        ↓
mensagem aparece no console
```

---

# 17. O que você aprendeu com esse primeiro programa

Mesmo sendo um simples "Olá Mundo", você já teve contato com:

- classe;
- modificador de acesso;
- método;
- `static`;
- `void`;
- parâmetros;
- `String`;
- arrays;
- biblioteca padrão;
- `System`;
- campos;
- objetos;
- `PrintStream`;
- métodos;
- entrada e saída padrão;
- `print()`;
- `println()`;
- `printf()`.

O mais importante não é decorar a linha:

```java
System.out.println("Ola Mundo");
```

O objetivo é conseguir enxergar sua estrutura:

```text
System
  ↓
out
  ↓
objeto PrintStream
  ↓
println()
```

E conseguir interpretar a assinatura:

```java
public static void main(String[] args)
```

como:

> Um método público, estático, que não retorna valor, chamado `main`, e que recebe um array de `String` chamado `args`.

---

# 18. Resumo rápido

| Elemento | O que é |
|---|---|
| `public` | Modificador de acesso |
| `class` | Palavra-chave para declarar uma classe |
| `Program` | Nome da classe |
| `static` | Indica que o método pertence à classe |
| `void` | Indica que o método não retorna valor |
| `main` | Método de entrada da aplicação |
| `String` | Tipo que representa uma sequência de caracteres |
| `[]` | Indica um array |
| `args` | Nome do parâmetro |
| `System` | Classe da biblioteca padrão Java |
| `out` | Campo de `System` que representa a saída padrão |
| `PrintStream` | Tipo do objeto referenciado por `out` |
| `println()` | Método de `PrintStream` para imprimir uma linha |
| `print()` | Método para imprimir sem adicionar uma nova linha |
| `printf()` | Método para saída formatada |

---

## Ideia principal para guardar

```java
System.out.println("Ola Mundo");
```

não significa:

> "`System` tem um método chamado `println`."

Significa:

> **`System` é uma classe → `out` é um campo dela → `out` referencia um objeto `PrintStream` → esse objeto possui o método `println()`.**
