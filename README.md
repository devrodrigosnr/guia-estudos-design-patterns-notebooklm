# guia-estudos-design-patterns-notebooklm

Base de estudos para entendimento da aplicação de Design Patterns no desenvolvimento de software

---

# Contexto e Objetivos

O objetivo central do caderno temático criado é elevar a maturidade técnica no desenvolvimento de software, tendo como base fontes que abordam o Design Patterns.

Meu objetivo é esclarecer como eu já uso algum padrão de projeto de forma inconsciente em meu dia a dia e entender como aplicar os principais padrões existentes.

---

# Fontes utilizadas

- https://www.alura.com.br/artigos/design-patterns-introducao-padroes-projeto
- https://refactoring.guru/pt-br/design-patterns
- https://www.youtube.com/watch?v=pdU874J56Bg&t=228s

---

# Engenharia de Prompts e "Cicatrizes"

## Pergunta

> "de forma resumida explique o que é SOLID"

## Resposta

> "O **SOLID** é um acrônimo que representa cinco **princípios de design** para a programação orientada a objetos. Diferente dos padrões de projeto, que são "plantas de engenharia" para soluções específicas, os princípios SOLID funcionam como as **"leis da física"** de uma boa arquitetura de software.

Seguir esses princípios torna o software mais robusto, flexível e fácil de manter. Aqui estão os cinco princípios resumidos:

*   **S - SRP (*Single Responsibility Principle*):** Uma classe deve ter um, e somente um, motivo para ser alterada, ou seja, deve ter apenas uma responsabilidade.
*   **O - OCP (*Open-Closed Principle*):** O código deve estar aberto para extensão (novas funcionalidades), mas fechado para modificação (não deve ser necessário alterar o código original).
*   **L - LSP (*Liskov Substitution Principle*):** Uma classe filha deve poder substituir sua classe pai sem quebrar o funcionamento do sistema.
*   **I - ISP (*Interface Segregation Principle*):** Uma classe não deve ser obrigada a depender de métodos (interfaces) que ela não utiliza.
*   **D - DIP (*Dependency Inversion Principle*):** Módulos de alto nível não devem depender de módulos de baixo nível; ambos devem depender de abstrações.

Em resumo, enquanto os padrões de projeto oferecem soluções para problemas recorrentes, o SOLID fornece as diretrizes fundamentais para garantir que essas soluções (e o seu código como um todo) sejam de alta qualidade."

---

## Pergunta

> "Forneça exemplos de código em Java que mostrem de forma clara a aplicação de cada uma das letras do acrônimo SOLID."

## Resposta

> "Embora as fontes fornecidas definam o acrônimo SOLID como as "leis da física" da arquitetura de software e apresentem suas definições teóricas, elas não contêm exemplos de código específicos.

Os exemplos de código em Java a seguir foram elaborados com base em conhecimento externo às fontes para ilustrar os conceitos mencionados nos textos. Recomenda-se a verificação independente desses exemplos.

### S - Single Responsibility Principle (Responsabilidade Única)

Uma classe deve ter apenas um motivo para mudar.

Como não fazer: Uma classe que salva dados e também gera um relatório.

Como fazer:

```java
// Classe responsável apenas pelos dados do Usuário
public class Usuario {
    private String nome;
    // getters e setters
}

// Classe responsável apenas por salvar no banco
public class UsuarioRepository {
    public void salvar(Usuario usuario) {
        // lógica de persistência
    }
}
```

### O - Open-Closed Principle (Aberto-Fechado)

Objetos devem estar abertos para extensão, mas fechados para modificação.

Como fazer: Usar interfaces para adicionar novos comportamentos sem alterar o código existente.

```java
public interface Desconto {
    double aplicar(double valor);
}

public class DescontoNatal implements Desconto {
    public double aplicar(double valor) { return valor * 0.9; }
}

// A classe Calculadora não muda se um novo desconto for criado
public class CalculadoraDePrecos {
    public double calcular(double valor, Desconto desconto) {
        return desconto.aplicar(valor);
    }
}
```

### L - Liskov Substitution Principle (Substituição de Liskov)

Uma classe derivada deve ser substituível por sua classe base.

Como fazer: Garantir que subclasses não alterem o comportamento esperado da base.

```java
public abstract class Ave {
    // Comportamentos comuns a todas as aves
}

public abstract class AveQueVoa extends Ave {
    public abstract void voar();
}

public class Pinguim extends Ave {
    // Pinguim não é forçado a implementar voar() e quebrar o princípio
}
```

