# Arquitectura

## Decisión

Code Review Agent CLI utiliza una **arquitectura MVC ligera, adaptada a Go**.

MVC funciona aquí como una forma sencilla de separar responsabilidades; no buscamos reproducir un MVC web ni introducir un framework. La estructura debe ayudar a entender el flujo del programa, no imponer capas por obligación.

La prioridad es mantener el código idiomático, directo y fácil de probar. No adoptamos arquitectura hexagonal ni añadimos abstracciones anticipadamente.

## Responsabilidades

### `cmd/`: punto de entrada y ensamblado

- Contiene el `main.go` de cada ejecutable.
- Lee o recibe los argumentos iniciales y construye las dependencias.
- Selecciona la configuración y el proveedor que se utilizará.
- Conecta controllers y services.
- Inicia la ejecución y establece el código de salida del proceso.

El `main.go` debe mantenerse pequeño. No debe contener reglas del flujo de revisión ni lógica de negocio.

### Controllers: entrada y salida

Los controllers coordinan la interacción entre la CLI y los casos de uso.

- Reciben los datos ya interpretados por la capa de entrada de la CLI.
- Validan aspectos propios de la solicitud y preparan los parámetros del caso de uso.
- Invocan los services correspondientes.
- Traducen los resultados y errores a una salida entendible para quien ejecuta el comando.

No deben contener la lógica central de revisión ni implementar operaciones Git o llamadas a proveedores.

Un controller solo debe existir cuando aporte una responsabilidad real. No hay que crear uno por cada función o service.

### Services: casos de uso

Los services contienen la lógica que coordina las operaciones del producto.

Ejemplos de responsabilidades:

- Detectar y validar referencias Git.
- Construir y analizar el diff.
- Identificar archivos relacionados.
- Construir el contexto de revisión.
- Coordinar el proveedor principal y el proveedor de respaldo.
- Normalizar los resultados de revisión.

Un service puede utilizar otros componentes para realizar tareas concretas, pero no debe encargarse de imprimir directamente en consola ni depender de detalles de presentación.

### Models: datos del dominio

Contienen los tipos que representan conceptos del proceso de revisión, por ejemplo:

- Diff.
- Review.
- Finding.
- Configuración y opciones de ejecución, cuando corresponda.

Los modelos deben ser claros y contener únicamente los datos y comportamientos que realmente necesiten. No crear tipos para envolver estructuras sin aportar significado.

### Providers: integración con modelos de IA

Cada proveedor encapsula los detalles necesarios para comunicarse con un servicio de IA, por ejemplo Gemini u OpenCode.

- La lógica específica del proveedor permanece dentro de su implementación.
- Los services no deben conocer SDK, endpoints HTTP ni mecanismos de autenticación particulares.
- La selección del proveedor se realiza desde el ensamblado de dependencias.
- El contrato común debe ser pequeño y responder a una necesidad concreta del consumidor.

No es necesario crear una jerarquía de interfaces o fábricas para soportar proveedores futuros hipotéticos.

### Repositories: acceso a Git y fuentes de datos

Agrupan operaciones de acceso a información externa al flujo central, empezando por las operaciones Git necesarias para obtener referencias, diffs y archivos del repositorio.

No convertir cada comando Git en una abstracción independiente. Agrupar operaciones relacionadas cuando facilite su uso, pruebas o mantenimiento.

### Config: configuración

Responsable de cargar, interpretar y validar la configuración de la aplicación. Debe mantener separadas las opciones públicas, los valores por defecto y las credenciales obtenidas de mecanismos seguros.

## Flujo general

Una ejecución típica sigue este recorrido:

```text
CLI / cmd
   |
   v
Controller
   |
   v
Service
   |
   +----> Repository (Git)
   |
   +----> Provider (Gemini / OpenCode)
   |
   v
Model / resultado
   |
   v
Controller
   |
   v
Salida de CLI
```

`main.go` construye los componentes y entrega sus dependencias. El flujo de ejecución no debe depender de un contenedor de inyección de dependencias ni de un framework.

## Dependencias e interfaces

- Preferir llamadas directas cuando una interfaz no aporte flexibilidad o capacidad de prueba real.
- Introducir interfaces pequeñas cuando exista más de una implementación útil o sea necesario aislar una dependencia externa en las pruebas.
- En Go, definir las interfaces cerca del código que las consume, no crear interfaces por cada implementación.
- Mantener los detalles de proveedores y Git fuera de la lógica que coordina el caso de uso.
- Evitar dependencias circulares entre paquetes.

La inversión de dependencias se resuelve de forma pragmática con interfaces pequeñas y ensamblado explícito; no implica adoptar una arquitectura hexagonal completa.

## Organización del código

La estructura de carpetas debe reflejar responsabilidades reales. Una posible organización inicial es:

```text
cmd/
└── review-agent/
    └── main.go

internal/
├── controllers/
├── services/
├── models/
├── providers/
│   ├── gemini/
│   └── opencode/
├── repositories/
│   └── git/
└── config/
```

Esta estructura es una referencia, no una obligación de crear todos los paquetes desde el primer día. En Go, los paquetes deben agruparse por cohesión y uso; no crear carpetas vacías para completar un diagrama.

## Pruebas

- Probar los services por comportamiento, aislando dependencias externas solo cuando sea necesario.
- Probar controllers para validar la traducción entre entrada, caso de uso y salida.
- Probar providers y repositories con respuestas controladas, repositorios temporales o dobles de prueba.
- Evitar que las pruebas unitarias requieran credenciales reales o llamadas de red.
- Mantener las pruebas cerca del paquete que verifican, usando archivos `*_test.go`.

## Criterios para mantener la arquitectura simple

Antes de agregar una capa, interfaz, paquete o patrón, responder:

1. ¿Qué responsabilidad concreta separa?
2. ¿Qué problema actual resuelve?
3. ¿Hace más sencillo probar, cambiar o entender el código?
4. ¿Podemos resolverlo con una función o dependencia directa más simple?

Si no existe un beneficio claro, no agregar la abstracción.

La arquitectura puede evolucionar cuando el código y sus necesidades lo justifiquen. La documentación debe actualizarse junto con esos cambios.
