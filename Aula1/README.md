# Aula 1 de Java: Classe, main, variáveis e System.out.println

Bem-vindo(a)! Este material foi feito para quem **nunca programou em Java** e quer entender o primeiro programa de verdade, linha por linha, sem só copiar e colar.

Ao final desta aula você vai saber:

- o que é uma **classe** e por que todo programa Java começa com uma;
- o que é o método **`main`** e por que ele é a "porta de entrada" do programa;
- o que são **variáveis** e quais são os **tipos básicos** (`int`, `double`, `float`, `char`, `boolean`, `String`);
- como **mostrar informações na tela** e **juntar textos** (concatenação);
- como **pular linha** com `\n`;
- como **compilar e executar** o programa.

---

## 1. O que você precisa ter instalado

1. **JDK (Java Development Kit)**, versão 17 ou mais nova. É ele que compila e roda programas Java.
2. Um editor de texto ou IDE (VS Code, IntelliJ IDEA, Eclipse, NetBeans...).

Para conferir se o Java está instalado, abra o terminal e digite:

```bash
java -version
javac -version
```

Se os dois comandos mostrarem uma versão, está tudo certo.

> **`java` x `javac`:** o `javac` é o **compilador** (transforma seu código em algo que a máquina Java entende). O `java` é quem **executa** o resultado.

---

## 2. O código completo

Salve este código em um arquivo chamado **`objetos.java`** (o nome do arquivo precisa ser igual ao nome da classe pública, explico o porquê na seção 4).

```java
public class objetos {

    public static void main(String[] args) {

        int idade = 23;
        double altura = 1.75;
        float peso = 70.5f;
        char sexo = 'M';
        boolean estudante = true;
        String nome = "Juan Carlos";

        System.out.println("Nome: " + nome + "\n"
                + " Idade: " + idade + "\n"
                + " Altura: " + altura + "\n"
                + " Peso: " + peso + "\n"
                + " Sexo: " + sexo + "\n"
                + " Estudante: " + estudante);
    }
}
```

---

## 3. Como compilar e executar

No terminal, dentro da pasta onde salvou o arquivo:

```bash
javac objetos.java    # compila: gera o arquivo objetos.class
java objetos          # executa o programa
```

### Saída esperada

```
Nome: Juan Carlos
 Idade: 23
 Altura: 1.75
 Peso: 70.5
 Sexo: M
 Estudante: true
```

Repare que as linhas depois da primeira começam com **um espaço**. Isso acontece porque, no código, escrevemos `"\n" + " Idade: "`, e o texto `" Idade: "` começa com espaço. Detalhe pequeno, mas bom para treinar a leitura do código.

---

## 4. Explicação passo a passo

### 4.1 A classe

```java
public class objetos {
    ...
}
```

**O que é uma classe?** Java é uma linguagem de **programação orientada a objetos**. Nela, quase tudo vive dentro de uma *classe*. Pense na classe como uma **caixa** que organiza o código. Mais pra frente você vai usar classes como "moldes" para criar objetos (por exemplo, uma classe `Carro` para criar vários carros). Por enquanto, ela é a caixa onde nosso programa mora.

Peça por peça:

| Palavra | Significado |
|---|---|
| `public` | Modificador de acesso: a classe pode ser acessada de qualquer lugar do projeto. |
| `class` | Avisa ao Java: "estou criando uma classe". |
| `objetos` | O nome da classe, escolhido por nós. |
| `{ ... }` | As chaves marcam onde a classe começa e termina. |

**Regra importante:** em Java, uma classe `public` deve estar em um arquivo com **exatamente o mesmo nome**. Classe `objetos` → arquivo `objetos.java`. Se o nome for diferente, o compilador reclama.

> **Boa prática:** por convenção, nomes de classe começam com **letra maiúscula** (`Objetos`, `Carro`, `ContaBancaria`). Neste exemplo está em minúscula e funciona, mas o padrão do mercado é maiúscula. Se mudar, lembre de renomear o arquivo também (`Objetos.java`).

