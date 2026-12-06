# Java Studies

Repositório de estudos de Java: anotações em Markdown sobre instalação e versões da linguagem e os dois primeiros programas estudados (Hello World), como projetos do Eclipse.

## Conteúdo

| Item | Descrição |
|---|---|
| [`instalacao-jdk.md`](instalacao-jdk.md) | Passo a passo de instalação do JDK (a anotação orienta a escolher a versão 25) |
| [`versoes-do-java.md`](versoes-do-java.md) | Versões do Java desde a 8 e resumo das versões LTS |
| [`conceitos-de-programacao.pdf`](conceitos-de-programacao.pdf) | Material de conceitos de programação |
| [`primeiro_programa_java/`](primeiro_programa_java) | Projeto Eclipse com o primeiro programa (`public class Program` com `public static void main`, imprimindo "Ola Mundo") e o resumo em `resumo-primeiro-programa-java.md` |
| [`segundo-programa-java/`](segundo-programa-java) | Projeto Eclipse com a sintaxe simplificada de `void main()` e `IO.println`, e o resumo em `resumo-segundo-programa-java.md` |

Os projetos do Eclipse estão configurados para Java 25 (`org.eclipse.jdt.core.compiler.source=25`).

## Como executar

Requer o JDK instalado (ver `instalacao-jdk.md`). Os projetos podem ser abertos no Eclipse. Também é possível executar o arquivo diretamente pela linha de comando; por exemplo, com o JDK 25:

```bash
java primeiro_programa_java/src/Program.java
```

O segundo programa usa a forma simplificada de programa (sem declaração de classe), recurso de versões recentes do Java, descrito no resumo da pasta.
