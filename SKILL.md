---
name: hexagonal-architecture
description: >-
  Diseña, implementa, revisa o refactoriza funcionalidades con arquitectura
  hexagonal (Ports and Adapters) en cualquier lenguaje, framework o dominio.
  Actívala cuando el usuario pida aplicar arquitectura hexagonal, añadir un
  caso de uso, puerto, adaptador o integrar una tecnología externa sin acoplar
  el núcleo de negocio a ella.
---

# Arquitectura hexagonal (Ports and Adapters)

Usa esta guía como criterio adaptable, no como una plantilla que haya que
copiar literalmente. Conserva el lenguaje, las convenciones, las versiones y
las decisiones arquitectónicas que ya tenga el repositorio. Antes de crear
capas o abstracciones, confirma que resuelven una necesidad real.

Esta skill es independiente del dominio: no presupongas entidades, operaciones
CRUD, nombres de paquetes, lenguajes o frameworks concretos. Identifica los
conceptos del negocio en el proyecto y usa esos nombres. No introduzcas
entidades de ejemplo ajenas al dominio solicitado.

## Objetivo y dirección de dependencias

Mantén la lógica de negocio en el núcleo y trata HTTP, bases de datos,
frameworks y servicios externos como detalles reemplazables.

```text
Adaptador de entrada (REST, CLI, mensajería)
             -> puerto de entrada / caso de uso
             -> aplicación y dominio
             -> puerto de salida
             <- adaptador de salida (base de datos, API externa, filesystem)
```

Las flechas representan llamadas. El código de dominio y los contratos internos
no deben depender de Spring MVC, JPA, DTOs HTTP, clientes de proveedores ni
clases de infraestructura. La infraestructura puede depender de los puertos
internos para implementarlos. La inyección de dependencias conecta las piezas
en el borde de la aplicación.

## Estructura orientativa

Adapta los nombres a la estructura existente; no muevas todo el proyecto solo
para que coincida con este ejemplo.

```text
<feature>/
  domain/
    model/
    ports/
      in/       # contratos de casos de uso
      out/      # contratos de lo que el núcleo necesita
  application/
    usecases/   # orquestación y reglas de aplicación
  infrastructure/
    web/        # controladores, DTOs y mapeadores HTTP
    persistence/# modelos de persistencia, repositorios y adaptadores
```

Es una estructura ilustrativa, no obligatoria. Usa las convenciones y
tecnologías del proyecto: puede ser un monolito modular, varios módulos o una
estructura distinta. En proyectos pequeños se pueden agrupar los puertos y
casos de uso de otra forma. Lo importante es la dirección de dependencias y
que cada adaptador quede fuera del núcleo, no el nombre exacto de cada paquete.

## Flujo de trabajo

1. **Reconoce el proyecto antes de editar.** Lee instrucciones locales,
   estructura, modelos, casos de uso, puertos, adaptadores, configuración,
   pruebas y build. Identifica versiones de Java/Spring, patrones ya usados,
   reglas de negocio y puntos de entrada. Busca implementaciones similares y
   evita duplicar abstracciones.
2. **Traza la funcionalidad verticalmente.** Sigue la solicitud desde el
   adaptador de entrada hasta el puerto de entrada, la aplicación, los puertos
   de salida y sus adaptadores. Para una funcionalidad existente, encuentra
   también sus pruebas y sus efectos observables.
3. **Define el contrato y comportamiento.** Aclara entradas, salidas, errores,
   límites transaccionales y semántica de operaciones (incluidos no encontrado,
   duplicados y actualizaciones parciales). Pregunta al usuario solo si queda
   una decisión de comportamiento importante que no pueda inferirse.
4. **Implementa por el camino mínimo completo.** Modifica los contratos
   necesarios, la lógica de aplicación y los adaptadores involucrados; conserva
   el estilo del repositorio. No introduzcas capas, bibliotecas ni interfaces
   genéricas sin necesidad.
5. **Verifica las fronteras.** Añade o actualiza pruebas para las reglas y
   comportamientos relevantes. Ejecuta las pruebas y comprobaciones más
   específicas disponibles, y corrige fallos causados por el cambio.
6. **Revisa dependencias y salida.** Comprueba que el dominio no importa
   infraestructura, que las conversiones ocurren en los adaptadores y que la
   API conserva su contrato esperado. Informa brevemente qué cambió y qué
   comprobaciones se ejecutaron.

## Responsabilidades por componente

### Dominio

- Representa conceptos y reglas del negocio sin anotaciones ni tipos de
  infraestructura.
- No conviertas cada objeto en una entidad rica artificialmente: introduce
  invariantes y comportamiento en el dominio cuando el problema lo justifique.
- Usa tipos adecuados para valores y resultados. No expongas entidades JPA o
  modelos de transporte como modelo de dominio.

### Puertos de entrada y aplicación

- Define puertos de entrada para las operaciones que un actor externo puede
  solicitar. Sus contratos expresan intención de negocio, no detalles HTTP.
- Define puertos de salida en términos de las necesidades del caso de uso
  (por ejemplo, cargar o guardar un producto), no de Spring Data.
