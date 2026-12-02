<div align="center">

# Administración de Proyectos Informáticos

### ISW-912 · Ingeniería del Software

**Universidad Técnica Nacional**  
**Sede Regional de San Carlos**

**Docentes:** Deiver Cubero Molina y Yesenia Calvo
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
  - [Product Goal](#17-product-goal)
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
  - [Ciclo de vida y primer Sprint](#34-ciclo-de-vida-y-primer-sprint)
- [Semana 4: Planificación ágil del trabajo](#semana-4-planificación-ágil-del-trabajo)
  - [Criterios y horizonte de planificación](#41-criterios-y-horizonte-de-planificación)
  - [Product Backlog inicial](#42-product-backlog-inicial)
  - [Product Backlog refinado](#43-product-backlog-refinado)
  - [Plan de Sprints de diez semanas](#44-plan-de-sprints-de-diez-semanas)
  - [Sprint Backlogs y tareas](#45-sprint-backlogs-y-tareas)
  - [Definition of Done](#46-definition-of-done-dod)
  - [Seguimiento y control de cambios](#47-seguimiento-y-control-de-cambios)
- [Semana 5: Historias de usuario del proyecto](#semana-5-historias-de-usuario-del-proyecto)
  - [Prioridad, estimación y aceptación](#51-prioridad-estimación-y-aceptación)
  - [Relación entre requerimientos e historias](#52-relación-entre-requerimientos-e-historias)
  - [Historias de usuario](#53-historias-de-usuario)
  - [Pruebas de aceptación del Sprint 1](#54-pruebas-de-aceptación-del-sprint-1)
- [Semana 6: Alcance, tiempo y costos](#semana-6-alcance-tiempo-y-costos)
  - [Matriz de estimación](#61-matriz-de-estimación)
  - [Cronograma de las diez semanas](#62-cronograma-de-las-diez-semanas)
  - [Puntos, capacidad y costo por Sprint](#63-puntos-capacidad-y-costo-por-sprint)
  - [Seguimiento de puntos y gasto](#64-seguimiento-de-puntos-y-gasto)
  - [Costo del equipo de desarrollo](#65-costo-del-equipo-de-desarrollo)
- [Semana 7: Calidad, equipo y comunicaciones](#semana-7-calidad-equipo-y-comunicaciones)
  - [Plan de comunicaciones](#71-plan-de-comunicaciones)
  - [Revisiones por Sprint y escalamiento](#72-revisiones-por-sprint-y-escalamiento)
  - [Tablero de trabajo y límites WIP](#73-tablero-de-trabajo-y-límites-wip)
  - [Estrategia de calidad y validación](#74-estrategia-de-calidad-y-validación)
- [Semana 8: Administración de riesgos y adquisiciones](#semana-8-administración-de-riesgos-y-adquisiciones)
  - [Objetivo y criterios de evaluación](#81-objetivo-y-criterios-de-evaluación)
  - [Matriz y registro de riesgos](#82-matriz-y-registro-de-riesgos)
  - [Mapa de calor](#83-mapa-de-calor)
  - [Plan de respuesta y mitigación](#84-plan-de-respuesta-y-mitigación)
  - [Cronograma de revisión por Sprint](#85-cronograma-de-revisión-por-sprint)
  - [Acciones vinculadas al Sprint Backlog](#86-acciones-vinculadas-al-sprint-backlog)
  - [Adquisiciones y dependencias de terceros](#87-adquisiciones-y-dependencias-de-terceros)
  - [Seguimiento e historial de cambios](#88-seguimiento-e-historial-de-cambios)
- [Semana 9: Funciones, responsabilidades y equipo del proyecto](#semana-9-funciones-responsabilidades-y-equipo-del-proyecto)
  - [Acta de Sprint Review · Sprint 3](#91-acta-de-sprint-review--sprint-3)
  - [Acta de Sprint Retrospective · Sprint 3](#92-acta-de-sprint-retrospective--sprint-3)
  - [Matriz de responsabilidades (RACI)](#93-matriz-de-responsabilidades-raci)
- [Semana 10: Liderazgo, toma de decisiones y manejo de conflictos](#semana-10-liderazgo-toma-de-decisiones-y-manejo-de-conflictos)
  - [Registro de Solicitudes de Cambio](#101-registro-de-solicitudes-de-cambio)
  - [Working Agreements](#102-working-agreements)
  - [Registro de decisiones](#103-registro-de-decisiones)
  - [Evidencias del proyecto](#104-evidencias-del-proyecto)
- [Semana 11: Incremento final y cierre del proyecto](#semana-11-incremento-final-y-cierre-del-proyecto)
  - [Informe Final](#111-informe-final)
  - [Resultados y estado del incremento](#112-resultados-y-estado-del-incremento)
  - [Demostración final](#113-demostración-final)
  - [Cierre del proyecto](#114-cierre-del-proyecto)
- [Bitácora de cambios](#bitácora-de-cambios)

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

[Repositorio de la aplicación de Moya’s Pizza](https://github.com/MoyasPizza/Moyas_Pizza_AplicacionWeb)

### 1.4 Valor esperado

El proyecto busca reducir las interrupciones en cocina y dar al negocio un registro de los pedidos y las ventas.

- Reducir errores al permitir que cada cliente seleccione sus productos y que el sistema calcule el total con los precios vigentes.
- Aumentar la capacidad de atención al disminuir las interrupciones para contestar llamadas.
- Consultar las ventas por día o por rango de fechas.
- Dar autonomía al dueño para modificar precios, publicar promociones y cerrar temporalmente el negocio sin intervención técnica.
- Evitar costos operativos recurrentes adicionales y comisiones por pedido.

### 1.5 Indicadores de verificación

| Indicador | Qué permitirá verificar |
| --- | --- |
| Porcentaje de pedidos recibidos por el sitio frente a llamadas | Adopción del canal digital. |
| Cantidad de pedidos con errores antes y después de implementar el sistema | Reducción de errores en la toma de pedidos. |
| Disponibilidad del historial diario de ventas | Acceso a información para la gestión del negocio. |

### 1.6 Objetivos

#### Objetivo general

Desarrollar e implementar un sistema web que permita a Moya's Pizza publicar su catálogo, recibir pedidos en línea y administrar su operación diaria, manteniendo el dominio anual como único costo recurrente previsto para el negocio.

#### Objetivos específicos (planteamiento inicial)

1. Analizar el proceso actual de toma de pedidos del negocio e identificar sus principales puntos de falla.
2. Definir los requerimientos funcionales y no funcionales del sistema junto con el cliente.
3. Diseñar la estructura de datos que soporte el catálogo, las promociones y el registro histórico de pedidos.
4. Desarrollar el sitio público y el panel de administración conforme a los requerimientos definidos.

### 1.7 Product Goal

Disponer de un canal web propio, utilizable desde el teléfono, que permita a los clientes de Moya's Pizza consultar el menú y registrar pedidos completos, y al dueño organizar su recepción, actualizar el catálogo y consultar las ventas, sin incorporar cobros en línea ni costos recurrentes previstos distintos de la renovación del dominio.

El Product Goal orienta las 14 historias del Product Backlog. Ryan, como Product Owner, lo comunica al equipo y al negocio. El progreso hacia esta meta se inspecciona en cada Sprint Review; su cumplimiento se comprueba mediante el recorrido completo del cliente y del administrador y los criterios de aceptación de las historias. Los indicadores de adopción y reducción de errores se miden con el sitio en operación.

---

## Semana 2: Taller de interesados del proyecto

### 2.1 Identificación y registro de interesados

El registro incluye nueve grupos. Las valoraciones iniciales de poder e interés utilizan una escala de 1 (muy bajo) a 5 (muy alto).

| Interesado | Necesidad | Poder | Interés | Actitud | Estrategia | Responsable del contacto |
|---|---|:---:|:---:|---|---| --- |
| Dueño de Moya's Pizza | Administrar pedidos, productos, promociones y ventas. | 5 | 5 | Favorable | Gestionar de cerca. | Ryan |
| Clientes | Consultar el menú y realizar pedidos fácilmente. | 3 | 5 | Favorable | Mantener informados. | Ryan |
| Personal de cocina | Recibir pedidos claros y conocer los tiempos de preparación. | 3 | 5 | Favorable | Involucrar en pruebas. | Ryan |
| Equipo de desarrollo | Contar con requerimientos claros y recursos suficientes. | 4 | 5 | Favorable | Gestionar de cerca. | Ambos |
| Administrador del sistema | Gestionar el catálogo, los pedidos y las promociones. | 4 | 5 | Favorable | Gestionar de cerca. | Ryan |
| Proveedores tecnológicos | Garantizar el uso adecuado de sus servicios. | 4 | 3 | Neutral | Mantener satisfechos. | John |
| Docentes del curso | Verificar el cumplimiento de los objetivos académicos. | 4 | 4 | Favorable | Gestionar de cerca. | Ambos |
| Proveedores de ingredientes | Mantener la relación comercial con el negocio. | 2 | 2 | Neutral | Monitorear. | Ryan, mediante el dueño |
| Personal de entrega | Recibir información correcta de los pedidos. | 2 | 4 | Favorable | Mantener informado. | Ryan |

### 2.2 Justificación de las valoraciones

- **Dueño (5, 5):** autoriza las decisiones comerciales y tiene interés directo en mejorar la operación diaria.
- **Clientes (3, 5):** necesitan consultar información y hacer pedidos sin dificultades; influyen mediante sus comentarios, aunque no aprueban el proyecto.
- **Personal de cocina (3, 5):** el flujo de recepción de pedidos y los tiempos de preparación afectan directamente su trabajo.
- **Equipo de desarrollo (4, 5):** toma decisiones técnicas y ejecuta el proyecto, dentro del alcance acordado con el dueño.
- **Administrador del sistema (4, 5):** utiliza las funciones de gestión del catálogo, pedidos y promociones, por lo que tiene influencia operativa e interés elevado. Este rol podría ser desempeñado por el propio dueño.
- **Proveedores tecnológicos (4, 3):** las condiciones y límites de los servicios gratuitos pueden afectar la implementación, aunque no participan en las decisiones comerciales.
- **Docentes (4, 4):** supervisan los entregables académicos y evalúan el trabajo del equipo.
- **Proveedores de ingredientes (2, 2):** mantienen una relación comercial con la pizzería, pero su participación en el desarrollo del sistema es limitada.
- **Personal de entrega (2, 4):** necesita datos correctos para las entregas, aunque tiene poca autoridad sobre el alcance del proyecto.

### 2.3 Mapa Poder-Interés

Los valores de 4 y 5 representan poder o interés alto. Los valores de 1 a 3 representan poder o interés bajo.

![Mapa Poder-Interés del proyecto Moya's Pizza](assets/mapa-poder-interes.png)

| | **Interés bajo (1–3)** | **Interés alto (4–5)** |
|---|---|---|
| **Poder alto (4–5)** | **Mantener satisfechos:** proveedores tecnológicos (4, 3). | **Gestionar de cerca:** dueño de Moya's Pizza (5, 5); equipo de desarrollo (4, 5); administrador del sistema (4, 5); docentes del curso (4, 4). |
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

| Elemento | Definición |
|---|---|
| Nombre del proyecto | Sistema web de catálogo y gestión de pedidos para Moya's Pizza. |
| Organización beneficiaria | Moya's Pizza. |
| Patrocinador y responsable de validación comercial | Dueño de Moya's Pizza. |
| Equipo ejecutor | John Alejandro Araya Echeverría y Ryan Eliecer Vega Solano. |
| Contexto académico | ISW-912, Universidad Técnica Nacional, período de trabajo de 14 semanas. |
| Enfoque de gestión | Híbrido: planificación general predictiva y desarrollo incremental adaptativo. |
| Estado del acta | Propuesta para validación formal del patrocinador. |

#### 3.1.1 Justificación

Actualmente, el dueño recibe pedidos por llamadas y WhatsApp mientras prepara pizzas. Esto ocasiona interrupciones, errores o pérdida de pedidos y falta de registros de ventas. El proyecto busca organizar la recepción de pedidos y facilitar la consulta del menú, las promociones y la información de ventas, sin incorporar costos operativos recurrentes adicionales a la renovación prevista del dominio.

#### 3.1.2 Objetivos

**Objetivo general:** Desarrollar e implementar un sistema web que permita a Moya's Pizza publicar su catálogo, recibir pedidos en línea y administrar su operación diaria, manteniendo el dominio anual como único costo recurrente previsto para el negocio.

**Objetivos específicos:**

1. Analizar el proceso actual de toma de pedidos e identificar sus principales puntos de falla.
2. Definir los requerimientos funcionales y no funcionales junto con el cliente.
3. Diseñar la estructura de datos del catálogo, las promociones y el historial de pedidos.
4. Desarrollar el sitio público y el panel administrativo conforme a los requerimientos definidos.

#### 3.1.3 Alcance general y límites

**Incluye:** catálogo público de pizzas, combos, promociones y precios; carrito y proceso guiado para registrar pedidos con datos de contacto y tiempo estimado de espera; panel de acceso restringido para gestionar productos, precios, descuentos y promociones, visualizar y actualizar pedidos, y consultar el historial de ventas; adaptación a dispositivos móviles, selección informativa del método de pago y pausa temporal de recepción de pedidos.

**Excluye:** procesamiento de pagos en línea, cobro automático, comisiones por pedidos mediante plataformas externas, inventario de ingredientes, integración de servicios externos de reparto y rastreo geográfico. El pago se realizará en el local o contra entrega, según el método declarado por el cliente.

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

El equipo y el dueño validarán la solución mediante los siguientes criterios.

1. El catálogo muestra productos y precios vigentes.
2. El cliente puede registrar un pedido con los datos de contacto requeridos.
3. El dueño puede consultar y actualizar los pedidos desde el panel.
4. El historial permite consultar las ventas por fecha.
5. El flujo de compra respeta el alcance acordado, incluido el cobro en el local o contra entrega.

Una vez en operación, el negocio podrá medir la adopción del canal digital, los errores en los pedidos y la disponibilidad del historial. [Indicadores del proyecto](#15-indicadores-de-verificación)

### 3.2 Definición del Scrum Team

John y Ryan comparten las tareas de desarrollo, pruebas y documentación. John también ejerce como Scrum Master y Ryan como Product Owner.

#### 3.2.1 Asignación de roles

| Integrante | Rol asignado | Responsabilidades principales |
|---|---|---|
| **John Alejandro Araya Echeverría** | **Scrum Master y Developer** | Facilitar los eventos de Scrum, dar seguimiento a impedimentos, promover la mejora continua y desarrollar y probar funcionalidades. |
| **Ryan Eliecer Vega Solano** | **Product Owner y Developer** | Organizar y priorizar el Product Backlog, aclarar requisitos con el dueño, orientar las decisiones hacia el valor del producto y desarrollar y probar funcionalidades. |

El dueño de Moya's Pizza patrocina el proyecto y valida las necesidades y decisiones comerciales.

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

#### 3.3.1 Factores ambientales de la empresa (EEFs)

| Factor | Condición relevante | Impacto y consideración para el proyecto |
|---|---|---|
| Tecnológico | Uso de servicios externos con planes gratuitos. | Las cuotas, políticas y disponibilidad del proveedor pueden limitar la solución; deben revisarse antes de desplegar. |
| Económico | El negocio busca evitar costos recurrentes adicionales. | Condiciona la selección de infraestructura y obliga a vigilar el consumo de recursos. |
| Organizacional y operativo | El dueño atiende pedidos y participa en la preparación. | Su disponibilidad para entrevistas y pruebas puede ser limitada; conviene programar validaciones breves. |
| Legal y privacidad | El sitio recopilará datos de contacto para gestionar pedidos. | Deben considerarse las obligaciones aplicables de protección de datos y el acceso restringido a esa información. |
| Académico | El curso establece un horizonte de trabajo de 14 semanas. | Exige priorizar entregables y coordinar las revisiones académicas. |
| Adopción de usuarios | Los clientes están acostumbrados a llamadas y WhatsApp. | La interfaz debe ser clara y el cambio de canal debe validarse con usuarios. |

La estructura de trabajo prevista es simple y centralizada en el dueño para las decisiones sobre precios, menú y condiciones de venta. John y Ryan organizan el desarrollo técnico y consultan con el dueño los cambios que afectan la operación.

#### 3.3.2 Lean Canvas del proyecto

El Lean Canvas reúne las hipótesis iniciales sobre el negocio, el uso del sitio y los costos de operación.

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

[Registro de interesados](#21-identificación-y-registro-de-interesados) · [Mapa de poder e interés](#23-mapa-poder-interés)

| Interesado o grupo | Influencia principal | Respuesta prevista |
|---|---|---|
| Dueño de Moya's Pizza | Autoriza decisiones comerciales y valida necesidades. | Reuniones y demostraciones periódicas. |
| Clientes | Determinan la facilidad de uso y la aceptación del canal web. | Pruebas de usabilidad y recopilación de comentarios. |
| Personal de cocina | Aporta información sobre la recepción y preparación de pedidos. | Entrevistas y validación del flujo operativo. |
| Equipo de desarrollo | Define e implementa las soluciones técnicas. | Coordinación de Sprints y revisión de calidad. |
| Administrador del sistema | Gestionará el catálogo y los pedidos; puede ser el dueño. | Validar permisos y tareas administrativas. |
| Proveedores tecnológicos | Condicionan la disponibilidad y los límites de infraestructura. | Revisar condiciones y monitorear uso. |
| Docentes del curso | Evalúan los entregables y requisitos académicos. | Presentar avances y atender observaciones. |
| Proveedores de ingredientes | Relación comercial indirecta con el proyecto informático. | Monitorear sin involucramiento intensivo. |
| Personal de entrega | Requiere información correcta para completar entregas. | Consultar necesidades relacionadas con datos de pedido. |

#### 3.3.4 Relación con el enfoque híbrido

El equipo fija el plazo académico, las exclusiones del producto y el presupuesto previsto. En cada Sprint, el dueño aporta observaciones sobre el incremento y Ryan ajusta el orden del backlog. [Enfoque de gestión](#25-enfoque-de-gestión-del-proyecto)

#### 3.3.5 Estructura organizacional

Moya's Pizza es un negocio pequeño dirigido directamente por su dueño, por lo que funciona con una **estructura funcional simple**: el dueño concentra las decisiones comerciales y operativas, y el personal de cocina y de entrega responde directamente a él. No existe un área de tecnología ni una oficina de proyectos.

| Aspecto | Situación en Moya's Pizza | Efecto en el proyecto |
|---|---|---|
| Autoridad | El dueño decide sobre el menú, los precios, las promociones y la forma de atender los pedidos. | Las decisiones del producto dependen de su validación; Ryan canaliza las consultas como Product Owner. |
| Recursos | El negocio no cuenta con personal técnico propio. | El equipo de John y Ryan aporta la gestión y el desarrollo como un equipo externo al negocio. |
| Disponibilidad | El dueño atiende pedidos y participa en la preparación. | Las validaciones se programan como revisiones breves al cierre de cada Sprint. |
| Comunicación | La coordinación interna es directa y verbal. | El plan de comunicaciones establece el registro escrito de los acuerdos. |

### 3.4 Ciclo de vida y primer Sprint

| Momento | Aplicación al proyecto | Resultado que permite avanzar |
|---|---|---|
| Inicio | El dueño describe los problemas de recibir pedidos por llamadas y WhatsApp. Ryan y John delimitan la solución junto con el negocio. | Problema, objetivos, interesados y exclusiones recogidos en el acta. |
| Planificación | Ryan ordena las historias por valor y dependencia. Ambos estiman, revisan su disponibilidad y seleccionan las tareas. | Product Backlog, objetivo de Sprint y plan de entregas. |
| Ejecución y seguimiento | Los dos desarrollan, prueban e integran cada cambio. En el Daily revisan el tablero, en la Review inspeccionan el resultado con el negocio y en la retrospectiva acuerdan mejoras. | Incremento verificable, resultados de prueba y cambios registrados. |
| Cierre y transición | En S5 el equipo prepara la entrega, documenta el uso del panel y registra las observaciones del dueño. Luego el negocio puede revisar sus indicadores de adopción y errores. | Guía de uso, evidencia de pruebas y registro de la decisión de entrega. |

El primer Sprint toma PB-01, PB-02 y la base móvil de PB-14. El cliente necesita ver un producto y elegir su tamaño antes de poder agregarlo al carrito. Con el catálogo se puede comprobar temprano si las opciones y los precios representan el menú real. El detalle de tareas está en el [Sprint Backlog 1](#451-sprint-1--semanas-1-y-2).

---

## Semana 4: Planificación ágil del trabajo

### 4.1 Criterios y horizonte de planificación

- **Horizonte de ejecución.** Cinco Sprints de dos semanas dentro del período académico de 14 semanas.
- **Responsables.** Ryan ordena el Product Backlog. John facilita el seguimiento de las tareas. Ambos desarrollan, prueban y documentan.
- **Prioridades.** P0 identifica una función imprescindible para el flujo básico, P1 una función importante para la operación y P2 una mejora reordenable.
- **Selección de historias.** Al inicio de cada Sprint, el equipo confirma qué historias puede atender según su disponibilidad y las decisiones del dueño.
- **Estado.** Las fechas y estimaciones conservan la línea base de planificación; el estado de ejecución al cierre del 01/12/2026 se registra en los Sprint Backlogs, en la [Semana 6](#64-seguimiento-de-puntos-y-gasto) y en la [bitácora](#bitácora-de-cambios).
- **Límite de alcance:** no se incluyen pagos en línea, gestión de inventario de ingredientes ni servicios externos de reparto.

### 4.2 Product Backlog inicial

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

El orden propuesto prioriza las funciones que habilitan el trabajo siguiente. El catálogo y los tamaños preceden al carrito, y el acceso al panel precede a la administración del menú.

| Orden | ID | Historia de usuario | Prioridad | Criterio de aceptación principal | Estado final |
|---:|---|---|:---:|---|---|
| 1 | PB-01 | Como cliente, quiero ver el catálogo para conocer los productos disponibles. | P0 | Se muestran productos activos con nombre, imagen y precio correspondiente. | Completada |
| 2 | PB-02 | Como cliente, quiero consultar tamaños y precios para escoger una opción. | P0 | Cada opción muestra su precio vigente y se puede seleccionar. | Completada |
| 3 | PB-14 | Como cliente, quiero usar el sitio desde mi teléfono para navegar sin dificultad. | P0 | Catálogo y formularios son utilizables en pantalla móvil. | Completada |
| 4 | PB-05 | Como dueño, quiero iniciar sesión para proteger la administración. | P0 | Las rutas administrativas requieren autenticación y permiten cerrar sesión. | Completada |
| 5 | PB-06 | Como dueño, quiero actualizar productos y precios para mantener el menú vigente. | P0 | Los cambios válidos se guardan y se reflejan en el catálogo. | Completada |
| 6 | PB-03 | Como cliente, quiero añadir, modificar o quitar productos del carrito para revisar mi compra. | P0 | Cantidades y total se recalculan correctamente. | Completada |
| 7 | PB-04 | Como cliente, quiero registrar mi pedido con datos de contacto para que el negocio lo reciba. | P0 | Se valida la información, se registra el pedido y se confirma su recepción. | Completada |
| 8 | PB-12 | Como cliente, quiero indicar cómo pagaré para coordinar el cobro al recibir mi pedido. | P1 | Se registra la opción elegida sin procesar un pago digital. | Completada |
| 9 | PB-07 | Como dueño, quiero consultar pedidos entrantes para organizar la atención. | P0 | Los pedidos registrados aparecen en el panel con su detalle. | Completada |
| 10 | PB-08 | Como dueño, quiero actualizar estados para controlar el avance de cada pedido. | P0 | El cambio se guarda y el estado actualizado es visible. | Completada |
| 11 | PB-10 | Como dueño, quiero gestionar promociones para comunicar ofertas vigentes. | P1 | Se pueden activar/desactivar promociones y se muestra el precio aplicable. | Completada |
| 12 | PB-13 | Como dueño, quiero pausar la recepción de pedidos para cerrar temporalmente. | P1 | El sitio informa el cierre y bloquea nuevos registros mientras esté activo. | Completada |
| 13 | PB-09 | Como dueño, quiero consultar ventas por fechas para analizar la actividad. | P1 | El reporte lista pedidos y totales por rango seleccionado, según reglas acordadas. | Completada |
| 14 | PB-11 | Como cliente, quiero conocer una espera estimada para planificar mi pedido. | P1 | Se presenta una estimación calculada con reglas validadas por el negocio. | Completada |

El registro del pedido requiere un carrito válido. La gestión de estados y la consulta de ventas requieren pedidos guardados y acceso administrativo. El dueño define qué estados se contabilizan como ventas.

### 4.4 Plan de Sprints de diez semanas

| Sprint | Semanas de desarrollo | Período de 2026 | Objetivo del Sprint | Elementos seleccionados | Resultado demostrable previsto | Estado final |
|---|:---:|---|---|---|---|---|
| Sprint 1 | 1–2 | 23/09–06/10 | Preparar la base técnica y presentar el catálogo. | PB-01, PB-02, PB-14 (base móvil) | Catálogo navegable en móvil con tamaños y precios. | Completado |
| Sprint 2 | 3–4 | 07/10–20/10 | Proteger el panel y administrar productos. | PB-05, PB-06 | Acceso restringido y cambio de precio reflejado en el menú. | Completado |
| Sprint 3 | 5–6 | 21/10–03/11 | Registrar un pedido desde el carrito. | PB-03, PB-04, PB-12 (flujo público) | Pedido persistido con método de pago y confirmación desde el teléfono. Se completa la prueba móvil de PB-14. | Completado |
| Sprint 4 | 7–8 | 04/11–17/11 | Atender pedidos y administrar la operación. | PB-07, PB-08, PB-10, PB-13 | Detalle con el método registrado en PB-12, cambios de estado, descuentos y pausa de recepción. | Completado |
| Sprint 5 | 9–10 | 18/11–01/12 | Completar reportes, espera y validación integral. | PB-09, PB-11 e integración final | Historial por fecha, espera estimada y pruebas de extremo a extremo. | Completado |

PB-14 se cerró en S3 tras completar el recorrido de compra desde el teléfono. PB-12 se cerró en S4 al completar la consulta del método de pago en el panel. PB-09 y PB-11 se cerraron en S5. El release concluyó con las 14 historias completadas. [Puntos por Sprint](#63-puntos-capacidad-y-costo-por-sprint)

### 4.5 Sprint Backlogs y tareas

El plan comprende 44 tareas. El responsable coordina su ejecución y ambos integrantes pueden colaborar. Las tablas muestran el estado final de cada tarea al **01/12/2026**. Los cinco Sprints se encuentran completados.

| Sprint | Tareas | Terminadas | En revisión | En proceso | Pendientes | Estado del Sprint |
|---|:---:|:---:|:---:|:---:|:---:|---|
| Sprint 1 | 8 | 8 | 0 | 0 | 0 | Cerrado el 06/10/2026 |
| Sprint 2 | 8 | 8 | 0 | 0 | 0 | Cerrado el 20/10/2026 |
| Sprint 3 | 9 | 9 | 0 | 0 | 0 | Cerrado el 03/11/2026 |
| Sprint 4 | 9 | 9 | 0 | 0 | 0 | Cerrado el 17/11/2026 |
| Sprint 5 | 10 | 10 | 0 | 0 | 0 | Cerrado el 01/12/2026 |
| **Total** | **44** | **44** | **0** | **0** | **0** | **5 de 5 Sprints completados** |

#### 4.5.1 Sprint 1 — Semanas 1 y 2

**Período previsto del 23/09/2026 al 06/10/2026.**

**Objetivo:** disponer de un catálogo funcional y adaptable a móviles.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S1-01 | Transversal | Confirmar requisitos del catálogo y recopilar menú, tamaños y precios | Ryan | Terminada |
| S1-02 | Transversal | Configurar repositorio, estructura del proyecto y entorno de desarrollo | John | Terminada |
| S1-03 | PB-01 | Diseñar modelo de datos y carga inicial de productos | John | Terminada |
| S1-04 | PB-01 | Implementar consulta y listado de productos activos | John | Terminada |
| S1-05 | PB-02 | Construir vista de detalles, tamaños y precios | Ryan | Terminada |
| S1-06 | PB-14 | Adaptar navegación y catálogo a pantallas móviles | Ryan | Terminada |
| S1-07 | PB-01/02/14 | Probar catálogo, datos y visualización móvil; corregir defectos | Ambos | Terminada |
| S1-08 | Transversal | Documentar el incremento y demostrarlo al dueño | Ambos | Terminada |

#### 4.5.2 Sprint 2 — Semanas 3 y 4

**Período previsto del 07/10/2026 al 20/10/2026.**

**Objetivo:** proteger el panel y permitir gestionar productos y precios.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S2-01 | PB-05 | Definir permisos y flujo de acceso administrativo | Ryan | Terminada |
| S2-02 | PB-05 | Implementar inicio y cierre de sesión | John | Terminada |
| S2-03 | PB-05 | Proteger rutas y operaciones administrativas | John | Terminada |
| S2-04 | PB-06 | Diseñar formularios de alta y edición de productos | Ryan | Terminada |
| S2-05 | PB-06 | Implementar persistencia y validación de productos y precios | John | Terminada |
| S2-06 | PB-06 | Reflejar cambios del panel en el catálogo público | Ryan | Terminada |
| S2-07 | PB-05/06 | Probar permisos, formularios, errores y actualización de datos | Ambos | Terminada |
| S2-08 | Transversal | Documentar y presentar el incremento para validación | Ambos | Terminada |

#### 4.5.3 Sprint 3 — Semanas 5 y 6

**Período previsto del 21/10/2026 al 03/11/2026.**

**Objetivo:** permitir que el cliente registre un pedido completo sin pago en línea.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S3-01 | PB-03/04 | Definir datos y reglas del pedido con el dueño | Ryan | Terminada |
| S3-02 | PB-03 | Implementar selección de productos y tamaños en el carrito | Ryan | Terminada |
| S3-03 | PB-03 | Implementar cambio de cantidades, eliminación y cálculo del total | John | Terminada |
| S3-04 | PB-04 | Diseñar formulario de contacto y validaciones | Ryan | Terminada |
| S3-05 | PB-04 | Crear estructura de pedidos y persistencia de sus detalles | John | Terminada |
| S3-06 | PB-12 | Guardar el método de pago elegido y mostrarlo en la confirmación del pedido | Ryan | Terminada |
| S3-07 | PB-04 | Implementar confirmación y prevención de envíos duplicados | John | Terminada |
| S3-08 | PB-03/04/12/14 | Probar totales, validaciones, envío duplicado y compra completa desde el teléfono | Ambos | Terminada |
| S3-09 | Transversal | Documentar y demostrar el flujo completo de compra | Ambos | Terminada |

#### 4.5.4 Sprint 4 — Semanas 7 y 8

**Período previsto del 04/11/2026 al 17/11/2026.**

**Objetivo:** permitir al negocio atender pedidos y administrar promociones y disponibilidad.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S4-01 | PB-07/12 | Construir el listado de pedidos con actualización automática, mostrar el método de pago en el detalle e incorporar la opción informativa SINPE Móvil (CR-01) | John | Terminada |
| S4-02 | PB-08 | Acordar estados y transiciones válidas con el dueño | Ryan | Terminada |
| S4-03 | PB-08 | Implementar actualización y persistencia de estados | John | Terminada |
| S4-04 | PB-10 | Diseñar gestión de promociones y descuentos | Ryan | Terminada |
| S4-05 | PB-10 | Implementar activación, vigencia y aplicación de promociones | John | Terminada |
| S4-06 | PB-13 | Implementar estado abierto/cerrado del negocio | John | Terminada |
| S4-07 | PB-13 | Informar cierre al cliente y bloquear pedidos nuevos | Ryan | Terminada |
| S4-08 | PB-07/08/10/12/13 | Probar recepción del pedido, método de pago (incluido SINPE Móvil), estados, permisos, descuentos y bloqueo de pedidos | Ambos | Terminada |
| S4-09 | Transversal | Documentar y demostrar la operación del panel | Ambos | Terminada |

#### 4.5.5 Sprint 5 — Semanas 9 y 10

**Período previsto del 18/11/2026 al 01/12/2026.**

**Objetivo:** completar consultas de ventas, estimación de espera y validación integral.

| Tarea | PB | Actividad | Responsable | Estado |
|---|---|---|---|---|
| S5-01 | PB-09 | Definir con el dueño qué pedidos cuentan como venta y cómo calcular totales | Ryan | Terminada |
| S5-02 | PB-09 | Implementar consultas de historial y filtro por fechas | John | Terminada |
| S5-03 | PB-09 | Construir interfaz del historial y totales de ventas | Ryan | Terminada |
| S5-04 | PB-11 | Acordar reglas de estimación según carga de cocina | Ryan | Terminada |
| S5-05 | PB-11 | Implementar cálculo y presentación de espera estimada | John | Terminada |
| S5-06 | Transversal | Ejecutar pruebas integrales de catálogo, carrito, pedidos y panel, incluido el historial de ventas y la espera estimada | Ambos | Terminada |
| S5-07 | Transversal | Revisar controles de acceso, manejo de datos y límites de servicios gratuitos | John | Terminada |
| S5-08 | Transversal | Corregir defectos detectados y verificar regresiones | Ambos | Terminada |
| S5-09 | Transversal | Preparar despliegue, configuración y documentación de uso, y verificar el costo y la vigencia del dominio | John | Terminada |
| S5-10 | Transversal | Presentar demostración final y registrar observaciones del dueño | Ambos | Terminada |

### 4.6 Definition of Done (DoD)

Una historia está **Terminada (Done)** cuando cumple sus criterios de aceptación y todos los criterios de calidad aplicables.

- Cumple la historia de usuario y sus criterios de aceptación acordados.
- El código está integrado en la rama principal o en la rama de entrega acordada y no presenta errores que impidan ejecutar la funcionalidad.
- Se revisaron los cambios por el otro integrante o mediante revisión conjunta documentada.
- Se ejecutaron pruebas pertinentes (funcionales, validaciones, permisos y casos de error) y se registró el resultado.
- No quedan defectos críticos conocidos en la funcionalidad entregada.
- La interfaz se verificó en móvil cuando corresponde al uso del cliente o del administrador.
- Los datos se almacenan y recuperan correctamente cuando la funcionalidad requiere persistencia.
- Se revisaron permisos y tratamiento de datos de contacto cuando corresponde.
- Se actualizó la documentación necesaria (configuración, comportamiento o decisiones técnicas).
- El incremento puede demostrarse y el equipo verificó su funcionamiento integrado.

Los **criterios de aceptación** son específicos de cada historia y figuran en las [historias de usuario](#53-historias-de-usuario); la **DoD** es el estándar de calidad común a todos los incrementos. La Sprint Review recoge la validación comercial del dueño, sin reemplazar las verificaciones técnicas de la DoD.

**DoD v1.0 · Acordada por el equipo.** Las reglas de cálculo se comprueban con pruebas unitarias, el guardado y los permisos con pruebas de integración, y el recorrido del cliente con una prueba manual en el entorno acordado. John, como Scrum Master y Developer, y Ryan, como Product Owner y Developer, acordaron esta versión. Para cerrar cada historia, el registro de pruebas identificará el criterio, el resultado y la revisión del otro integrante.

**Aplicación al cierre:** las 14 historias se registran como terminadas conforme al estado final del release. Los criterios de calidad y la estrategia de validación se detallan en la [sección 7.4](#74-estrategia-de-calidad-y-validación).

### 4.7 Seguimiento y control de cambios

En la planificación, Ryan prioriza las historias por valor y John facilita la coordinación. Ambos seleccionan tareas según su capacidad. En el Daily Scrum actualizan el tablero y atienden los impedimentos. Cada tarea pasa por **Pendiente, En proceso, En revisión y Terminada**.

En la Sprint Review, el equipo demuestra el incremento y registra la retroalimentación. Las historias que sigan abiertas vuelven al Product Backlog para su priorización. Antes de acordar un cambio de alcance, costo o fecha, el equipo evalúa sus efectos con el dueño. Ryan registra la decisión y las historias afectadas. John da seguimiento a las tareas correspondientes. [Acta de inicio](#31-acta-de-inicio-project-charter)

[Plan de comunicaciones y tablero](#semana-7-calidad-equipo-y-comunicaciones) · [Bitácora de cambios](#bitácora-de-cambios)

---

## Semana 5: Historias de usuario del proyecto

<a id="51-criterios-de-elaboración"></a>

### 5.1 Prioridad, estimación y aceptación

Las 14 historias corresponden a los requerimientos del [Product Backlog inicial](#42-product-backlog-inicial). La declaración de alcance y sus exclusiones se mantienen en el [Acta de Inicio, sección 3.1.3](#313-alcance-general-y-límites); los criterios de aceptación de esta semana precisan el resultado verificable de cada elemento.

- **Prioridad.** P0 identifica las historias imprescindibles para el flujo básico y P1 las importantes para la operación.
- **Estimación.** John y Ryan usaron Planning Poker para valorar el esfuerzo, la complejidad y la incertidumbre de cada historia. [Matriz de estimación](#61-matriz-de-estimación)
- **Aceptación.** El equipo comprueba los criterios específicos de la historia y la [Definition of Done](#46-definition-of-done-dod).

### 5.2 Relación entre requerimientos e historias

El [Product Backlog refinado](#43-product-backlog-refinado) establece el orden de implementación.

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
**Estimación propuesta:** 3 puntos de historia.

**Criterios de aceptación**

1. **Dado que** existen productos activos, **cuando** el cliente ingresa al catálogo, **entonces** el sistema muestra su nombre, imagen y precio correspondiente.
2. **Dado que** un producto está inactivo, **cuando** el cliente consulta el catálogo, **entonces** ese producto no aparece entre las opciones disponibles.
3. **Dado que** no existen productos activos, **cuando** el cliente ingresa al catálogo, **entonces** el sistema muestra un mensaje indicando que no hay productos disponibles.
4. **Dado que** una pizza tiene diferentes precios según su tamaño, **cuando** aparece en el catálogo, **entonces** el precio mostrado indica a qué tamaño corresponde.

**Conversación y dependencias**

El dueño validará los productos, las imágenes y los precios del menú inicial. La selección de tamaños corresponde a PB-02.

#### 5.3.2 PB-02: Consultar y seleccionar tamaños

**Requerimiento relacionado:** PB-02 — Ver detalles, tamaños y precios.

**Como** cliente de Moya’s Pizza,  
**quiero** consultar los tamaños disponibles de una pizza y seleccionar uno conociendo su precio,  
**para** escoger la opción que se ajuste a mis necesidades y presupuesto.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 3 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el cliente está consultando el catálogo, **cuando** abre el detalle de una pizza, **entonces** el sistema muestra los tamaños disponibles y el precio vigente de cada uno.
2. **Dado que** el cliente está viendo los tamaños de una pizza, **cuando** selecciona uno, **entonces** el sistema identifica claramente el tamaño elegido y su precio.
3. **Dado que** el cliente ya seleccionó un tamaño, **cuando** selecciona otro, **entonces** el sistema reemplaza la selección anterior y muestra el precio de la nueva opción.
4. **Dado que** un tamaño no está disponible para una pizza, **cuando** el cliente consulta su detalle, **entonces** el sistema no permite seleccionarlo.

**Conversación y dependencias**

Depende del catálogo de PB-01. El dueño validará los tamaños y precios por pizza. PB-03 incorpora la selección al carrito.

#### 5.3.3 PB-03: Administrar el carrito

**Requerimiento relacionado:** PB-03 — Armar y modificar un carrito.

**Como** cliente de Moya’s Pizza,  
**quiero** agregar productos al carrito, modificar sus cantidades y eliminarlos,  
**para** revisar y ajustar mi compra antes de registrar el pedido.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el cliente seleccionó un producto disponible y su tamaño cuando corresponde, **cuando** lo agrega al carrito, **entonces** el sistema muestra su nombre, tamaño, cantidad, precio unitario y subtotal.
2. **Dado que** el carrito contiene productos, **cuando** el cliente cambia una cantidad por un número entero mayor que cero, **entonces** el sistema recalcula el subtotal de esa línea y el total de la compra.
3. **Dado que** el cliente intenta ingresar una cantidad negativa, decimal o igual a cero, **cuando** confirma el cambio, **entonces** el sistema rechaza el valor e indica que debe ingresar un número entero mayor que cero.
4. **Dado que** el carrito contiene un producto, **cuando** el cliente lo elimina, **entonces** el sistema retira esa línea y recalcula el total. Si era el último producto, muestra el carrito vacío y el total en cero.
5. **Dado que** el carrito tiene varias líneas, **cuando** el cliente revisa el resumen, **entonces** cada subtotal corresponde al precio unitario aplicable multiplicado por la cantidad y el total coincide con la suma de los subtotales.

**Conversación y dependencias**

Depende de PB-01 y PB-02. El dueño definirá si corresponde un límite de cantidad por producto. PB-04 registra el pedido y PB-10 incorpora los descuentos vigentes.

#### 5.3.4 PB-04: Registrar un pedido

**Requerimiento relacionado:** PB-04 — Registrar pedido y datos de contacto.

**Como** cliente de Moya’s Pizza,  
**quiero** registrar mi pedido con mis datos de contacto,  
**para** que el negocio reciba correctamente los productos que solicito y pueda comunicarse conmigo.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 8 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el cliente tiene un carrito válido, **cuando** continúa al registro del pedido, **entonces** el sistema muestra el resumen de productos y el formulario de datos de contacto.
2. **Dado que** falta un dato obligatorio o un dato no cumple el formato acordado, **cuando** el cliente intenta confirmar, **entonces** el sistema identifica el campo que debe corregirse y no registra el pedido.
3. **Dado que** el negocio recibe pedidos, el carrito y los datos son válidos y el cliente confirmó el total vigente, **cuando** confirma el envío, **entonces** el sistema guarda el pedido con un identificador, fecha, datos de contacto, productos, tamaños, cantidades, precios y total, y muestra la confirmación de recepción.
4. **Dado que** el carrito está vacío o contiene una opción que ya no está disponible, **cuando** el cliente intenta registrar el pedido, **entonces** el sistema impide el registro e informa qué debe corregirse. Si cambió un precio, solicita revisar y confirmar el nuevo total antes de registrarlo.
5. **Dado que** una confirmación ya está en proceso o fue registrada, **cuando** se repite el envío de esa misma operación, **entonces** el sistema evita crear un segundo pedido por duplicación del envío.
6. **Dado que** no se logra guardar el pedido, **cuando** el sistema recibe el resultado de la operación, **entonces** informa el problema y no muestra una confirmación de recepción exitosa.

**Conversación y dependencias**

Depende de PB-03. El dueño validará los campos de contacto, sus formatos y los datos requeridos para cada modalidad de entrega. PB-12 aporta el método de pago y PB-13 controla la recepción durante un cierre. La confirmación acredita la recepción del pedido.

#### 5.3.5 PB-05: Acceder al panel administrativo

**Requerimiento relacionado:** PB-05 — Acceder al panel con autenticación.

**Como** dueño de Moya’s Pizza,  
**quiero** iniciar y cerrar sesión en el panel administrativo,  
**para** proteger la gestión del negocio y sus datos frente a personas no autorizadas.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño tiene credenciales válidas y permisos de administración, **cuando** inicia sesión, **entonces** el sistema le permite acceder al panel administrativo.
2. **Dado que** las credenciales son incorrectas, **cuando** se intenta iniciar sesión, **entonces** el sistema rechaza el acceso y muestra un mensaje de error.
3. **Dado que** una persona no tiene una sesión administrativa válida, **cuando** intenta acceder directamente a una ruta o ejecutar una operación administrativa, **entonces** el sistema bloquea el acceso a los datos y la operación.
4. **Dado que** el dueño tiene una sesión iniciada, **cuando** cierra sesión, **entonces** el sistema finaliza el acceso y exige autenticarse nuevamente para consultar datos o realizar operaciones administrativas.
5. **Dado que** una persona tiene una cuenta sin permisos administrativos, **cuando** intenta ingresar al panel, **entonces** el sistema deniega el acceso aunque sus credenciales sean válidas.

**Conversación y dependencias**

El dueño definirá las cuentas autorizadas y cómo se habilitan. PB-05 protege las operaciones de PB-06, PB-07, PB-08, PB-09, PB-10 y PB-13. Los clientes tienen acceso público al catálogo.

#### 5.3.6 PB-06: Gestionar productos y precios

**Requerimiento relacionado:** PB-06 — Crear y editar productos y precios.

**Como** dueño de Moya’s Pizza,  
**quiero** crear productos y actualizar sus datos y precios desde el panel,  
**para** mantener el menú vigente sin depender del equipo de desarrollo para cada cambio.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño inició sesión, **cuando** registra un producto con los datos obligatorios válidos, **entonces** el sistema guarda su nombre, imagen, opciones de tamaño cuando corresponda, precios y estado.
2. **Dado que** un producto ya está registrado, **cuando** el dueño modifica sus datos y guarda cambios válidos, **entonces** el sistema conserva la actualización y la muestra al volver a consultar el producto.
3. **Dado que** falta un dato obligatorio o se ingresa un precio negativo o no numérico, **cuando** el dueño intenta guardar, **entonces** el sistema identifica el error y no guarda esos cambios.
4. **Dado que** se guardó una actualización de un producto activo, **cuando** un cliente vuelve a consultar el catálogo o su detalle, **entonces** el sistema muestra los datos y precios actualizados.
5. **Dado que** el dueño cambia un producto a inactivo y guarda, **cuando** el cliente consulta las opciones disponibles, **entonces** el sistema deja de ofrecer ese producto; al reactivarlo, vuelve a mostrarlo.

**Conversación y dependencias**

Depende de PB-05 y se integra con PB-01 y PB-02. El dueño validará los campos obligatorios de pizzas y combos. Cada pedido conserva los precios vigentes al registrarse.

#### 5.3.7 PB-07: Consultar pedidos entrantes

**Requerimiento relacionado:** PB-07 — Consultar pedidos entrantes.

**Como** dueño de Moya’s Pizza,  
**quiero** consultar los pedidos que ingresan al sistema y sus detalles,  
**para** organizar la atención y preparar correctamente lo que solicita cada cliente.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño tiene una sesión válida y existen pedidos registrados, **cuando** abre la sección de pedidos, **entonces** el sistema muestra su identificador, fecha, estado y total.
2. **Dado que** el dueño mantiene abierta la sección de pedidos y existe conexión, **cuando** un cliente registra un nuevo pedido, **entonces** el sistema lo incorpora al listado sin que el dueño tenga que recargar manualmente la página.
3. **Dado que** el dueño selecciona un pedido, **cuando** abre su detalle, **entonces** el sistema muestra los datos de contacto, productos, tamaños, cantidades, precios, total y método de pago registrado.
4. **Dado que** no hay pedidos registrados, **cuando** el dueño abre la sección, **entonces** el sistema muestra un mensaje indicando que no hay pedidos para consultar.
5. **Dado que** se pierde la conexión necesaria para recibir actualizaciones, **cuando** el sistema detecta la interrupción, **entonces** informa que la información puede no estar actualizada; al restablecerse la conexión, sincroniza el listado sin duplicar pedidos.

**Conversación y dependencias**

Depende de PB-04 y PB-05. El detalle incluye el método guardado en PB-12. El dueño y el equipo acordarán el orden de los pedidos y la demora máxima aceptable para comprobar la actualización automática del panel.

#### 5.3.8 PB-08: Actualizar el estado de los pedidos

**Requerimiento relacionado:** PB-08 — Cambiar estado de pedidos.

**Como** dueño de Moya’s Pizza,  
**quiero** actualizar el estado de cada pedido conforme avanza su atención,  
**para** controlar cuáles están pendientes, en preparación o entregados según el flujo acordado con el negocio.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 3 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño consulta un pedido, **cuando** abre las opciones de cambio de estado, **entonces** el sistema muestra su estado actual y las transiciones permitidas por las reglas acordadas.
2. **Dado que** el dueño selecciona una transición válida, **cuando** confirma el cambio, **entonces** el sistema guarda el nuevo estado y lo muestra en el listado y en el detalle del pedido.
3. **Dado que** se guardó un cambio de estado, **cuando** se vuelve a consultar el pedido, **entonces** el sistema conserva el estado actualizado.
4. **Dado que** se intenta una transición no permitida, **cuando** se solicita el cambio, **entonces** el sistema lo rechaza, conserva el estado anterior e informa el motivo.
5. **Dado que** ocurre un error al guardar el cambio, **cuando** la operación falla, **entonces** el sistema informa el error y no presenta el nuevo estado como confirmado.

**Conversación y dependencias**

Depende de PB-04, PB-05 y PB-07. El dueño validará los estados y las transiciones antes de implementarlos. El panel permite el seguimiento administrativo del pedido. El rastreo geográfico queda fuera del alcance.

#### 5.3.9 PB-09: Consultar el historial de ventas

**Requerimiento relacionado:** PB-09 — Consultar historial de ventas.

**Como** dueño de Moya’s Pizza,  
**quiero** consultar el historial de ventas por día o por rango de fechas,  
**para** conocer la actividad del negocio y disponer de registros que apoyen mis decisiones.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño tiene una sesión válida y selecciona un rango de fechas válido, **cuando** consulta el historial, **entonces** el sistema lista los pedidos que cumplen la regla acordada para considerarse ventas dentro de ese rango, incluidas ambas fechas.
2. **Dado que** la consulta contiene ventas, **cuando** se muestran los resultados, **entonces** cada registro incluye su identificador, fecha e importe, y el total del período coincide con la suma de los importes incluidos.
3. **Dado que** un pedido no cumple la regla acordada para contabilizar una venta, **cuando** se calcula el total del período, **entonces** ese pedido no se suma al total de ventas.
4. **Dado que** no hay ventas en el rango seleccionado, **cuando** el dueño consulta, **entonces** el sistema muestra un mensaje sin resultados y un total de cero.
5. **Dado que** la fecha inicial es posterior a la fecha final, **cuando** el dueño intenta consultar, **entonces** el sistema solicita corregir el rango antes de ejecutar la consulta.

**Conversación y dependencias**

Depende de PB-04, PB-05 y de los estados de PB-08. El dueño definirá cuándo un pedido cuenta como venta y qué fecha se usará en el filtro. El historial toma los importes guardados en cada pedido.

#### 5.3.10 PB-10: Gestionar promociones y descuentos

**Requerimiento relacionado:** PB-10 — Gestionar promociones y descuentos.

**Como** dueño de Moya’s Pizza,  
**quiero** crear, modificar, activar y desactivar promociones y descuentos,  
**para** comunicar ofertas vigentes y aplicar correctamente sus precios a las compras que correspondan.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño inició sesión, **cuando** guarda una promoción con productos, descuento y período de vigencia válidos, **entonces** el sistema registra la promoción y permite consultarla y editarla desde el panel.
2. **Dado que** una promoción está activa y dentro de su vigencia, **cuando** un cliente consulta un producto al que aplica, **entonces** el sistema muestra la oferta y su precio aplicable.
3. **Dado que** un producto cumple las condiciones de una promoción vigente, **cuando** se calcula su importe en el carrito y se confirma el pedido, **entonces** el sistema aplica el descuento acordado y guarda el precio resultante en el pedido.
4. **Dado que** una promoción fue desactivada o está fuera de su vigencia, **cuando** el cliente consulta o confirma una nueva compra, **entonces** el sistema no aplica ese descuento. Si cambió el total que había revisado, solicita confirmarlo nuevamente.
5. **Dado que** se ingresa un descuento negativo, uno que produciría un precio menor que cero o una fecha final anterior a la inicial, **cuando** el dueño intenta guardar, **entonces** el sistema rechaza esos datos e indica la corrección necesaria.

**Conversación y dependencias**

Depende de PB-05 y PB-06. Los precios promocionales se integran con PB-01, PB-02, PB-03 y PB-04. El dueño definirá el tipo de descuento y la regla para promociones coincidentes. Los cambios posteriores respetan los importes de pedidos ya registrados.

#### 5.3.11 PB-11: Consultar el tiempo estimado de espera

**Requerimiento relacionado:** PB-11 — Mostrar tiempo estimado de espera.

**Como** cliente de Moya’s Pizza,  
**quiero** consultar una estimación del tiempo de espera antes de confirmar mi pedido,  
**para** decidir si ese tiempo se ajusta a mi disponibilidad.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** existen datos de carga de cocina y reglas de cálculo validadas, **cuando** el cliente consulta la espera antes de confirmar su pedido, **entonces** el sistema calcula y muestra la estimación con su unidad de tiempo.
2. **Dado que** se usa un conjunto de pedidos de prueba con un resultado esperado calculado según las reglas acordadas, **cuando** el sistema realiza la estimación, **entonces** el resultado coincide con ese valor esperado.
3. **Dado que** cambió la carga de la cocina, **cuando** el cliente vuelve a consultar el tiempo, **entonces** el sistema utiliza la carga actual y aplica las reglas validadas para obtener la estimación.
4. **Dado que** el sistema muestra un tiempo de espera, **cuando** el cliente lo consulta, **entonces** la interfaz lo identifica como estimado y no como una hora garantizada de entrega.
5. **Dado que** faltan los datos necesarios o falla el cálculo, **cuando** el cliente consulta la espera, **entonces** el sistema informa que no puede calcularla en ese momento, sin mostrar un valor inventado ni cero como sustituto del error.

**Conversación y dependencias**

El cálculo utiliza los pedidos de PB-04 y los estados de PB-08. El dueño y el personal de cocina validarán los tiempos base, los estados que representan carga de trabajo y la regla con que se estima la espera.

#### 5.3.12 PB-12: Indicar el método de pago

**Requerimiento relacionado:** PB-12 — Indicar método de pago sin cobrar en línea.

**Como** cliente de Moya’s Pizza,  
**quiero** indicar el método con el que pagaré al recibir mi pedido o retirarlo en el local,  
**para** que el negocio conozca mi elección y pueda coordinar el cobro.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 2 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el cliente está completando su pedido, **cuando** consulta el campo de método de pago, **entonces** el sistema muestra únicamente las opciones aceptadas por el negocio.
2. **Dado que** el cliente selecciona una opción válida, **cuando** registra el pedido, **entonces** el sistema guarda esa elección junto con el pedido y la muestra en su confirmación y en el detalle administrativo.
3. **Dado que** el cliente no seleccionó una opción o envía una que no está permitida, **cuando** intenta confirmar el pedido, **entonces** el sistema solicita elegir un método válido antes de registrarlo.
4. **Dado que** el cliente elige un método de pago, **cuando** confirma el pedido, **entonces** el sistema informa que el pago se realizará en el local o contra entrega y no ejecuta ningún cobro en línea.

**Conversación y dependencias**

El dueño validará los métodos de pago disponibles. S3-06 y S3-08 cubren la selección, el guardado en PB-04 y la confirmación al cliente. S4-01 y S4-08 comprueban el mismo valor en el detalle de PB-07. El formulario registra la opción elegida sin pedir credenciales bancarias ni datos de tarjetas. El cobro se realiza en el local o contra entrega.

#### 5.3.13 PB-13: Pausar la recepción de pedidos

**Requerimiento relacionado:** PB-13 — Cerrar temporalmente el negocio.

**Como** dueño de Moya’s Pizza,  
**quiero** pausar y reactivar la recepción de pedidos desde el panel,  
**para** evitar solicitudes nuevas cuando el negocio no puede atenderlas.

**Prioridad:** Media — P1, importante para la operación.  
**Estimación propuesta:** 3 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el dueño tiene una sesión válida, **cuando** activa el cierre temporal, **entonces** el sistema guarda el estado cerrado y muestra ese estado en el panel.
2. **Dado que** el negocio está temporalmente cerrado, **cuando** un cliente ingresa al sitio o continúa con su pedido, **entonces** el sistema informa que no se reciben pedidos y bloquea su confirmación.
3. **Dado que** un cliente tenía la página abierta antes del cierre, **cuando** intenta confirmar después de que se activó el cierre, **entonces** el sistema verifica el estado actual, rechaza el nuevo registro e informa el motivo.
4. **Dado que** ya existían pedidos antes del cierre temporal, **cuando** se pausa la recepción, **entonces** el sistema conserva esos pedidos y permite al dueño continuar su gestión.
5. **Dado que** el negocio está cerrado temporalmente, **cuando** el dueño reactiva la recepción, **entonces** el sistema guarda el estado abierto, retira el aviso de cierre y permite registrar nuevos pedidos válidos.

**Conversación y dependencias**

Depende de PB-05 y se integra con PB-04 y PB-07. El dueño validará el aviso de cierre y controlará manualmente cuándo pausar o reactivar la recepción.

#### 5.3.14 PB-14: Utilizar el sitio desde un teléfono

**Requerimiento relacionado:** PB-14 — Adaptar la interfaz a móviles.

**Como** cliente de Moya’s Pizza,  
**quiero** navegar por el sitio y completar mi pedido desde el teléfono,  
**para** utilizar el servicio sin necesitar una computadora.

**Prioridad:** Alta — P0, imprescindible para el flujo básico.  
**Estimación propuesta:** 5 puntos de historia.

**Criterios de aceptación**

1. **Dado que** el cliente abre el sitio en una pantalla móvil acordada para las pruebas, **cuando** navega por el catálogo, **entonces** los nombres, imágenes y precios se muestran sin superposiciones, recortes ni desplazamiento horizontal de la página.
2. **Dado que** el cliente consulta una pizza desde el teléfono, **cuando** abre su detalle y selecciona un tamaño, **entonces** puede leer las opciones, activar los controles táctiles y cerrar la vista sin perder acceso a la navegación.
3. **Dado que** el carrito está disponible, **cuando** el cliente modifica cantidades o elimina productos desde el teléfono, **entonces** puede completar las acciones y visualizar los subtotales y el total actualizados.
4. **Dado que** el formulario de pedidos está disponible, **cuando** el cliente lo completa desde el teléfono, **entonces** los campos, mensajes de validación y botón de confirmación son visibles y utilizables, incluso al abrir el teclado.
5. **Dado que** el cliente completa un pedido válido desde un dispositivo y navegador móviles acordados, **cuando** confirma el envío, **entonces** puede ver la confirmación de registro sin elementos ocultos o superpuestos.

**Conversación y dependencias**

Se integra con PB-01, PB-02, PB-03, PB-04 y PB-12. El equipo acordará los tamaños de pantalla, dispositivos y navegadores de prueba. S1-07 cubre el catálogo y el detalle. S3-08 cubre el carrito, el formulario y la confirmación desde el teléfono.

<a id="54-verificación-del-primer-incremento"></a>

### 5.4 Pruebas de aceptación del Sprint 1

La revisión del 06/10/2026 contempla las pruebas del catálogo, los tamaños y la navegación móvil. [Sprint Backlog 1](#451-sprint-1--semanas-1-y-2) · [DoD del equipo](#46-definition-of-done-dod) · [Tablero del Sprint 1](#73-tablero-de-trabajo-y-límites-wip)

| Historia | Qué se probará | Evidencia esperada |
|---|---|---|
| PB-01 · Catálogo | Cargar productos activos e inactivos y comprobar que el cliente ve los activos con su precio. Repetir con el catálogo vacío. | Datos de prueba, resultado de ambos casos y revisión del otro integrante. |
| PB-02 · Tamaños | Abrir el detalle, cambiar entre dos tamaños con precios distintos e intentar seleccionar uno no disponible. | Precio esperado y obtenido por opción y resultado de la prueba de indisponibilidad. |
| PB-14 · Uso móvil | Navegar y elegir un tamaño desde el teléfono en S1. En S3-08 probar además cantidades, formulario, teclado y confirmación. | Pantalla y navegador de prueba, resultados de S1-07 y S3-08. El cierre de la historia requiere ambas verificaciones. |

---

## Semana 6: Alcance, tiempo y costos

### 6.1 Matriz de estimación

Tomamos **PB-02, consultar y seleccionar un tamaño, como referencia de 3 puntos**. El cliente abre el detalle, compara opciones y ve el precio de su selección. PB-12 es menor, con 2 puntos, porque incorpora una elección informativa al pedido. PB-04 llega a 8 porque combina validaciones, persistencia, control de duplicados y recuperación ante un fallo de registro.

La escala propuesta para Planning Poker sigue la secuencia de Fibonacci: **1, 2, 3, 5, 8 y 13**. John y Ryan estimaron cada historia de forma independiente, revelaron sus cartas y discutieron las diferencias antes de registrar el valor acordado. Una estimación superior a 8 puntos dará lugar a revisar la división de la historia.

| ID | Historia | Prioridad | Puntos | Dependencias o condición de validación | Sprint de inicio | Sprint previsto de cierre |
|---|---|:---:|---:|---|:---:|:---:|
| PB-01 | Consultar el catálogo | P0 | 3 | Menú inicial, imágenes y precios del negocio. | 1 | 1 |
| PB-02 | Consultar y seleccionar tamaños | P0 | 3 | PB-01 y precios por tamaño. | 1 | 1 |
| PB-03 | Administrar el carrito | P0 | 5 | PB-01 y PB-02. Las promociones se integran con PB-10 en S4. | 3 | 3 |
| PB-04 | Registrar un pedido | P0 | 8 | PB-03 y reglas para validar contacto, total y envío duplicado. | 3 | 3 |
| PB-05 | Acceder al panel administrativo | P0 | 5 | Credenciales y permisos acordados con el dueño. | 2 | 2 |
| PB-06 | Gestionar productos y precios | P0 | 5 | PB-05. Los cambios válidos deben reflejarse en PB-01 y PB-02. | 2 | 2 |
| PB-07 | Consultar pedidos entrantes | P0 | 5 | PB-04 y PB-05. El detalle usa la opción guardada por PB-12. | 4 | 4 |
| PB-08 | Actualizar el estado del pedido | P0 | 3 | PB-04, PB-05 y PB-07. El dueño define las transiciones permitidas. | 4 | 4 |
| PB-09 | Consultar el historial de ventas | P1 | 5 | PB-04 y PB-05. Acordar qué estado de PB-08 cuenta como venta. | 5 | 5 |
| PB-10 | Gestionar promociones y descuentos | P1 | 5 | PB-05 y PB-06. Verificar el precio en catálogo, carrito y pedido. | 4 | 4 |
| PB-11 | Consultar la espera estimada | P1 | 5 | PB-04 y PB-08. Cocina y dueño validan la regla de cálculo. | 5 | 5 |
| PB-12 | Indicar el método de pago | P1 | 2 | PB-04 guarda la elección en S3. PB-07 permite comprobarla en el panel en S4. | 3 | 4 |
| PB-13 | Pausar la recepción de pedidos | P1 | 3 | PB-05. Se prueba el bloqueo en PB-04 y que PB-07 conserve los pedidos existentes. | 4 | 4 |
| PB-14 | Completar el flujo desde un teléfono | P0 | 5 | PB-01 y PB-02 en S1. En S3, probar carrito, formulario, selección de pago y confirmación con PB-03, PB-04 y la parte pública de PB-12. | 1 | 3 |
| **Total** | **14 historias** | | **62** | **42 puntos P0 y 20 puntos P1.** | | |

| Épica | Historias incluidas | Puntos |
|---|---|---:|
| Catálogo y experiencia móvil | PB-01, PB-02, PB-14 | 11 |
| Administración del menú y las ofertas | PB-05, PB-06, PB-10 | 15 |
| Compra y registro del pedido | PB-03, PB-04, PB-12 | 15 |
| Operación de pedidos | PB-07, PB-08, PB-13 | 11 |
| Ventas y tiempos de espera | PB-09, PB-11 | 10 |
| **Total del Product Backlog** | **Cada historia pertenece a una épica.** | **62** |

Las estimaciones suponen que el negocio puede facilitar el menú y aclarar las reglas de pedidos, estados y ventas. La disponibilidad de los dos estudiantes y las pruebas en distintos teléfonos pueden aumentar el trabajo. Si cambia un criterio, Ryan actualiza la historia y ambos revisan su estimación antes de modificar el plan.

### 6.2 Cronograma de las diez semanas

El plan de entregas (*Release Plan*) va del **23/09/2026 al 01/12/2026**. La clase 2 marca la primera semana de desarrollo. Cada Sprint comprende dos semanas de miércoles a martes. Las fechas de demostración son hitos previstos.

| Desarrollo | Clase | Fechas de 2026 | Sprint | Tareas del Sprint Backlog | Trabajo o hito previsto | Estado al cierre |
|:---:|:---:|---|:---:|---|---|---|
| 1 | 2 | 23/09–29/09 | 1 | S1-01 a S1-04 | Reunir el menú, preparar el entorno y listar los productos activos. | Completado |
| 2 | 3 | 30/09–06/10 | 1 | S1-05 a S1-08 | Probar tamaños y navegación móvil. **Demo 06/10** con catálogo, detalle y precios. | Completado |
| 3 | 4 | 07/10–13/10 | 2 | S2-01 a S2-04 | Definir permisos, proteger el panel y preparar los formularios del menú. | Completado |
| 4 | 5 | 14/10–20/10 | 2 | S2-05 a S2-08 | Persistir productos y precios y verificar su publicación. **Demo 20/10** con edición desde el panel. | Completado |
| 5 | 6 | 21/10–27/10 | 3 | S3-01 a S3-04 | Acordar datos de contacto y desarrollar carrito, cálculo de importes y formulario. | Completado |
| 6 | 7 | 28/10–03/11 | 3 | S3-05 a S3-09 | Guardar el pedido y el método de pago. **Demo 03/11** con pedido completo desde teléfono y prueba de envío duplicado. | Completado |
| 7 | 8 | 04/11–10/11 | 4 | S4-01 a S4-04 | Listar pedidos y su método de pago, acordar estados y diseñar promociones. | Completado |
| 8 | 9 | 11/11–17/11 | 4 | S4-05 a S4-09 | Integrar descuentos y pausa de pedidos. **Demo 17/11** con recepción, cambio de estado, promoción y cierre temporal. | Completado |
| 9 | 10 | 18/11–24/11 | 5 | S5-01 a S5-05 | Implementar el historial por fechas y validar la regla de espera con cocina y dueño. | Completado |
| 10 | 11 | 25/11–01/12 | 5 | S5-06 a S5-10 | Ejecutar pruebas integrales, revisar permisos y preparar el despliegue. **Demo final 01/12** con ventas y espera estimada. | Completado |

Ryan recoge las decisiones comerciales en cada revisión. John coordina la demostración y da seguimiento a los impedimentos. Los responsables de cada tarea se consultan en los [Sprint Backlogs](#45-sprint-backlogs-y-tareas) y las revisiones de riesgos tienen fechas propias en el [cronograma de riesgos](#85-cronograma-de-revisión-por-sprint).

### 6.3 Puntos, capacidad y costo por Sprint

Los **puntos asignados** corresponden al Sprint donde se selecciona cada historia por primera vez. Los **puntos de cierre previsto** corresponden al Sprint donde ya se podrán probar todos sus criterios. Una historia aporta su estimación completa una sola vez al cierre real, después de cumplir la DoD.

| Sprint y fechas de 2026 | Historias seleccionadas por primera vez | Tareas base | Puntos asignados | Historias que se prevé cerrar | Puntos de cierre previsto | Desembolso previsto (US$) |
|---|---|---:|---:|---|---:|---:|
| S1 · 23/09–06/10 | PB-01, PB-02, PB-14 | 8 | 11 | PB-01, PB-02 | 6 | 0 |
| S2 · 07/10–20/10 | PB-05, PB-06 | 8 | 10 | PB-05, PB-06 | 10 | 0 |
| S3 · 21/10–03/11 | PB-03, PB-04, PB-12 | 9 | 15 | PB-03, PB-04, PB-14 | 18 | 0 |
| S4 · 04/11–17/11 | PB-07, PB-08, PB-10, PB-13 | 9 | 16 | PB-07, PB-08, PB-10, PB-12, PB-13 | 18 | 0 |
| S5 · 18/11–01/12 | PB-09, PB-11 | 10 | 10 | PB-09, PB-11 | 10 | 16,18 |
| **Total** | **14 historias** | **44** | **62** | **14 historias** | **62** | **16,18** |

**Capacidad.** Para cubrir 62 puntos en cinco Sprints se necesita un promedio de **12,4 puntos terminados por Sprint**. Esta es la referencia inicial de planificación. La velocidad real se obtendrá al sumar las historias que cumplan la DoD en cada cierre. Los 18 puntos previstos tanto en S3 como en S4 incluyen trabajo empezado antes. John y Ryan revisarán su disponibilidad y las validaciones pendientes al planificar esos Sprints.

| Escenario hipotético | Velocidad supuesta | Cálculo redondeado hacia arriba | Duración por volumen |
|---|---:|---|---|
| Capacidad menor | 10 puntos/Sprint | 62 ÷ 10 → 7 Sprints | 14 semanas |
| Ritmo requerido | 12,4 puntos/Sprint | 62 ÷ 12,4 → 5 Sprints | 10 semanas |
| Capacidad mayor | 16 puntos/Sprint | 62 ÷ 16 → 4 Sprints | 8 semanas |

El rango de **4 a 7 Sprints** muestra cómo variaría el plazo según la capacidad. La propuesta mantiene las diez semanas del calendario y las dependencias entre entregas. Si el ritmo observado fuera de 10 puntos, al cabo de cinco Sprints quedarían 12 puntos. En ese caso, Ryan propondría reordenar historias P1 con el dueño y el equipo documentaría el cambio de alcance o fecha.

**Presupuesto de caja.** En S5 se presupuestan **US$16,18** para el primer año del dominio de Moya's Pizza en Namecheap: US$15,98 de registro de un dominio .com, según la tarifa de referencia registrada en el presupuesto del 11/11/2026, más US$0,20 de tarifa ICANN. La renovación anual posterior se estima en US$20,18 (US$19,98 más la tarifa ICANN). El desembolso corresponde al período en que se registre o renueve el dominio. Firebase, Cloudinary y Cloudflare se estiman en US$0 mientras el uso permanezca dentro de los planes gratuitos. El riesgo R-01 cubre sus cuotas y condiciones.

El presupuesto de caja contempla el dominio y los servicios tecnológicos. El costo del trabajo de John y Ryan se detalla en la [sección 6.5](#65-costo-del-equipo-de-desarrollo).

### 6.4 Seguimiento de puntos y gasto

El *burndown* del proyecto parte de **62 puntos pendientes**. Al cerrar cada Sprint, John registra los puntos de las historias que cumplieron la DoD y Ryan revisa si cambió el alcance. El saldo real se calcula como **saldo anterior + puntos añadidos − puntos retirados − puntos terminados**. La columna de gasto se completa con el comprobante y permite comparar el desembolso real acumulado con el previsto.

| Corte | Puntos pendientes previstos | Puntos terminados reales en el Sprint | Puntos pendientes reales | Gasto previsto acumulado (US$) | Gasto real acumulado (US$) |
|---|---:|---:|---:|---:|---:|
| Inicio · 23/09 | 62 | — | 62 (base inicial) | 0 | — |
| S1 · 06/10 | 56 | 6 | 56 | 0 | 0 |
| S2 · 20/10 | 46 | 10 | 46 | 0 | 0 |
| S3 · 03/11 | 28 | 18 | 28 | 0 | 0 |
| S4 · 17/11 | 10 | 18 | 10 | 0 | 0 |
| S5 · 01/12 | 0 | 10 | 0 | 16,18 | — |

```mermaid
xychart-beta
    title "Burndown previsto y registrado al cierre"
    x-axis ["Inicio", "S1", "S2", "S3", "S4", "S5"]
    y-axis "Puntos pendientes" 0 --> 62
    line [62, 56, 46, 28, 10, 0]
```

La curva prevista y la registrada coinciden en los cinco cierres; por eso se muestran en una sola línea.

**Velocidad final.** Los cinco Sprints cerraron 6, 10, 18, 18 y 10 puntos, respectivamente. El indicador de cumplimiento del cronograma basado en puntos (puntos terminados ÷ puntos de cierre previsto) fue 1,0 en cada corte. Este indicador de avance ágil no equivale al SPI monetario de valor ganado (EV/PV). La velocidad promedio final fue de **12,4 puntos por Sprint**, igual a la referencia de planificación.

Al cierre del 01/12/2026 se completaron **62 de 62 puntos (100 %), 14 de 14 historias y 44 de 44 tareas (100 %)**. El saldo final del Product Backlog correspondiente a este release es cero. No se incorporaron los puntos de CR-02 ni CR-03, por estar fuera del alcance del release.

El cierre del desarrollo no implica que el dominio comercial ya se haya adquirido. El gasto real del dominio se registra al realizar su compra para la publicación del sitio; el símbolo **—** indica que aún no se dispone del registro de ese desembolso.

### 6.5 Costo del equipo de desarrollo

Para dimensionar el costo económico de referencia del trabajo se asigna un **pago de referencia** a cada desarrollador. Es un valor ficticio con fines de planificación: el proyecto se desarrolla como trabajo académico y no genera pagos a los estudiantes.

#### 6.5.1 Bases de cálculo

| Elemento | Valor | Criterio |
|---|---|---|
| Tarifa por hora | ₡2 766,99 | Salario mínimo mensual de Bachiller Universitario 2026 (₡664 078,07, Decreto N.° 45303-MTSS), dividido entre 30 días y 8 horas. |
| Dedicación por desarrollador | 10 horas por semana · 20 horas por Sprint | Disponibilidad acordada por John y Ryan junto con sus demás cursos. |
| Capacidad del equipo | 40 horas por Sprint · 200 horas en el release | 2 desarrolladores × 20 horas × 5 Sprints. |
| Tarifa por rol | Igual para ambos | Los dos trabajan como Developers; los roles de Scrum Master y Product Owner forman parte de su dedicación. |
| Reserva de contingencia | 10 % del costo del equipo | Cubre retrabajo o tiempo adicional por riesgos conocidos, como R-05. |

#### 6.5.2 Pago por desarrollador y por Sprint

| Sprint | Fechas de 2026 | John · horas | John · pago | Ryan · horas | Ryan · pago | Total del Sprint |
|---|---|---:|---:|---:|---:|---:|
| Sprint 1 | 23/09–06/10 | 20 | ₡55 339,80 | 20 | ₡55 339,80 | ₡110 679,60 |
| Sprint 2 | 07/10–20/10 | 20 | ₡55 339,80 | 20 | ₡55 339,80 | ₡110 679,60 |
| Sprint 3 | 21/10–03/11 | 20 | ₡55 339,80 | 20 | ₡55 339,80 | ₡110 679,60 |
| Sprint 4 | 04/11–17/11 | 20 | ₡55 339,80 | 20 | ₡55 339,80 | ₡110 679,60 |
| Sprint 5 | 18/11–01/12 | 20 | ₡55 339,80 | 20 | ₡55 339,80 | ₡110 679,60 |
| **Total** | | **100** | **₡276 699,00** | **100** | **₡276 699,00** | **₡553 398,00** |

| Concepto | Monto |
|---|---:|
| Pago del equipo de desarrollo (200 horas) | ₡553 398,00 |
| Reserva de contingencia (10 %) | ₡55 339,80 |
| **Presupuesto de personal del release** | **₡608 737,80** |
| Dominio .com, primer año (presupuesto de caja de la sección 6.3) | US$16,18 |

#### 6.5.3 Costo por tarea

Las horas de cada tarea se distribuyen según su complejidad y su responsable; las tareas compartidas reparten las horas entre ambos. El costo de cada tarea equivale a sus horas multiplicadas por la tarifa por hora.

**Sprint 1 · 23/09–06/10/2026**

| Tarea | Historia | Actividad | Responsable | Horas John | Horas Ryan | Costo |
|---|---|---|---|---:|---:|---:|
| S1-01 | Transversal | Confirmar requisitos del catálogo y recopilar menú, tamaños y precios | Ryan | 0 | 4 | ₡11 067,96 |
| S1-02 | Transversal | Configurar repositorio, estructura del proyecto y entorno de desarrollo | John | 4 | 0 | ₡11 067,96 |
| S1-03 | PB-01 | Diseñar modelo de datos y carga inicial de productos | John | 5 | 0 | ₡13 834,95 |
| S1-04 | PB-01 | Implementar consulta y listado de productos activos | John | 6 | 0 | ₡16 601,94 |
| S1-05 | PB-02 | Construir vista de detalles, tamaños y precios | Ryan | 0 | 6 | ₡16 601,94 |
| S1-06 | PB-14 | Adaptar navegación y catálogo a pantallas móviles | Ryan | 0 | 5 | ₡13 834,95 |
| S1-07 | PB-01/02/14 | Probar catálogo, datos y visualización móvil; corregir defectos | Ambos | 3 | 3 | ₡16 601,94 |
| S1-08 | Transversal | Documentar el incremento y demostrarlo al dueño | Ambos | 2 | 2 | ₡11 067,96 |
| **Subtotal** | | | | **20** | **20** | **₡110 679,60** |

**Sprint 2 · 07/10–20/10/2026**

| Tarea | Historia | Actividad | Responsable | Horas John | Horas Ryan | Costo |
|---|---|---|---|---:|---:|---:|
| S2-01 | PB-05 | Definir permisos y flujo de acceso administrativo | Ryan | 0 | 4 | ₡11 067,96 |
| S2-02 | PB-05 | Implementar inicio y cierre de sesión | John | 6 | 0 | ₡16 601,94 |
| S2-03 | PB-05 | Proteger rutas y operaciones administrativas | John | 5 | 0 | ₡13 834,95 |
| S2-04 | PB-06 | Diseñar formularios de alta y edición de productos | Ryan | 0 | 6 | ₡16 601,94 |
| S2-05 | PB-06 | Implementar persistencia y validación de productos y precios | John | 5 | 0 | ₡13 834,95 |
| S2-06 | PB-06 | Reflejar cambios del panel en el catálogo público | Ryan | 0 | 6 | ₡16 601,94 |
| S2-07 | PB-05/06 | Probar permisos, formularios, errores y actualización de datos | Ambos | 2 | 2 | ₡11 067,96 |
| S2-08 | Transversal | Documentar y presentar el incremento para validación | Ambos | 2 | 2 | ₡11 067,96 |
| **Subtotal** | | | | **20** | **20** | **₡110 679,60** |

**Sprint 3 · 21/10–03/11/2026**

| Tarea | Historia | Actividad | Responsable | Horas John | Horas Ryan | Costo |
|---|---|---|---|---:|---:|---:|
| S3-01 | PB-03/04 | Definir datos y reglas del pedido con el dueño | Ryan | 0 | 3 | ₡8 300,97 |
| S3-02 | PB-03 | Implementar selección de productos y tamaños en el carrito | Ryan | 0 | 5 | ₡13 834,95 |
| S3-03 | PB-03 | Implementar cambio de cantidades, eliminación y cálculo del total | John | 5 | 0 | ₡13 834,95 |
| S3-04 | PB-04 | Diseñar formulario de contacto y validaciones | Ryan | 0 | 5 | ₡13 834,95 |
| S3-05 | PB-04 | Crear estructura de pedidos y persistencia de sus detalles | John | 6 | 0 | ₡16 601,94 |
| S3-06 | PB-12 | Guardar el método de pago elegido y mostrarlo en la confirmación del pedido | Ryan | 0 | 3 | ₡8 300,97 |
| S3-07 | PB-04 | Implementar confirmación y prevención de envíos duplicados | John | 5 | 0 | ₡13 834,95 |
| S3-08 | PB-03/04/12/14 | Probar totales, validaciones, envío duplicado y compra completa desde el teléfono | Ambos | 2 | 2 | ₡11 067,96 |
| S3-09 | Transversal | Documentar y demostrar el flujo completo de compra | Ambos | 2 | 2 | ₡11 067,96 |
| **Subtotal** | | | | **20** | **20** | **₡110 679,60** |

**Sprint 4 · 04/11–17/11/2026**

| Tarea | Historia | Actividad | Responsable | Horas John | Horas Ryan | Costo |
|---|---|---|---|---:|---:|---:|
| S4-01 | PB-07/12 | Construir el listado de pedidos con actualización automática, mostrar el método de pago en el detalle e incorporar la opción informativa SINPE Móvil (CR-01) | John | 6 | 0 | ₡16 601,94 |
| S4-02 | PB-08 | Acordar estados y transiciones válidas con el dueño | Ryan | 0 | 3 | ₡8 300,97 |
| S4-03 | PB-08 | Implementar actualización y persistencia de estados | John | 4 | 0 | ₡11 067,96 |
| S4-04 | PB-10 | Diseñar gestión de promociones y descuentos | Ryan | 0 | 5 | ₡13 834,95 |
| S4-05 | PB-10 | Implementar activación, vigencia y aplicación de promociones | John | 4 | 0 | ₡11 067,96 |
| S4-06 | PB-13 | Implementar estado abierto/cerrado del negocio | John | 2 | 0 | ₡5 533,98 |
| S4-07 | PB-13 | Informar cierre al cliente y bloquear pedidos nuevos | Ryan | 0 | 6 | ₡16 601,94 |
| S4-08 | PB-07/08/10/12/13 | Probar recepción del pedido, método de pago (incluido SINPE Móvil), estados, permisos, descuentos y bloqueo de pedidos | Ambos | 2 | 3 | ₡13 834,95 |
| S4-09 | Transversal | Documentar y demostrar la operación del panel | Ambos | 2 | 3 | ₡13 834,95 |
| **Subtotal** | | | | **20** | **20** | **₡110 679,60** |

**Sprint 5 · 18/11–01/12/2026**

| Tarea | Historia | Actividad | Responsable | Horas John | Horas Ryan | Costo |
|---|---|---|---|---:|---:|---:|
| S5-01 | PB-09 | Definir con el dueño qué pedidos cuentan como venta y cómo calcular totales | Ryan | 0 | 3 | ₡8 300,97 |
| S5-02 | PB-09 | Implementar consultas de historial y filtro por fechas | John | 5 | 0 | ₡13 834,95 |
| S5-03 | PB-09 | Construir interfaz del historial y totales de ventas | Ryan | 0 | 6 | ₡16 601,94 |
| S5-04 | PB-11 | Acordar reglas de estimación según carga de cocina | Ryan | 0 | 3 | ₡8 300,97 |
| S5-05 | PB-11 | Implementar cálculo y presentación de espera estimada | John | 5 | 0 | ₡13 834,95 |
| S5-06 | Transversal | Ejecutar pruebas integrales de catálogo, carrito, pedidos y panel, incluido el historial de ventas y la espera estimada | Ambos | 2 | 3 | ₡13 834,95 |
| S5-07 | Transversal | Revisar controles de acceso, manejo de datos y límites de servicios gratuitos | John | 2 | 0 | ₡5 533,98 |
| S5-08 | Transversal | Corregir defectos detectados y verificar regresiones | Ambos | 2 | 3 | ₡13 834,95 |
| S5-09 | Transversal | Preparar despliegue, configuración y documentación de uso, y verificar el costo y la vigencia del dominio | John | 3 | 0 | ₡8 300,97 |
| S5-10 | Transversal | Presentar demostración final y registrar observaciones del dueño | Ambos | 1 | 2 | ₡8 300,97 |
| **Subtotal** | | | | **20** | **20** | **₡110 679,60** |

#### 6.5.4 Seguimiento del costo de personal

| Corte | Costo de referencia previsto acumulado | Costo de referencia según horas registradas |
|---|---:|---:|
| S1 · 06/10 | ₡110 679,60 | ₡110 679,60 |
| S2 · 20/10 | ₡221 359,20 | ₡221 359,20 |
| S3 · 03/11 | ₡332 038,80 | ₡332 038,80 |
| S4 · 17/11 | ₡442 718,40 | ₡442 718,40 |
| S5 · 01/12 | ₡553 398,00 | ₡553 398,00 |

El costo de referencia ejecutado se calcula con las horas dedicadas por cada desarrollador. En los cinco Sprints, las horas registradas coincidieron con las 20 previstas por integrante, por lo que no fue necesario utilizar la reserva de ₡55 339,80. Estos importes son de referencia y no constituyen pagos a los estudiantes. El dominio se presupuesta en dólares y no se suma a los montos en colones.

---

## Semana 7: Calidad, equipo y comunicaciones

### 7.1 Plan de comunicaciones

Ryan coordina las consultas de negocio y John facilita el seguimiento técnico. Los canales y frecuencias propuestos cubren los cinco Sprints. [Registro de interesados](#21-identificación-y-registro-de-interesados)

| Destinatario | Poder / interés (1–5) | Información que necesita | Momento o frecuencia | Canal y constancia | Responsable de comunicar |
|---|:---:|---|---|---|---|
| Dueño de Moya’s Pizza | 5 / 5 | Decisiones sobre menú, pedidos, ventas y cambios que afecten costo o fecha. | Consulta breve semanal y Sprint Review al cierre de cada Sprint. | WhatsApp para coordinar, demostración presencial o por videollamada y resumen del acuerdo en el expediente. | Ryan |
| Clientes | 3 / 5 | Qué flujo pueden probar y cómo comunicar un problema de uso. | Pruebas breves de catálogo móvil en S1 y de compra en S3. Seguimiento al probar la espera en S5. | Prueba guiada y notas de usabilidad asociadas al ID de historia. | Ryan |
| Personal de cocina | 3 / 5 | Datos que debe mostrar un pedido, estados útiles y reglas para estimar la espera. | Consulta antes de S4 y validación de estados en S4 y de tiempos en S5. | Entrevista breve o demostración y registro de la regla acordada. | Ryan |
| Equipo de desarrollo | 4 / 5 | Objetivo actual, tarea en curso, impedimentos, revisión y capacidad. | Planning al inicio, Daily de hasta 15 minutos cada día de trabajo y retrospectiva al cierre. | Tablero para las tareas, conversación directa para bloqueos y repositorio para acuerdos y revisiones. | Ambos. John facilita el seguimiento. |
| Administrador del sistema | 4 / 5 | Acceso, edición de productos, atención de pedidos y uso del historial. | Demostraciones de S2, S4 y S5 y ante cambios de permisos. | Demostración del panel y guía breve o incidencia del repositorio. | Ryan, con apoyo técnico de John |
| Proveedores tecnológicos | 4 / 3 | Incidencias de disponibilidad, cuotas o configuración que requieran soporte. | Revisión de condiciones en la planificación y consulta si se dispara R-01 o R-02. | Consola, página de estado o soporte oficial. John guarda la referencia de la incidencia. | John |
| Docentes del curso | 4 / 4 | Entregable semanal, relación con la materia, evidencia disponible y dudas que requieran criterio académico. | Según el calendario de clases y cada entrega solicitada. | Campus UTN o clase, con referencia a la sección y al commit del expediente cuando exista. | John y Ryan |
| Proveedores de ingredientes | 2 / 2 | Una consulta sobre disponibilidad cuando un cambio de insumos afecte el menú publicado. | Por excepción, a través del negocio. | El dueño usa su canal habitual. Ryan registra el efecto sobre el catálogo si procede. | Ryan coordina con el dueño |
| Personal de entrega | 2 / 4 | Datos del pedido y método de pago que necesita consultar al entregar. | Consulta en S3 sobre datos requeridos y en S4 sobre el detalle administrativo. | Consulta breve con el negocio y observaciones en PB-04, PB-07 o PB-12. | Ryan |

### 7.2 Revisiones por Sprint y escalamiento

En la Sprint Review, John prepara la demostración y Ryan registra las decisiones junto al ID de la historia.

| Review prevista | A quién se consulta | Qué se muestra o pregunta | Evidencia que debe quedar |
|---|---|---|---|
| S1 · 06/10 | Dueño y clientes que prueben el catálogo | ¿Se distinguen las opciones de tamaño y su precio desde el teléfono? | Productos revisados, pantallas probadas y ajustes a PB-01, PB-02 o PB-14. |
| S2 · 20/10 | Dueño y administrador | ¿Puede actualizar un precio, comprobarlo en el catálogo y cerrar la sesión? | Prueba de acceso y actualización, con sus resultados para PB-05 y PB-06. |
| S3 · 03/11 | Dueño y clientes de prueba | ¿Se puede enviar un pedido desde un teléfono, ver el total y confirmar el método de pago? | Pedido de prueba, resultado en móvil y seguimiento de la verificación administrativa de PB-12. |
| S4 · 17/11 | Dueño, administrador y cocina | ¿Ven el método elegido, cambian estados y pueden aplicar una oferta o pausar la recepción? | Pruebas del panel, regla de descuentos y observaciones sobre PB-07, PB-08, PB-10, PB-12 y PB-13. |
| S5 · 01/12 | Dueño, cocina y administrador | ¿El reporte suma las ventas correctas por fecha y la espera sigue las reglas de cocina? | Casos esperados frente a obtenidos, resultados de regresión, guía de uso y observaciones de entrega. |

**Acuerdos de coordinación propuestos**

1. Quien detecte un bloqueo marca la tarea, anota qué decisión necesita y avisa a la otra persona ese día de trabajo. Las consultas ordinarias del equipo se revisan a más tardar el siguiente día de trabajo.
2. John da seguimiento a los impedimentos técnicos. Si siguen abiertos al siguiente Daily, ambos acuerdan trabajar juntos, cambiar el orden de las tareas o pedir apoyo y registran quién continúa.
3. Una duda sobre precios, estados, descuentos o ventas pasa a Ryan, que la consulta con el dueño. Si puede afectar la fecha, el presupuesto o el Sprint Goal, Ryan avisa al dueño al identificar el impacto. Una consulta sin respuesta queda abierta y el equipo continúa con tareas independientes.
4. El chat sirve para avisar y coordinar. El acuerdo que modifique alcance, costo o fecha queda en la [bitácora](#bitácora-de-cambios) con la historia afectada, la decisión, la fecha y su evidencia. Las observaciones académicas se registran con el entregable correspondiente.

### 7.3 Tablero de trabajo y límites WIP

**Tablero del proyecto en Trello:** [Moya's Pizza – Tablero Scrum (ISW-912)](https://trello.com/b/9Jm95Axy/moyas-pizza-tablero-scrum-isw-912)

El tablero tiene las cuatro columnas de la tabla siguiente, con su límite WIP indicado en el nombre de cada lista. Cada tarjeta indica la tarea, la historia relacionada, su responsable y, en la descripción, el Sprint al que pertenece. La regla para mover una tarjeta a «Terminada» está en la descripción del tablero.

**Carga inicial planificada del Sprint 1 (23/09/2026).** La tabla representa la distribución inicial de trabajo, incorporada al registro del tablero; la creación de Trello se documenta el 11/11/2026 en B-09. Cada tarjeta corresponde a una tarea y se agrupa por historia. El límite de trabajo en progreso (WIP) se aplica a las tareas. [Sprint Backlog 1](#451-sprint-1--semanas-1-y-2)

| Historia o grupo | Pendiente | En proceso · máx. 2 | En revisión · máx. 1 | Terminada |
|---|---|---|---|---|
| PB-01 · Catálogo | S1-03 Modelo y datos · John<br>S1-04 Listado · John | — | — | — |
| PB-02 · Tamaños y precios | S1-05 Detalle y selección · Ryan | — | — | — |
| PB-14 · Uso móvil | S1-06 Navegación y catálogo móvil · Ryan | — | — | — |
| PB-01, PB-02 y PB-14 · Pruebas | S1-07 Pruebas de catálogo y móvil · Ambos | — | — | — |
| Preparación y revisión del incremento | S1-01 Menú y requisitos · Ryan<br>S1-02 Entorno · John<br>S1-08 Documentación y demo · Ambos | — | — | — |

| Columna | Regla de movimiento |
|---|---|
| Pendiente | Incluye las tareas seleccionadas. El límite es el contenido acordado del Sprint Backlog. |
| En proceso | Máximo dos tareas en total. Cada desarrollador puede concentrarse en una. Si trabajan en pareja sobre una tarea, esta ocupa un espacio. |
| En revisión | Máximo una tarea a la vez. El otro integrante revisa los cambios y los resultados. Si la columna está llena, el equipo ayuda a revisar antes de iniciar otra tarea. |
| Terminada | Una tarea pasa con su resultado verificado y su evidencia registrada. Una historia se cierra únicamente cuando se cumplen todos sus criterios de aceptación y la DoD. La columna acumula los cierres del Sprint. |

La prueba móvil de PB-14 comienza con el catálogo en S1-07 y concluye con el registro del pedido en S3-08.

**Estado final del Sprint 5 al 01/12/2026 (44 tareas completadas en el release).**

| Historia o grupo | Pendiente | En proceso · máx. 2 | En revisión · máx. 1 | Terminada |
|---|---|---|---|---|
| PB-09 · Historial de ventas | — | — | — | S5-01 Regla de venta · Ryan<br>S5-02 Consultas y filtro por fechas · John<br>S5-03 Interfaz y totales · Ryan |
| PB-11 · Espera estimada | — | — | — | S5-04 Reglas de estimación · Ryan<br>S5-05 Cálculo y presentación · John |
| Pruebas, despliegue y cierre | — | — | — | S5-06 Pruebas integrales · Ambos<br>S5-07 Accesos, datos y límites de servicios · John<br>S5-08 Corrección de defectos y regresiones · Ambos<br>S5-09 Despliegue y documentación de uso · John<br>S5-10 Demostración final · Ambos |

### 7.4 Estrategia de calidad y validación

La calidad del incremento se asegura durante el desarrollo (QA) y se controla mediante pruebas y revisiones (QC). Los Developers verifican los criterios de aceptación y la [DoD](#46-definition-of-done-dod); Ryan recoge la validación del negocio y John facilita la corrección de impedimentos. Las pruebas de una historia no sustituyen la comprobación de su integración con las demás funcionalidades.

#### 7.4.1 Criterios de calidad y controles

| Criterio | Aseguramiento (QA) | Control (QC) | Condición de aceptación |
|---|---|---|---|
| Exactitud de productos, tamaños y precios | Definir reglas del menú y revisar cambios entre integrantes. | Comparar datos del catálogo, detalle, carrito y pedido persistido. | Los importes coinciden con las reglas vigentes y los pedidos históricos conservan sus importes. |
| Integridad del pedido | Validar entradas y manejar errores de persistencia. | Probar registros válidos, datos inválidos, envíos duplicados y fallos de conexión. | No se registra un pedido inválido ni se muestra confirmación de una operación fallida. |
| Seguridad y privacidad | Restringir rutas, operaciones y datos de contacto; evitar secretos en el repositorio. | Probar acceso con y sin permisos y revisar las reglas de Firestore y las operaciones del servidor. | Las operaciones administrativas y los datos protegidos no son accesibles a usuarios no autorizados. |
| Usabilidad móvil | Revisar el diseño adaptable desde el primer incremento. | Probar catálogo, carrito y formularios en dispositivos y navegadores acordados. | Flujo completo utilizable, sin elementos críticos ocultos ni desplazamiento horizontal. |
| Operación del negocio | Acordar estados, promociones, cierre, ventas y cálculo de espera con dueño y cocina. | Verificar transiciones, descuentos, bloqueo, filtros y cálculos con casos esperados. | Los resultados coinciden con las reglas de negocio y las condiciones de aceptación. |
| Continuidad y mantenibilidad | Revisar cuotas, documentar configuración y conservar una versión recuperable. | Probar errores de servicios externos, revisar despliegue y ejecutar regresión. | Los fallos se informan correctamente; no hay defectos críticos conocidos antes de entregar. |

**Validación.** Los criterios de aceptación de las 14 historias (Semana 5) se verifican en S1-07, S2-07, S3-08, S4-08 y S5-06 a S5-08, según corresponda. Las acciones GR-03, GR-05, GR-06, GR-09 y GR-11 complementan las pruebas de permisos, cálculos, desconexión, compatibilidad y privacidad. Ambos integrantes revisan los resultados contra la DoD. Los defectos críticos bloquean el cierre de la funcionalidad afectada; las correcciones y pruebas de regresión se registran en las tareas correspondientes. Al cierre del release, las 14 historias y las tareas de verificación se registran como completadas.

---

## Semana 8: Administración de riesgos y adquisiciones

### 8.1 Objetivo y criterios de evaluación

El registro cubre amenazas y oportunidades del catálogo, el flujo de pedidos, el panel administrativo y los servicios de Firebase, Cloudinary y Cloudflare que utiliza la aplicación Nuxt 4.

La probabilidad (P) y el impacto (I) se estiman en una escala de 1 a 3. La **prioridad = P × I**. Se considera baja entre 1 y 2, media entre 3 y 4, y alta entre 6 y 9. En una oportunidad, el impacto representa el beneficio potencial.

El responsable de cada riesgo coordina la respuesta y el seguimiento en el Sprint asignado.

### 8.2 Matriz y registro de riesgos

| ID | Descripción condicional del riesgo | Categoría | Tipo | P | I | P × I | Prioridad | Dueño |
|---|---|---|---|:---:|:---:|:---:|---|---|
| **R-01** | Si se alcanzan cuotas o cambian las condiciones de los planes gratuitos de Firebase, Cloudinary o Cloudflare, entonces algunas operaciones del sistema podrían quedar limitadas. | Terceros | Amenaza | 2 | 3 | **6** | Alta | John |
| **R-02** | Si un proveedor externo presenta una interrupción, entonces el catálogo, las imágenes o el registro de pedidos podrían quedar temporalmente indisponibles. | Terceros | Amenaza | 2 | 3 | **6** | Alta | John |
| **R-03** | Si el dueño no dispone de tiempo para validar cambios, entonces podrían retrasarse decisiones y ajustes del sistema. | Negocio | Amenaza | 2 | 2 | **4** | Media | Ryan |
| **R-04** | Si surgen requerimientos nuevos durante la ejecución, entonces podrían producirse retrabajos o desajustes en la planificación. | Alcance | Amenaza | 2 | 2 | **4** | Media | Ryan |
| **R-05** | Si el tiempo disponible de John y Ryan resulta insuficiente, entonces podrían retrasarse actividades, pruebas y entregables dentro del plazo académico. | Equipo | Amenaza | 3 | 3 | **9** | Alta | John |
| **R-06** | Si existen configuraciones incorrectas de autenticación o permisos, entonces personas no autorizadas podrían acceder a funciones administrativas o datos protegidos. | Técnico | Amenaza | 2 | 3 | **6** | Alta | John |
| **R-07** | Si un error de cálculo no detectado afecta precios, tamaños, cantidades o descuentos, entonces podrían registrarse pedidos con importes incorrectos. | Técnico | Amenaza | 2 | 3 | **6** | Alta | Ryan |
| **R-08** | Si una combinación de navegador o dispositivo no contemplada presenta incompatibilidades, entonces algunas funciones podrían fallar para ciertos clientes. | Técnico | Amenaza | 2 | 2 | **4** | Media | Ryan |
| **R-09** | Si la validación con el dueño permite identificar mejoras útiles, entonces podría aumentar la adecuación del sistema a la operación del negocio. | Negocio | Oportunidad | 2 | 2 | **4** | Media | Ryan |
| **R-10** | Si los componentes existentes resultan reutilizables para nuevas necesidades, entonces podrían reducirse los tiempos de implementación y mantenimiento. | Técnico | Oportunidad | 3 | 2 | **6** | Alta | John |
| **R-11** | Si los datos de contacto de los clientes se recopilan en exceso o quedan expuestos, entonces podría afectarse su privacidad y la confianza en el negocio. | Negocio | Amenaza | 1 | 3 | **3** | Media | John |

**R-05 tiene la prioridad más alta (9)** por la disponibilidad limitada del equipo de dos personas. R-01, R-02, R-06 y R-07 requieren atención por su efecto sobre la disponibilidad, los permisos y los importes de los pedidos. R-10 también tiene prioridad alta (6) por el ahorro que podría aportar la reutilización de componentes. R-11 queda en prioridad media por su baja probabilidad, aunque su impacto sería alto; por eso tiene una acción de mitigación en el Sprint 5.

### 8.3 Mapa de calor

Cada celda indica el valor de P × I y los riesgos correspondientes. **A** identifica una amenaza y **O** una oportunidad.

| Probabilidad ↓ / Impacto → | **1 — Bajo** | **2 — Medio** | **3 — Alto** |
|---|---|---|---|
| **3 — Alta** | 🟡 3 · Sin riesgos | 🔴 **6 · R-10 (O)** | 🔴 **9 · R-05 (A)** |
| **2 — Media** | 🟢 2 · Sin riesgos | 🟡 **4 · R-03, R-04, R-08 (A); R-09 (O)** | 🔴 **6 · R-01, R-02, R-06, R-07 (A)** |
| **1 — Baja** | 🟢 1 · Sin riesgos | 🟢 2 · Sin riesgos | 🟡 **3 · R-11 (A)** |

🟢 **Baja** (1–2) · 🟡 **Media** (3–4) · 🔴 **Alta** (6–9).

### 8.4 Plan de respuesta y mitigación

| ID | Estrategia | Acciones concretas | Disparador | Contingencia | Respaldo (fallback) | Riesgo residual |
|---|---|---|---|---|---|---|
| R-01 | **Mitigar** | Revisar cuotas de uso y verificar que los errores de los servicios se manejen sin confirmar operaciones fallidas. | Alertas de consumo, cuotas cercanas al límite o errores por exceso de uso. | Identificar el servicio afectado, informar de la operación no completada y reducir consumos evitables. | Evaluar un proveedor alternativo o un cambio de plan sujeto a presupuesto y aprobación. | Las cuotas y condiciones pueden cambiar y aún interrumpir operaciones. |
| R-02 | **Mitigar** | Revisar respuestas ante errores de conexión y evitar confirmaciones falsas de pedidos. | Fallos de conexión, tiempos de espera o reportes de indisponibilidad. | Identificar el servicio afectado, comunicar la interrupción y evitar nuevas operaciones no confirmables. | Suspender temporalmente la función afectada hasta restablecerla o habilitar una alternativa verificada. | No es posible controlar la disponibilidad de terceros. |
| R-03 | **Mitigar** | Coordinar con anticipación demostraciones y consultas concretas con el dueño. | Cancelación o falta de respuesta a una validación acordada. | Reprogramar la revisión y continuar con tareas independientes de su aprobación. | Consolidar dudas y solicitar una validación breve priorizada antes de tomar decisiones irreversibles. | La disponibilidad del dueño puede seguir siendo limitada. |
| R-04 | **Mitigar** | Registrar solicitudes en el Product Backlog y analizar prioridad, esfuerzo e impacto antes de aceptarlas. | Solicitud nueva que modifica el alcance planificado. | Evaluar el cambio y reorganizar el backlog de acuerdo con la capacidad del equipo. | Posponer mejoras secundarias para otra iteración sin comprometer la Definition of Done. | Pueden surgir nuevas necesidades durante o después del Sprint. |
| R-05 | **Mitigar** | Planificar según capacidad real, distribuir responsabilidades y revisar tareas bloqueadas. | Acumulación de pendientes, impedimentos o desvíos respecto al Sprint. | Redistribuir trabajo y priorizar entregables y pruebas críticas. | Reprogramar mejoras no esenciales conservando criterios de aceptación y DoD. | Imprevistos académicos o personales pueden reducir el tiempo disponible. |
| R-06 | **Mitigar** | Revisar Firebase Authentication, reglas de Firestore y restricciones de las funciones administrativas. | Acceso inesperado, permiso excesivo o resultado fallido de una prueba de autorización. | Restringir el acceso afectado, corregir permisos y verificar nuevamente. | Deshabilitar temporalmente la función comprometida hasta asegurarla. | Pueden permanecer vulnerabilidades no detectadas. |
| R-07 | **Mitigar** | Probar combinaciones de tamaños, cantidades, descuentos y totales esperados. | Diferencia entre el importe esperado y el calculado. | Corregir la lógica y repetir las pruebas antes de liberar cambios. | Revertir a una versión anterior verificada, si está disponible. | Pueden existir combinaciones de cálculo no cubiertas. |
| R-08 | **Mitigar** | Probar navegación, carrito y registro de pedidos en pantallas y navegadores distintos. | Error reproducible en un dispositivo o navegador específico. | Corregir el problema y volver a probar el flujo afectado. | Priorizar una solución compatible con los dispositivos acordados y documentar limitaciones temporales. | No se pueden probar todas las combinaciones existentes. |
| R-09 | **Mejorar** | Mostrar el sistema al dueño, recopilar observaciones y valorar beneficios concretos. | Se identifica una mejora viable durante una validación. | Registrar la oportunidad y priorizarla si aporta valor y cabe en el Sprint. | Conservarla en el Product Backlog para una iteración posterior si no hay capacidad. | La retroalimentación puede no generar mejoras aplicables. |
| R-10 | **Mejorar** | Revisar componentes existentes antes de crear otros y comprobar su compatibilidad. | Nueva necesidad que parece resolverse mediante reutilización. | Reutilizar el componente si reduce esfuerzo sin afectar calidad. | Desarrollar una solución específica si adaptar el componente resulta más costoso. | La reutilización puede no producir el ahorro esperado. |
| R-11 | **Mitigar** | Solicitar solo los datos necesarios para el pedido y restringir su consulta al panel administrativo protegido. | Un dato de contacto visible sin sesión administrativa o una solicitud de datos no necesaria. | Retirar el dato expuesto, corregir la regla de acceso y verificar nuevamente. | Deshabilitar temporalmente la consulta afectada hasta asegurarla. | Pueden existir exposiciones no detectadas. |

### 8.5 Cronograma de revisión por Sprint

El registro de riesgos se elaboró en la Semana 8 del curso. Las revisiones se programaron a partir del Sprint 4 y coinciden con sus eventos; las fechas de la tabla son previstas y no sustituyen el registro de los resultados de revisión. El responsable también revisará la exposición en la planificación y la retrospectiva cuando cambien las condiciones.

| Fecha prevista de revisión | Sprint | Evento | Riesgos | Responsable | Objetivo de revisión |
|---|---|---|---|---|---|
| **11/11/2026** | Sprint 4 | Daily Scrum de inicio de la semana 8 | R-05, R-03, R-04 | John (R-05); Ryan (R-03, R-04) | Capacidad para cerrar los 18 puntos del Sprint 4, disponibilidad del dueño y solicitudes nuevas. |
| **17/11/2026** | Sprint 4 | Sprint Review y Retrospective | R-06, R-07, R-10 | John (R-06, R-10); Ryan (R-07) | Permisos del panel, exactitud de totales con descuentos y reutilización de componentes. |
| **18/11/2026** | Sprint 5 | Sprint Planning | R-01, R-02, R-05 | John | Cuotas y fallos de proveedores antes del despliegue; capacidad para los 10 puntos del Sprint 5. |
| **25/11/2026** | Sprint 5 | Daily Scrum de inicio de la semana 10 | R-08, R-11, R-09 | Ryan (R-08, R-09); John (R-11) | Compatibilidad en dispositivos, tratamiento de datos de contacto y oportunidades de mejora. |
| **01/12/2026** | Sprint 5 | Sprint Review final | Todos | John y Ryan | Riesgo residual de cada riesgo y riesgos que permanecen después de la entrega. |

[Cronograma de entregas de las diez semanas](#62-cronograma-de-las-diez-semanas)

### 8.6 Acciones vinculadas al Sprint Backlog

Las once acciones de gestión de riesgos se integran como actividades de las tareas indicadas del [Sprint Backlog](#45-sprint-backlogs-y-tareas). El responsable de cada acción registrará su resultado y la evidencia obtenida. Los puntos corresponden a las historias de usuario; las acciones GR no agregan puntos, horas ni tareas base a las 44 ya estimadas.

| Acción GR | Sprint | Tarea base | Riesgo | Acción verificable | Responsable | Evidencia esperada | Estado al cierre |
|---|---|---|---|---|---|---|---|
| GR-01 | 4 | S4-09 | R-05 | Revisar la carga restante del Sprint 4 y preparar la propuesta de alcance para el Sprint 5. | John | Puntos pendientes y distribución de tareas. | Tarea base completada |
| GR-02 | 4 | S4-04 / S4-05 | R-10 | Evaluar y reutilizar, cuando sea viable, los formularios y validaciones de productos de PB-06 en la gestión de promociones. | John, con Ryan (diseño) | Componentes reutilizados y ajustes necesarios. | Tarea base completada |
| GR-03 | 4 | S4-08 | R-06 | Comprobar que las operaciones de pedidos, estados, promociones y cierre requieren sesión administrativa. | John | Registro de pruebas de autorización. | Tarea base completada |
| GR-04 | 5 | S5-07 | R-01 | Verificar cuotas y respuesta a errores por límites de servicio. | John | Lista de cuotas revisadas y casos de error. | Tarea base completada |
| GR-05 | 4 | S4-08 | R-07 | Repetir los casos de precios, cantidades y totales con los descuentos de PB-10. | Ryan | Casos, resultados y correcciones, si aplican. | Tarea base completada |
| GR-06 | 4 | S4-01 / S4-08 | R-02 | Verificar el aviso de desconexión y la sincronización del listado de pedidos sin duplicados. | John | Registro de escenarios de error y resultados. | Tarea base completada |
| GR-07 | 4 | S4-09 | R-03 | Coordinar la revisión de funcionalidades con el dueño. | Ryan | Observaciones o registro de reprogramación. | Tarea base completada |
| GR-08 | 4 | S4-09 | R-04 | Evaluar solicitudes y cambios contra el alcance acordado. | Ryan | Decisiones y prioridades en Product Backlog. | Tarea base completada |
| GR-09 | 5 | S5-06 | R-08 | Ejecutar pruebas en dispositivos y navegadores seleccionados. | Ryan | Matriz de compatibilidad y resultados. | Tarea base completada |
| GR-10 | 5 | S5-10 | R-09 | Registrar oportunidades de mejora tras la validación. | Ryan | Mejoras evaluadas y decisión de priorización. | Tarea base completada |
| GR-11 | 5 | S5-07 | R-11 | Revisar qué datos de contacto se solicitan y comprobar que solo se consultan desde el panel protegido. | John | Lista de campos revisados y resultado de la prueba de acceso. | Tarea base completada |

### 8.7 Adquisiciones y dependencias de terceros

El equipo desarrollará el catálogo, el carrito, el registro de pedidos y el panel administrativo. La base de datos, la autenticación, las imágenes y el alojamiento utilizarán servicios externos sujetos a las condiciones de cada proveedor. El proyecto contempla el registro del dominio en Namecheap.

| Proveedor | Servicio adquirido o integrado | Modalidad / tipo de relación | Riesgos relacionados | Seguimiento y plan de salida |
|---|---|---|---|---|
| **Firebase (Google)** | Firestore y Firebase Authentication. | Plan gratuito Spark, sujeto a límites y términos del proveedor. | R-01, R-02, R-06, R-11 | Revisar cuotas, permisos y continuidad; conservar procedimientos de respaldo/exportación y evaluar una alternativa de datos/autenticación si deja de ser viable. Una migración exigiría cambios técnicos. |
| **Cloudinary** | Almacenamiento y entrega de imágenes. | Servicio en plan gratuito, sujeto a cuotas y términos. | R-01, R-02 | Vigilar consumo y errores; mantener copia de las imágenes originales y evaluar otro servicio de almacenamiento si es necesario. |
| **Cloudflare Pages** | Publicación y alojamiento de la aplicación Nuxt. | Servicio en plan gratuito, sujeto a condiciones de uso. | R-01, R-02 | Conservar el código y configuración reproducible; evaluar otro alojamiento compatible con Nuxt y sus funciones de servidor si fuera necesario. |
| **Namecheap** | Registro y renovación del dominio. | Servicio de registro con renovación periódica de pago; costo sujeto a la tarifa vigente. | Dependencia externa y continuidad del dominio | Controlar la fecha de vencimiento; renovar oportunamente o evaluar transferencia a otro registrador conforme a sus condiciones. |

**Criterios de selección y control.** Compatibilidad con Nuxt, costo previsto, facilidad de integración, seguridad, cuotas de uso, documentación y alternativas de migración.

**Modalidad contractual y cierre.** Los tres servicios gratuitos se integran bajo las condiciones de servicio de sus proveedores, sin asumir un SLA negociado ni una garantía de disponibilidad no documentada. El dominio se presupuesta como registro anual a tarifa publicada, sujeto a la renovación; no se ha previsto contratación externa a precio fijo, costo reembolsable o tiempo y materiales para desarrollar la aplicación. John revisa las cuentas, cuotas, accesos y vencimiento en S5-07 y S5-09. Antes de la transición se conserva la configuración necesaria, se verifica el responsable de cada cuenta y se comunica al dueño cualquier costo o limitación pendiente.

### 8.8 Seguimiento e historial de cambios

- En la planificación y en la retrospectiva, los responsables revisarán la probabilidad, el impacto y las respuestas de los riesgos que hayan cambiado. Si el evento ocurre, se registrará como incidencia.
- El responsable de la acción GR registrará su resultado en la tarea del Sprint correspondiente.
- Ryan registrará las decisiones que cambien el alcance o la prioridad en el Product Backlog y en la [bitácora de cambios](#bitácora-de-cambios). John dará seguimiento a las tareas afectadas.

**Seguimiento al cierre del Sprint 5 (01/12/2026).** Las once acciones GR quedan comprendidas en las tareas base completadas. El cierre de las acciones no elimina los riesgos residuales de operación ni acredita por sí solo mediciones específicas de cada control.

| Riesgos | Acciones GR | Estado de las tareas base | Seguimiento residual |
|---|---|---|---|
| R-03, R-04, R-05, R-06, R-07, R-10 | GR-01, GR-02, GR-03, GR-05, GR-07, GR-08 | Completadas en S4; S5 también cerrado. | Conservar los controles de permisos, cálculo y cambios. R-05 deja de afectar el plazo de este release; puede volver a presentarse en futuras mejoras. |
| R-02 | GR-06 | Completada en S4. | Vigilar la disponibilidad y recuperación de proveedores. |
| R-01, R-11 | GR-04, GR-11 | Completadas en S5. | Vigilar cuotas, privacidad y accesos administrativos. |
| R-08 | GR-09 | Completada en S5. | Repetir pruebas de compatibilidad cuando se publiquen cambios. |
| R-09 | GR-10 | Completada en S5. | Evaluar nuevas oportunidades con el negocio para un release posterior. |

Los valores de P e I del mapa de calor se conservan como línea base. No se asignan nuevas puntuaciones residuales sin una evaluación documentada. Los riesgos de terceros, seguridad y continuidad permanecen como aspectos de seguimiento operativo, aunque el alcance académico de este release esté completado.

---

## Semana 9: Funciones, responsabilidades y equipo del proyecto

### 9.1 Acta de Sprint Review · Sprint 3

| Elemento | Registro |
|---|---|
| Fecha y duración | Martes 03/11/2026 · 50 minutos |
| Modalidad | Demostración presencial en el local de Moya's Pizza |
| Asistentes del equipo Scrum | Ryan Eliecer Vega Solano (Product Owner y Developer) y John Alejandro Araya Echeverría (Scrum Master y Developer) |
| Interesados | Dueño de Moya's Pizza y dos clientes de prueba |
| Sprint Goal | Permitir que el cliente registre un pedido completo desde el teléfono, sin pago en línea. |
| ¿Se cumplió? | Sí. El pedido se registró de extremo a extremo con carrito, datos de contacto, método de pago y confirmación. |

**Historias mostradas**

| Historia | Qué se mostró | ¿Cumple la DoD? |
|---|---|---|
| PB-03 · Administrar el carrito | Agregar, cambiar cantidades y eliminar productos con recálculo del total. | Sí, se cierra en S3. |
| PB-04 · Registrar un pedido | Formulario de contacto, validaciones, confirmación y prevención de envíos duplicados. | Sí, se cierra en S3. |
| PB-14 · Uso desde un teléfono | Compra completa desde el teléfono, incluido el formulario con el teclado abierto. | Sí, se cierra en S3 con S1-07 y S3-08. |
| PB-12 · Indicar el método de pago | Selección del método y su aparición en la confirmación del pedido. | Parcial, según lo planificado: se cierra en S4, cuando el método pueda consultarse en el panel. |

**Retroalimentación de los interesados**

| Interesado | Observación | Resultado |
|---|---|---|
| Dueño | Solicita que SINPE Móvil aparezca como método de pago informativo, además de efectivo. | Se registra como CR-01 en la [Semana 10](#101-registro-de-solicitudes-de-cambio). |
| Dueño | Confirma que el resumen del pedido muestra la información que necesita la cocina. | Sin cambios. |
| Clientes de prueba | Completaron el pedido desde el teléfono sin ayuda. | Sin cambios. |

**Cambios al Product Backlog acordados.** Se mantiene el orden del backlog refinado. CR-01 se incorpora a PB-12 en el Sprint 4 sin modificar su estimación.

**Estado del release.** Al cierre del Sprint 3 se completaron 34 de 62 puntos (55 %), conforme al [Cronograma de Entregas](#62-cronograma-de-las-diez-semanas), con un indicador de cumplimiento de puntos planificados de 1,0.

### 9.2 Acta de Sprint Retrospective · Sprint 3

| Elemento | Registro |
|---|---|
| Fecha y duración | Martes 03/11/2026 · 40 minutos, después de la Sprint Review |
| Participantes | John (facilitador como Scrum Master) y Ryan |
| Formato | Start / Stop / Continue |
| Seguimiento del Sprint anterior | Primera retrospectiva documentada en el expediente; no hay acciones previas registradas. |

| Categoría | Observación | Evidencia |
|---|---|---|
| Continue | Revisar cada cambio por el otro integrante antes de integrarlo. | Las 9 tareas del Sprint 3 pasaron por la columna «En revisión». |
| Continue | Probar desde el teléfono dentro del mismo Sprint. | S3-08 permitió cerrar PB-14 en el Sprint 3. |
| Stop | Esperar respuestas del dueño por mensajes sueltos. | S3-01 esperó tres días la confirmación de los datos del pedido. |
| Start | Atender las revisiones pendientes antes de iniciar otra tarea. | Dos tareas permanecieron más de un día en «En revisión». |

**Acciones de mejora para el Sprint 4**

| ID | Acción | Dueño | Fecha | Verificación |
|---|---|---|---|---|
| A-01 | Enviar por escrito al dueño las consultas pendientes un día antes de la reunión semanal. | Ryan | Desde el 04/11/2026 | Mensaje enviado antes de cada reunión semanal del Sprint 4. |
| A-02 | Revisar los cambios en «En revisión» en menos de 24 horas. | John | Desde el 04/11/2026 | Ninguna tarjeta del Sprint 4 permanece más de un día en «En revisión». |

Ambas acciones se incorporaron al tablero del Sprint 4, vinculadas al seguimiento de las consultas de negocio (A-01, S4-02 y S4-09) y a la revisión de los cambios (A-02, S4-08 y reglas del tablero). Según el acta registrada, se revisaron en su Retrospective del 17/11/2026, donde se dieron por cumplidas. A-02 pasó a formar parte de los [Working Agreements](#102-working-agreements).

### 9.3 Matriz de responsabilidades (RACI)

La matriz aclara quién responde por cada actividad del proyecto. Se complementa con el [Plan de comunicaciones](#71-plan-de-comunicaciones) y con los [Working Agreements](#102-working-agreements).

**R** = realiza el trabajo · **A** = responde por el resultado (una sola persona o rol por actividad) · **C** = se le consulta · **I** = se le informa.

| Actividad | Product Owner (Ryan) | Scrum Master (John) | Developers (John y Ryan) | Dueño de Moya's Pizza | Docentes del curso |
|---|:---:|:---:|:---:|:---:|:---:|
| Definir el Product Goal y ordenar el Product Backlog | A / R | C | C | C | I |
| Validar las reglas del negocio (precios, estados, ventas, espera) | R | I | C | A | — |
| Estimar las historias de usuario | C | C | A / R | — | I |
| Definir y cumplir la Definition of Done | C | C | A / R | — | I |
| Planificar el Sprint y su Sprint Backlog | C | C | A / R | — | — |
| Facilitar los eventos de Scrum | C | A / R | C | — | — |
| Remover impedimentos | C | A / R | C | — | — |
| Mantener actualizado el tablero de trabajo | I | A | R | — | I |
| Verificar el Incremento contra la DoD | C | C | A / R | I | — |
| Registrar el resultado de la Sprint Review y adaptar el backlog | A / R | C | C | C | I |
| Validar comercialmente la entrega al negocio | R | C | C | A | I |
| Evaluar y decidir las solicitudes de cambio | A / R | C | C | C | I |
| Gestionar el registro de riesgos | C | A / R | R | — | I |
| Controlar el cronograma y los costos | A | R | C | I | I |
| Comunicar avances al dueño | A / R | C | C | I | — |
| Actualizar el Expediente del Proyecto | C | A | R | — | I |
| Presentar los resultados del release | C | A | R | I | I |

---

## Semana 10: Liderazgo, toma de decisiones y manejo de conflictos

### 10.1 Registro de Solicitudes de Cambio

#### 10.1.1 Flujo de un cambio

| Paso | Qué ocurre | Responsable |
|---|---|---|
| 1. Solicitud | Cualquier interesado puede pedir un cambio; se registra con su descripción y justificación. | Ryan (Product Owner) |
| 2. Evaluación | Se estima en puntos y se analiza su efecto en alcance, tiempo, costo, calidad y riesgo frente al Acta de Inicio. | John y Ryan |
| 3. Decisión | Se aprueba, se difiere o se rechaza. Durante un Sprint no se acepta un cambio que comprometa el Sprint Goal. Si la solicitud es urgente, Ryan y los Developers negocian el alcance del Sprint; si altera el presupuesto, plazo o compromiso comercial, se consulta y obtiene la decisión del dueño antes de incorporarla. | Ryan (Product Owner) |
| 4. Registro y comunicación | Se anota la decisión en este registro y se comunica al solicitante en la siguiente Sprint Review. | Ryan |

#### 10.1.2 Registro

| ID | Fecha | Solicitante | Descripción | Impacto | Decisión y justificación | Responsable | Sprint |
|---|---|---|---|---|---|---|---|
| CR-01 | 03/11/2026 | Dueño | Agregar SINPE Móvil como método de pago informativo, además de efectivo. | Alcance: valor nuevo en la lista de PB-12 · +0 puntos adicionales · sin extensión del Sprint ni costo externo adicional · calidad: comprobar el valor en confirmación y panel · riesgo bajo | **Aprobado.** No requiere pasarela ni cobro en línea, por lo que respeta las exclusiones del Acta de Inicio. | Ryan | Sprint 4 |
| CR-02 | 17/11/2026 | Dueño | Cobrar los pedidos en línea con tarjeta. | Alcance: módulo de pago fuera de línea base · +13 puntos estimados · +1 Sprint estimado · comisiones por transacción · calidad: nuevas pruebas de seguridad e integración · riesgo alto | **Rechazado.** El Acta de Inicio excluye los pagos en línea y el proyecto no admite costos recurrentes adicionales al dominio. | Ryan | — |
| CR-03 | 17/11/2026 | Dueño | Avisar al cliente por WhatsApp cuando cambie el estado de su pedido. | Alcance: notificaciones fuera de línea base · +8 puntos estimados · +1 Sprint estimado · posible costo de mensajería · calidad: pruebas de envío y manejo de errores · riesgo medio por dependencia de terceros | **Diferido** a una segunda versión, fuera del plazo académico. No cabe en el Sprint 5 sin desplazar PB-09 y PB-11. | Ryan | Release 2 |

Las estimaciones de CR-02 y CR-03 representan escenarios de cambio, no trabajo incorporado al release. CR-01 se integra a PB-12 mediante la actualización de las opciones de pago y su verificación en la confirmación y el panel (S4-01 y S4-08); no se abre una nueva historia ni se cuentan puntos adicionales. Los 62 puntos y las 44 tareas base permanecen sin cambios.

### 10.2 Working Agreements

Acuerdos de trabajo de John y Ryan. Cada uno se cerró con puño de cinco y puede verificarse durante el Sprint.

| N.° | Área | Acuerdo | Verificación | Puño de cinco (John / Ryan) |
|---|---|---|---|---|
| 1 | Comunicación | Coordinamos el trabajo por el chat del equipo y confirmamos por escrito, el mismo día, toda decisión del proyecto en el issue o en el acta correspondiente. | Cada decisión tiene su registro escrito. | 5 / 5 |
| 2 | Comunicación | Respondemos las consultas que bloquean una tarea el mismo día y las demás en un máximo de 24 horas. | Tiempo de respuesta en el chat del equipo. | 4 / 5 |
| 3 | Ritmo de trabajo | Hacemos el Daily Scrum de lunes a viernes, por llamada y en un máximo de 15 minutos; acordamos y registramos la hora al planificar el Sprint. | Asistencia a cada Daily del Sprint. | 5 / 4 |
| 4 | Ritmo de trabajo | Mencionamos en el Daily toda tarjeta que lleve más de dos días en «En proceso». | Ninguna tarjeta supera dos días sin mencionarse. | 5 / 5 |
| 5 | Calidad | Revisamos los cambios del otro integrante en menos de 24 horas desde que pasan a «En revisión». | Tiempo de permanencia en «En revisión» en el tablero. | 5 / 5 |
| 6 | Calidad | Movemos una tarjeta a «Terminada» cuando su resultado y evidencia están verificados; cerramos una historia cuando cumple sus criterios y la Definition of Done. | Revisión de las tarjetas terminadas en la Sprint Review. | 5 / 5 |
| 7 | Decisiones | Ryan decide qué se construye y en qué orden; las decisiones técnicas se toman por consenso con puño de cinco. Con 3 o más de ambos integrantes cerramos la decisión; si no hay consenso, escuchamos las reservas, hacemos una prueba corta de máximo un día cuando corresponda y revisamos la decisión con sus resultados. | Registro de la decisión y, cuando aplique, de la prueba realizada. | 4 / 5 |
| 8 | Conflictos | Planteamos los desacuerdos con hechos observables y primero entre nosotros. Si no se resuelven en 48 horas, acordamos una intervención facilitada y escalamos a los docentes si persisten o requieren apoyo académico; revisamos el proceso en la Retrospective. Los bloqueos urgentes se atienden el mismo día. | Desacuerdos resueltos o escalados dentro del plazo. | 5 / 4 |
| 9 | Cambios | Registramos toda solicitud de cambio en el Registro de Solicitudes de Cambio antes de trabajarla. | Cada cambio trabajado tiene su CR. | 5 / 5 |

**Acordados el 18/11/2026** y firmados en el commit por John Alejandro Araya Echeverría y Ryan Eliecer Vega Solano. **Fecha de revisión:** Sprint Retrospective del Sprint 5 (01/12/2026).

### 10.3 Registro de decisiones

Las decisiones del proyecto se toman en el nivel más bajo posible: Ryan, como Product Owner, decide qué se construye y en qué orden; los Developers deciden cómo construirlo.

| ID | Fecha | Decisión | Método | Quién decide | Justificación | Registro |
|---|---|---|---|---|---|---|
| D-01 | 23/09/2026 | Gestionar el proyecto con un enfoque híbrido. | Consenso | John y Ryan | El plazo académico y las restricciones son fijos, mientras que las funciones se validan con el dueño en cada Sprint. | [2.5](#25-enfoque-de-gestión-del-proyecto) |
| D-02 | 30/09/2026 | Excluir los pagos en línea y usar servicios en planes gratuitos. | Consulta al dueño | Ryan | El negocio no admite comisiones ni costos recurrentes adicionales al dominio. | [3.1](#31-acta-de-inicio-project-charter) |
| D-03 | 07/10/2026 | Registrar el plan de cinco Sprints de dos semanas, con inicio de desarrollo el 23/09. | Consenso | John y Ryan | Permite cinco revisiones con el dueño dentro de las diez semanas de desarrollo. | [4.4](#44-plan-de-sprints-de-diez-semanas) |
| D-04 | 28/10/2026 | Fijar límites WIP de 2 tareas en proceso y 1 en revisión. | Consenso con puño de cinco | John y Ryan | Con dos desarrolladores, cada uno trabaja una tarea a la vez y las revisiones no se acumulan. | [7.3](#73-tablero-de-trabajo-y-límites-wip) |
| D-05 | 03/11/2026 | Aprobar CR-01 (SINPE Móvil como método de pago informativo). | Consulta al equipo | Ryan | No cambia la estimación ni requiere pasarela de pago. | [10.1](#101-registro-de-solicitudes-de-cambio) |
| D-06 | 11/11/2026 | Gestionar el tablero de trabajo en Trello. | Consenso | John y Ryan | Herramienta conocida por ambos, accesible para los docentes con un enlace. | [7.3](#73-tablero-de-trabajo-y-límites-wip) |
| D-07 | 17/11/2026 | Rechazar CR-02 (pago en línea) y diferir CR-03 (avisos por WhatsApp). | Consulta al equipo y al dueño | Ryan | CR-02 contradice el Acta de Inicio; CR-03 no cabe en el Sprint 5 sin desplazar PB-09 y PB-11. | [10.1](#101-registro-de-solicitudes-de-cambio) |
| D-08 | 30/11/2026 | Valorar el trabajo del equipo con una tarifa de referencia por hora. | Consenso | John y Ryan | Permite estimar el costo de personal por Sprint y por tarea con una base verificable. | [6.5](#65-costo-del-equipo-de-desarrollo) |

### 10.4 Evidencias del proyecto

| Evidencia | Dónde se encuentra | Sección relacionada |
|---|---|---|
| Repositorio de la aplicación e incremento | [MoyasPizza/Moyas_Pizza_AplicacionWeb](https://github.com/MoyasPizza/Moyas_Pizza_AplicacionWeb) | [1.3](#13-proyecto-propuesto) y [11.3](#113-demostración-final) |
| Expediente del Proyecto e historial de commits | Repositorio [JohnArayaE/ISW-912-Sistema-Pizzeria](https://github.com/JohnArayaE/ISW-912-Sistema-Pizzeria) | Todo el expediente |
| Mapa Poder-Interés | `assets/mapa-poder-interes.png` en el repositorio | [2.3](#23-mapa-poder-interés) |
| Tablero de trabajo con las 44 tareas | [Tablero de Trello](https://trello.com/b/9Jm95Axy/moyas-pizza-tablero-scrum-isw-912) | [7.3](#73-tablero-de-trabajo-y-límites-wip) |
| Matriz de estimación y Cronograma de Entregas | Expediente | [6.1](#61-matriz-de-estimación) y [6.2](#62-cronograma-de-las-diez-semanas) |
| Burndown del release y costo de personal | Expediente | [6.4](#64-seguimiento-de-puntos-y-gasto) y [6.5](#65-costo-del-equipo-de-desarrollo) |
| Matriz de riesgos y plan de mitigación | Expediente | [8.2](#82-matriz-y-registro-de-riesgos) y [8.4](#84-plan-de-respuesta-y-mitigación) |
| Actas de Sprint Review y Retrospective | Expediente | [9.1](#91-acta-de-sprint-review--sprint-3) y [9.2](#92-acta-de-sprint-retrospective--sprint-3) |
| Registro de cambios y de decisiones | Expediente | [10.1](#101-registro-de-solicitudes-de-cambio) y [10.3](#103-registro-de-decisiones) |
| Historial de versiones del expediente | Expediente | [Bitácora de cambios](#bitácora-de-cambios) |
| Estrategia de calidad y validación | Expediente; criterios de aceptación y tareas de verificación S1-07, S2-07, S3-08, S4-08 y S5-06 a S5-08. | [4.6](#46-definition-of-done-dod), [5.3](#53-historias-de-usuario) y [7.4](#74-estrategia-de-calidad-y-validación) |
| Pruebas finales y regresión | Sprint Backlog 5 y [tablero de Trello](https://trello.com/b/9Jm95Axy/moyas-pizza-tablero-scrum-isw-912): S5-06, S5-07 y S5-08. | [4.5.5](#455-sprint-5--semanas-9-y-10) y [7.4](#74-estrategia-de-calidad-y-validación) |
| Versión de entrega y preparación del despliegue | Repositorio de la aplicación y tarea S5-09 del Sprint Backlog 5. | [4.5.5](#455-sprint-5--semanas-9-y-10) y [11.4](#114-cierre-del-proyecto) |
| Demostración del incremento y observaciones del negocio | Tarea S5-10 del Sprint Backlog 5; recorrido funcional y cierre del release en la Semana 11. | [11.3](#113-demostración-final) y [11.4](#114-cierre-del-proyecto) |
| Informe Final y cierre del release | Expediente | [11.1](#111-informe-final) y [11.4](#114-cierre-del-proyecto) |

Las referencias a tareas permiten localizar el trabajo de verificación y entrega. Los resultados detallados de pruebas, la referencia del commit de entrega y la constancia de aceptación se conservan como evidencias específicas cuando están disponibles; el estado de una tarea no sustituye dichos registros.

---

## Semana 11: Incremento final y cierre del proyecto

### 11.1 Informe Final

**Proyecto:** Sistema web de catálogo y gestión de pedidos para Moya's Pizza.  
**Equipo:** John Alejandro Araya Echeverría (Scrum Master y Developer) y Ryan Eliecer Vega Solano (Product Owner y Developer).  
**Período de desarrollo:** 23/09/2026–01/12/2026, cinco Sprints de dos semanas.  
**Fecha de cierre:** 01/12/2026. **Estado:** Release completado; cinco Sprints cerrados.

#### 11.1.1 Problema y propósito

Moya's Pizza necesita organizar los pedidos recibidos por llamadas y WhatsApp, disminuir errores y disponer de registros de ventas sin aumentar innecesariamente sus costos de operación. El proyecto propone un catálogo web, un flujo guiado de pedidos y un panel de administración para apoyar el trabajo diario del negocio. El [Product Goal](#17-product-goal) orienta las funcionalidades y la validación con el dueño.

#### 11.1.2 Gestión y alcance del producto

El equipo aplicó un enfoque híbrido: se definieron alcance, plazo y restricciones iniciales, y se organizó el desarrollo mediante Scrum. Las 14 historias se distribuyeron en cinco Sprints; el trabajo se desglosó en 44 tareas con responsables, estimaciones, criterios de aceptación y controles de calidad. Se utilizó el tablero de Trello para dar visibilidad al trabajo y se registraron interesados, riesgos, adquisiciones, decisiones, acuerdos y cambios dentro del mismo expediente.

La solución utiliza Nuxt 4, Firestore y Firebase Authentication, Cloudinary y Cloudflare Pages, con un dominio previsto en Namecheap. El equipo construye la lógica propia del negocio y utiliza servicios externos para funciones estándar de infraestructura. Se mantiene el pago fuera de la aplicación; las solicitudes de cobro en línea y avisos por WhatsApp no forman parte del release actual.

#### 11.1.3 Resultados de gestión

| Indicador | Línea base o meta | Resultado final al 01/12/2026 |
|---|---|---|
| Sprints | 5 de dos semanas | 5 cerrados (100 %). |
| Historias de usuario | 14 | 14 cerradas (100 %). |
| Puntos de historia | 62 | 62 cerrados (100 %); 0 pendientes. |
| Tareas base | 44 | 44 terminadas (100 %); 0 tareas abiertas. |
| Velocidad promedio | 12,4 puntos/Sprint requeridos | 12,4 puntos/Sprint en S1–S5. |
| Costo de personal de referencia | ₡553 398,00 más ₡55 339,80 de reserva | ₡553 398,00 de costo de referencia ejecutado en 200 horas; reserva de ₡55 339,80 sin utilizar. Sin pagos a estudiantes. |
| Presupuesto de caja | US$16,18 para el dominio en S5 | US$16,18 presupuestados; la compra se realiza al publicar el sitio. |
| Gestión de riesgos | Matriz y respuestas | 11 riesgos y 11 acciones GR vinculadas a tareas completadas; seguimiento residual operativo. |
| Solicitudes de cambio | Controlar impacto sobre el release | 3 registradas: una aprobada, una rechazada y una diferida. |

Los resultados de planificación y ejecución se detallan en las [secciones 4.5](#45-sprint-backlogs-y-tareas), [6.4](#64-seguimiento-de-puntos-y-gasto) y [6.5](#65-costo-del-equipo-de-desarrollo). El release alcanza el 100 % de las historias y puntos planificados.

**Lecciones aprendidas.** Las pruebas móviles desde S1 y su integración en S3 permitieron validar temprano el recorrido del cliente. Las acciones A-01 y A-02 de la retrospectiva de S3 reforzaron la coordinación con el dueño y la revisión oportuna del código. El control de cambios permitió mantener el alcance acordado y separar las mejoras futuras del release entregado.

### 11.2 Resultados y estado del incremento

| Incremento | Historias cerradas según el registro | Resultado del release |
|---|---|---|
| S1 | PB-01, PB-02 (6 pts) | Catálogo y selección de tamaños; base móvil iniciada. |
| S2 | PB-05, PB-06 (10 pts) | Acceso administrativo y gestión de productos. |
| S3 | PB-03, PB-04, PB-14 (18 pts) | Carrito, registro y compra móvil; método de pago público integrado; su consulta en el panel se completó en S4. |
| S4 | PB-07, PB-08, PB-10, PB-12, PB-13 (18 pts) | Pedidos, estados, descuentos, método de pago y control de recepción. |
| S5 | PB-09, PB-11 (10 pts) | Historial de ventas, espera estimada y pruebas de regresión completados. |

El historial de ventas y la estimación de espera se registran como historias cerradas en S5, completando el Product Goal y el alcance del release. Los indicadores de valor para el negocio se miden con el sitio en operación; el 100 % del alcance desarrollado no implica por sí mismo una mejora operativa ya medida:

| Indicador de valor | Forma de medición |
|---|---|
| Adopción digital | Pedidos recibidos por el sitio ÷ total de pedidos recibidos por todos los canales × 100. |
| Reducción de errores | Comparar la proporción de pedidos con errores antes y después, en períodos comparables. |
| Historial disponible | Verificar consultas de ventas por fecha y contrastar los resultados con los pedidos que cumplen la regla de venta. |

### 11.3 Demostración final

La entrega oficial comprende el Expediente del Proyecto, el Informe Final, la demostración en vivo del incremento y la defensa oral. Se presenta el producto desarrollado y se explica su gestión con el Expediente y el [tablero de Trello](https://trello.com/b/9Jm95Axy/moyas-pizza-tablero-scrum-isw-912). Ambos integrantes responden las preguntas de los docentes.

**Demostración funcional del incremento**

La demostración se realiza sobre la versión de entrega de la [aplicación](https://github.com/MoyasPizza/Moyas_Pizza_AplicacionWeb), con datos de prueba y sin divulgar credenciales ni datos personales.

| Paso | Responsable | Acción en vivo | Resultado esperado | Historias |
|---|---|---|---|---|
| 1 | Ryan | Abrir el catálogo desde un teléfono, consultar productos y seleccionar un tamaño. | Precios y tamaños visibles; navegación adaptable. | PB-01, PB-02, PB-14 |
| 2 | Ryan | Agregar productos, modificar cantidades y revisar el total. | Subtotales y total coherentes con los precios vigentes. | PB-03 |
| 3 | Ryan | Completar el formulario, seleccionar método de pago y enviar el pedido de prueba. | Pedido persistido y confirmación; sin cobro digital. | PB-04, PB-12 |
| 4 | John | Iniciar sesión en el panel y consultar el pedido recién creado. | Acceso autorizado, detalle completo y método de pago. | PB-05, PB-07 |
| 5 | John | Cambiar el estado del pedido y comprobar la persistencia. | Transición válida registrada; actualización visible. | PB-08 |
| 6 | John | Editar un producto, aplicar una promoción válida y comprobar su precio en el catálogo y carrito. | Cambio reflejado y descuento correcto. | PB-06, PB-10 |
| 7 | John | Pausar la recepción, intentar un nuevo pedido y reactivar el negocio. | Aviso de cierre, bloqueo de registro y reapertura. | PB-13 |
| 8 | Ryan | Consultar ventas por fechas y contrastar el total con pedidos de prueba que cumplan la regla de venta. | Historial y total correctos. | PB-09 |
| 9 | Ryan | Consultar la espera con cargas de cocina distintas. | Estimación según reglas validadas; identificada como estimada. | PB-11 |
| 10 | John y Ryan | Mostrar evidencias de pruebas negativas, seguridad, riesgos y seguimiento. | Resultados verificables contra DoD y alcance. | Transversal |

Si la conexión o un proveedor impide la demostración, el equipo informa el incidente y aplica la respuesta de R-02. Las capturas o resultados previamente registrados sirven de respaldo, sin presentarlos como ejecución en vivo. Las pruebas de seguridad se realizan en un entorno autorizado y con datos de prueba.

**Defensa del expediente y del tablero**

Cada integrante expone los bloques de gestión que se indican a continuación.

| Paso | Responsable | Qué se muestra | Resultado esperado | Secciones |
|---|---|---|---|---|
| 1 | Ryan | Problema, Product Goal, Acta de Inicio y Scrum Team. | Se comprende la necesidad del negocio, el alcance y sus exclusiones. | 1.2, 1.7, 3.1 y 3.2 |
| 2 | John | Registro de interesados, mapa Poder-Interés, EEFs y estructura organizacional. | Se identifica a quién afecta el proyecto y cómo se gestiona a cada interesado. | 2.1–2.4 y 3.3 |
| 3 | Ryan | Product Backlog refinado, historias de usuario y criterios de aceptación. | Se observa la trazabilidad de los 14 requerimientos a sus criterios verificables. | 4.2, 4.3 y 5.3 |
| 4 | John | Tablero de Trello: columnas, límites WIP, responsables y estado de las 44 tareas. | El tablero coincide con los Sprint Backlogs del expediente. | 4.5 y 7.3 |
| 5 | John | Matriz de estimación, cronograma, burndown y costo del equipo por Sprint y por tarea. | Se explican los 62 puntos, la velocidad y el presupuesto de personal. | 6.1–6.5 |
| 6 | John | Matriz de riesgos, mapa de calor, plan de mitigación y adquisiciones. | Se justifican las respuestas a los riesgos de mayor prioridad. | 8.2–8.7 |
| 7 | Ryan | Definition of Done, estrategia de calidad y plan de comunicaciones. | Se muestra cómo se verifica que una historia está terminada. | 4.6, 7.1 y 7.4 |
| 8 | Ryan | Actas del Sprint 3, RACI, registro de cambios, decisiones y Working Agreements. | Se evidencia cómo se inspeccionó, decidió y gestionó el trabajo del equipo. | 9.1–9.3 y 10.1–10.3 |
| 9 | John y Ryan | Resultados del release y lecciones aprendidas. | Se presenta el cierre del proyecto frente a lo planificado. | 11.1 y 11.2 |

### 11.4 Cierre del proyecto

El release se cerró el **01/12/2026**, con los cinco Sprints completados, las 14 historias cerradas, los 62 puntos de historia entregados y las 44 tareas terminadas. S5-08, S5-09 y S5-10 registran la finalización de la corrección y regresión, la preparación del despliegue y documentación de uso, y la demostración final del incremento, respectivamente.

CR-02 permanece excluida y CR-03 se reserva para una versión posterior. Los riesgos residuales y la continuidad de los servicios externos se gestionan según la [Semana 8](#semana-8-administración-de-riesgos-y-adquisiciones). Para la continuidad del producto, se conserva la configuración de los servicios y la documentación de uso preparada en S5-09; John coordina los aspectos técnicos y Ryan comunica al dueño las condiciones de operación y las mejoras futuras.

El cierre del release corresponde al alcance de desarrollo registrado en el expediente. La adquisición del dominio y la publicación comercial se distinguen de este cierre, así como la aceptación formal del negocio y la evaluación académica. Los comprobantes de adquisición, las referencias de publicación y las constancias de aceptación corresponden a sus registros respectivos.

---

## Bitácora de cambios

| ID | Fecha | Cambio | Alcance |
|---|---|---|---|
| B-01 | 05/11/2026 | Primera versión del registro de riesgos, las respuestas y las dependencias de proveedores. | Diez riesgos con responsable y fecha prevista de revisión. |
| B-02 | 10/11/2026 | Registro de Yesenia junto a Deiver Cubero Molina como docentes del curso. | Portada del expediente. |
| B-03 | 10/11/2026 | Plan de entregas de diez semanas y presupuesto del dominio en S5. | 14 historias, 62 puntos estimados y 44 tareas distribuidas en cinco Sprints. |
| B-04 | 10/11/2026 | Planificación de la prueba móvil completa de PB-14 en S3 y de la consulta administrativa del método de pago de PB-12 en S4. | S3-08, S4-01 y S4-08. |
| B-05 | 10/11/2026 | Plan de comunicaciones por interesado y tablero del Sprint 1 con límites de trabajo en progreso. | Dos tareas en proceso y una en revisión como máximos simultáneos. |
| B-06 | 10/11/2026 | Asignación de las acciones GR-01 a GR-10 a tareas de los Sprint Backlogs en la versión de ese momento. | Plan de seguimiento de riesgos; posteriormente actualizado en B-08. |
| B-07 | 11/11/2026 | Actualización del presupuesto del dominio según la tarifa de Namecheap vigente desde el 01/11/2026. | Desembolso previsto de S5: US$16,18; renovación anual estimada: US$20,18. |
| B-08 | 11/11/2026 | Registro del avance de los Sprints 1 a 3 cerrados y del Sprint 4 en curso, velocidad medida, burndown real y estado del tablero del Sprint 4. Estructura organizacional del negocio, riesgo R-11, acción GR-11 y cronograma de revisión de riesgos desde el Sprint 4. | 28 tareas terminadas, 34 puntos cerrados y 11 riesgos registrados. |
| B-09 | 11/11/2026 | Creación del tablero del proyecto en Trello con las 44 tareas de los Sprint Backlogs en su estado actual. | Enlace al tablero en la sección 7.3. |
| B-10 | 30/11/2026 | Costo de referencia del equipo de desarrollo: tarifa por hora, pago por desarrollador y por Sprint, costo por tarea y seguimiento. | Sección 6.5: 200 horas y presupuesto de personal del release. |
| B-11 | 30/11/2026 | Actas de Sprint Review y Sprint Retrospective del Sprint 3. | Semana 9: acciones de mejora A-01 y A-02. |
| B-12 | 30/11/2026 | Registro de Solicitudes de Cambio y Working Agreements del equipo. | Semana 10: CR-01 a CR-03 y nueve acuerdos. |
| B-13 | 30/11/2026 | Registro del cierre del Sprint 4 y del avance del Sprint 5. | 41 de 44 tareas terminadas y 52 de 62 puntos cerrados. |
| B-14 | 30/11/2026 | Matriz de responsabilidades (RACI), registro de decisiones y evidencias del proyecto. | Secciones 9.3, 10.3 y 10.4. |
| B-15 | 01/12/2026 | Integración del Product Goal, estrategia de calidad, trazabilidad de pruebas, precisiones de gobernanza y seguimiento de riesgos. | Semanas 1, 3, 5, 6, 7, 8, 9 y 10; se conserva la línea base de 14 historias, 62 puntos y 44 tareas. |
| B-16 | 01/12/2026 | Incorporación del Informe Final, plan de demostración, transición, acta de cierre y correspondencia de las trece secciones del expediente. | Semana 11; primera integración de los resultados disponibles al 30/11/2026. |
| B-17 | 01/12/2026 | Actualización del cierre del Sprint 5 y del release en todo el expediente. | 5 Sprints, 14 historias, 62 puntos y 44 tareas completados; burndown final en cero, matriz de pruebas, tablero e Informe Final actualizados. |
| B-18 | 01/12/2026 | Consolidación de los entregables de calidad y cierre, y simplificación del expediente. | Estrategia de validación integrada, Informe Final, demostración y cierre; se conserva el estado completado de los cinco Sprints. |
| B-19 | 01/12/2026 | Ajuste de la demostración final al recorrido del expediente y del tablero, registro del costo de personal del Sprint 5 y precisión de la redacción de los Working Agreements, las evidencias y el cierre. | Secciones 6.4, 6.5, 10.2, 10.4, 11.1, 11.3 y 11.4. |
| B-20 | 02/12/2026 | Consolidación final del expediente: referencias a la aplicación y evidencias, demostración funcional y defensa, y precisiones de seguimiento y cierre. | Secciones 1.3, 4.5, 6.4, 6.5, 7.3, 10.1, 10.4 y 11; se mantienen 5 Sprints, 14 historias, 62 puntos y 44 tareas completados. |
