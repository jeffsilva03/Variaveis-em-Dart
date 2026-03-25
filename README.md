# 📘 Variáveis e Tipos em Dart

Este repositório contém exercícios introdutórios sobre variáveis e tipos de dados em Dart. O objetivo é apresentar os conceitos fundamentais da linguagem de forma prática e progressiva.

---

## 📁 Estrutura do Repositório

```
📂 variaveis/
├── ex01_variaveis.dart   → Tipos primitivos e interpolação de string
├── ex02_variaveis.dart   → Nullable types e operador ??
├── ex03_variaveis.dart   → Listas (List<T>)
└── ex04_variaveis.dart   → Mapas (Map<K, V>)
```

---

## 🧠 Conceitos Abordados

### 1. Tipos Primitivos

Em Dart, toda variável possui um tipo definido. Os tipos mais comuns são:

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `int` | Número inteiro | `18`, `-5`, `0` |
| `double` | Número decimal | `1.76`, `3.14` |
| `String` | Cadeia de caracteres | `'Jeff'`, `"Dart"` |
| `bool` | Valor lógico | `true`, `false` |

Dart é uma linguagem **fortemente tipada**, ou seja, o tipo de cada variável é verificado em tempo de compilação. Você pode declarar explicitamente o tipo ou usar `var` para inferência automática:

```dart
int idade = 18;
var nome = 'Jeff'; // Dart infere como String
```

---

### 2. Interpolação de String

Em Dart, você pode embutir variáveis dentro de uma String usando `$variavel` ou `${expressao}`:

```dart
String nome = 'Jeff';
int idade = 18;
double altura = 1.76;

print("Seu nome é: $nome, você tem: $idade anos, e $altura m de altura");
// Saída: Seu nome é: Jeff, você tem: 18 anos, e 1.76 m de altura
```

> 📄 **Exercício:** [`ex01_variaveis.dart`](ex01_variaveis.dart)

---

### 3. Nullable Types e o Operador `??`

Por padrão, variáveis em Dart **não podem ser nulas** (null safety). Para permitir que uma variável aceite `null`, adiciona-se `?` ao tipo:

```dart
String? nome; // pode ser null
```

O operador `??` (**null coalescing**) retorna o valor da esquerda se ele não for nulo, ou o valor da direita como alternativa:

```dart
String? nome;
print(nome ?? "sem apelido");
// Como nome é null, imprime: sem apelido
```

Isso evita erros de `NullPointerException` de forma elegante e segura.

> 📄 **Exercício:** [`ex02_variaveis.dart`](ex02_variaveis.dart)

---

### 4. Listas — `List<T>`

Uma `List` é uma coleção **ordenada** de elementos do mesmo tipo. Os itens são acessados pelo índice, que começa em `0`:

```dart
List<String> linguagens = ["Dart", "Python", "Java"];

print(linguagens[0]); // Dart
print(linguagens[1]); // Python
print(linguagens[2]); // Java
```

Você também pode usar interpolação para imprimir múltiplos itens em uma única instrução:

```dart
print("${linguagens[0]}\n${linguagens[1]}\n${linguagens[2]}");
```

**Métodos úteis em listas:**

```dart
linguagens.add("Kotlin");       // adiciona ao final
linguagens.length;              // tamanho da lista
linguagens.contains("Dart");    // verifica existência
linguagens.remove("Java");      // remove um elemento
```

> 📄 **Exercício:** [`ex03_variaveis.dart`](ex03_variaveis.dart)

---

### 5. Mapas — `Map<K, V>`

Um `Map` é uma coleção de pares **chave → valor**. A chave é única e é usada para acessar seu respectivo valor:

```dart
Map<String, int> nomeIdade = {
  "Jeff":   18,
  "Mabell": 18,
};

print(nomeIdade);           // {Jeff: 18, Mabell: 18}
print(nomeIdade["Jeff"]);   // 18
```

O tipo `Map<String, int>` indica que as **chaves são Strings** e os **valores são inteiros**.

**Métodos úteis em mapas:**

```dart
nomeIdade.containsKey("Jeff"); // verifica se chave existe
nomeIdade.keys;                // retorna todas as chaves
nomeIdade.values;              // retorna todos os valores
nomeIdade.remove("Mabell");    // remove uma entrada
```

> 📄 **Exercício:** [`ex04_variaveis.dart`](ex04_variaveis.dart)

---

## ▶️ Como Executar

Certifique-se de ter o [Dart SDK](https://dart.dev/get-dart) instalado e execute qualquer arquivo com:

```bash
dart ex01_variaveis.dart
```

---

## 🔗 Recursos para Aprender Mais

- [Documentação oficial do Dart](https://dart.dev/language)
- [Tour pela linguagem Dart](https://dart.dev/language/variables)
- [DartPad — editor online](https://dartpad.dev)

---

> Feito para aprender Dart na prática, um exercício de cada vez. 🎯