- Implementa el comportamiento en casos de uso. La aplicación coordina dominio
  y puertos; el dominio conserva las reglas del negocio.
- Devuelve resultados que permitan representar explícitamente la ausencia,
  conflicto o resultado de la operación. Evita ocultar esos resultados.
- Mantén límites transaccionales donde corresponda a la operación de aplicación
  y según las prácticas del proyecto; no los sitúes en controladores por
  conveniencia.

### Adaptadores de entrada

- Traduce HTTP/CLI/mensajes al contrato del caso de uso y traduce sus
  resultados a respuestas propias del canal.
- Mantén DTOs de entrada/salida separados del dominio cuando exista un contrato
  externo. Valida formato y restricciones de entrada en el borde y valida
  invariantes de negocio en el núcleo.
- Traduce errores de aplicación a códigos/respuestas del canal en un lugar
  coherente (por ejemplo, un manejador global de excepciones REST). No repitas
  `try/catch` por controlador ni descartes el contexto del error.
- No inyectes directamente un repositorio de infraestructura en un controlador.

### Adaptadores de salida

- Implementa puertos internos y convierte los modelos de dominio a modelos
  específicos de persistencia o proveedor, y viceversa, cuando los modelos
  difieran.
- Mantén SDKs, clientes de proveedores, modelos ORM, consultas y configuración
  técnica dentro de infraestructura.
- Asegura que las operaciones de actualización no sobrescriban campos con
  valores por defecto o datos omitidos accidentalmente.
- Propaga errores técnicos de forma explícita o tradúcelos a errores internos
  conocidos; no devuelvas éxito ficticio ni uses valores por defecto silenciosos.

### Composición

- Deja que el mecanismo de composición existente conecte implementaciones con
  contratos; puede ser un contenedor de dependencias, configuración explícita
  u otro mecanismo del stack.
- Reutiliza el mecanismo de composición existente. Añade configuración manual
  solo si el proyecto ya lo requiere o si hace falta resolver ambigüedad.

## Pruebas que se deben considerar

Elige las pruebas proporcionales al cambio y al stack existente:

- **Dominio/aplicación:** reglas, resultados, ausencia, conflictos y llamadas
  esperadas a puertos; estas pruebas no deberían requerir base de datos ni
  contexto Spring si no es necesario.
- **Adaptador de persistencia:** conversión entre dominio y entidad, consultas,
  actualización, borrado y comportamiento con registros ausentes.
- **Adaptador web:** validación de request, códigos y cuerpos de respuesta,
  traducción de errores y contrato de rutas.
- **Integración:** composición real del contexto y, cuando aporte valor,
  persistencia o API completa.

No consideres suficiente una prueba que solo arranca el contexto si la
funcionalidad modifica reglas, persistencia o respuestas. Evita acoplar las
pruebas a detalles internos que no forman parte del contrato.

## Decisiones para operaciones y estados

- **Identidad y persistencia:** define quién genera y controla los identificadores;
  no confíes en valores externos sin validar las reglas del dominio.
- **Ausencia y conflictos:** representa explícitamente resultados como no
  encontrado, duplicado o conflicto, y tradúcelos al protocolo del adaptador
  entrante cuando corresponda.
- **Colecciones:** acuerda orden, filtros y paginación si el volumen o el
  contrato lo requieren; no añadas complejidad preventiva.
- **Cambios de estado:** distingue entre reemplazo y cambio parcial. Conserva
  los datos que no deban cambiar y valida las transiciones según las reglas del
  dominio.
- **Operaciones repetibles:** decide y prueba el comportamiento ante reintentos
  y solicitudes repetidas cuando pueda haber efectos secundarios.
- **Validación y errores:** valida el formato en la entrada, las reglas de
  negocio en el núcleo y los fallos técnicos en el adaptador. No confundas
  esos tipos de error.

El número y tamaño de los puertos depende de la cohesión de las operaciones:
pueden existir contratos separados o uno más cohesivo. Sigue los patrones
existentes si son consistentes con el objetivo. Evita clases de servicio que
solo delegan si no aportan orquestación o una frontera útil.

## Adaptación al dominio del proyecto

Antes de diseñar una solución, extrae el vocabulario real del repositorio y de
la solicitud: actores, conceptos, invariantes, procesos y sistemas externos.
Usa ese vocabulario en nombres, contratos y pruebas. Si el proyecto es de
aviación, trabaja con sus conceptos reales (por ejemplo, los que ya defina el
proyecto) y no lo conviertas en un catálogo de productos; si es de otro sector,
adáptate de la misma manera. No inventes reglas de negocio por analogía.

## Criterios de finalización

Antes de terminar, verifica que:

- cada interacción externa atraviesa un puerto y ningún controlador llama
  directamente a persistencia;
- el núcleo no importa clases de infraestructura o transporte;
- modelos y errores se traducen en la frontera adecuada;
- los resultados de ausencia, validación y fallos técnicos no quedan ocultos;
- las pruebas cubren el comportamiento afectado, no solo el arranque;
- se ejecutaron las comprobaciones pertinentes y se comunicaron sus resultados.
