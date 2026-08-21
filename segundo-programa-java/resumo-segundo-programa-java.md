# Segundo programa em Java - Estrutura simplificada

Este documento resume o segundo programa Java estudado utilizando a sintaxe simplificada introduzida nas versões mais recentes da linguagem.

---

## Código

```java
void main() {
    IO.println("Olá mundo");
}
```

---

## Explicação

### void

Tipo de retorno do método.

Indica que o método não retorna nenhum valor.

### main

Nome do método principal.

É o ponto de entrada da aplicação.

### ()

Lista de parâmetros.

Neste exemplo não existem parâmetros.

### {}

Delimitam o corpo do método.

Tudo que estiver dentro das chaves faz parte da implementação do método.

### IO.println()

Responsável por imprimir uma mensagem no console.

```java
IO.println("Olá mundo");
```

Exibe:

```text
Olá mundo
```

---

## Comparação com a forma tradicional

Forma simplificada:

```java
void main() {
    IO.println("Olá mundo");
}
```

Forma tradicional:

```java
public class Program {

    public static void main(String[] args) {

        System.out.println("Olá mundo");

    }

}
```

A versão simplificada reduz a quantidade de código necessária para programas inicantes, escondendo detalhes como classe, modificadores e parâmetros do método principal.

---

## Conceitos estudados

- Método principal
- Tipo de retorno
- Corpo do método
- Impressão no console
- Sintaxe simplificada do Java
- Diferença entre Java tradicional e Java simplificado
