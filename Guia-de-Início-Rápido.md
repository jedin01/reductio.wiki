# Guia de Início Rápido

Este guia te levará através dos primeiros passos com a biblioteca Reductio, desde a criação de expressões simples até a análise de funções complexas.

## 🎯 Seu Primeiro Programa

Vamos começar com um exemplo simples que demonstra as capacidades básicas da Reductio:

```java
import com.reductio.Parser;
import com.reductio.Expr;
import com.reductio.funcoes.Function;

public class PrimeiroExemplo {
    public static void main(String[] args) {
        // 1. Analisar uma expressão simples
        Expr expr = Parser.parse("2x + 3");
        System.out.println("Expressão original: " + expr.show());
        
        // 2. Simplificar a expressão
        Expr simplificada = expr.simplify();
        System.out.println("Expressão simplificada: " + simplificada.show());
        
        // 3. Identificar o tipo de função
        Function funcao = Function.identify(simplificada, "x");
        System.out.println("Tipo de função: " + funcao.getType());
        
        // 4. Avaliar para um valor específico
        Map<String, Double> variaveis = Map.of("x", 5.0);
        double resultado = expr.evaluate(variaveis);
        System.out.println("f(5) = " + resultado);
    }
}
```

**Saída esperada:**
```
Expressão original: 2x + 3
Expressão simplificada: 2x + 3
Tipo de função: Linear
f(5) = 13.0
```

## 📝 Conceitos Fundamentais

### 1. Análise de Expressões (Parser)

O `Parser` é o ponto de entrada para converter strings em expressões matemáticas:

```java
// Expressões aritméticas simples
Expr simples = Parser.parse("2 + 3 * 4");

// Expressões com variáveis
Expr comVariaveis = Parser.parse("2x + 3y - 5");

// Expressões com funções
Expr comFuncoes = Parser.parse("sin(x) + cos(y)");

// Expressões complexas
Expr complexa = Parser.parse("(x^2 + 2x + 1) / (x + 1)");
```

### 2. Simplificação de Expressões

A Reductio pode simplificar automaticamente suas expressões:

```java
Expr expr1 = Parser.parse("x + x + x");
System.out.println(expr1.simplify().show()); // "3x"

Expr expr2 = Parser.parse("2 * 3 + 4 * 5");
System.out.println(expr2.simplify().show()); // "26"

Expr expr3 = Parser.parse("(x + 1)^2");
System.out.println(expr3.simplify().show()); // "x^2 + 2x + 1"
```

### 3. Avaliação Numérica

Calcule valores numéricos fornecendo valores para as variáveis:

```java
Expr expr = Parser.parse("x^2 + 2x + 1");

// Avaliação com um valor
Map<String, Double> valores = Map.of("x", 3.0);
double resultado = expr.evaluate(valores);
System.out.println("Resultado: " + resultado); // 16.0

// Avaliação com múltiplas variáveis
Expr expr2 = Parser.parse("2x + 3y");
Map<String, Double> valores2 = Map.of("x", 2.0, "y", 4.0);
double resultado2 = expr2.evaluate(valores2);
System.out.println("Resultado: " + resultado2); // 16.0
```

### 4. Identificação de Funções

A Reductio pode identificar automaticamente tipos de função:

```java
// Função linear
Function linear = Function.identify(Parser.parse("2x + 3"), "x");
System.out.println(linear.getType()); // "Linear"

// Função quadrática
Function quadratica = Function.identify(Parser.parse("x^2 - 4x + 3"), "x");
System.out.println(quadratica.getType()); // "Quadrática"

// Função exponencial
Function exponencial = Function.identify(Parser.parse("2^x"), "x");
System.out.println(exponencial.getType()); // "Exponencial"
```

## 🔍 Exemplos Práticos

### Exemplo 1: Análise de Função Quadrática

```java
import com.reductio.funcoes.polinomial.Quadrada;

public class ExemploQuadratica {
    public static void main(String[] args) {
        // Criar função quadrática
        Expr expr = Parser.parse("x^2 - 6x + 8");
        Function funcao = Function.identify(expr, "x");
        
        if (funcao instanceof Quadrada) {
            Quadrada quad = (Quadrada) funcao;
            
            // Propriedades matemáticas
            System.out.println("Discriminante: " + quad.getDiscriminante());
            System.out.println("Vértice: " + Arrays.toString(quad.getVertice()));
            System.out.println("Raízes: " + Arrays.toString(quad.encontrarRaizes()));
            System.out.println("Concavidade para cima: " + quad.isConcavidadeParaCima());
            
            // Avaliação
            System.out.println("f(3) = " + quad.evaluate(3.0));
        }
    }
}
```