### 4.2 O método `main`

```java
public static void main(String[] args) {
    ...
}
```

O `main` é o **ponto de entrada**: quando você manda executar o programa, o Java procura o `main` e começa a rodar a partir dele. **Sem `main`, o programa não inicia.**

> **Função ou método?** Em outras linguagens (como C) fala-se "função". Em Java, como tudo fica dentro de classes, o nome correto é **método**.

Peça por peça:

| Palavra | Por que está aí |
|---|---|
| `public` | O Java precisa conseguir "chamar" o `main` de fora da classe. |
| `static` | O método pertence à **classe**, não a um objeto. Assim o Java consegue executá-lo sem precisar criar um objeto antes. |
| `void` | "Vazio": o método **não devolve nenhum valor** quando termina. |
| `main` | O nome obrigatório do ponto de entrada. |
| `String[] args` | Uma lista (array) de textos que podem ser passados ao programa na hora de executar. Não vamos usar agora, mas precisa estar lá. |

> **Sobre o `args`:** você pode dar outro nome ao parâmetro (por exemplo `ages`) e vai funcionar, mas o nome padrão que todo mundo usa é `args` (de *arguments*). Use `args` para seu código ser reconhecido por outros programadores.

### 4.3 Variáveis

Uma **variável** é um espaço na memória do computador com um **nome**, onde guardamos um valor. A forma geral de declarar é:

```
tipo nomeDaVariavel = valor;
```

- **tipo**: que espécie de dado a variável guarda;
- **nome**: como vamos chamar essa "caixinha";
- **valor**: o que guardamos nela;
- **`;`** (ponto e vírgula): termina a instrução. Esquecer dele é o erro mais comum de iniciante.

Java é **fortemente tipado**: você precisa dizer o tipo de cada variável, e ela não muda de tipo depois.

### 4.4 Os tipos usados na aula

| Tipo | Guarda | Exemplo no código | Observações |
|---|---|---|---|
| `int` | Números inteiros | `int idade = 23;` | Sem casas decimais. |
| `double` | Números decimais | `double altura = 1.75;` | O decimal "padrão" do Java, mais preciso. |
| `float` | Números decimais | `float peso = 70.5f;` | Menos preciso que `double`; exige o **`f`** no final. |
| `char` | **Um único** caractere | `char sexo = 'M';` | Usa **aspas simples** `' '`. |
| `boolean` | Verdadeiro ou falso | `boolean estudante = true;` | Só aceita `true` ou `false`. |
| `String` | Texto | `String nome = "Juan Carlos";` | Usa **aspas duplas** `" "`. Começa com maiúscula. |

Pontos que costumam confundir:

1. **Decimal usa ponto, não vírgula.** Em Java escrevemos `1.75`. Escrever `1,75` dá erro.
2. **Por que o `f` no `float`?** Para o Java, `70.5` é um `double` por padrão. O `f` avisa: "este número é um float". Sem ele, o compilador reclama.
3. **Aspas simples x aspas duplas.** `'M'` é um `char` (um caractere só). `"M"` seria uma `String` (texto). Parecem iguais, mas são tipos diferentes.
4. **`String` é diferente dos outros.** `int`, `double`, `float`, `char` e `boolean` são **tipos primitivos** (começam com letra minúscula). `String` é uma **classe** do Java, por isso começa com maiúscula. Você verá a diferença na prática mais adiante.

#### Outros tipos primitivos que existem (para conhecer)

| Tipo | Para quê |
|---|---|
| `byte` | Inteiros bem pequenos (-128 a 127). |
| `short` | Inteiros pequenos. |
| `long` | Inteiros muito grandes (use `L` no final: `10000000000L`). |

### 4.5 Mostrando na tela: `System.out.println`

```java
System.out.println("Olá!");
```

Imprime uma mensagem no terminal e **pula para a próxima linha** no final.

- `System` é uma classe do Java com recursos do sistema;
- `out` é a "saída padrão" (a tela);
- `println` vem de *print line* (imprimir linha).