### I - Interface Segregation Principle (Segregação de Interface)

Clientes não devem ser forçados a depender de interfaces que não utilizam.

Como fazer: Interfaces pequenas e específicas em vez de uma "interface gorda".

```java
public interface Trabalhador {
    void trabalhar();
}

public interface Comedor {
    void comer();
}

public class Robo implements Trabalhador {
    public void trabalhar() { /* trabalha */ }
    // Robo não precisa implementar comer()
}
```

### D - Dependency Inversion Principle (Inversão de Dependência)

Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações.

Como fazer: Injetar interfaces em vez de classes concretas.

```java
public interface Dispositivo {
    void ligar();
}

public class Lampada implements Dispositivo {
    public void ligar() { /* ... */ }
}

public class Interruptor {
    private Dispositivo dispositivo; // Depende da abstração

    public Interruptor(Dispositivo dispositivo) {
        this.dispositivo = dispositivo;
    }

    public void acionar() {
        dispositivo.ligar();
    }
}
```

Dominar esses princípios, segundo as fontes, permite que você construa sistemas mais robustos e profissionais, servindo como base para a aplicação correta dos Design Patterns"

---

## Pergunta

> "em que casos eu deveria usar o padrão strategy? me forneça exemplos claros de código em Java."

## Resposta

> "De acordo com as fontes, o padrão Strategy é um padrão comportamental utilizado para resolver problemas onde uma tarefa pode ser executada de várias maneiras diferentes.

## Em que casos usar o padrão Strategy?

Você deve aplicar este padrão nos seguintes cenários:

### Variantes de um Algoritmo

Quando você tem uma família de algoritmos (maneiras de fazer algo) e precisa que o sistema escolha ou troque entre eles dinamicamente.

Exemplo: um aplicativo de mapas que oferece as opções de "caminho mais rápido", "caminho mais curto" ou "caminho sem pedágios".

### Isolamento de Lógica

Quando você deseja separar a lógica de um algoritmo específico da classe que o utiliza (o "contexto"), mantendo o código mais limpo e organizado.

### Substituição de Condicionais (Refatoração)

Como uma técnica de refatoração para eliminar estruturas complexas de if/else ou switch que verificam tipos de dados para decidir qual ação tomar.

### Independência de Código

Para permitir que novas estratégias sejam adicionadas sem que seja necessário modificar o código que as consome, respeitando o princípio de estar aberto para extensão e fechado para modificação.

---

# Exemplos de Código em Java

Como as fontes mencionam a existência de exemplos em Java mas não fornecem o código completo nos trechos, os exemplos abaixo foram elaborados com base em conhecimento geral de desenvolvimento para ilustrar os conceitos citados nos textos.

Estas implementações não constam nas fontes e devem ser verificadas de forma independente.

## Exemplo 1: Cálculo de Frete (Estratégias Intercambiáveis)

Neste exemplo, definimos uma interface para o cálculo e diferentes implementações para cada transportadora.

```java
// 1. A Interface Strategy
public interface EstrategiaFrete {
    double calcular(double peso);
}

// 2. Estratégias Concretas
public class FreteExpresso implements EstrategiaFrete {
    public double calcular(double peso) { return peso * 15.0; }
}

public class FreteComum implements EstrategiaFrete {
    public double calcular(double peso) { return peso * 5.0; }
}

// 3. O Contexto (Onde a estratégia é usada)
public class CalculadoraDeFrete {
    private EstrategiaFrete estrategia;

    public void setEstrategia(EstrategiaFrete estrategia) {
        this.estrategia = estrategia;
    }

    public double realizarCalculo(double peso) {
        return estrategia.calcular(peso);
    }
}
```

## Exemplo 2: Rotas de Mapa (Baseado no exemplo das fontes)

```java
// Interface que define o contrato para qualquer tipo de rota
public interface EstrategiaDeRota {
    void construirRota(String pontoA, String pontoB);
}

// Implementações específicas
public class RotaCaminhando implements EstrategiaDeRota {
    public void construirRota(String a, String b) {
        System.out.println("Calculando rota a pé por calçadas e parques.");
    }
}

public class RotaCarro implements EstrategiaDeRota {
    public void construirRota(String a, String b) {
        System.out.println("Calculando rota por avenidas, evitando ruas de terra.");
    }
}

// O App de Mapa usa a estratégia sem saber os detalhes internos dela
public class AppMapa {
    public void gerarRota(String a, String b, EstrategiaDeRota estrategia) {
        estrategia.construirRota(a, b);
    }
}
```