### Exemplo 2: Trabalhando com Funções Trigonométricas

```java
import com.reductio.funcoes.trigonometrica.Trigonometrica;

public class ExemploTrigonometrica {
    public static void main(String[] args) {
        // Função trigonométrica
        Expr expr = Parser.parse("2*sin(3x + 1)");
        Function funcao = Function.identify(expr, "x");
        
        if (funcao instanceof Trigonometrica) {
            Trigonometrica trig = (Trigonometrica) funcao;
            
            // Propriedades
            System.out.println("Amplitude: " + trig.getAmplitude());
            System.out.println("Período: " + trig.getPeriodo());
            System.out.println("Frequência: " + trig.getFrequencia());
            System.out.println("Deslocamento de fase: " + trig.getDeslocamentoFase());
            
            // Verificar propriedades
            System.out.println("É função par: " + trig.isFuncaoPar());
            System.out.println("É função ímpar: " + trig.isFuncaoImpar());
        }
    }
}
```

### Exemplo 3: Simplificação Passo a Passo

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class ExemploSimplificacao {
    public static void main(String[] args) {
        // Expressão complexa
        Expr expr = Parser.parse("(x + 2)^2 - (x + 2)");
        
        // Simplificação com passos
        Map<Integer, String> passos = new LinkedHashMap<>();
        int[] contador = {0};
        
        Expr resultado = expr.simplify(passos, contador);
        
        // Mostrar cada passo
        System.out.println("Simplificação passo a passo:");
        passos.forEach((passo, expressao) -> 
            System.out.println("Passo " + passo + ": " + expressao));
        
        System.out.println("Resultado final: " + resultado.show());
    }
}
```

## 🎨 Padrões de Uso Comuns

### 1. Validação de Expressões

```java
public boolean isValidExpression(String input) {
    try {
        Parser.parse(input);
        return true;
    } catch (Parser.ParseException e) {
        return false;
    }
}
```

### 2. Calculadora de Funções

```java
public class CalculadoraFuncoes {
    private Function funcao;
    
    public void definirFuncao(String expressao, String variavel) {
        Expr expr = Parser.parse(expressao);
        this.funcao = Function.identify(expr, variavel);
    }
    
    public double calcular(double valor) {
        return funcao.evaluate(valor);
    }
    
    public String analisar() {
        return funcao.getAnaliseCompleta();
    }
}
```

### 3. Processamento em Lote

```java
public void processarExpressoes(List<String> expressoes) {
    expressoes.stream()
        .map(Parser::parse)
        .map(Expr::simplify)
        .map(Expr::show)
        .forEach(System.out::println);
}
```

## 🚨 Dicas Importantes

### ✅ Boas Práticas

1. **Sempre trate exceções** ao fazer parsing
2. **Simplifique expressões** antes de identificar funções
3. **Use Map.of()** para variáveis pequenas
4. **Verifique tipos** antes de fazer cast de Function

### ❌ Erros Comuns

1. **Esquecer parênteses**: `2x + 3` vs `2(x + 3)`
2. **Não tratar exceções**: Parser.ParseException
3. **Variáveis não definidas**: Verificar se todas as variáveis têm valores
4. **Tipo de função incorreto**: Sempre verificar instanceof

### 🔧 Debugging

```java
// Verificar se a expressão é válida
if (Parser.isValid("x^2 + 2x + 1")) {
    // Processar...
}

// Obter funções suportadas
Set<String> funcoes = Parser.getSupportedFunctions();
System.out.println("Funções disponíveis: " + funcoes);

// Verificar tipo de função identificada
Function f = Function.identify(expr, "x");
System.out.println("Tipo identificado: " + f.getClass().getSimpleName());
```

## 📚 Próximos Passos

Agora que você conhece o básico:

1. 📖 Explore os [Conceitos Básicos](Conceitos-Basicos.md) em detalhes
2. 🔍 Mergulhe na [Documentação da API](API-Parser.md)
3. 📋 Veja mais [Exemplos de Uso](Exemplos-de-Uso.md)
4. 🎯 Leia sobre [Tipos de Função](Funcoes-Polinomiais.md) específicos

## 🆘 Precisa de Ajuda?

- 💭 [Perguntas Frequentes](FAQ.md)
- 🔧 [Solução de Problemas](Solucao-Problemas.md)
- 💬 [Discussões no GitHub](https://github.com/sudojed/reductio/discussions)

---

[← Voltar: Instalação](Instalacao.md) | [Home](Home.md) | [Próximo: Conceitos Básicos →](Conceitos-Basicos.md)