Existe também o `System.out.print(...)`, que imprime **sem** pular linha.

### 4.6 Concatenação com `+`

Quando um dos lados do `+` é texto, o Java **junta** (concatena) os valores em um texto só:

```java
"Idade: " + idade     // vira "Idade: 23"
```

O Java converte o número em texto automaticamente. Isso permite criar mensagens dinâmicas: se você mudar o valor da variável, a mensagem muda junto.

> **Cuidado:** se os dois lados do `+` forem números, ele **soma**. `2 + 3` dá `5`, mas `"2" + 3` dá `"23"`.

### 4.7 Pulando linha com `\n`

O `\n` é um **caractere de escape**: dentro de um texto, ele significa "quebra de linha". Por isso o programa mostra uma informação por linha.

Outros escapes úteis:

| Escape | Efeito |
|---|---|
| `\n` | Nova linha |
| `\t` | Tabulação (espaço largo) |
| `\"` | Aspas duplas dentro do texto |
| `\\` | Uma barra invertida |

### 4.8 Comentários

```java
// Comentário de uma linha: o Java ignora tudo depois das duas barras.

/* Comentário
   de várias linhas */
```

Comentários servem para **explicar o porquê** do código para outras pessoas (e para você mesmo no futuro). Quanto mais experiente você ficar, mais vai comentar o *porquê* e menos o *o quê*.

---

## 5. Erros comuns de quem está começando

| Erro | Causa provável | Como resolver |
|---|---|---|
| `class objetos is public, should be declared in a file named objetos.java` | Nome do arquivo diferente do nome da classe | Renomeie o arquivo ou a classe para ficarem iguais. |
| `';' expected` | Faltou o ponto e vírgula | Confira o final da linha indicada. |
| `incompatible types: possible lossy conversion from double to float` | Faltou o `f` no `float` | Escreva `70.5f`. |
| `cannot find symbol` | Nome de variável escrito errado (Java diferencia maiúscula de minúscula) | `nome` e `Nome` são variáveis diferentes. Confira a grafia. |
| `unclosed string literal` | Esqueceu de fechar as aspas | Confira se todo `"` tem seu par. |
| `Error: Main method not found` | `main` escrito errado | Deve ser exatamente `public static void main(String[] args)`. |

---

## 6. Exercícios para praticar

1. **Seus dados:** troque os valores das variáveis pelos seus dados e rode de novo.
2. **Novas variáveis:** adicione `String cidade` e `int anoNascimento` e mostre-as na tela.
3. **Sem `\n`:** mostre os mesmos dados usando vários `System.out.println`, um para cada variável. Compare com a versão que usa `\n`. Qual fica mais legível?
4. **Quebre de propósito:** remova um `;`, tire o `f` do `70.5f`, troque `'M'` por `"M"`. Leia a mensagem de erro de cada um. Aprender a ler erros é uma habilidade central de quem programa.
5. **Desafio:** declare `int anoAtual = 2026;` e `int anoNascimento = 2003;` e mostre a idade calculada com `anoAtual - anoNascimento`. (Dica: use parênteses ao juntar com texto: `"Idade: " + (anoAtual - anoNascimento)`. Por que eles são necessários?)

---

## 7. Resumo rápido

- Todo programa Java vive dentro de uma **classe**, e o nome do arquivo deve ser igual ao nome da classe pública.
- O **`main`** é por onde o programa começa.
- **Variáveis** guardam valores e precisam de um **tipo**: `int`, `double`, `float`, `char`, `boolean`, `String`.
- `System.out.println(...)` mostra texto na tela; `+` junta textos; `\n` pula linha.
- Compile com `javac` e execute com `java`.

Na próxima aula, o passo natural é **ler dados digitados pelo usuário** (com a classe `Scanner`) e fazer **cálculos** com operadores.

Bons estudos! Errar faz parte do processo, e cada erro que você entende é um conceito aprendido.