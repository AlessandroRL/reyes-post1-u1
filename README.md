# Taller Unidad 1 – Refactorización con Principios SOLID

## Información del Proyecto

**Repositorio:** reyes-post1-u1  
**Estudiante:** Alessandro Reyes  
**Asignatura:** Patrones de Diseño  
**Unidad:** Unidad 1 – Refactorización y Principios SOLID  

---

# Descripción del Proyecto

Este proyecto consiste en analizar un sistema de procesamiento de órdenes que presenta múltiples violaciones a los principios **SOLID** de diseño de software.

Posteriormente se realiza una **refactorización del código** con el objetivo de mejorar su diseño, separando responsabilidades, reduciendo el acoplamiento y permitiendo que el sistema sea más fácil de extender y mantener.

El sistema permite:

- Procesar órdenes
- Calcular impuestos
- Aplicar descuentos
- Guardar órdenes
- Enviar notificaciones por correo
- Generar reportes de órdenes

---

# Tecnologías utilizadas

- Java
- Maven
- Git
- GitHub
- Visual Studio Code

---

# Análisis de Violaciones SOLID

A continuación se identifican las principales violaciones a los principios SOLID presentes en el código original y la solución aplicada en la refactorización.

| Principio SOLID | Violación identificada | Solución aplicada |
|----------------|-----------------------|------------------|
| **Single Responsibility Principle (SRP)** | La lógica de cálculo, persistencia y notificación estaba concentrada en una sola clase. | Se separaron responsabilidades en clases independientes como `OrderRepository`, `EmailNotifier` y `TaxCalculator`. |
| **Open/Closed Principle (OCP)** | El sistema requería modificar código existente para agregar nuevos tipos de descuento. | Se creó la interfaz `DiscountStrategy` para permitir agregar nuevas estrategias sin modificar el código existente. |
| **Liskov Substitution Principle (LSP)** | No existía una abstracción clara para los descuentos. | Las clases `VipDiscount`, `RegularDiscount` y `NoDiscount` implementan `DiscountStrategy`, permitiendo intercambiarlas sin afectar el sistema. |
| **Interface Segregation Principle (ISP)** | No existía separación clara de interfaces para funcionalidades específicas. | Se definió la interfaz `DiscountStrategy` con un único propósito: aplicar descuentos. |
| **Dependency Inversion Principle (DIP)** | `OrderService` dependía directamente de implementaciones concretas. | Se modificó para depender de la abstracción `DiscountStrategy`. |

---

# Estructura del Repositorio
reyes-post1-u1
│
├── src
│ └── main
│ └── java
│ └── com
│ └── patrones
│ └── u1
│ ├── Main.java
│ ├── OrderService.java
│ ├── OrderRepository.java
│ ├── OrderReporter.java
│ ├── EmailNotifier.java
│ ├── TaxCalculator.java
│ ├── DiscountStrategy.java
│ ├── VipDiscount.java
│ ├── RegularDiscount.java
│ └── NoDiscount.java
│
└── pom.xml

---

# Instrucciones para ejecutar el proyecto

## 1 Clonar el repositorio
git clone https://github.com/TU_USUARIO/reyes-post1-u1.git

## 2 Entrar a la carpeta del proyecto
cd reyes-post1-u1

## 3 Limpiar el proyecto
mvn clean

## 4 Compilar el proyecto
mvn compile

## 5 Ejecutar el programa
java -cp target/classes com.patrones.u1.Main


Resultados

A continuación se muestra la ejecución del programa desde la clase Main.

<img width="1364" height="767" alt="image" src="https://github.com/user-attachments/assets/06fca34c-6dc6-4b4a-b368-9a76ec399757" />
