# Biblioteca Universitaria

![Maven CI](https://github.com/Jhonatan-gif/Biclioteca-/actions/workflows/ci.yml/badge.svg)

Proyecto en Java para la materia de Calidad de Software. Modela el préstamo y la devolución de libros de una biblioteca universitaria, y aplica pruebas unitarias, cobertura y análisis estático para medir y mejorar la calidad del código.

- **Autor:** Jhonatan ([@Jhonatan-gif](https://github.com/Jhonatan-gif))
- **Grupo:** Grupo 5 - Martes

## Funcionalidad

La clase `Libro` permite:

- Crear un libro con título y autor, sin aceptar valores nulos ni vacíos.
- Prestar un libro disponible; si ya está prestado, lanza `IllegalStateException`.
- Devolver un libro.
- Consultar si está disponible.
- Comparar títulos y libros por su contenido.

## Herramientas

| Herramienta | Uso |
|---|---|
| Java 17 | Versión del código compilado |
| Maven | Compilación y dependencias |
| JUnit 5 | Pruebas unitarias |
| JaCoCo | Cobertura de código |
| Checkstyle | Estilo, con las reglas de Google |
| PMD | Malas prácticas y código sin uso |
| SpotBugs | Detección de posibles defectos |
| GitHub Actions | Integración continua |

## Estructura

```text
.
├── .github/workflows/ci.yml    Pipeline de integración continua
├── src/main/java/Libro.java    Clase principal
├── src/test/java/LibroTest.java    Pruebas unitarias
├── METRICAS_INICIALES.md       Resultados antes de las mejoras
├── METRICAS_FINALES.md         Resultados después de las mejoras
├── Grupo_5_Martes.pdf          Informe de la actividad
└── pom.xml                     Configuración de Maven
```

## Cómo ejecutarlo

Se necesita JDK 17 o superior y Maven. El pipeline usa JDK 21.

```bash
# Ejecutar las pruebas
mvn test

# Ejecutar las pruebas y generar el reporte de cobertura
mvn clean verify

# Ejecutar el análisis estático
mvn checkstyle:checkstyle pmd:pmd compile spotbugs:spotbugs
```

Los reportes se generan en la carpeta `target/`. El de cobertura está en `target/site/jacoco/index.html`.

## Resultados

| Métrica | Inicial | Final |
|---|---:|---:|
| Cobertura de instrucciones | 77,97% | 96,46% |
| Cobertura de líneas | 80,95% | 92,86% |
| Cobertura de ramas | 50,00% | 75,00% |
| Advertencias de Checkstyle | 39 | 0 |
| Violaciones de PMD | 3 | 0 |
| Defectos de SpotBugs | 2 | 0 |

Las 16 pruebas unitarias pasan sin fallos. El detalle está en [METRICAS_INICIALES.md](METRICAS_INICIALES.md) y [METRICAS_FINALES.md](METRICAS_FINALES.md).

## Integración continua

Cada push o pull request a `main` ejecuta seis trabajos: compilación, pruebas, cobertura, Checkstyle, PMD y SpotBugs.
