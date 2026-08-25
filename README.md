# Desafio: Componentes e Injeção de Dependência

Desafio prático do curso **Java Spring Professional** da [Dev Superior](https://devsuperior.club), com foco nos conceitos de **Componentes** (`@Service`) e **Injeção de Dependência via construtor** no Spring Boot.

## 💡 Sobre o desafio

A aplicação simula o cálculo do valor total de um pedido (`Order`), somando o valor do frete e aplicando um desconto percentual. A regra de negócio foi dividida em dois serviços que se comunicam por injeção de dependência:

- **`ShippingService`**: calcula o valor do frete com base no valor básico do pedido:
  - Menor que R$ 100,00 → frete de R$ 20,00
  - Entre R$ 100,00 e R$ 200,00 → frete de R$ 12,00
  - A partir de R$ 200,00 → frete grátis
- **`OrderService`**: depende de `ShippingService` (injetado via construtor) para calcular o valor total do pedido, aplicando o desconto sobre o valor básico e somando o frete.

## 🧱 Estrutura

src/main/java/com/devsuperior/desafio
├── DesafioApplication.java
├── entities
│ └── Order.java
└── services
├── OrderService.java
└── ShippingService.java

## 🔧 Conceitos aplicados

- Componentes Spring (`@Service`)
- Injeção de Dependência via **construtor**
- Inversão de Controle (IoC Container)
- Separação de responsabilidades entre camadas de serviço

## ▶️ Como executar

```bash
./mvnw spring-boot:run
```

Ao subir a aplicação, o `CommandLineRunner` executa automaticamente um exemplo:

Pedido código: 1309
Valor total: R$ 95,90


## 🛠️ Tecnologias

- Java 
- Spring Boot
- Maven

## 📚 Curso

Curso [Java Spring Professional](https://devsuperior.club/courses/5) — Dev Superior