Ao utilizar o Strategy, você cria um sistema onde os objetos se tornam "peças de Lego" que podem ser trocadas conforme a necessidade, facilitando a manutenção e a expansão do software de forma profissional."

---

As respostas do chat se mostraram fiés as fontes definidas e serve como suporte para o entendimento dos padrões e princípios de projetos. Algo que já utilizo diariamente, mas que as vezes nem sabemos que estamos usando.

---

# Miniguia de Estudo (Entrega Final)

## Resumos estruturados do assunto

Os **Padrões de Projeto** (*Design Patterns*) são soluções consolidadas para problemas recorrentes que surgem durante o desenvolvimento e design de software. Eles funcionam como **plantas de construção** ou modelos conceituais que descrevem como resolver um desafio específico, podendo ser adaptados e implementados em diferentes linguagens de programação.

Abaixo, apresento um resumo estruturado com base nas fontes:

### 1. Definição e Conceito

*   **Não são códigos prontos:** Um padrão não é uma biblioteca ou um pedaço de código para copiar e colar, mas sim um modelo de como resolver um problema.

*   **Analogia:** Assim como na engenharia civil não se reinventa a planta de uma viga para cada prédio, na engenharia de software utilizam-se padrões para evitar "reinventar a roda".

*   **Origem:** Embora o conceito tenha surgido na arquitetura em 1978, ele se tornou fundamental no software com o livro da **Gang of Four (GoF)** em 1994, que catalogou 23 padrões clássicos.

### 2. Benefícios da Utilização

*   **Linguagem Comum:** Facilitam a comunicação entre desenvolvedores. Ao dizer "vamos usar um *Strategy*", a equipe entende a intenção sem necessidade de explicações longas.

*   **Economia de Tempo:** Por serem soluções testadas e otimizadas por milhares de programadores, evitam armadilhas comuns e aceleram o processo de desenvolvimento.

*   **Qualidade do Código:** Resultam em sistemas mais organizados, flexíveis, fáceis de manter e extensíveis.

### 3. Categorias Principais (Padrões GoF)

Os padrões são divididos em três grupos, dependendo do tipo de problema que resolvem:

*   **Padrões Criacionais:** Focam nos mecanismos de **criação de objetos**, tornando o sistema mais flexível e independente. Exemplos incluem **Singleton** (garante uma única instância), **Factory Method** e **Builder**.

*   **Padrões Estruturais:** Tratam da **composição de classes e objetos** em estruturas maiores. Exemplos incluem **Adapter** (permite que interfaces incompatíveis colaborem), **Decorator** e **Facade**.

*   **Padrões Comportamentais:** Concentram-se nos **algoritmos e na comunicação** entre os objetos. Exemplos incluem **Strategy** (torna algoritmos intercambiáveis), **Observer** e **Chain of Responsibility**.

### 4. Relação com o SOLID

Embora distintos, os padrões de projeto e o SOLID estão conectados. Enquanto os princípios **SOLID** são vistos como as "leis da física" (diretrizes de alto nível para uma boa arquitetura), os **Design Patterns** são as "plantas de engenharia" que aplicam essas leis para construir soluções específicas. Muitos padrões implementam um ou mais princípios SOLID em sua estrutura.

---

# Glossário

Aqui está um glossário estruturado com os principais conceitos sobre Padrões de Projeto e arquitetura de software, baseados nas fontes e em nossa conversa:

## Conceitos Fundamentais

*   **Padrões de Projeto (Design Patterns):** São soluções típicas e consagradas para problemas comuns que ocorrem repetidamente no design de software. Funcionam como "plantas de construção" ou modelos que descrevem como resolver um desafio, devendo ser customizados para cada situação real.

*   **Gang of Four (GoF):** Termo utilizado para se referir aos quatro autores (Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides) que publicaram, em 1994, o livro fundamental que catalogou os 23 padrões clássicos de projeto.

*   **Linguagem Comum:** Um dos maiores benefícios dos padrões, permitindo que desenvolvedores se comuniquem de forma eficiente; ao citar o nome de um padrão, todos na equipe entendem a lógica da solução sem necessidade de explicações longas.

## Categorias de Padrões

