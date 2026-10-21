<div align="center">

# Administración de Proyectos Informáticos

### ISW-912 · Ingeniería del Software

**Universidad Técnica Nacional**  
**Sede Regional de San Carlos**

**Profesor:** Deiver Cubero Molina  
**Estudiantes:** John Alejandro Araya Echeverría y Ryan Eliecer Vega Solano  
**Septiembre de 2026**

---

# Sistema web de catálogo y gestión de pedidos para Moya's Pizza

*Repositorio de entregables semanales del curso*

</div>

## Tabla de contenido

- [Semana 1: Planteamiento del proyecto](#semana-1-planteamiento-del-proyecto)
  - [Tema del proyecto](#11-tema-del-proyecto)
  - [Problema identificado](#12-problema-identificado)
  - [Proyecto propuesto](#13-proyecto-propuesto)
  - [Valor esperado](#14-valor-esperado)
  - [Indicadores de verificación](#15-indicadores-de-verificación)
  - [Objetivos](#16-objetivos)
- [Semana 2: Taller de interesados del proyecto](#semana-2-taller-de-interesados-del-proyecto)
  - [Identificación y registro de interesados](#21-identificación-y-registro-de-interesados)
  - [Justificación de las valoraciones](#22-justificación-de-las-valoraciones)
  - [Mapa Poder-Interés](#23-mapa-poder-interés)
  - [Tres interesados críticos](#24-tres-interesados-críticos)
  - [Enfoque de gestión del proyecto](#25-enfoque-de-gestión-del-proyecto)
- [Semana 3: Formalización y gestión del proyecto](#semana-3-formalización-y-gestión-del-proyecto)
  - [Acta de Inicio (Project Charter)](#31-acta-de-inicio-project-charter)
  - [Definición del Scrum Team](#32-definición-del-scrum-team)
  - [Análisis del entorno (Lean Canvas y EEFs)](#33-análisis-del-entorno-lean-canvas-y-eefs)
- [Semana 4: Planificación ágil del trabajo](#semana-4-planificación-ágil-del-trabajo)
  - [Criterios y horizonte de planificación](#41-criterios-y-horizonte-de-planificación)
  - [Product Backlog inicial](#42-product-backlog-inicial)
  - [Product Backlog refinado](#43-product-backlog-refinado)
  - [Plan de Sprints de diez semanas](#44-plan-de-sprints-de-diez-semanas)
  - [Sprint Backlogs y tareas](#45-sprint-backlogs-y-tareas)
  - [Definition of Done](#46-definition-of-done-dod)
  - [Seguimiento y control de cambios](#47-seguimiento-y-control-de-cambios)
- [Semana 5: Historias de usuario del proyecto](#semana-5-historias-de-usuario-del-proyecto)
  - [Criterios de elaboración](#51-criterios-de-elaboración)
  - [Relación entre requerimientos e historias](#52-relación-entre-requerimientos-e-historias)
  - [Historias de usuario](#53-historias-de-usuario)
- [Próximas semanas](#próximas-semanas)

---

## Semana 1: Planteamiento del proyecto

### 1.1 Tema del proyecto

**Sistema web de catálogo y gestión de pedidos para Moya's Pizza.**

### 1.2 Problema identificado

Moya's Pizza es una pizzería local que recibe pedidos únicamente mediante llamadas telefónicas y mensajes de WhatsApp. El dueño atiende estos canales mientras prepara las pizzas, lo que ocasiona los siguientes problemas:

- **Errores y pérdida de pedidos:** los pedidos se anotan en papel o se recuerdan de memoria, con posibles equivocaciones en tamaños, cantidades y precios.
- **Interrupciones en la cocina:** atender llamadas durante la preparación aumenta los tiempos de entrega y limita la cantidad de pedidos que pueden atenderse simultáneamente.
- **Ausencia de registros de ventas:** no es posible consultar cuánto se vendió en un día, identificar los productos más solicitados ni fundamentar decisiones sobre precios y promociones.
- **Información limitada para los clientes:** deben llamar para conocer el menú, los precios, las promociones y los tiempos de espera.

### 1.3 Proyecto propuesto

Se propone desarrollar e implementar un sitio web propio compuesto por tres elementos:

1. **Catálogo público:** permitirá consultar pizzas, combos, promociones, precios actualizados y descuentos vigentes.
2. **Proceso de pedido guiado:** permitirá crear un carrito, consultar un tiempo estimado de espera según la carga de la cocina, proporcionar datos de contacto y registrar el pedido directamente en la base de datos.
3. **Panel de administración:** ofrecerá al dueño acceso restringido para gestionar el menú, los precios, las promociones y los descuentos; recibir pedidos en tiempo real, actualizar su estado hasta la entrega y consultar el historial de ventas.

El sistema se plantea sobre servicios con planes gratuitos, por lo que el único costo recurrente previsto es la renovación anual del dominio. **No se procesarán pagos en línea:** el cliente indicará su método de pago y cancelará en el local o contra entrega.

### 1.4 Valor esperado

El proyecto busca reducir la carga de trabajo del dueño y proporcionarle información útil para administrar el negocio. Se esperan los siguientes beneficios:

- Reducir errores al permitir que cada cliente seleccione sus productos y que el sistema calcule el total con los precios vigentes.
- Aumentar la capacidad de atención al disminuir las interrupciones para contestar llamadas.
- Consultar las ventas por día o por rango de fechas.
- Dar autonomía al dueño para modificar precios, publicar promociones y cerrar temporalmente el negocio sin intervención técnica.
- Evitar costos operativos recurrentes adicionales y comisiones por pedido.

### 1.5 Indicadores de verificación

Para evaluar los resultados del proyecto se proponen estos indicadores:

| Indicador | Qué permitirá verificar |
| --- | --- |
| Porcentaje de pedidos recibidos por el sitio frente a llamadas | Adopción del canal digital. |
| Cantidad de pedidos con errores antes y después de implementar el sistema | Reducción de errores en la toma de pedidos. |
| Disponibilidad del historial diario de ventas | Acceso a información para la gestión del negocio. |

### 1.6 Objetivos

#### Objetivo general

Desarrollar e implementar un sistema web que permita a Moya's Pizza publicar su catálogo, recibir pedidos en línea y administrar su operación diaria, sin incorporar costos recurrentes al negocio.

#### Objetivos específicos (planteamiento inicial)

1. Analizar el proceso actual de toma de pedidos del negocio e identificar sus principales puntos de falla.
2. Definir los requerimientos funcionales y no funcionales del sistema junto con el cliente.
3. Diseñar la estructura de datos que soporte el catálogo, las promociones y el registro histórico de pedidos.
4. Desarrollar el sitio público y el panel de administración conforme a los requerimientos definidos.

---

## Semana 2: Taller de interesados del proyecto

### 2.1 Identificación y registro de interesados

Se identificaron **nueve interesados** relacionados con el proyecto. El poder y el interés se valoran de **1 (muy bajo) a 5 (muy alto)**. Las actitudes y puntuaciones son valoraciones iniciales para el taller.

| Interesado | Necesidad | Poder | Interés | Actitud | Estrategia |
|---|---|:---:|:---:|---|---|
| Dueño de Moya's Pizza | Administrar pedidos, productos, promociones y ventas. | 5 | 5 | Favorable | Gestionar de cerca. |
| Clientes | Consultar el menú y realizar pedidos fácilmente. | 3 | 5 | Favorable | Mantener informados. |
| Personal de cocina | Recibir pedidos claros y conocer los tiempos de preparación. | 3 | 5 | Favorable | Involucrar en pruebas. |
| Equipo de desarrollo | Contar con requerimientos claros y recursos suficientes. | 4 | 5 | Favorable | Gestionar de cerca. |
| Administrador del sistema | Gestionar el catálogo, los pedidos y las promociones. | 4 | 5 | Favorable | Gestionar de cerca. |
| Proveedores tecnológicos | Garantizar el uso adecuado de sus servicios. | 4 | 3 | Neutral | Mantener satisfechos. |
| Profesor del curso | Verificar el cumplimiento de los objetivos académicos. | 4 | 4 | Favorable | Gestionar de cerca. |
| Proveedores de ingredientes | Mantener la relación comercial con el negocio. | 2 | 2 | Neutral | Monitorear. |
| Personal de entrega | Recibir información correcta de los pedidos. | 2 | 4 | Favorable | Mantener informado. |

### 2.2 Justificación de las valoraciones

- **Dueño (5, 5):** autoriza las decisiones comerciales y tiene interés directo en mejorar la operación diaria.
- **Clientes (3, 5):** necesitan consultar información y hacer pedidos sin dificultades; influyen mediante sus comentarios, aunque no aprueban el proyecto.
- **Personal de cocina (3, 5):** el flujo de recepción de pedidos y los tiempos de preparación afectan directamente su trabajo.
- **Equipo de desarrollo (4, 5):** toma decisiones técnicas y ejecuta el proyecto, dentro del alcance acordado con el dueño.
- **Administrador del sistema (4, 5):** utiliza las funciones de gestión del catálogo, pedidos y promociones, por lo que tiene influencia operativa e interés elevado. Este rol podría ser desempeñado por el propio dueño.
- **Proveedores tecnológicos (4, 3):** las condiciones y límites de los servicios gratuitos pueden afectar la implementación, aunque no participan en las decisiones comerciales.
- **Profesor (4, 4):** supervisa los entregables académicos y evalúa el trabajo, sin dirigir el negocio.
- **Proveedores de ingredientes (2, 2):** mantienen una relación comercial con la pizzería, pero su participación en el desarrollo del sistema es limitada.
- **Personal de entrega (2, 4):** necesita datos correctos para las entregas, aunque tiene poca autoridad sobre el alcance del proyecto.

### 2.3 Mapa Poder-Interés

Se consideran **altos los valores 4 y 5** y **bajos los valores de 1 a 3**. El mapa corresponde a los nueve interesados del registro anterior.

![Mapa Poder-Interés del proyecto Moya's Pizza](assets/mapa-poder-interes.png)

| | **Interés bajo (1–3)** | **Interés alto (4–5)** |
|---|---|---|
| **Poder alto (4–5)** | **Mantener satisfechos:** proveedores tecnológicos (4, 3). | **Gestionar de cerca:** dueño de Moya's Pizza (5, 5); equipo de desarrollo (4, 5); administrador del sistema (4, 5); profesor del curso (4, 4). |
| **Poder bajo (1–3)** | **Monitorear:** proveedores de ingredientes (2, 2). | **Mantener informados:** clientes (3, 5); personal de cocina (3, 5); personal de entrega (2, 4). |

### 2.4 Tres interesados críticos

**1. Dueño de Moya's Pizza.** Tiene autoridad para aprobar las decisiones comerciales y conoce las necesidades del negocio. Se le involucrará mediante reuniones semanales, revisión de prototipos, demostraciones del sistema y validación de los entregables.

**2. Personal de cocina.** El sistema debe presentar pedidos claros y tiempos de preparación realistas. Se le involucrará mediante entrevistas sobre el proceso actual y pruebas del flujo de recepción y actualización de pedidos.

**3. Clientes.** Utilizarán el catálogo y el proceso de pedidos. Se les involucrará mediante encuestas breves y pruebas de usabilidad para evaluar la navegación, la claridad de precios y la facilidad para realizar pedidos.

### 2.5 Enfoque de gestión del proyecto

**Enfoque seleccionado: híbrido (predictivo y adaptativo).**

El componente **predictivo** se utilizará para establecer el alcance general, los entregables, los recursos y las restricciones conocidas desde el inicio. Entre ellas están el uso de servicios en sus planes gratuitos, el dominio como único costo recurrente previsto y la decisión de no procesar pagos en línea.

El componente **adaptativo** se utilizará para desarrollar y validar progresivamente el catálogo, el proceso de pedidos y el panel administrativo. Las revisiones con el dueño y las pruebas con usuarios permitirán ajustar la navegación, la presentación de la información y los flujos de trabajo conforme se identifiquen necesidades.

El enfoque híbrido permite conservar una planificación inicial y controlar las restricciones del proyecto, sin impedir ajustes basados en la retroalimentación de los interesados durante el desarrollo.

---

## Semana 3: Formalización y gestión del proyecto

### 3.1 Acta de Inicio (Project Charter)

El acta formaliza el propósito, el alcance inicial y las condiciones generales del proyecto. Constituye una base de referencia para el equipo y para la validación de las decisiones con el dueño del negocio. **Se presenta como propuesta académica, pendiente de validación formal con el patrocinador.**

| Elemento | Definición |
|---|---|
| Nombre del proyecto | Sistema web de catálogo y gestión de pedidos para Moya's Pizza. |
| Organización beneficiaria | Moya's Pizza. |
| Patrocinador y responsable de validación comercial | Dueño de Moya's Pizza. |
| Equipo ejecutor | John Alejandro Araya Echeverría y Ryan Eliecer Vega Solano. |
| Contexto académico | ISW-912, Universidad Técnica Nacional, período de trabajo de 14 semanas. |
| Enfoque de gestión | Híbrido: planificación general predictiva y desarrollo incremental adaptativo. |
| Estado del acta | Propuesta inicial, sujeta a revisión y aprobación. |

#### 3.1.1 Justificación

Actualmente, el dueño recibe pedidos por llamadas y WhatsApp mientras prepara pizzas. Esto ocasiona interrupciones, errores o pérdida de pedidos y falta de registros de ventas. El proyecto busca organizar la recepción de pedidos y facilitar la consulta del menú, las promociones y la información de ventas, sin incorporar costos operativos recurrentes adicionales a la renovación prevista del dominio.

#### 3.1.2 Objetivos

**Objetivo general:** Desarrollar e implementar un sistema web que permita a Moya's Pizza publicar su catálogo, recibir pedidos en línea y administrar su operación diaria, sin incorporar costos recurrentes al negocio.

**Objetivos específicos:**

1. Analizar el proceso actual de toma de pedidos e identificar sus principales puntos de falla.
2. Definir los requerimientos funcionales y no funcionales junto con el cliente.
3. Diseñar la estructura de datos del catálogo, las promociones y el historial de pedidos.
4. Desarrollar el sitio público y el panel administrativo conforme a los requerimientos definidos.

#### 3.1.3 Alcance general y límites

**Incluye:** catálogo público de pizzas, combos, promociones y precios; carrito y proceso guiado para registrar pedidos con datos de contacto y tiempo estimado de espera; panel de acceso restringido para gestionar productos, precios, descuentos y promociones, visualizar y actualizar pedidos, y consultar el historial de ventas.

**Excluye:** procesamiento de pagos en línea, cobro automático y comisiones por pedidos mediante plataformas externas. El pago se realizará en el local o contra entrega, según el método declarado por el cliente.

**Límite operativo:** la gestión cotidiana del negocio y el abastecimiento de ingredientes no forman parte del desarrollo del sistema. El cálculo de espera deberá validarse con el negocio antes de considerarse una función terminada.

#### 3.1.4 Entregables principales

| Entregable | Resultado esperado |
|---|---|
| Análisis de requerimientos | Necesidades funcionales y no funcionales documentadas y revisadas. |
| Diseño de datos | Estructura para productos, promociones, pedidos e historial de ventas. |
| Catálogo público | Consulta de productos, precios y promociones vigentes. |
| Flujo de pedidos | Carrito, captura de datos y registro de pedidos. |
| Panel administrativo | Gestión del menú y de pedidos, con consulta de ventas. |
| Pruebas y documentación | Evidencia de validación funcional y documentación de entrega. |

#### 3.1.5 Restricciones y supuestos

| Tipo | Descripción |
|---|---|
| Tiempo | El trabajo académico se organiza en un período de 14 semanas. |
| Costo | Se priorizarán servicios en planes gratuitos; el único costo recurrente previsto es el dominio anual. |
| Alcance | No se integrarán pagos en línea. |
| Disponibilidad | La revisión de requisitos y resultados depende del tiempo que pueda dedicar el dueño. |
| Supuesto | El negocio podrá facilitar información del menú y retroalimentación para las validaciones. |
| Supuesto | Los servicios gratuitos elegidos serán suficientes para el alcance inicial; esto debe verificarse. |

#### 3.1.6 Riesgos iniciales

| Riesgo | Posible efecto | Respuesta propuesta |
|---|---|---|
| Límites o cambios en los planes gratuitos | Restricciones técnicas o necesidad de ajustar la solución. | Revisar cuotas y condiciones; evitar dependencias innecesarias. |
| Poca disponibilidad del dueño | Retrasos en decisiones y validaciones. | Acordar revisiones breves y registrar decisiones pendientes. |
| Cambios de requisitos durante el desarrollo | Retrabajo o retrasos. | Priorizar el Product Backlog y evaluar cada cambio frente al alcance. |
| Tiempo académico limitado | Funcionalidades incompletas. | Entregar incrementos funcionales y priorizar lo indispensable. |
| Manejo inadecuado de datos de contacto | Riesgos de privacidad y confianza. | Limitar los datos recopilados y aplicar controles de acceso. |

#### 3.1.7 Criterios de éxito y validación

Se considerará que la solución cumple su propósito inicial cuando se demuestre que: **(a)** el catálogo presenta productos y precios vigentes; **(b)** un cliente puede registrar un pedido con los datos requeridos; **(c)** el dueño puede consultar y actualizar los pedidos desde el panel; **(d)** existe un historial de ventas consultable; y **(e)** se respetan las exclusiones y restricciones acordadas. Estos criterios deberán convertirse en casos de prueba y ser validados con el dueño.

Los indicadores de impacto definidos en la [Semana 1](#15-indicadores-de-verificación) —adopción del canal digital, errores de pedidos e historial de ventas— servirán para evaluar los resultados después de la puesta en uso. No se fijan porcentajes de mejora sin una línea base.

### 3.2 Definición del Scrum Team

El equipo académico está integrado por dos estudiantes. Para cubrir las responsabilidades solicitadas en clase, ambos participarán como **Developers** y cada uno asumirá adicionalmente una responsabilidad de gestión. Esta es una adaptación práctica por el tamaño del equipo, no una estructura de tres personas distintas.

#### 3.2.1 Asignación de roles

| Integrante | Rol asignado | Responsabilidades principales |
|---|---|---|
| **John Alejandro Araya Echeverría** | **Scrum Master y Developer** | Facilitar los eventos de Scrum, dar seguimiento a impedimentos, promover la mejora continua y desarrollar y probar funcionalidades. |
| **Ryan Eliecer Vega Solano** | **Product Owner y Developer** | Organizar y priorizar el Product Backlog, aclarar requisitos con el dueño, orientar las decisiones hacia el valor del producto y desarrollar y probar funcionalidades. |

El **dueño de Moya's Pizza** actuará como referente del negocio para validar necesidades y entregables; no se le asigna formalmente un rol interno del Scrum Team académico.

#### 3.2.2 Responsabilidades compartidas

| Actividad | John | Ryan |
|---|---|---|
| Planificación de Sprint | Participa y facilita | Participa y prioriza |
| Gestión del Product Backlog | Apoya con estimaciones técnicas | Responsable de ordenarlo y aclararlo |
| Seguimiento de impedimentos | Facilita su resolución | Colabora |
| Diseño e implementación | Developer | Developer |
| Pruebas y revisión de calidad | Developer | Developer |
| Documentación y entregables académicos | Compartida | Compartida |
| Revisión con el dueño | Facilita y presenta avances | Recopila retroalimentación y valida prioridades |

### 3.3 Análisis del entorno (Lean Canvas y EEFs)

El análisis identifica condiciones que pueden favorecer o limitar el desarrollo de Moya's Pizza. Se distinguen los **factores ambientales (EEFs)**, que no están bajo control directo del equipo, de las decisiones internas de alcance y organización.

#### 3.3.1 Factores ambientales de la empresa (EEFs)

| Factor | Condición relevante | Impacto y consideración para el proyecto |
|---|---|---|
| Tecnológico | Uso de servicios externos con planes gratuitos. | Las cuotas, políticas y disponibilidad del proveedor pueden limitar la solución; deben revisarse antes de desplegar. |
| Económico | El negocio busca evitar costos recurrentes adicionales. | Condiciona la selección de infraestructura y obliga a vigilar el consumo de recursos. |
| Organizacional y operativo | El dueño atiende pedidos y participa en la preparación. | Su disponibilidad para entrevistas y pruebas puede ser limitada; conviene programar validaciones breves. |
| Legal y privacidad | El sitio recopilará datos de contacto para gestionar pedidos. | Deben considerarse las obligaciones aplicables de protección de datos y el acceso restringido a esa información. |
| Académico | El curso establece un horizonte de trabajo de 14 semanas. | Exige priorizar entregables y coordinar las revisiones académicas. |
| Adopción de usuarios | Los clientes están acostumbrados a llamadas y WhatsApp. | La interfaz debe ser clara y el cambio de canal debe validarse con usuarios. |

#### 3.3.2 Lean Canvas del proyecto

El siguiente Lean Canvas es un **planteamiento inicial** para analizar la solución; sus hipótesis deberán contrastarse con el dueño y los usuarios.

| Bloque | Aplicación en Moya's Pizza |
|---|---|
| **1. Problema** | Errores o pérdida de pedidos, interrupciones en cocina y ausencia de registros de ventas. |
| **2. Segmentos de clientes** | Clientes actuales y potenciales de la pizzería que desean consultar el menú y realizar pedidos. |
| **3. Propuesta única de valor** | Un canal propio que organiza los pedidos y permite al dueño gestionar información comercial sin depender de comisiones por pedido. |
| **4. Solución** | Catálogo público, proceso guiado de pedidos y panel administrativo. |
| **5. Canales** | Sitio web propio; llamadas y WhatsApp como canales actuales de contacto y posible difusión. |
| **6. Fuentes de ingresos** | Ventas de pizzas, combos y otros productos del negocio; el sistema no introduce pagos digitales. |
| **7. Estructura de costos** | Renovación anual del dominio y uso previsto de planes gratuitos; cualquier cambio de consumo deberá evaluarse. |
| **8. Métricas clave** | Porcentaje de pedidos digitales, cantidad de errores reportados y disponibilidad del historial de ventas. |
| **9. Ventaja diferencial** | Adaptación del catálogo y del flujo de pedidos a la operación específica de Moya's Pizza; ventaja propuesta, aún no validada. |

#### 3.3.3 Influencia de los interesados (stakeholders)

Se retoma el registro de **nueve interesados** de la [Semana 2](#21-identificación-y-registro-de-interesados), sin modificar sus puntuaciones ni reemplazar el [mapa Poder-Interés](#23-mapa-poder-interés).

| Interesado o grupo | Influencia principal | Respuesta prevista |
|---|---|---|
| Dueño de Moya's Pizza | Autoriza decisiones comerciales y valida necesidades. | Reuniones y demostraciones periódicas. |
| Clientes | Determinan la facilidad de uso y la aceptación del canal web. | Pruebas de usabilidad y recopilación de comentarios. |
| Personal de cocina | Aporta información sobre la recepción y preparación de pedidos. | Entrevistas y validación del flujo operativo. |
| Equipo de desarrollo | Define e implementa las soluciones técnicas. | Coordinación de Sprints y revisión de calidad. |
| Administrador del sistema | Gestionará el catálogo y los pedidos; puede ser el dueño. | Validar permisos y tareas administrativas. |
| Proveedores tecnológicos | Condicionan la disponibilidad y los límites de infraestructura. | Revisar condiciones y monitorear uso. |
| Profesor del curso | Evalúa los entregables y requisitos académicos. | Presentar avances y atender observaciones. |
| Proveedores de ingredientes | Relación comercial indirecta con el proyecto informático. | Monitorear sin involucramiento intensivo. |
| Personal de entrega | Requiere información correcta para completar entregas. | Consultar necesidades relacionadas con datos de pedido. |

#### 3.3.4 Relación con el enfoque híbrido

El **componente predictivo** permite acordar límites, recursos, criterios de éxito y entregables generales. El **componente adaptativo**, organizado mediante Sprints, permite revisar incrementos, priorizar el Product Backlog y ajustar detalles a partir de las validaciones. Así se mantiene la coherencia con el enfoque seleccionado en la [Semana 2](#25-enfoque-de-gestión-del-proyecto).

---

## Semana 4: Planificación ágil del trabajo

### 4.1 Criterios y horizonte de planificación

Esta sección transforma el alcance acordado en las semanas anteriores en un plan de ejecución **propuesto para diez semanas de trabajo**. Se distinguen el **Product Backlog** (lista ordenada de necesidades del producto), el **Sprint Backlog** (objetivo, elementos seleccionados y plan de tareas de cada Sprint) y la **Definition of Done** (criterios comunes para considerar terminado un incremento).

- **Horizonte de ejecución propuesto:** 10 semanas, distribuidas en 5 Sprints de 2 semanas. Esto no sustituye el período académico de 14 semanas descrito en el Acta de Inicio; las otras semanas corresponden al marco académico y no se asignan aquí como Sprints de desarrollo.
- **Responsables:** Ryan (Product Owner y Developer) ordena el Product Backlog; John (Scrum Master y Developer) facilita el seguimiento. Ambos desarrollan, prueban y documentan.
- **Prioridades:** P0 = imprescindible para el flujo básico; P1 = importante para la operación; P2 = mejora que puede reordenarse.
- **Estado:** todo lo presentado es planificación inicial, **no evidencia de trabajo completado**. La selección final de cada Sprint se confirma en su planificación, según capacidad real y validaciones del dueño.
- **Límite de alcance:** no se incluyen pagos en línea, gestión de inventario de ingredientes ni servicios externos de reparto.

### 4.2 Product Backlog inicial

Primera identificación de funcionalidades y necesidades derivadas del planteamiento del proyecto. Los identificadores **PB** se mantienen para facilitar la trazabilidad.

| ID | Elemento del producto | Valor esperado | Prioridad inicial |
|---|---|---|:---:|
| PB-01 | Consultar catálogo de pizzas y combos | Acceso al menú sin llamar | P0 |
| PB-02 | Ver detalles, tamaños y precios | Elegir correctamente | P0 |
| PB-03 | Armar y modificar un carrito | Evitar errores en cantidades | P0 |
| PB-04 | Registrar pedido y datos de contacto | Recibir pedidos estructurados | P0 |
| PB-05 | Acceder al panel con autenticación | Restringir funciones administrativas | P0 |
| PB-06 | Crear y editar productos y precios | Autonomía del negocio | P0 |
| PB-07 | Consultar pedidos entrantes | Organizar preparación | P0 |
| PB-08 | Cambiar estado de pedidos | Dar seguimiento operativo | P0 |
| PB-09 | Consultar historial de ventas | Disponer de registros | P1 |
| PB-10 | Gestionar promociones y descuentos | Actualizar ofertas | P1 |
| PB-11 | Mostrar tiempo estimado de espera | Informar al cliente | P1 |
| PB-12 | Indicar método de pago sin cobrar en línea | Conservar el cobro presencial | P1 |
| PB-13 | Cerrar temporalmente el negocio | Evitar pedidos cuando no se atiende | P1 |
| PB-14 | Adaptar la interfaz a móviles | Facilitar el uso | P0 |

### 4.3 Product Backlog refinado

Segunda versión del backlog: se expresan los elementos como historias de usuario con **criterios de aceptación comprobables** y se establece un orden de implementación. Es un refinamiento propuesto, sujeto a revisión con el dueño.

| Orden | ID | Historia de usuario | Prioridad | Criterio de aceptación principal |
|---:|---|---|:---:|---|
| 1 | PB-01 | Como cliente, quiero ver el catálogo para conocer los productos disponibles. | P0 | Se muestran productos activos con nombre, imagen y precio correspondiente. |
| 2 | PB-02 | Como cliente, quiero consultar tamaños y precios para escoger una opción. | P0 | Cada opción muestra su precio vigente y se puede seleccionar. |
| 3 | PB-14 | Como cliente, quiero usar el sitio desde mi teléfono para navegar sin dificultad. | P0 | Catálogo y formularios son utilizables en pantalla móvil. |
| 4 | PB-05 | Como dueño, quiero iniciar sesión para proteger la administración. | P0 | Las rutas administrativas requieren autenticación y permiten cerrar sesión. |
| 5 | PB-06 | Como dueño, quiero actualizar productos y precios para mantener el menú vigente. | P0 | Los cambios válidos se guardan y se reflejan en el catálogo. |
| 6 | PB-03 | Como cliente, quiero añadir, modificar o quitar productos del carrito para revisar mi compra. | P0 | Cantidades y total se recalculan correctamente. |
| 7 | PB-04 | Como cliente, quiero registrar mi pedido con datos de contacto para que el negocio lo reciba. | P0 | Se valida la información, se registra el pedido y se confirma su recepción. |
| 8 | PB-12 | Como cliente, quiero indicar cómo pagaré para coordinar el cobro al recibir mi pedido. | P1 | Se registra la opción elegida sin procesar un pago digital. |
| 9 | PB-07 | Como dueño, quiero consultar pedidos entrantes para organizar la atención. | P0 | Los pedidos registrados aparecen en el panel con su detalle. |
| 10 | PB-08 | Como dueño, quiero actualizar estados para controlar el avance de cada pedido. | P0 | El cambio se guarda y el estado actualizado es visible. |
| 11 | PB-10 | Como dueño, quiero gestionar promociones para comunicar ofertas vigentes. | P1 | Se pueden activar/desactivar promociones y se muestra el precio aplicable. |
| 12 | PB-13 | Como dueño, quiero pausar la recepción de pedidos para cerrar temporalmente. | P1 | El sitio informa el cierre y bloquea nuevos registros mientras esté activo. |
| 13 | PB-09 | Como dueño, quiero consultar ventas por fechas para analizar la actividad. | P1 | El reporte lista pedidos y totales por rango seleccionado, según reglas acordadas. |
| 14 | PB-11 | Como cliente, quiero conocer una espera estimada para planificar mi pedido. | P1 | Se presenta una estimación calculada con reglas validadas por el negocio. |

**Dependencias principales:** PB-01 y PB-02 preceden al carrito; PB-03 precede al registro de pedidos; PB-04 precede a la consulta y actualización de pedidos; PB-05 protege las funciones administrativas; PB-09 depende de pedidos registrados y de una regla acordada para contabilizar ventas.

### 4.4 Plan de Sprints de diez semanas

| Sprint | Semanas | Objetivo del Sprint | Elementos seleccionados (propuesta) | Resultado demostrable |
|---|---|---|---|---|
| Sprint 1 | 1–2 | Preparar la base técnica y presentar el catálogo | PB-01, PB-02, PB-14 (base) | Catálogo navegable en móvil |
| Sprint 2 | 3–4 | Habilitar la administración de productos | PB-05, PB-06 | Acceso protegido y edición de menú |
| Sprint 3 | 5–6 | Completar el registro de pedidos | PB-03, PB-04, PB-12 | Pedido persistido desde carrito |
| Sprint 4 | 7–8 | Gestionar pedidos y operación | PB-07, PB-08, PB-10, PB-13 | Panel operativo con estados y promociones |
| Sprint 5 | 9–10 | Completar reportes, espera estimada y validación | PB-09, PB-11; integración final | Historial, estimación y pruebas de extremo a extremo |

### 4.5 Sprint Backlogs y tareas

Las siguientes tablas contienen **todas las tareas planificadas inicialmente** para ejecutar los elementos seleccionados, incluidas preparación, integración, pruebas, documentación y revisión. La columna de responsable indica quién coordina la tarea; ambos pueden colaborar. Estado inicial: **Pendiente** para todas las tareas.

#### 4.5.1 Sprint 1 — Semanas 1 y 2

**Objetivo:** disponer de un catálogo funcional y adaptable a móviles.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S1-01 | Transversal | Confirmar requisitos del catálogo y recopilar menú, tamaños y precios | Ryan | Pendiente |
| S1-02 | Transversal | Configurar repositorio, estructura del proyecto y entorno de desarrollo | John | Pendiente |
| S1-03 | PB-01 | Diseñar modelo de datos y carga inicial de productos | John | Pendiente |
| S1-04 | PB-01 | Implementar consulta y listado de productos activos | John | Pendiente |
| S1-05 | PB-02 | Construir vista de detalles, tamaños y precios | Ryan | Pendiente |
| S1-06 | PB-14 | Adaptar navegación y catálogo a pantallas móviles | Ryan | Pendiente |
| S1-07 | PB-01/02/14 | Probar catálogo, datos y visualización móvil; corregir defectos | Ambos | Pendiente |
| S1-08 | Transversal | Documentar el incremento y demostrarlo al dueño | Ambos | Pendiente |

#### 4.5.2 Sprint 2 — Semanas 3 y 4

**Objetivo:** proteger el panel y permitir gestionar productos y precios.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S2-01 | PB-05 | Definir permisos y flujo de acceso administrativo | Ryan | Pendiente |
| S2-02 | PB-05 | Implementar inicio y cierre de sesión | John | Pendiente |
| S2-03 | PB-05 | Proteger rutas y operaciones administrativas | John | Pendiente |
| S2-04 | PB-06 | Diseñar formularios de alta y edición de productos | Ryan | Pendiente |
| S2-05 | PB-06 | Implementar persistencia y validación de productos y precios | John | Pendiente |
| S2-06 | PB-06 | Reflejar cambios del panel en el catálogo público | Ryan | Pendiente |
| S2-07 | PB-05/06 | Probar permisos, formularios, errores y actualización de datos | Ambos | Pendiente |
| S2-08 | Transversal | Documentar y presentar el incremento para validación | Ambos | Pendiente |

#### 4.5.3 Sprint 3 — Semanas 5 y 6

**Objetivo:** permitir que el cliente registre un pedido completo sin pago en línea.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S3-01 | PB-03/04 | Definir datos y reglas del pedido con el dueño | Ryan | Pendiente |
| S3-02 | PB-03 | Implementar selección de productos y tamaños en el carrito | Ryan | Pendiente |
| S3-03 | PB-03 | Implementar cambio de cantidades, eliminación y cálculo del total | John | Pendiente |
| S3-04 | PB-04 | Diseñar formulario de contacto y validaciones | Ryan | Pendiente |
| S3-05 | PB-04 | Crear estructura de pedidos y persistencia de sus detalles | John | Pendiente |
| S3-06 | PB-12 | Añadir selección informativa de método de pago, sin pasarela | Ryan | Pendiente |
| S3-07 | PB-04 | Implementar confirmación y prevención de envíos duplicados | John | Pendiente |
| S3-08 | PB-03/04/12 | Probar totales, validaciones y registro de pedidos | Ambos | Pendiente |
| S3-09 | Transversal | Documentar y demostrar el flujo completo de compra | Ambos | Pendiente |

#### 4.5.4 Sprint 4 — Semanas 7 y 8

**Objetivo:** permitir al negocio atender pedidos y administrar promociones y disponibilidad.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S4-01 | PB-07 | Construir listado administrativo de pedidos con detalle | John | Pendiente |
| S4-02 | PB-08 | Acordar estados y transiciones válidas con el dueño | Ryan | Pendiente |
| S4-03 | PB-08 | Implementar actualización y persistencia de estados | John | Pendiente |
| S4-04 | PB-10 | Diseñar gestión de promociones y descuentos | Ryan | Pendiente |
| S4-05 | PB-10 | Implementar activación, vigencia y aplicación de promociones | John | Pendiente |
| S4-06 | PB-13 | Implementar estado abierto/cerrado del negocio | John | Pendiente |
| S4-07 | PB-13 | Informar cierre al cliente y bloquear pedidos nuevos | Ryan | Pendiente |
| S4-08 | PB-07/08/10/13 | Probar estados, permisos, descuentos y bloqueo de pedidos | Ambos | Pendiente |
| S4-09 | Transversal | Documentar y demostrar la operación del panel | Ambos | Pendiente |

#### 4.5.5 Sprint 5 — Semanas 9 y 10

**Objetivo:** completar consultas de ventas, estimación de espera y validación integral.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S5-01 | PB-09 | Definir con el dueño qué pedidos cuentan como venta y cómo calcular totales | Ryan | Pendiente |
| S5-02 | PB-09 | Implementar consultas de historial y filtro por fechas | John | Pendiente |
| S5-03 | PB-09 | Construir interfaz del historial y totales de ventas | Ryan | Pendiente |
| S5-04 | PB-11 | Acordar reglas de estimación según carga de cocina | Ryan | Pendiente |
| S5-05 | PB-11 | Implementar cálculo y presentación de espera estimada | John | Pendiente |
| S5-06 | Transversal | Ejecutar pruebas integrales de catálogo, carrito, pedidos y panel | Ambos | Pendiente |
| S5-07 | Transversal | Revisar controles de acceso, manejo de datos y límites de servicios gratuitos | John | Pendiente |
| S5-08 | Transversal | Corregir defectos detectados y verificar regresiones | Ambos | Pendiente |
| S5-09 | Transversal | Preparar despliegue, configuración y documentación de uso | John | Pendiente |
| S5-10 | Transversal | Presentar demostración final y registrar observaciones del dueño | Ambos | Pendiente |

### 4.6 Definition of Done (DoD)

Un elemento del Product Backlog se considera **Terminado (Done)** únicamente cuando se cumplen **todos** los criterios aplicables de la siguiente lista. Si falta alguno, permanece pendiente o en proceso, aunque la interfaz parezca completa.

- [ ] Cumple la historia de usuario y sus criterios de aceptación acordados.
- [ ] El código está integrado en la rama principal o en la rama de entrega acordada y no presenta errores que impidan ejecutar la funcionalidad.
- [ ] Se revisaron los cambios por el otro integrante o mediante revisión conjunta documentada.
- [ ] Se ejecutaron pruebas pertinentes (funcionales, validaciones, permisos y casos de error) y se registró el resultado.
- [ ] No quedan defectos críticos conocidos en la funcionalidad entregada.
- [ ] La interfaz se verificó en móvil cuando corresponde al uso del cliente o del administrador.
- [ ] Los datos se almacenan y recuperan correctamente cuando la funcionalidad requiere persistencia.
- [ ] Se revisaron permisos y tratamiento de datos de contacto cuando corresponde.
- [ ] Se actualizó la documentación necesaria (configuración, comportamiento o decisiones técnicas).
- [ ] El incremento puede demostrarse y el equipo verificó su funcionamiento integrado.

**Diferencia importante:** los **criterios de aceptación** son específicos de cada historia (tabla 4.3); la **DoD** es el estándar de calidad común a todos los incrementos. La aprobación comercial del dueño se documentará en la revisión, sin reemplazar las verificaciones técnicas de la DoD.

### 4.7 Seguimiento y control de cambios

En cada planificación de Sprint, Ryan revisará el orden del Product Backlog con base en el valor para el negocio y las observaciones del dueño; John facilitará la identificación de impedimentos y la coordinación. Ambos definirán las tareas y verificarán el cumplimiento de la DoD. Durante el Sprint se registrará el avance de cada tarea con estados **Pendiente, En proceso, En revisión o Terminada**.

Al finalizar cada Sprint se demostrará el incremento, se registrará la retroalimentación y se actualizará el Product Backlog. Si una tarea no se completa, no se marcará como Done: se evaluará su continuidad y se replanteará en el siguiente Sprint. Los cambios que afecten costo, tiempo o exclusiones se contrastarán con el Acta de Inicio de la [Semana 3](#31-acta-de-inicio-project-charter).

---

## Semana 5: Historias de usuario del proyecto

### 5.1 Criterios de elaboración

Se desarrollan las historias de usuario de los **14 requerimientos del Product Backlog** de la [Semana 4](#42-product-backlog-inicial), conservando sus identificadores y prioridades. Cada historia presenta título, requerimiento relacionado, descripción **Como / Quiero / Para**, prioridad, estimación, criterios de aceptación **Dado que / Cuando / Entonces** y notas para la conversación con el equipo y el dueño.

- **Prioridad:** P0 = alta, imprescindible para el flujo básico; P1 = media, importante para la operación. Estos niveles conservan el significado definido en la Semana 4.
- **Estimación:** se propone utilizar puntos de historia de la secuencia de Fibonacci **1, 2, 3, 5, 8…**, considerando esfuerzo, complejidad e incertidumbre. Los valores son propuestas para acordar entre nosotros según lo visto en clase y comprendiendo el como funciona la secuencia de Finonacci.
- **Estado:** las historias y sus criterios constituyen un refinamiento propuesto. No representan funcionalidades implementadas o aprobadas por el dueño. Las reglas comerciales pendientes se indican en las notas de cada historia.
- **Calidad:** para considerar terminada una historia deben cumplirse sus criterios de aceptación y la [Definition of Done](#46-definition-of-done-dod).

### 5.2 Relación entre requerimientos e historias

La numeración siguiente facilita localizar cada requerimiento; el orden de implementación continúa definido en el [Product Backlog refinado](#43-product-backlog-refinado).

| ID | Requerimiento del proyecto | Historia desarrollada | Prioridad | Puntos propuestos |
|---|---|---|:---:|:---:|
| PB-01 | Consultar catálogo de pizzas y combos | [Consultar el catálogo](#531-pb-01-consultar-el-catálogo) | P0 | 3 |
| PB-02 | Ver detalles, tamaños y precios | [Consultar y seleccionar tamaños](#532-pb-02-consultar-y-seleccionar-tamaños) | P0 | 3 |
| PB-03 | Armar y modificar un carrito | [Administrar el carrito](#533-pb-03-administrar-el-carrito) | P0 | 5 |
| PB-04 | Registrar pedido y datos de contacto | [Registrar un pedido](#534-pb-04-registrar-un-pedido) | P0 | 8 |
| PB-05 | Acceder al panel con autenticación | [Acceder al panel administrativo](#535-pb-05-acceder-al-panel-administrativo) | P0 | 5 |
| PB-06 | Crear y editar productos y precios | [Gestionar productos y precios](#536-pb-06-gestionar-productos-y-precios) | P0 | 5 |
| PB-07 | Consultar pedidos entrantes | [Consultar pedidos entrantes](#537-pb-07-consultar-pedidos-entrantes) | P0 | 5 |
| PB-08 | Cambiar estado de pedidos | [Actualizar el estado de los pedidos](#538-pb-08-actualizar-el-estado-de-los-pedidos) | P0 | 3 |
| PB-09 | Consultar historial de ventas | [Consultar el historial de ventas](#539-pb-09-consultar-el-historial-de-ventas) | P1 | 5 |
| PB-10 | Gestionar promociones y descuentos | [Gestionar promociones y descuentos](#5310-pb-10-gestionar-promociones-y-descuentos) | P1 | 5 |
| PB-11 | Mostrar tiempo estimado de espera | [Consultar el tiempo estimado de espera](#5311-pb-11-consultar-el-tiempo-estimado-de-espera) | P1 | 5 |
| PB-12 | Indicar método de pago sin cobrar en línea | [Indicar el método de pago](#5312-pb-12-indicar-el-método-de-pago) | P1 | 2 |
| PB-13 | Cerrar temporalmente el negocio | [Pausar la recepción de pedidos](#5313-pb-13-pausar-la-recepción-de-pedidos) | P1 | 3 |
| PB-14 | Adaptar la interfaz a móviles | [Utilizar el sitio desde un teléfono](#5314-pb-14-utilizar-el-sitio-desde-un-teléfono) | P0 | 5 |

### 5.3 Historias de usuario

#### 5.3.1 PB-01: Consultar el catálogo

**Requerimiento relacionado:** PB-01 — Consultar catálogo de pizzas y combos.

**Como** cliente de Moya’s Pizza,  
**quiero** consultar el catálogo de pizzas y combos disponibles,  
**para** conocer el menú y decidir qué comprar sin tener que llamar al negocio.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 3 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** existen productos activos, **cuando** el cliente ingresa al catálogo, **entonces** el sistema muestra su nombre, imagen y precio correspondiente.
2. **Dado que** un producto está inactivo, **cuando** el cliente consulta el catálogo, **entonces** ese producto no aparece entre las opciones disponibles.
3. **Dado que** no existen productos activos, **cuando** el cliente ingresa al catálogo, **entonces** el sistema muestra un mensaje indicando que no hay productos disponibles.
4. **Dado que** una pizza tiene diferentes precios según su tamaño, **cuando** aparece en el catálogo, **entonces** el precio mostrado indica a qué tamaño corresponde.

**Conversación y notas**

Confirmar con el dueño los productos, imágenes y precios del catálogo inicial. La selección de tamaños se desarrolla en PB-02.

#### 5.3.2 PB-02: Consultar y seleccionar tamaños

**Requerimiento relacionado:** PB-02 — Ver detalles, tamaños y precios.

**Como** cliente de Moya’s Pizza,  
**quiero** consultar los tamaños disponibles de una pizza y seleccionar uno conociendo su precio,  
**para** escoger la opción que se ajuste a mis necesidades y presupuesto.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 3 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el cliente está consultando el catálogo, **cuando** abre el detalle de una pizza, **entonces** el sistema muestra los tamaños disponibles y el precio vigente de cada uno.
2. **Dado que** el cliente está viendo los tamaños de una pizza, **cuando** selecciona uno, **entonces** el sistema identifica claramente el tamaño elegido y su precio.
3. **Dado que** el cliente ya seleccionó un tamaño, **cuando** selecciona otro, **entonces** el sistema reemplaza la selección anterior y muestra el precio de la nueva opción.
4. **Dado que** un tamaño no está disponible para una pizza, **cuando** el cliente consulta su detalle, **entonces** el sistema no permite seleccionarlo.

**Conversación y notas**

Confirmar con el dueño los tamaños y precios de cada pizza. Esta historia depende del catálogo de PB-01. Agregar la selección al carrito corresponde a PB-03.

#### 5.3.3 PB-03: Administrar el carrito

**Requerimiento relacionado:** PB-03 — Armar y modificar un carrito.

**Como** cliente de Moya’s Pizza,  
**quiero** agregar productos al carrito, modificar sus cantidades y eliminarlos,  
**para** revisar y ajustar mi compra antes de registrar el pedido.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el cliente seleccionó un producto disponible y su tamaño cuando corresponde, **cuando** lo agrega al carrito, **entonces** el sistema muestra su nombre, tamaño, cantidad, precio unitario y subtotal.
2. **Dado que** el carrito contiene productos, **cuando** el cliente cambia una cantidad por un número entero mayor que cero, **entonces** el sistema recalcula el subtotal de esa línea y el total de la compra.
3. **Dado que** el cliente intenta ingresar una cantidad negativa, decimal o igual a cero, **cuando** confirma el cambio, **entonces** el sistema rechaza el valor e indica que debe ingresar un número entero mayor que cero.
4. **Dado que** el carrito contiene un producto, **cuando** el cliente lo elimina, **entonces** el sistema retira esa línea y recalcula el total. Si era el último producto, muestra el carrito vacío y el total en cero.
5. **Dado que** el carrito tiene varias líneas, **cuando** el cliente revisa el resumen, **entonces** cada subtotal corresponde al precio unitario aplicable multiplicado por la cantidad y el total coincide con la suma de los subtotales.

**Conversación y notas**

Depende de PB-01 y PB-02. Confirmar si el negocio necesita un límite de cantidad por producto. La aplicación de descuentos se valida junto con PB-10 cuando esté disponible; el registro del pedido corresponde a PB-04.

#### 5.3.4 PB-04: Registrar un pedido

**Requerimiento relacionado:** PB-04 — Registrar pedido y datos de contacto.

**Como** cliente de Moya’s Pizza,  
**quiero** registrar mi pedido con mis datos de contacto,  
**para** que el negocio reciba correctamente los productos que solicito y pueda comunicarse conmigo.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 8 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el cliente tiene un carrito válido, **cuando** continúa al registro del pedido, **entonces** el sistema muestra el resumen de productos y el formulario de datos de contacto.
2. **Dado que** falta un dato obligatorio o un dato no cumple el formato acordado, **cuando** el cliente intenta confirmar, **entonces** el sistema identifica el campo que debe corregirse y no registra el pedido.
3. **Dado que** el negocio recibe pedidos, el carrito y los datos son válidos y el cliente confirmó el total vigente, **cuando** confirma el envío, **entonces** el sistema guarda el pedido con un identificador, fecha, datos de contacto, productos, tamaños, cantidades, precios y total, y muestra la confirmación de recepción.
4. **Dado que** el carrito está vacío o contiene una opción que ya no está disponible, **cuando** el cliente intenta registrar el pedido, **entonces** el sistema impide el registro e informa qué debe corregirse. Si cambió un precio, solicita revisar y confirmar el nuevo total antes de registrarlo.
5. **Dado que** una confirmación ya está en proceso o fue registrada, **cuando** se repite el envío de esa misma operación, **entonces** el sistema evita crear un segundo pedido por duplicación del envío.
6. **Dado que** no se logra guardar el pedido, **cuando** el sistema recibe el resultado de la operación, **entonces** informa el problema y no muestra una confirmación de recepción exitosa.

**Conversación y notas**

Depende de PB-03. Confirmar con el dueño los campos de contacto, sus formatos y los datos necesarios según la modalidad de entrega. PB-12 incorpora el método de pago y PB-13 controla el cierre temporal. La confirmación indica que el pedido fue registrado; no representa un pago realizado. La estimación considera las validaciones, la persistencia y la prevención de duplicados.

#### 5.3.5 PB-05: Acceder al panel administrativo

**Requerimiento relacionado:** PB-05 — Acceder al panel con autenticación.

**Como** dueño de Moya’s Pizza,  
**quiero** iniciar y cerrar sesión en el panel administrativo,  
**para** proteger la gestión del negocio y sus datos frente a personas no autorizadas.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño tiene credenciales válidas y permisos de administración, **cuando** inicia sesión, **entonces** el sistema le permite acceder al panel administrativo.
2. **Dado que** las credenciales son incorrectas, **cuando** se intenta iniciar sesión, **entonces** el sistema rechaza el acceso y muestra un mensaje de error.
3. **Dado que** una persona no tiene una sesión administrativa válida, **cuando** intenta acceder directamente a una ruta o ejecutar una operación administrativa, **entonces** el sistema bloquea el acceso a los datos y la operación.
4. **Dado que** el dueño tiene una sesión iniciada, **cuando** cierra sesión, **entonces** el sistema finaliza el acceso y exige autenticarse nuevamente para consultar datos o realizar operaciones administrativas.
5. **Dado que** una persona tiene una cuenta sin permisos administrativos, **cuando** intenta ingresar al panel, **entonces** el sistema deniega el acceso aunque sus credenciales sean válidas.

**Conversación y notas**

Confirmar quiénes tendrán acceso administrativo y cómo se habilitarán sus cuentas. Esta historia protege PB-06, PB-07, PB-08, PB-09, PB-10 y PB-13. No exige crear cuentas para que los clientes consulten el catálogo.

#### 5.3.6 PB-06: Gestionar productos y precios

**Requerimiento relacionado:** PB-06 — Crear y editar productos y precios.

**Como** dueño de Moya’s Pizza,  
**quiero** crear productos y actualizar sus datos y precios desde el panel,  
**para** mantener el menú vigente sin depender del equipo de desarrollo para cada cambio.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño inició sesión, **cuando** registra un producto con los datos obligatorios válidos, **entonces** el sistema guarda su nombre, imagen, opciones de tamaño cuando corresponda, precios y estado.
2. **Dado que** un producto ya está registrado, **cuando** el dueño modifica sus datos y guarda cambios válidos, **entonces** el sistema conserva la actualización y la muestra al volver a consultar el producto.
3. **Dado que** falta un dato obligatorio o se ingresa un precio negativo o no numérico, **cuando** el dueño intenta guardar, **entonces** el sistema identifica el error y no guarda esos cambios.
4. **Dado que** se guardó una actualización de un producto activo, **cuando** un cliente vuelve a consultar el catálogo o su detalle, **entonces** el sistema muestra los datos y precios actualizados.
5. **Dado que** el dueño cambia un producto a inactivo y guarda, **cuando** el cliente consulta las opciones disponibles, **entonces** el sistema deja de ofrecer ese producto; al reactivarlo, vuelve a mostrarlo.

**Conversación y notas**

Depende de PB-05 y se integra con PB-01 y PB-02. Confirmar los campos obligatorios y cómo se registran pizzas y combos. Los cambios del menú no deben modificar los precios que ya quedaron guardados en pedidos anteriores.

#### 5.3.7 PB-07: Consultar pedidos entrantes

**Requerimiento relacionado:** PB-07 — Consultar pedidos entrantes.

**Como** dueño de Moya’s Pizza,  
**quiero** consultar los pedidos que ingresan al sistema y sus detalles,  
**para** organizar la atención y preparar correctamente lo que solicita cada cliente.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño tiene una sesión válida y existen pedidos registrados, **cuando** abre la sección de pedidos, **entonces** el sistema muestra su identificador, fecha, estado y total.
2. **Dado que** el dueño mantiene abierta la sección de pedidos y existe conexión, **cuando** un cliente registra un nuevo pedido, **entonces** el sistema lo incorpora al listado sin que el dueño tenga que recargar manualmente la página.
3. **Dado que** el dueño selecciona un pedido, **cuando** abre su detalle, **entonces** el sistema muestra los datos de contacto, productos, tamaños, cantidades, precios, total y método de pago registrado.
4. **Dado que** no hay pedidos registrados, **cuando** el dueño abre la sección, **entonces** el sistema muestra un mensaje indicando que no hay pedidos para consultar.
5. **Dado que** se pierde la conexión necesaria para recibir actualizaciones, **cuando** el sistema detecta la interrupción, **entonces** informa que la información puede no estar actualizada; al restablecerse la conexión, sincroniza el listado sin duplicar pedidos.

**Conversación y notas**

Depende de PB-04 y PB-05, e incorpora el método declarado en PB-12. La actualización automática corresponde a la recepción en tiempo real prevista en la Semana 1. Confirmar con el dueño el orden de visualización y acordar una tolerancia de actualización para las pruebas. No se incluyen servicios externos de reparto.

#### 5.3.8 PB-08: Actualizar el estado de los pedidos

**Requerimiento relacionado:** PB-08 — Cambiar estado de pedidos.

**Como** dueño de Moya’s Pizza,  
**quiero** actualizar el estado de cada pedido conforme avanza su atención,  
**para** controlar cuáles están pendientes, en preparación o entregados según el flujo acordado con el negocio.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 3 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño consulta un pedido, **cuando** abre las opciones de cambio de estado, **entonces** el sistema muestra su estado actual y las transiciones permitidas por las reglas acordadas.
2. **Dado que** el dueño selecciona una transición válida, **cuando** confirma el cambio, **entonces** el sistema guarda el nuevo estado y lo muestra en el listado y en el detalle del pedido.
3. **Dado que** se guardó un cambio de estado, **cuando** se vuelve a consultar el pedido, **entonces** el sistema conserva el estado actualizado.
4. **Dado que** se intenta una transición no permitida, **cuando** se solicita el cambio, **entonces** el sistema lo rechaza, conserva el estado anterior e informa el motivo.
5. **Dado que** ocurre un error al guardar el cambio, **cuando** la operación falla, **entonces** el sistema informa el error y no presenta el nuevo estado como confirmado.

**Conversación y notas**

Depende de PB-04, PB-05 y PB-07. Acordar antes de implementar la lista definitiva de estados y sus transiciones; los estados mencionados en la descripción son una referencia del flujo. El seguimiento de esta historia es administrativo; no incorpora rastreo en un mapa.

#### 5.3.9 PB-09: Consultar el historial de ventas

**Requerimiento relacionado:** PB-09 — Consultar historial de ventas.

**Como** dueño de Moya’s Pizza,  
**quiero** consultar el historial de ventas por día o por rango de fechas,  
**para** conocer la actividad del negocio y disponer de registros que apoyen mis decisiones.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño tiene una sesión válida y selecciona un rango de fechas válido, **cuando** consulta el historial, **entonces** el sistema lista los pedidos que cumplen la regla acordada para considerarse ventas dentro de ese rango, incluidas ambas fechas.
2. **Dado que** la consulta contiene ventas, **cuando** se muestran los resultados, **entonces** cada registro incluye su identificador, fecha e importe, y el total del período coincide con la suma de los importes incluidos.
3. **Dado que** un pedido no cumple la regla acordada para contabilizar una venta, **cuando** se calcula el total del período, **entonces** ese pedido no se suma al total de ventas.
4. **Dado que** no hay ventas en el rango seleccionado, **cuando** el dueño consulta, **entonces** el sistema muestra un mensaje sin resultados y un total de cero.
5. **Dado que** la fecha inicial es posterior a la fecha final, **cuando** el dueño intenta consultar, **entonces** el sistema solicita corregir el rango antes de ejecutar la consulta.

**Conversación y notas**

Depende de PB-04 y PB-05, y de los estados de PB-08 cuando determinen qué pedidos cuentan como venta. Acordar con el dueño la regla de contabilización y qué fecha del pedido se usará para el filtro. Los importes se obtienen del pedido registrado, no de los precios actuales del catálogo. No se presupone que todo pedido recibido sea una venta realizada.

#### 5.3.10 PB-10: Gestionar promociones y descuentos

**Requerimiento relacionado:** PB-10 — Gestionar promociones y descuentos.

**Como** dueño de Moya’s Pizza,  
**quiero** crear, modificar, activar y desactivar promociones y descuentos,  
**para** comunicar ofertas vigentes y aplicar correctamente sus precios a las compras que correspondan.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño inició sesión, **cuando** guarda una promoción con productos, descuento y período de vigencia válidos, **entonces** el sistema registra la promoción y permite consultarla y editarla desde el panel.
2. **Dado que** una promoción está activa y dentro de su vigencia, **cuando** un cliente consulta un producto al que aplica, **entonces** el sistema muestra la oferta y su precio aplicable.
3. **Dado que** un producto cumple las condiciones de una promoción vigente, **cuando** se calcula su importe en el carrito y se confirma el pedido, **entonces** el sistema aplica el descuento acordado y guarda el precio resultante en el pedido.
4. **Dado que** una promoción fue desactivada o está fuera de su vigencia, **cuando** el cliente consulta o confirma una nueva compra, **entonces** el sistema no aplica ese descuento. Si cambió el total que había revisado, solicita confirmarlo nuevamente.
5. **Dado que** se ingresa un descuento negativo, uno que produciría un precio menor que cero o una fecha final anterior a la inicial, **cuando** el dueño intenta guardar, **entonces** el sistema rechaza esos datos e indica la corrección necesaria.

**Conversación y notas**

Depende de PB-05 y PB-06; se integra con PB-01, PB-02, PB-03 y PB-04. Acordar si los descuentos serán porcentuales, montos fijos u otra modalidad del alcance, y qué sucede si coinciden dos promociones. No se asume que sean acumulables. Los cambios posteriores no modifican pedidos ya registrados.

#### 5.3.11 PB-11: Consultar el tiempo estimado de espera

**Requerimiento relacionado:** PB-11 — Mostrar tiempo estimado de espera.

**Como** cliente de Moya’s Pizza,  
**quiero** consultar una estimación del tiempo de espera antes de confirmar mi pedido,  
**para** decidir si ese tiempo se ajusta a mi disponibilidad.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** existen datos de carga de cocina y reglas de cálculo validadas, **cuando** el cliente consulta la espera antes de confirmar su pedido, **entonces** el sistema calcula y muestra la estimación con su unidad de tiempo.
2. **Dado que** se usa un conjunto de pedidos de prueba con un resultado esperado calculado según las reglas acordadas, **cuando** el sistema realiza la estimación, **entonces** el resultado coincide con ese valor esperado.
3. **Dado que** cambió la carga de la cocina, **cuando** el cliente vuelve a consultar el tiempo, **entonces** el sistema utiliza la carga actual y aplica las reglas validadas para obtener la estimación.
4. **Dado que** el sistema muestra un tiempo de espera, **cuando** el cliente lo consulta, **entonces** la interfaz lo identifica como estimado y no como una hora garantizada de entrega.
5. **Dado que** faltan los datos necesarios o falla el cálculo, **cuando** el cliente consulta la espera, **entonces** el sistema informa que no puede calcularla en ese momento, sin mostrar un valor inventado ni cero como sustituto del error.

**Conversación y notas**

Depende de los pedidos de PB-04 y de sus estados en PB-08. El dueño debe validar los tiempos base, qué pedidos representan carga de cocina y las reglas de cálculo antes de cerrar la historia. La estimación no incluye seguimiento de repartidores ni incorpora una fórmula de espera no aprobada.

#### 5.3.12 PB-12: Indicar el método de pago

**Requerimiento relacionado:** PB-12 — Indicar método de pago sin cobrar en línea.

**Como** cliente de Moya’s Pizza,  
**quiero** indicar el método con el que pagaré al recibir mi pedido o retirarlo en el local,  
**para** que el negocio conozca mi elección y pueda coordinar el cobro.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 2 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el cliente está completando su pedido, **cuando** consulta el campo de método de pago, **entonces** el sistema muestra únicamente las opciones aceptadas por el negocio.
2. **Dado que** el cliente selecciona una opción válida, **cuando** registra el pedido, **entonces** el sistema guarda esa elección junto con el pedido y la muestra en su confirmación y en el detalle administrativo.
3. **Dado que** el cliente no seleccionó una opción o envía una que no está permitida, **cuando** intenta confirmar el pedido, **entonces** el sistema solicita elegir un método válido antes de registrarlo.
4. **Dado que** el cliente elige un método de pago, **cuando** confirma el pedido, **entonces** el sistema informa que el pago se realizará en el local o contra entrega y no ejecuta ningún cobro en línea.

**Conversación y notas**

Se integra con PB-04 y PB-07. Confirmar con el dueño la lista de métodos aceptados. La selección es informativa: no acredita que el pedido esté pagado, no requiere una pasarela y no solicita credenciales bancarias ni datos de tarjetas.

#### 5.3.13 PB-13: Pausar la recepción de pedidos

**Requerimiento relacionado:** PB-13 — Cerrar temporalmente el negocio.

**Como** dueño de Moya’s Pizza,  
**quiero** pausar y reactivar la recepción de pedidos desde el panel,  
**para** evitar solicitudes nuevas cuando el negocio no puede atenderlas.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 3 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el dueño tiene una sesión válida, **cuando** activa el cierre temporal, **entonces** el sistema guarda el estado cerrado y muestra ese estado en el panel.
2. **Dado que** el negocio está temporalmente cerrado, **cuando** un cliente ingresa al sitio o continúa con su pedido, **entonces** el sistema informa que no se reciben pedidos y bloquea su confirmación.
3. **Dado que** un cliente tenía la página abierta antes del cierre, **cuando** intenta confirmar después de que se activó el cierre, **entonces** el sistema verifica el estado actual, rechaza el nuevo registro e informa el motivo.
4. **Dado que** ya existían pedidos antes del cierre temporal, **cuando** se pausa la recepción, **entonces** el sistema conserva esos pedidos y permite al dueño continuar su gestión.
5. **Dado que** el negocio está cerrado temporalmente, **cuando** el dueño reactiva la recepción, **entonces** el sistema guarda el estado abierto, retira el aviso de cierre y permite registrar nuevos pedidos válidos.

**Conversación y notas**

Depende de PB-05 y se integra con PB-04 y PB-07. Confirmar con el dueño el mensaje de cierre. El alcance es un control manual de recepción; no se añade programación automática de horarios.

#### 5.3.14 PB-14: Utilizar el sitio desde un teléfono

**Requerimiento relacionado:** PB-14 — Adaptar la interfaz a móviles.

**Como** cliente de Moya’s Pizza,  
**quiero** navegar por el sitio y completar mi pedido desde el teléfono,  
**para** utilizar el servicio sin necesitar una computadora.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia, utilizando la secuencia de Fibonacci.

**Criterios de aceptación**

1. **Dado que** el cliente abre el sitio en una pantalla móvil acordada para las pruebas, **cuando** navega por el catálogo, **entonces** los nombres, imágenes y precios se muestran sin superposiciones, recortes ni desplazamiento horizontal de la página.
2. **Dado que** el cliente consulta una pizza desde el teléfono, **cuando** abre su detalle y selecciona un tamaño, **entonces** puede leer las opciones, activar los controles táctiles y cerrar la vista sin perder acceso a la navegación.
3. **Dado que** el carrito está disponible, **cuando** el cliente modifica cantidades o elimina productos desde el teléfono, **entonces** puede completar las acciones y visualizar los subtotales y el total actualizados.
4. **Dado que** el formulario de pedidos está disponible, **cuando** el cliente lo completa desde el teléfono, **entonces** los campos, mensajes de validación y botón de confirmación son visibles y utilizables, incluso al abrir el teclado.
5. **Dado que** el cliente completa un pedido válido desde un dispositivo y navegador móviles acordados, **cuando** confirma el envío, **entonces** puede ver la confirmación de registro sin elementos ocultos o superpuestos.

**Conversación y notas**

Se verifica junto con PB-01, PB-02, PB-03, PB-04 y PB-12. Acordar los tamaños de pantalla, dispositivos y navegadores de prueba. Según la planificación de la Semana 4, el Sprint 1 desarrolla la base móvil del catálogo; las verificaciones del carrito y los formularios se completan cuando esos componentes estén disponibles. Probar solo el catálogo no demuestra que toda esta historia esté terminada.

---


## Próximas semanas

Las siguientes entregas se incorporarán a este mismo README, con una sección independiente por semana y sus respectivos enlaces en la tabla de contenido.
:)
