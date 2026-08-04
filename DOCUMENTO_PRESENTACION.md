# Documento de presentación

## Proyecto: Calculadora de IMC

### Descripción general
Esta aplicación desarrollada en Flutter permite calcular el Índice de Masa Corporal (IMC) a partir del peso y la estatura ingresados por el usuario. La solución está diseñada para ser clara, funcional y fácil de usar, además de mostrar una estructura organizada que permite comprender el funcionamiento de la aplicación de forma sencilla.

### Objetivo del proyecto
El objetivo de esta aplicación es demostrar la implementación de una solución básica pero completa en Flutter, aplicando conceptos de:
- captura de datos por parte del usuario,
- validación de entradas,
- cálculo del IMC,
- clasificación del resultado según rangos de referencia,
- presentación de resultados en una pantalla independiente,
- y pruebas unitarias para verificar la lógica.

### Funcionalidades implementadas
- Ingreso de peso y estatura.
- Validación de datos para evitar valores inválidos.
- Cálculo automático del IMC.
- Clasificación del resultado en categorías como bajo peso, peso normal, sobrepeso y obesidad.
- Mostrar una recomendación general según la categoría obtenida.
- Pantalla de resultados con diseño claro y organizado.

### Estructura del proyecto
El proyecto está organizado en carpetas para separar responsabilidades:

- lib/main.dart: punto de entrada de la aplicación.
- lib/logic/: contiene la lógica de negocio.
- lib/models/: contiene los modelos de datos.
- lib/screens/: contiene las pantallas de la interfaz.
- lib/widgets/: contiene los componentes reutilizables.
- test/: contiene las pruebas unitarias.

### Lógica de negocio
La lógica del cálculo del IMC se encuentra separada de la interfaz. Esto permite que la aplicación sea más fácil de mantener y probar. La clase encargada de este proceso valida los datos y clasifica el resultado según la fórmula del IMC.

### Pruebas realizadas
Se implementaron pruebas unitarias para verificar que la lógica del cálculo funcione correctamente en distintos casos, incluyendo:
- IMC normal,
- bajo peso,
- sobrepeso,
- obesidad,
- y entradas inválidas.

### Valor académico del proyecto
Este proyecto permite evidenciar el uso de técnicas básicas de desarrollo de aplicaciones móviles, así como la organización del código y la importancia de separar la lógica de negocio de la interfaz.

### Conclusión
La aplicación cumple con la función principal para la que fue creada: calcular y clasificar el IMC de forma sencilla, clara y organizada, ofreciendo una experiencia básica pero funcional para el usuario.
