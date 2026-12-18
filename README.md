# Exercícios Java — fundamentos

Coleção de exercícios Java com interface gráfica Swing, geração de códigos aleatórios e codificação Base64.

| Arquivo | Objetivo |
| --- | --- |
| `java/src/CodigoAleatorio.java` | Gerar e exibir um código aleatório |
| `java/src/Funcao.java` | Funções de codificação e decodificação Base64 |
| `java/src/Descriptografando.java` | Interface de entrada e visualização do resultado Base64 |

## Execução
Em ambiente gráfico com JDK:
```bash
cd java/src
javac *.java
java CodigoAleatorio
java Descriptografando
```

## Observações
Base64 é codificação, não criptografia. Os códigos aleatórios usam `Random` e não devem ser empregados como senhas ou tokens de segurança. Trata-se de exercícios de lógica; não foi realizada execução nesta revisão.

## English
Educational Java Swing exercises exploring random code generation and Base64 encoding/decoding, not cryptographic security.
