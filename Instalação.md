# Instalação da Reductio

Este guia te ajudará a instalar e configurar a biblioteca Reductio no seu projeto Java.

## 📋 Pré-requisitos

- **Java 11** ou superior
- **Maven 3.6+** ou **Gradle 7.0+**
- IDE de sua preferência (IntelliJ IDEA, Eclipse, VS Code, etc.)

## 🚀 Métodos de Instalação

### Método 1: JitPack (Recomendado)

O JitPack é a forma mais fácil de incluir a Reductio no seu projeto.

#### Maven

1. Adicione o repositório JitPack ao seu `pom.xml`:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

2. Adicione a dependência:

```xml
<dependencies>
    <dependency>
        <groupId>com.github.sudojed</groupId>
        <artifactId>reductio</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```

#### Gradle

1. Adicione o repositório JitPack ao seu `build.gradle`:

```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```

2. Adicione a dependência:

```gradle
dependencies {
    implementation 'com.github.sudojed:reductio:1.0.0'
}
```

#### SBT (Scala)

```scala
resolvers += "jitpack" at "https://jitpack.io"
libraryDependencies += "com.github.sudojed" % "reductio" % "1.0.0"
```

#### Leiningen (Clojure)

```clojure
:repositories [["jitpack" "https://jitpack.io"]]
:dependencies [[com.github.sudojed/reductio "1.0.0"]]
```

### Método 2: Instalação Manual

Se preferir compilar do código fonte:

1. Clone o repositório:
```bash
git clone https://github.com/sudojed/reductio.git
cd reductio
```

2. Compile e instale localmente:
```bash
mvn clean install
```

3. Adicione ao seu projeto Maven:
```xml
<dependency>
    <groupId>com.github.sudojed</groupId>
    <artifactId>reductio</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Método 3: Download do JAR

1. Baixe o JAR da [página de releases](https://github.com/sudojed/reductio/releases)
2. Adicione o JAR ao classpath do seu projeto

## ✅ Verificação da Instalação

Crie um arquivo de teste para verificar se a instalação foi bem-sucedida:

```java
import com.reductio.Parser;
import com.reductio.Expr;

public class TesteInstalacao {
    public static void main(String[] args) {
        try {
            // Teste simples de análise
            Expr expr = Parser.parse("2 + 3 * 4");
            Expr simplificada = expr.simplify();
            
            System.out.println("Expressão original: 2 + 3 * 4");
            System.out.println("Resultado: " + simplificada.show());
            System.out.println("✅ Reductio instalada com sucesso!");
            
        } catch (Exception e) {
            System.out.println("❌ Erro na instalação: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

Se você ver a saída "✅ Reductio instalada com sucesso!" e o resultado "14", a instalação foi bem-sucedida!

## 🔧 Configuração Adicional

### Para IDEs

#### IntelliJ IDEA
1. Abra seu projeto
2. Vá em **File → Project Structure → Libraries**
3. Clique em **+** e selecione **From Maven**
4. Digite: `com.github.sudojed:reductio:1.0.0`

#### Eclipse
1. Clique com botão direito no projeto
2. **Properties → Java Build Path → Libraries**
3. **Add External JARs** ou configure Maven

#### VS Code
Certifique-se de ter as extensões Java instaladas e que o Maven/Gradle está configurado.

### Configuração de Encoding

Para garantir que caracteres especiais funcionem corretamente:

#### Maven
```xml
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
</properties>
```

#### Gradle
```gradle
compileJava.options.encoding = 'UTF-8'
compileTestJava.options.encoding = 'UTF-8'
```

## 📚 Próximos Passos

Agora que você tem a Reductio instalada:

1. 📖 Leia o [Guia de Início Rápido](Guia-Inicio-Rapido.md)
2. 🔍 Explore os [Conceitos Básicos](Conceitos-Basicos.md)
3. 💡 Veja [Exemplos de Uso](Exemplos-de-Uso.md)
4. 📋 Consulte a [Documentação da API](API-Parser.md)

## 🆘 Solução de Problemas

### Erro: "Package does not exist"
- Verifique se adicionou o repositório JitPack
- Confirme a versão da dependência
- Execute `mvn clean install` ou `gradle clean build`

### Erro: "Unsupported class file major version"
- Verifique se está usando Java 11 ou superior
- Configure a versão do Java no seu build tool

### Erro de dependência transitiva
- Use `mvn dependency:tree` para verificar conflitos
- Exclua dependências conflitantes se necessário

### Problemas com caracteres especiais
- Configure o encoding UTF-8 conforme mostrado acima
- Verifique as configurações de locale do sistema

## 📞 Suporte

Se encontrar problemas durante a instalação:

1. 📖 Consulte a [Seção de Solução de Problemas](Solucao-Problemas.md)
2. 💬 Procure nas [Discussões do GitHub](https://github.com/sudojed/reductio/discussions)
3. 🐛 Abra uma [Issue](https://github.com/sudojed/reductio/issues) se necessário
4. 📧 Entre em contato: abnerjaredejede@gmail.com

---

[← Voltar ao Home](Home.md) | [Próximo: Guia de Início Rápido →](Guia-Inicio-Rapido.md)