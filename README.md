# Calculadora de IMC

Tarea 10 — Ingeniería de Software II — UNEV
Estudiante: **[Nombre del estudiante]**
Docente: Ing. Carlos Escalante

## 1. Descripción general

Esta aplicación desarrollada en Flutter permite calcular el Índice de Masa Corporal
(IMC) a partir del peso y la estatura ingresados por el usuario. La solución está
estructurada con una separación clara entre lógica de negocio, modelos y presentación,
con el propósito de cumplir con los requisitos académicos de la tarea y demostrar un
manejo adecuado de los principios de diseño de software, así como una presentación
clara y formal para una evaluación universitaria.

## 2. Objetivo académico

El proyecto busca evidenciar lo siguiente:
- Captura de datos por parte del usuario.
- Validación de entradas.
- Cálculo correcto del IMC.
- Clasificación del resultado según rangos de referencia.
- Presentación de resultados en una segunda pantalla.
- Implementación de pruebas unitarias.
- Aplicación de una arquitectura simple y organizada.

## 3. Funcionalidades implementadas

- Ingreso de peso y estatura con validación de datos.
- Cálculo automático del IMC mediante la fórmula $\text{IMC} = \frac{peso}{estatura^2}$.
- Clasificación según los rangos de la OMS: bajo peso, peso normal,
  sobrepeso y obesidad.
- Mensaje de recomendación general según la categoría obtenida.
- Pantalla de resultado independiente con opción de volver a calcular.
- Diseño visual más formal, limpio y adecuado para una presentación universitaria.
- Implementación de pruebas unitarias para validar la lógica de negocio.

## 4. Capturas de pantalla

> Pendiente: agregar aquí las evidencias solicitadas por la rúbrica.

| Entorno (`flutter doctor`) | Pantalla principal | Pantalla de resultado |
|---|---|---|
| _(captura aquí)_ | _(captura aquí)_ | _(captura aquí)_ |

## 5. Arquitectura del proyecto

```text
lib/
├── main.dart                     # Punto de arranque y configuración de MaterialApp
├── models/
│   └── resultado_imc.dart        # Entidad de dominio: ResultadoImc, CategoriaImc
├── logic/
│   └── calculadora_imc.dart      # Lógica de negocio pura (cálculo, validación, clasificación)
├── screens/
│   ├── home_screen.dart          # Pantalla 1: captura de peso y estatura
│   └── resultado_screen.dart     # Pantalla 2: muestra el resultado
└── widgets/
    ├── campo_numerico.dart       # Componente reutilizable de entrada numérica
    └── tarjeta_resultado.dart    # Componente reutilizable de presentación del resultado

test/
└── calculadora_imc_test.dart     # Pruebas unitarias de la lógica de negocio
```

### Principios aplicados

- Separación de capas: la lógica de negocio está aislada de la interfaz.
- Responsabilidad única: cada clase cumple una función específica.
- Nombres con intención: los métodos y clases expresan claramente su propósito.
- Comprobabilidad: la lógica puede validarse con pruebas unitarias sin depender de la UI.

## 6. Cómo ejecutar el proyecto

```bash
flutter pub get
flutter run
```

Para ejecutar las pruebas unitarias:

```bash
flutter test
```

## 7. Declaración de uso de IA

Se utilizó apoyo de herramientas de inteligencia artificial para estructurar el proyecto,
organizar la documentación y proponer una interfaz más clara y formal. Todo el código
fue revisado y comprendido antes de la entrega, con el fin de presentar una solución
coherente y sustentada ante el docente.

## 8. Enlaces

- Video explicativo: _pendiente_
- Repositorio GitHub: _pendiente_
