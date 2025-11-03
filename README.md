# 🔢 Projeto: Desafio Contador em Java

Este projeto é uma aplicação simples em **Java** que utiliza o tratamento de exceções para validar parâmetros de entrada e realizar uma contagem controlada.  
Ele faz parte de desafios introdutórios sobre **controle de fluxo**, **tratamento de erros** e **laços de repetição**.

---

## 📘 Sumário

- [Descrição do Projeto](#descrição-do-projeto)
- [Objetivos](#objetivos)
- [Funcionamento](#funcionamento)
- [Estrutura do Código](#estrutura-do-código)
- [Exemplo de Execução](#exemplo-de-execução)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Como Executar o Projeto](#como-executar-o-projeto)
- [Autor](#autor)

---

## 🧠 Descrição do Projeto

O programa **Contador** solicita dois números inteiros ao usuário e realiza uma contagem entre eles.  
Porém, se o **primeiro número for maior que o segundo**, o programa lança uma **exceção personalizada** chamada `ParametrosInvalidosException`, impedindo a execução da contagem e exibindo uma mensagem de erro amigável.

---

## 🎯 Objetivos

- Praticar o uso de **estruturas condicionais** e **laços de repetição** em Java.
- Aprender a **criar e tratar exceções personalizadas**.
- Validar entradas do usuário e controlar o fluxo do programa de forma segura.
- Utilizar a classe `Scanner` para leitura de dados via console.

---

## ⚙️ Funcionamento

1. O programa solicita dois números inteiros ao usuário.
2. Verifica se o **segundo número é maior que o primeiro**:
    - Caso contrário, lança a exceção `ParametrosInvalidosException`.
3. Calcula a diferença entre os dois números (`parametroDois - parametroUm`).
4. Realiza uma contagem de `1` até a diferença encontrada, exibindo cada número no console.

---

## 🧱 Estrutura do Código
```css
src/
├── contador.java
└── ParametrosInvalidosException.java
```


### Classe `contador.java`
Contém o método `main()` e a lógica de contagem.

```java
import java.util.Scanner;

public class contador {
    public static void main(String[] args) {
        Scanner terminal = new Scanner(System.in);
        System.out.println("Digite o primeiro parâmetro");
        int parametroUm = terminal.nextInt();
        System.out.println("Digite o segundo parâmetro");
        int parametroDois = terminal.nextInt();

        try {
            contar(parametroUm, parametroDois);
        } catch (ParametrosInvalidosException exception) {
            System.out.println("O segundo parâmetro deve ser maior que o primeiro.");
        }
    }

    static void contar(int parametroUm, int parametroDois) throws ParametrosInvalidosException {
        if (parametroUm > parametroDois) {
            throw new ParametrosInvalidosException();
        }

        int contagem = parametroDois - parametroUm;
        for (int i = 1; i <= contagem; i++) {
            System.out.println("Imprimindo o número " + i);
        }
    }
}
```

### Classe `ParametrosInvalidosException.java`
Cria a exceção personalizada usada para validar os parâmetros.

```java

public class ParametrosInvalidosException extends Exception {
}
```
### 💡 Exemplo de Execução
✅ Entrada Válida
```nginx
Digite o primeiro parâmetro
3
Digite o segundo parâmetro
7
```
Saída:

```nginx
Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
Imprimindo o número 4
```
### ⚠️ Entrada Inválida
```nginx
Digite o primeiro parâmetro
10
Digite o segundo parâmetro
5
```
Saída:
```mathematica
O segundo parâmetro deve ser maior que o primeiro.
```
### 🛠️ Tecnologias Utilizadas
- **Linguagem:** Java 17 (ou superior)
- **Bibliotecas padrão:**

    - `java.util.Scanner` → leitura de dados via terminal
    - `java.lang.Exception` → criação de exceções personalizadas

### ▶️ Como Executar o Projeto
Clonar o repositório:

```bash
    git clone https://github.com/seuusuario/DesafioContador.git
```
Acessar o diretório:
```bash
  cd DesafioContador/src
```
Compilar o programa:
```bash
    javac contador.java ParametrosInvalidosException.java
```
Executar:
```bash
  java contador
```

## 📄 Licença
Este projeto está licenciado sob a **MIT License**.  
Veja [LICENSE](https://github.com/JoaoVictorCore/DesafioControleFluxo/blob/main/LICENSE)
### 👨‍💻 Autor
### **João Victor**
💡 Projeto desenvolvido como prática de controle de fluxo e exceções em Java.
📬 Contato: [GitHub](https://github.com/JoaoVictorCore)