*   **Padrões Criacionais (Creational):** Focam nos mecanismos de criação de objetos, buscando aumentar a flexibilidade e a reutilização do código ao tornar o sistema independente de como seus objetos são criados.

*   **Padrões Estruturais (Structural):** Tratam de como montar objetos e classes em estruturas maiores e mais complexas, mantendo a flexibilidade e a eficiência dessa organização.

*   **Padrões Comportamentais (Behavioral):** Concentram-se nos algoritmos, na comunicação e na atribuição de responsabilidades entre os objetos.

## Princípios SOLID

Considerados as "leis da física" da boa arquitetura de software, são diretrizes de alto nível para tornar sistemas orientados a objetos mais robustos e fáceis de manter:

*   **S (SRP):** Princípio da Responsabilidade Única – uma classe deve ter apenas um motivo para mudar.

*   **O (OCP):** Princípio Aberto-Fechado – objetos devem estar abertos para extensão, mas fechados para modificação.

*   **L (LSP):** Princípio da Substituição de Liskov – classes filhas devem poder substituir suas classes base sem quebrar o sistema.

*   **I (ISP):** Princípio da Segregação de Interface – clientes não devem ser forçados a depender de métodos que não utilizam.

*   **D (DIP):** Princípio da Inversão de Dependência – módulos de alto nível não devem depender de módulos de baixo nível; ambos devem depender de abstrações.

## Padrões de Destaque

*   **Strategy:** Permite definir uma família de algoritmos e torná-los intercambiáveis, permitindo que a estratégia seja trocada dinamicamente em tempo de execução.

*   **Singleton:** Garante que uma classe tenha apenas uma única instância em todo o sistema, fornecendo um ponto de acesso global a ela.

*   **Adapter:** Funciona como um "tradutor" que permite que objetos com interfaces incompatíveis colaborem entre si.

*   **Observer:** Define um mecanismo de assinatura para notificar múltiplos objetos sobre qualquer evento que ocorra no objeto que eles estão observando.

*   **Facade (Fachada):** Oferece uma interface simplificada para um conjunto complexo de classes ou um subsistema inteiro.

---

# Conjunto de prompts

## 1. Revisão de Fundamentos e História

"Com base no catálogo do Gang of Four (GoF), explique a diferença conceitual entre os três grandes grupos de padrões (Criacionais, Estruturais e Comportamentais). Para cada grupo, cite um exemplo de problema real que ele visa resolver, utilizando a analogia da 'planta de construção' mencionada nas fontes."

## 2. Conexão entre SOLID e Design Patterns

"Explique por que os princípios SOLID são considerados as 'leis da física' enquanto os Design Patterns são as 'plantas de engenharia'. Como a aplicação do padrão Strategy ajuda a respeitar especificamente o princípio Open-Closed (OCP)? Forneça um exemplo comparativo."

## 3. Cenários de Tomada de Decisão (Problem-Solving)

"Atue como um Arquiteto de Software. Se eu tiver um sistema onde preciso adicionar novas funcionalidades a um objeto de forma dinâmica, sem alterar sua classe original (como adicionar coberturas a um café), qual padrão GoF devo utilizar? Detalhe a estrutura da solução (Decorator) e como ela evita a explosão de subclasses."

## 4. Vocabulário Técnico e Comunicação

"As fontes afirmam que padrões definem uma 'linguagem comum' para a equipe. Crie um diálogo curto entre dois desenvolvedores onde o uso dos termos 'Singleton', 'Facade' e 'Observer' agilize a discussão de uma solução técnica, demonstrando como esses nomes substituem explicações complexas."

## 5. Identificação de "Code Smells" e Refatoração

"Mencione como os padrões de projeto auxiliam no combate à dívida técnica. Identifique um 'mau cheiro' no código (como condicionais excessivos) e explique como a refatoração para o padrão Strategy ou State pode tornar o código mais limpo e fácil de manter."

## 6. Desafio Prático (Mão na Massa)

"Crie um exercício de implementação em Java que exija o uso do padrão Factory Method. O cenário deve ser um sistema de logística que precisa lidar com diferentes tipos de transporte (Caminhão, Navio, Avião) sem que o código principal precise conhecer as classes concretas de cada veículo."

## 7. Glossário e Autoavaliação

"Resuma os pontos principais dos padrões Adapter, Proxy e Builder. Para cada um, defina: 1) O Problema, 2) A Solução Proposta e 3) Um exemplo de uso no mundo real ou em frameworks famosos."
