<div align="center" style="margin-top: -5px; font-size: 18pt;">
<img src="resources/imgs/UPC_logo_transparente.png" alt="UPC_logo_transparente" style="width: 15%; height: auto;">

<br>
Universidad Peruana de Ciencias Aplicadas

Carrera de Ingeniería de Software

**1ASI0730**

**Aplicaciones Web**

NRC

**8093**

**Informe del Trabajo Final**

Docente

**Bautista Ubillús, Efrain Ricardo**

Equipo

**GreenTech**

Proyecto

**SkyCrop**


**Integrantes**

<table style="border: none; border-collapse: collapse;">
<tr>
<td style="border: none;">
  <strong>Código</strong>
</td>
<td style="border: none;">
  <strong>Apellidos y Nombres</strong>
</td>
</tr>

<tr>
<td style="border: none;">U202312912
</td>
<td style="border: none;">Jonseck Choque, Oliver
</td>
</tr>

<tr>
<td style="border: none;">U202410783
</td>
<td style="border: none;">Castillo Guevara, Mathias Alejandro
</td>
</tr>
</table>

**Período 202620**

**Diciembre 2026**

</div>

<div style="page-break-after: always;"></div>


# Registro de Versiones del Informe

El registro reúne las modificaciones principales del informe. La autoría del documento se presenta a nombre del equipo GreenTech.

| Versión | Fecha | Autor | Descripción de modificación |
| :--- | :--- | :--- | :--- |
| 1  | 2026-08-31 | Equipo GreenTech | Estructura inicial del informe y recursos de imagen. |
| 2  | 2026-09-04 | Equipo GreenTech | Desarrollo de la tabla de análisis competitivo. |
| 3  | 2026-09-10 | Equipo GreenTech | Incorporación de registros e imágenes de entrevistas. |
| 4  | 2026-09-14 | Equipo GreenTech | Desarrollo y análisis de la matriz de tareas. |
| 5  | 2026-09-15 | Equipo GreenTech | Documentación del Big Picture EventStorming con imágenes. |
| 6  | 2026-09-18 | Equipo GreenTech | Registro de la segunda entrevista de agricultores. |
| 7  | 2026-09-18 | Equipo GreenTech | Documentación del avance parcial de fundamentos visuales en Figma. |
| 8  | 2026-09-19 | Equipo GreenTech | Ampliación de las User Stories. |
| 9  | 2026-09-19 | Equipo GreenTech | Actualización de las hipótesis Lean UX. |
| 10 | 2026-09-19 | Equipo GreenTech | Actualización de los registros de entrevistas. |
| 11 | 2026-09-19 | Equipo GreenTech | Corrección de listas de EventStorming y ampliación del glosario. |
| 12 | 2026-09-19 | Equipo GreenTech | Documentación de la configuración de despliegue. |
| 13 | 2026-09-19 | Equipo GreenTech | Desarrollo de las historias de diagnósticos US-24, US-25 y US-26. |
| 14 | 2026-09-19 | Equipo GreenTech | Ajuste de los segmentos objetivo según las entrevistas. |
| 15 | 2026-10-09 | Equipo GreenTech | Definición de contextos y orden de requisitos por importancia del negocio. |
| 16 | 2026-10-09 | Equipo GreenTech | Incorporación de objetos de valor para nombres, datos de contacto y fechas. |
| 17 | 2026-10-09 | Equipo GreenTech | Relaciones entre agregados mediante identificadores. |
| 18 | 2026-10-09 | Equipo GreenTech | Coherencia del texto con el modelo del dominio. |
| 19 | 2026-10-09 | Equipo GreenTech | Diagramas de clases por capas y contexto. |
| 20 | 2026-10-09 | Equipo GreenTech | Vistas generales C4 y componentes de frontend y backend por contexto. |
| 21 | 2026-10-09 | Equipo GreenTech | Flujo y reglas de asignación de un dron al vuelo de una parcela. |
| 22 | 2026-10-09 | Equipo GreenTech | Consistencia de estimaciones del sprint y evidencia de despliegue en Azure. |
| 23 | 2026-10-09 | Equipo GreenTech | Ajustes de formato del informe y actualización del registro de versiones. |
| 24 | 2026-10-09 | Equipo GreenTech | Incorporación de la captura de Contributors para TB1 y descripción de los aportes registrados en el repositorio del informe. |
| 25 | 2026-10-09 | Equipo GreenTech | Documentación de la configuración de la aplicación web en Vercel, incorporación de capturas y verificación de la URL de producción. |
| 26 | 2026-10-09 | Equipo GreenTech | Documentación de servicios y evidencias de ejecución del Sprint 2; actualización de Student Outcome y conclusiones para TB1. |
| 27 | 2026-10-09 | Equipo GreenTech | Corrección de la planificación y trazabilidad del Sprint 2, referencias de repositorios y publicación, redacción académica, enlaces internos e incorporación de formularios en las evidencias de ejecución. |
| 28 | 2026-10-09 | Equipo GreenTech | Registro de la actualización de la landing page para TB1 y ampliación de las evidencias de ejecución con la confirmación de registro de parcela, los detalles del dron y el resultado de un diagnóstico simulado. |
| 29 | 2026-10-16 | Sunio Landa      | Correcciones al formato del informe |
| 30 | 2026-10-19 | Sebastián Rubio  | Correcciones a las observaciones registradas en el TB1 |
| 31 | 2026-10-26 | Sunio Landa      | Registro del Sprint planning 3 y la matriz de liderazgo y colaboración |
| 32 | 2026-11-11 | Sunio Landa      | Diseño de las entrevistas de validación |
| 33 | 2026-11-30 | Equipo GreenTech | Documentación completa del Sprint 4 (sección 5.2.4) con evidencias de desarrollo, servicios OpenAPI/Scalar, despliegue y colaboración de `skycrop-platform`, `skycrop-webapp` y `skycrop-website`. |
| 34 | 2026-12-01 | Equipo GreenTech | Incorporación del Bounded Context `Subscriptions` y pasarela de pagos PayPal Sandbox en Sprint 4 (secciones 5.2.4.1 a 5.2.4.8), evidencias visuales de ejecución/OpenAPI y actualización de Student Outcome TB2. |
| 35 | 2026-12-01 | Equipo GreenTech | Cierre del informe para TB2: timings del registro de entrevistas de validación, evaluación según heurísticas (5.3.3), Video About-the-Product (5.4), conclusiones finales y recomendaciones, Video About-the-Team, meta tags de Login, Register y Suscripciones, enlaces de video en los anexos A y B y actualización de los insights de colaboración. |
| 36 | 2026-12-01 | Equipo GreenTech | Ajustes finales de redacción en los Sprints 3 y 4 eliminando expresiones de funcionalidades faltantes o pendientes, reformulación de los Sprint Goals 3 y 4 sin terminología técnica y ampliación de referencias en la Bibliografía. |

<div style="page-break-after: always;"></div>

# Project Report Collaboration Insights

El informe se elabora en el [repositorio skycrop-report de GreenTech](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-report). Las modificaciones se organizan en ramas de trabajo y se integran en `develop`. El [historial de develop](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-report/commits/develop/) permite consultar los cambios de investigación, requisitos, diseño y documentación.

**Evidencias anteriores**

La captura de Pulse corresponde al período del 1 de septiembre al 1 de octubre de 2026 y muestra 29 pull requests integrados y actividad de cinco autores. Estas cifras corresponden al intervalo seleccionado en esa consulta.

![Pulse del repositorio del informe: evidencia anterior](resources/imgs/chapter_0/Insights-AV1.png)

La captura anterior de Contributors muestra los aportes a `main`, excluyendo los commits de merge, de las cuentas DanLandio, Yam-1CG, notoriussxd, DiegoPumahualcca y Olizzy-upc. El intervalo semanal visible abarca del 27 de junio al 26 de septiembre de 2026.

![Contributors del repositorio del informe: evidencia anterior](resources/imgs/chapter_0/Contributors-AV1.png)

**TB1: colaboración en el informe**

Para TB1 se incorporaron correcciones en la definición de Bounded Contexts, las relaciones entre agregados, los objetos de valor y los diagramas de clases y componentes. También se revisaron las estimaciones del Sprint 1, las evidencias de despliegue de la mock API y el formato del documento. Estas modificaciones se relacionan con los commits incluidos en el Registro de Versiones del Informe.

La captura de Contributors utiliza el filtro «Last 3 months» y presenta contribuciones semanales a `main`, excluyendo los commits de merge. El gráfico general indica el período del 4 de julio al 3 de octubre de 2026. Las tarjetas muestran los siguientes aportes:

| Cuenta de GitHub | Commits mostrados |
|---|---:|
| DanLandio | 35 |
| Yam-1CG | 32 |
| notoriussxd | 26 |
| DiegoPumahualcca | 20 |
| Olizzy-upc | 11 |

![Contributors del repositorio skycrop-report para TB1](resources/imgs/chapter_0/github-contributors-tb1.png)

La captura corresponde al historial mostrado en `main`; no representa un conteo exclusivo del Sprint 2. Los cambios integrados en `develop` se consultan en su historial y en el Registro de Versiones. Las cifras de commits describen la actividad registrada y se complementan con los artefactos elaborados y las responsabilidades del equipo para evaluar la participación.

**AV2: colaboración en el informe**

Para AV2, el equipo amplió la documentación del Sprint 3, actualizó los diagramas de arquitectura y diseño, y registró las entrevistas de validación. Las siguientes capturas de GitHub permiten observar la actividad del repositorio y los aportes registrados por los integrantes durante la preparación de esta entrega.

La captura de **Pulse** corresponde al período del **8 al 15 de noviembre de 2026**, con el filtro de una semana. Muestra **5 pull requests integrados**, ninguno abierto y ninguna incidencia activa. Excluyendo los merges, GitHub registra **5 autores y 107 commits en `main`**, así como 107 commits en todas las ramas. En `main` se modificaron **222 archivos**, con **11 959 adiciones y 72 eliminaciones**. Los cinco pull requests fueron integrados por dos personas.

![Pulse del repositorio skycrop-report para AV2: del 8 al 15 de noviembre de 2026](resources/imgs/chapter_0/Insights-AV2.png)

La captura de **Contributors** presenta las contribuciones de las cinco cuentas del equipo. Las tarjetas muestran los siguientes valores:

| Cuenta de GitHub | Commits mostrados | Adiciones | Eliminaciones |
|---|---:|---:|---:|
| DanLandio | 70 | 5 677 | 2 029 |
| DiegoPumahualcca | 35 | 6 849 | 2 009 |
| Olizzy-upc | 25 | 1 464 | 56 |
| Yam-1CG | 16 | 928 | 0 |
| notoriussxd | 3 | 2 827 | 2 |

![Contributors del repositorio skycrop-report para AV2](resources/imgs/chapter_0/Contributors-AV2.png)

El recorte de Contributors no muestra el filtro temporal ni la rama seleccionada; por ello, sus cifras se describen de forma independiente del intervalo semanal de Pulse. Los valores de ambas capturas no se suman ni se interpretan como un mismo conteo. Asimismo, Pulse presenta actividad de `main`, mientras que los cambios del informe se organizan e integran en `develop`.

Las evidencias muestran participación de las cinco cuentas y actividad de integración durante la preparación de AV2. El trabajo documentado comprende planificación del Sprint 3, revisión de diagramas, entrevistas de validación y evidencias de desarrollo y servicios. La cantidad de commits y líneas modificadas describe actividad registrada; la evaluación de la colaboración se complementa con los artefactos elaborados y la matriz de liderazgo y colaboración del Sprint 3.

**TB2: colaboración en el informe**

Para TB2, el equipo cerró el informe con la documentación completa del Sprint 4 (sección 5.2.4), el Bounded Context `Subscriptions` con la pasarela PayPal Sandbox, las evidencias de OpenAPI/Scalar y de despliegue, los timings del registro de entrevistas de validación, la evaluación según heurísticas, las secciones de Video About-the-Product y Video About-the-Team, las conclusiones finales y los enlaces de los anexos. El equipo está conformado actualmente por dos integrantes, Jonseck Choque, Oliver y Castillo Guevara, Mathias Alejandro, quienes participaron en la elaboración del informe. Los cambios se relacionan con las versiones 33 a 35 del Registro de Versiones del Informe y se integraron en `develop` mediante ramas de trabajo.

La captura de **Pulse** corresponde al período del **15 de noviembre al 1 de diciembre de 2026** y la de **Contributors** muestra las contribuciones de las cuentas del equipo en `skycrop-report`.

<div align="center">
  <img src="resources/imgs/chapter_0/Insights-TB2.png" alt="Pulse del repositorio skycrop-report para TB2" width="800">
</div>

<div align="center">
  <img src="resources/imgs/chapter_0/Contributors-TB2.png.png" alt="Contributors del repositorio skycrop-report para TB2" width="800">
</div>

Los valores de Pulse y de Contributors provienen de consultas distintas y no se suman. La cantidad de commits describe actividad registrada; la evaluación de la colaboración se complementa con los artefactos elaborados, la matriz de liderazgo y colaboración del Sprint 4 y el Participant Performance Report de TB2.

<div style="page-break-after: always;"></div>

# Contenido 

## Tabla de contenidos 
- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Contenido](#contenido)
  - [Tabla de contenidos](#tabla-de-contenidos)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1 Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2 Lean UX Process.](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements.](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions.](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements.](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas.](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo.](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation \& Analysis](#capítulo-ii-requirements-elicitation--analysis)
  - [2.1. Competidores.](#21-competidores)
    - [2.1.1. Análisis competitivo.](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores.](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas.](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas.](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas.](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas.](#223-análisis-de-entrevistas)
  - [2.3. Needfinding.](#23-needfinding)
    - [2.3.1. User Personas.](#231-user-personas)
    - [2.3.2. User Task Matrix.](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping.](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping.](#234-empathy-mapping)
  - [2.4. Big Picture EventStorming.](#24-big-picture-eventstorming)
  - [2.5. Ubiquitous Language.](#25-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  - [3.1. User Stories](#31-user-stories)
  - [3.2. Impact Mapping.](#32-impact-mapping)
  - [3.3. Product Backlog.](#33-product-backlog)
- [Capítulo IV: Product Design](#capítulo-iv-product-design)
  - [4.1. Style Guidelines.](#41-style-guidelines)
    - [4.1.1. General Style Guidelines.](#411-general-style-guidelines)
    - [4.1.2. Web Style Guidelines.](#412-web-style-guidelines)
  - [4.2. Information Architecture.](#42-information-architecture)
    - [4.2.1. Organization Systems.](#421-organization-systems)
    - [4.2.2. Labeling Systems.](#422-labeling-systems)
    - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
    - [4.2.4. Searching Systems.](#424-searching-systems)
    - [4.2.5. Navigation Systems.](#425-navigation-systems)
  - [4.3. Landing Page UI Design.](#43-landing-page-ui-design)
    - [4.3.1. Landing Page Wireframe.](#431-landing-page-wireframe)
    - [4.3.2. Landing Page Mock-up.](#432-landing-page-mock-up)
  - [4.4. Web Applications UX/UI Design.](#44-web-applications-uxui-design)
    - [4.4.1. Web Applications Wireframes.](#441-web-applications-wireframes)
    - [4.4.2. Web Applications Wireflow Diagrams.](#442-web-applications-wireflow-diagrams)
    - [4.4.3. Web Applications Mock-ups.](#443-web-applications-mock-ups)
    - [4.4.4. Web Applications User Flow Diagrams.](#444-web-applications-user-flow-diagrams)
  - [4.5. Web Applications Prototyping.](#45-web-applications-prototyping)
  - [4.6. Domain-Driven Software Architecture.](#46-domain-driven-software-architecture)
    - [4.6.1. Design-Level EventStorming.](#461-design-level-eventstorming)
    - [4.6.2. Software Architecture Context Diagram.](#462-software-architecture-context-diagram)
    - [4.6.3. Software Architecture Container Diagrams.](#463-software-architecture-container-diagrams)
    - [4.6.4. Software Architecture Components Diagrams.](#464-software-architecture-components-diagrams)
  - [4.7. Software Object-Oriented Design.](#47-software-object-oriented-design)
    - [4.7.1. Class Diagrams.](#471-class-diagrams)
  - [4.8. Database Design.](#48-database-design)
    - [4.8.1. Database Diagrams.](#481-database-diagrams)
- [Capítulo V: Product Implementation, Validation \& Deployment](#capítulo-v-product-implementation-validation--deployment)
  - [5.1. Software Configuration Management.](#51-software-configuration-management)
    - [5.1.1. Software Development Environment Configuration.](#511-software-development-environment-configuration)
    - [5.1.2. Source Code Management.](#512-source-code-management)
    - [5.1.3. Source Code Style Guide \& Conventions.](#513-source-code-style-guide--conventions)
    - [5.1.4. Software Deployment Configuration.](#514-software-deployment-configuration)
  - [5.2. Landing Page, Services \& Applications Implementation.](#52-landing-page-services--applications-implementation)
    - [5.2.1. Sprint 1](#521-sprint-1)
      - [5.2.1.1. Sprint Planning 1.](#5211-sprint-planning-1)
      - [5.2.1.2. Aspect Leaders and Collaborators.](#5212-aspect-leaders-and-collaborators)
      - [5.2.1.3. Sprint Backlog 1.](#5213-sprint-backlog-1)
      - [5.2.1.4. Development Evidence for Sprint Review.](#5214-development-evidence-for-sprint-review)
      - [5.2.1.5. Execution Evidence for Sprint Review.](#5215-execution-evidence-for-sprint-review)
      - [5.2.1.6. Services Documentation Evidence for Sprint Review.](#5216-services-documentation-evidence-for-sprint-review)
      - [5.2.1.7. Software Deployment Evidence for Sprint Review.](#5217-software-deployment-evidence-for-sprint-review)
      - [5.2.1.8. Team Collaboration Insights during Sprint.](#5218-team-collaboration-insights-during-sprint)
    - [5.2.2. Sprint 2](#522-sprint-2)
      - [5.2.2.1. Sprint Planning 2.](#5221-sprint-planning-2)
      - [5.2.2.2. Aspect Leaders and Collaborators.](#5222-aspect-leaders-and-collaborators)
      - [5.2.2.3. Sprint Backlog 2.](#5223-sprint-backlog-2)
      - [5.2.2.4. Development Evidence for Sprint Review.](#5224-development-evidence-for-sprint-review)
      - [5.2.2.5. Execution Evidence for Sprint Review.](#5225-execution-evidence-for-sprint-review)
      - [5.2.2.6. Services Documentation Evidence for Sprint Review.](#5226-services-documentation-evidence-for-sprint-review)
      - [5.2.2.7. Software Deployment Evidence for Sprint Review.](#5227-software-deployment-evidence-for-sprint-review)
      - [5.2.2.8. Team Collaboration Insights during Sprint.](#5228-team-collaboration-insights-during-sprint)
    - [5.2.3. Sprint 3](#523-sprint-3)
      - [5.2.3.1. Sprint Planning 3.](#5231-sprint-planning-3)
      - [5.2.3.2. Aspect Leaders and Collaborators.](#5232-aspect-leaders-and-collaborators)
      - [5.2.3.3. Sprint Backlog 3.](#5233-sprint-backlog-3)
      - [5.2.3.4. Development Evidence for Sprint Review.](#5234-development-evidence-for-sprint-review)
      - [5.2.3.5. Execution Evidence for Sprint Review.](#5235-execution-evidence-for-sprint-review)
      - [5.2.3.6. Services Documentation Evidence for Sprint Review.](#5236-services-documentation-evidence-for-sprint-review)
      - [5.2.3.7. Software Deployment Evidence for Sprint Review.](#5237-software-deployment-evidence-for-sprint-review)
      - [5.2.3.8. Team Collaboration Insights during Sprint.](#5238-team-collaboration-insights-during-sprint)
    - [5.2.4. Sprint 4](#524-sprint-4)
      - [5.2.4.1. Sprint Planning 4.](#5241-sprint-planning-4)
      - [5.2.4.2. Aspect Leaders and Collaborators.](#5242-aspect-leaders-and-collaborators)
      - [5.2.4.3. Sprint Backlog 4.](#5243-sprint-backlog-4)
      - [5.2.4.4. Development Evidence for Sprint Review.](#5244-development-evidence-for-sprint-review)
      - [5.2.4.5. Execution Evidence for Sprint Review.](#5245-execution-evidence-for-sprint-review)
      - [5.2.4.6. Services Documentation Evidence for Sprint Review.](#5246-services-documentation-evidence-for-sprint-review)
      - [5.2.4.7. Software Deployment Evidence for Sprint Review.](#5247-software-deployment-evidence-for-sprint-review)
      - [5.2.4.8. Team Collaboration Insights during Sprint.](#5248-team-collaboration-insights-during-sprint)
  - [5.3. Validation Interviews.](#53-validation-interviews)
    - [5.3.1. Diseño de Entrevistas.](#531-diseño-de-entrevistas)
    - [5.3.2. Registro de Entrevistas.](#532-registro-de-entrevistas)
    - [5.3.3. Evaluaciones según heurísticas.](#533-evaluaciones-según-heurísticas)
  - [5.4. Video About-the-Product.](#54-video-about-the-product)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
  - [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)
  - [Anexo A](#anexo-a)
  - [Anexo B](#anexo-b)

<div style="page-break-after: always;"></div>

# Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 5**

Criterio: La capacidad de funcionar efectivamente en un equipo cuyos miembros juntos proporcionan liderazgo, crean un entorno de colaboración e inclusivo, establecen objetivos, planifican tareas y cumplen objetivos.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 5.

<div align="center">
<table border="1">
  <tr>
  <th>Criterio Específico</th>
  <th>Acciones Realizadas</th>
  <th>Conclusiones</th>
  </tr>

  <tr>
  <th>Trabaja en equipo para proporcionar liderazgo en forma conjunta</th>

  <td>
  <strong>Pumahualcca Garcia, Diego Rodrigo</strong><br>
  AV1:<br>
  Aportó en la elaboración de artefactos en grupo.<br>
  TB1:<br>
  Asumió el desarrollo del registro de drones, sus vistas de detalle y la gestión de rutas, como parte de la distribución de funcionalidades del equipo.
  <br>AV2:<br>
  Asumió el desarrollo del backend de diagnósticos como parte de la distribución de responsabilidades de AV2, aportando el módulo asignado al trabajo conjunto del equipo.<br>

  <strong>Sunio Danilo Landa Sánchez</strong><br>
  AV1:<br>
  Promovió el uso de convenciones para el versionado del proyecto.<br>
  TB1:<br>
  Asumió el módulo de diagnósticos, con generación de datos estáticos y vistas de consulta, para integrar el seguimiento del cultivo en el avance del frontend.
  <br>AV2:<br>
  Asumió el desarrollo del backend de reportes y figuró como Team Leader en el Participant Performance Report de AV2. Su aporte combinó una responsabilidad técnica definida con el rol de liderazgo del equipo.<br>

  <strong>Cano Gomez Yam Antony Gabriel</strong><br>
  AV1:<br>
  Facilitó la realización de hitos durante el proyecto.<br>
  TB1:<br>
  Asumió el registro de cultivos y sus vistas de detalle, relacionando la información de los cultivos con las parcelas de SkyCrop.
  <br>AV2:<br>
  Asumió el desarrollo del backend de parcelas, contribuyendo desde su módulo al objetivo compartido de construir los servicios de SkyCrop para AV2.<br>

  <strong>Jonseck Choque Oliver</strong><br>
  AV1:<br>
  Ayudó en la elaboración de diagramas.<br>
  TB1:<br>
  Asumió el módulo de reportes, con listado y vistas de detalle, como parte de la implementación conjunta de las funcionalidades del sprint.
  <br>AV2:<br>
  Asumió el desarrollo del backend de IAM y notificaciones, aportando al trabajo conjunto en la gestión de identidad y acceso y en las notificaciones del sistema.<br>
  TB2:<br>
  Lideró la expansión integral de operaciones CRUD (<code>PUT</code>/<code>PATCH</code>/<code>DELETE</code>) en los controladores REST de <code>Plots</code>, <code>Crops</code>, <code>Drones</code>, <code>FlightRoutes</code>, <code>Flights</code>, <code>Diagnoses</code> y <code>Reports</code> del backend <code>skycrop-platform</code>, además de las actualizaciones finales de la landing page <code>skycrop-website</code> y la consolidación de la entrega TB2.<br>

  <strong>Luis Sebastián Rubio Ortiz</strong><br>
  AV1:<br>
  Aportó en el diseño de la solución.<br>
  TB1:<br>
  Asumió el registro de parcelas y sus vistas de detalle. Complementó este trabajo con la integración de la mock API, la configuración de despliegue y la actualización del informe.
  <br>AV2:<br>
  Asumió el desarrollo del backend de drones, notificaciones, rutas y vuelos. Su participación complementó la distribución de módulos del equipo e incluyó el área de notificaciones, también asignada a Oliver.<br>

  <strong>Castillo Guevara, Mathias Alejandro</strong><br>
  TB2:<br>
  Asumió el liderazgo técnico en el diseño e implementación de los Bounded Contexts <code>IAM</code> (agregado <code>User</code>, hashing BCrypt, emisión/validación de JWT Bearer, <code>AuthenticationController</code>, <code>UsersController</code>, <code>IamContextFacade</code> y documentación OpenAPI/Scalar) y <code>Subscriptions</code> (agregados <code>SubscriptionPlan</code>, <code>Subscription</code>, <code>Payment</code>, semilla USD, cliente <code>PayPalGateway</code> REST API v2 y controladores <code>SubscriptionPlansController</code>, <code>SubscriptionsController</code> y <code>PaymentsController</code>) en <code>skycrop-platform</code>, liderando su integración completa en <code>skycrop-webapp</code> (cliente <code>IamApi</code>, <code>token-storage.js</code>, interceptor Bearer en <code>BaseApi</code>, <code>session.store.js</code>, SDK <code>@paypal/paypal-js</code> en <code>subscriptions.vue</code> e i18n EN/ES), además de actualizar los tableros en Trello y el informe final.<br>
  </td>

  <td>
  AV1: <br>
  El grupo trabajó en equipo para proponer una solución y diseñarla de forma progresiva.
  <br><br> TB1: <br>
  La distribución de módulos permitió organizar el trabajo conjunto en parcelas, cultivos, drones, diagnósticos y reportes. Las contribuciones se relacionan con el objetivo compartido de presentar una primera versión del frontend y con las evidencias de desarrollo y ejecución del Sprint 2.
  <br><br> AV2: <br>
  En AV2, la distribución de responsabilidades permitió que cada integrante aportara al desarrollo del backend: diagnósticos, parcelas, IAM, notificaciones, reportes, drones, rutas y vuelos. Sunio Danilo Landa Sánchez figura como Team Leader. Estas responsabilidades técnicas y el rol de liderazgo sustentan la contribución individual al trabajo conjunto.
  <br><br> TB2: <br>
  Para la entrega final TB2, Jonseck Choque, Oliver y Castillo Guevara, Mathias Alejandro ejercieron un liderazgo compartido y complementario entre la consolidación CRUD del backend y la landing page (Oliver) y la seguridad IAM con autenticación JWT Bearer, suscripciones y pasarela de pagos PayPal Sandbox integradas con el frontend Vue (Mathias), logrando un ecosistema coherente y operativo entre <code>skycrop-platform</code>, <code>skycrop-webapp</code>, <code>skycrop-website</code> y <code>skycrop-report</code>.
  </td>
  </tr>

  <tr>
  <th>Crea un entorno colaborativo e inclusivo, establece metas, planifica tareas y cumple objetivos.  </th>

  <td>
  <strong>Pumahualcca Garcia, Diego Rodrigo</strong><br>
  AV1:<br>
  Facilitó el reparto de tareas.<br>
  TB1:<br>
  Participó en la distribución de módulos y tomó como responsabilidad el registro de drones, sus detalles y rutas, delimitando su parte del trabajo del Sprint 2.
  <br>AV2:<br>
  Desarrolló el backend de diagnósticos dentro del alcance asignado para AV2. El registro de desempeño señala que cumplió a tiempo, vinculando su responsabilidad individual con el plazo de la entrega conjunta.<br>

  <strong>Sunio Danilo Landa Sánchez</strong><br>
  AV1:<br>
  Proporcionó espacios de trabajo para distintas partes del proyecto.<br>
  TB1:<br>
  Trabajó en el módulo de diagnósticos con datos estáticos, de acuerdo con el alcance definido para esta entrega, diferenciando la simulación del análisis de imágenes del producto propuesto.
  <br>AV2:<br>
  Desarrolló el backend de reportes dentro de la distribución de tareas de AV2. El registro de desempeño señala que cumplió a tiempo, aportando al objetivo de completar los módulos asignados para la entrega.<br>

  <strong>Cano Gomez Yam Antony Gabriel</strong><br>
  AV1:<br>
  Propuso reuniones en equipo para la realización de partes del proyecto.<br>
  TB1:<br>
  Desarrolló las vistas de registro y consulta de cultivos dentro de la distribución acordada, aportando al objetivo de gestionar la información agrícola desde el frontend.
  <br>AV2:<br>
  Desarrolló el backend de parcelas como tarea delimitada dentro del trabajo del equipo. El registro de desempeño señala que cumplió a tiempo, contribuyendo al cumplimiento de la meta común de AV2.<br>

  <strong>Jonseck Choque Oliver</strong><br>
  AV1:<br>
  Aportó en la participación de reuniones.<br>
  TB1:<br>
  Trabajó en el listado y los detalles de reportes, completando su módulo dentro del conjunto de vistas seleccionado para el avance.
  <br>AV2:<br>
  Desarrolló el backend de IAM y notificaciones dentro del alcance asignado. El registro de desempeño señala que cumplió a tiempo; la responsabilidad de notificaciones aparece compartida con Luis Sebastián dentro de la distribución del equipo.<br>
  TB2:<br>
  Planificó y ejecutó las tareas del Sprint Backlog 4 asociadas a los contextos de negocio (<code>UT-09</code> a <code>UT-15</code>, <code>TG-01</code> y <code>TG-03</code>), integrando los cambios mediante Pull Requests en GitFlow y coordinando el cierre técnico del release.<br>

  <strong>Luis Sebastián Rubio Ortiz</strong><br>
  AV1:<br>
  Promovió el trabajo en equipo durante la elaboración del proyecto.<br>
  TB1:<br>
  Organizó los cambios de parcelas y las correcciones del informe en ramas y commits. Incorporó las capturas de ejecución y la documentación de los servicios y del despliegue para relacionar el avance con sus evidencias.
  <br>AV2:<br>
  Desarrolló el backend de drones, notificaciones, rutas y vuelos conforme a las responsabilidades registradas para AV2. El registro de desempeño señala que cumplió a tiempo, aportando los módulos asignados a la entrega del equipo.<br>

  <strong>Castillo Guevara, Mathias Alejandro</strong><br>
  TB2:<br>
  Planificó y cumplió a tiempo las tareas de autenticación, suscripciones, pasarela PayPal Sandbox e integración del Sprint Backlog 4 (<code>UT-01</code> a <code>UT-08</code>, <code>UT-16</code> a <code>UT-19</code> y <code>TG-02</code>), manteniendo comunicación directa para validar compilación y contratos REST, actualizando el seguimiento en Trello (Product Backlog y Sprint Backlog 3) y documentando las evidencias finales en <code>skycrop-report</code>.<br>
  </td>

  <td>
  AV1: <br>
  El grupo coopero en todo momento durante la elaboración del avance, aportando ideas entre sí y ayudandose unos entre otros.
  <br><br> TB1: <br>
  La planificación, el backlog y las evidencias de implementación vinculan las metas del sprint con entregables verificables. La publicación del frontend permite acceder a la primera versión de la aplicación. Las capturas documentan los estados visibles de las vistas y complementan el historial de desarrollo para evaluar el alcance presentado.
  <br><br> AV2: <br>
  El Participant Performance Report de AV2 identifica las tareas de los cinco integrantes y registra que todos cumplieron a tiempo. La asignación explícita de módulos y el cumplimiento del plazo respaldan la organización del trabajo y el logro de los objetivos de la entrega. Este registro aporta evidencia de responsabilidades y cumplimiento; la participación inclusiva se valora junto con las demás evidencias de colaboración del equipo.
  <br><br> TB2: <br>
  En la etapa final TB2, Jonseck Choque, Oliver y Castillo Guevara, Mathias Alejandro mantuvieron un entorno colaborativo e inclusivo mediante GitFlow, Conventional Commits y seguimiento en Trello, completando las 23 tareas planificadas del Sprint 4 (87 horas-persona estimadas), verificando los despliegues en GitHub Pages y Vercel, y cerrando el proyecto con trazabilidad completa entre código, diagramas e informe.
  </td>
  </tr>
</table>
</div>

<div style="page-break-after: always;"></div>

# Capítulo I: Introducción 

## 1.1. Startup Profile 

### 1.1.1. Descripción de la Startup

**GreenTech** es una startup del sector AgTech que desarrolla SkyCrop, una propuesta de software para apoyar el monitoreo de parcelas agrícolas. El proyecto se dirige a pequeños y medianos productores, ingenieros agrónomos y cooperativas agrarias.

La propuesta responde a dificultades relacionadas con el tiempo y el esfuerzo de las inspecciones manuales y con el acceso a herramientas tecnológicas para el seguimiento de los cultivos. Los registros de entrevistas del capítulo II describen estas necesidades y sus diferencias entre agricultores e ingenieros agrónomos.

SkyCrop propone centralizar información de parcelas, cultivos, drones, diagnósticos y reportes. Su objetivo es apoyar la identificación de condiciones que requieren atención, como estrés hídrico, plagas y deficiencias de fertilización. La mejora de productividad y el impacto agronómico se consideran objetivos del producto, sujetos a validación; el avance del Sprint 2 corresponde al frontend integrado con una mock API.

**Misión:**
Proveer a los productores agrícolas de soluciones tecnológicas accesibles y automatizadas para el monitoreo inteligente de sus parcelas, facilitando la detección temprana de anomalías y optimizando el uso de recursos críticos para lograr una agricultura más rentable y sostenible.

**Visión:**
Consolidarse como una empresa *AgTech* líder y referente en Latinoamérica, empoderando a agricultores y cooperativas de todos los tamaños mediante tecnología innovadora que elimine las barreras de entrada a la agricultura de precisión.

### 1.1.2. Perfiles de integrantes del equipo 

| **Integrante** | Jonseck Choque, Oliver |
| :--- | :--- |
| **Código del Estudiante** | U202312912 |
| **Carrera** | Ingeniería de Software |
| **Descripción** | Tiene 21 años y desarrolla proyectos personales de programación desde su ingreso a la universidad. Realiza trabajos independientes de forma ocasional. |
| **Foto** | <img src="resources/imgs/Integrante Oliver.jpeg" alt="Integrante Oliver" width="200"> |

---------------------

| **Integrante** | Castillo Guevara, Mathias Alejandro |
| :--- | :--- |
| **Código del Estudiante** | U202410783 |
| **Carrera** | Ingeniería de Software |
| **Descripción** | Tiene 19 años, estudia Ingeniería de Software, le gusta la programación y le apasiona aprender nuevas tecnologías. |
| **Foto** | <img src="resources/imgs/foto-mathias.png" alt="Castillo Guevara, Mathias Alejandro" width="200"> |

## 1.2. Solution Profile 

### 1.2.1 Antecedentes y problemática 

| 5w & 2H | Descripción|
|---------|------------|
| **What: ¿Cuál es el problema?**| El monitoreo agrícola manual requiere un alto costo de tiempo y esfuerzo físico, debido a la necesidad de supervisar extensas áreas de cultivo de manera constante. A esto se suma la falta de acceso a software comercial de automatización de vuelos de drones y análisis de imágenes agrícolas, debido a su alto costo y naturaleza cerrada, lo que limita la posibilidad de contar con soluciones personalizables y obliga a los agricultores a depender de procesos manuales poco eficientes.|
| **When: ¿Cuándo sucede este problema?**| Durante las revisiones periódicas del terreno, siendo especialmente crítico cuando las plagas, el estrés hídrico o las deficiencias de fertilizante avanzan rápidamente sin ser detectados a tiempo.|
| **Where: ¿Dónde se produce este suceso?** | A lo largo de parcelas y grandes extensiones de terrenos agrícolas, donde la escala del campo hace que las inspecciones humanas sean logísticamente ineficientes.|
| **Who: ¿Quiénes están involucrados?** | Los productores y agricultores que deben gestionar los cultivos, así como el personal encargado de la inspección física en el campo.|
| **Why: ¿Cuál es la causa del problema?** | Las alternativas tecnológicas actuales operan como ecosistemas cerrados y rígidos. Al no integrarse con las dinámicas y necesidades agronómicas específicas de cada cultivo, resultan inoperantes para el entorno real del productor, forzándolo a depender de las inspecciones físicas tradicionales. |
| **How: ¿Qué llevó a la persona a llegar a esta situación?** | Se manifiesta a través del monitoreo manual de las parcelas agrícolas, un proceso que requiere de mucho tiempo y esfuerzo físico, y que a menudo no detecta problemas hasta que están muy avanzados|
| **How Much: ¿Cuánto es el impacto financiero?** | Representa grandes pérdidas de cultivos por la identificación tardía de anomalías, además de los altos costos incurridos en la cantidad de horas necesarias de un trabajador para recorrer la parcela físicamente.|

**Objetivo y alcance de la solución**

SkyCrop busca facilitar el monitoreo de parcelas y la consulta de información sobre los cultivos para agricultores e ingenieros agrónomos. La propuesta comprende el registro de parcelas y cultivos, la planificación de vuelos con drones, el análisis de imágenes y la consulta de mapas, diagnósticos y reportes históricos. Incluye la colaboración entre usuarios con acceso a las parcelas, según las historias del capítulo III.

El proyecto se centra en el software, sin fabricar drones propios. La integración con equipos comerciales depende de sus capacidades y debe verificarse; no se presupone compatibilidad con cualquier modelo. El análisis también depende de la calidad de las imágenes y de los datos disponibles, mientras que la transferencia de información requiere contemplar la conectividad del campo. Las solicitudes de riego, fumigación y control de aves recogidas en las entrevistas quedan sujetas a evaluación y no forman parte del alcance comprometido. Los diagnósticos se plantean como apoyo a la evaluación agronómica.

### 1.2.2 Lean UX Process. 

#### 1.2.2.1. Lean UX Problem Statements.

El monitoreo manual de parcelas requiere tiempo y esfuerzo de los productores y de los ingenieros agrónomos que los asesoran. Los registros de entrevistas describen dificultades para supervisar los cultivos y acceder a información que permita identificar condiciones que requieren atención.

SkyCrop propone apoyar este proceso mediante una plataforma por suscripción que centralice parcelas, planificación de vuelos, diagnósticos, mapas y reportes. La integración con drones comerciales y el análisis de imágenes forman parte de la propuesta del producto y requieren validación técnica. El segmento inicial comprende pequeños y medianos productores, productores asociados a cooperativas e ingenieros agrónomos.

Como criterio propuesto de evaluación, se plantea una tasa de conversión del 25 % a suscripciones de pago durante los primeros seis meses y un uso recurrente de la herramienta de mapeo. Estas metas corresponden a hipótesis de negocio y no a resultados medidos del avance actual.

#### 1.2.2.2. Lean UX Assumptions. 

**Business Assumptions:**
* Se plantea como supuesto que los pequeños y medianos productores agrícolas y las cooperativas agrarias están dispuestos a pagar suscripciones (Básico, Profesional y Corporativo) por una plataforma accesible que se adapte a las necesidades agronómicas específicas de sus terrenos.
* Se plantea como supuesto que el modelo de negocio de SkyCrop será altamente escalable al integrarse con drones comerciales estándar, evitando la necesidad de fabricar hardware propio.
* Se plantea como supuesto que existe un espacio en el mercado para una alternativa abierta, personalizable y de menor costo frente a otras soluciones comerciales
* Se plantea como supuesto que el equipo cuenta con las capacidades técnicas necesarias para desarrollar la planificación automática de vuelos y el procesamiento de imágenes aéreas.

**Business Outcome Assumptions:**
* Se plantea como supuesto que se alcanzará una tasa de conversión del 25% hacia las suscripciones de pago durante los primeros 6 meses.
* Se plantea como supuesto que al menos el 60% de los suscriptores de pago generará como mínimo un mapa del terreno al mes durante los primeros 6 meses, evidenciando un uso recurrente de la plataforma.
* Se plantea como supuesto que se retendrá al menos al 70% de los suscriptores de pago después de los primeros 6 meses.

**User Assumptions:**
* Se plantea como supuesto que los agricultores (pequeños y medianos productores, independientes o asociados a cooperativas) supervisan sus parcelas mediante recorridos físicos y no cuentan con herramientas digitales de monitoreo.
* Se plantea como supuesto que los usuarios tienen acceso a drones comerciales (propios, de la cooperativa o de su ingeniero agrónomo), pero carecen de los conocimientos técnicos o de herramientas de software abiertas para automatizar sus vuelos.
* Se plantea como supuesto que los ingenieros agrónomos atienden varias parcelas o clientes a la vez y necesitan centralizar la información de todas ellas para diagnosticar con mayor rapidez.
* Se plantea como supuesto que los gestores de cooperativas coordinan a varios productores y equipos de trabajo sobre grandes extensiones de terreno.
* Se plantea como supuesto que los usuarios prefieren revisar datos consolidados desde una pantalla antes que realizar inspecciones físicas extenuantes y propensas a errores humanos.

**User Outcome and Benefit Assumptions:**
* Se plantea como supuesto que los usuarios desean detectar a tiempo el estrés hídrico, las plagas o las deficiencias de fertilizante, y que al lograrlo mitigarán la pérdida económica en sus cosechas.
* Se plantea como supuesto que los agricultores desean reducir el tiempo y el esfuerzo físico que dedican a recorrer sus parcelas, y que la plataforma les permitirá supervisarlas desde una pantalla.
* Se plantea como supuesto que los ingenieros agrónomos desean mejorar la precisión de sus diagnósticos y atender más parcelas en menos tiempo, apoyándose en mapas visuales e información histórica.
* Se plantea como supuesto que los gestores de cooperativas desean coordinar de forma colaborativa múltiples parcelas y equipos de trabajo, obteniendo una visión consolidada de toda la extensión.


**Feature Assumptions:**
* Se plantea como supuesto que la funcionalidad de **Planificación automatizada de rutas de vuelo** solucionará la necesidad de trazar y personalizar el recorrido del dron sobre áreas delimitadas sin requerir control manual intensivo.
* Se plantea como supuesto que la funcionalidad de **Generación de mapas visuales del terreno** satisfará la necesidad de procesar imágenes aéreas para resaltar anomalías y la salud general del cultivo.
* Se plantea como supuesto que la funcionalidad de **Análisis avanzado de imágenes** cruzará datos visuales de forma automatizada para diagnosticar problemas agronómicos específicos en los planes superiores.
* Se plantea como supuesto que la funcionalidad de **Historial de cultivos y reportes** respaldará la toma de decisiones mediante el almacenamiento seguro en la nube para comparar ciclos agrícolas estacionales.
* Se plantea como supuesto que la consola de **Gestión multiparcela y multiusuario** ayudará a las cooperativas a organizar de forma colaborativa grandes extensiones de tierra y múltiples equipos de trabajo.
  
#### 1.2.2.3. Lean UX Hypothesis Statements. 

**Hipótesis 1**

*Se plantea como hipótesis alcanzar* una tasa de conversión del 25% hacia las suscripciones de pago de SkyCrop durante los primeros 6 meses
*Si* los agricultores, los ingenieros agrónomos y los gestores de cooperativas
*Alcanzan* una reducción del tiempo y del esfuerzo manual necesarios para planificar vuelos de drones sobre sus parcelas
*Con* la funcionalidad de Planificación automatizada de rutas de vuelo, que permite delimitar áreas y generar automáticamente rutas de vuelo personalizadas.

**Hipótesis 2**

*Se plantea como hipótesis alcanzar* un uso mensual recurrente de la herramienta de mapeo por parte de al menos el 60% de los suscriptores de pago
*Si* los agricultores, los ingenieros agrónomos y los gestores de cooperativas
*Alcanzan* una visualización más rápida y comprensible del estado de sus cultivos y del terreno
*Con* la funcionalidad de Generación de mapas visuales del terreno, que procesa imágenes aéreas y genera mapas visuales que resaltan anomalías en los cultivos.

**Hipótesis 3**

*Se plantea como hipótesis alcanzar* una mayor adopción de las suscripciones Profesional y Corporativo
*Si* los ingenieros agrónomos y los gestores de cooperativas
*Alcanzan* una identificación más temprana de problemas agronómicos como el estrés de los cultivos, las plagas y las deficiencias de fertilizante
*Con* la funcionalidad de Análisis avanzado de imágenes, que analiza automáticamente las imágenes aéreas para identificar anomalías visuales relevantes.

**Hipótesis 4**

*Se plantea como hipótesis alcanzar* una tasa de retención del 70% de los suscriptores de pago después de los primeros 6 meses
*Si* los agricultores, los ingenieros agrónomos y los gestores de cooperativas
*Alcanzan* decisiones mejor informadas al comparar las condiciones históricas de los cultivos con la información de monitoreos anteriores
*Con* la funcionalidad de Historial de cultivos y reportes, que almacena de forma segura la información de monitoreo en la nube y permite comparar entre ciclos agrícolas.

**Hipótesis 5**

*Se plantea como hipótesis alcanzar* una mayor tasa de conversión hacia la suscripción Corporativa
*Si* los gestores de cooperativas y sus equipos
*Alcanzan* una gestión colaborativa más eficiente de múltiples parcelas y usuarios
*Con* la consola de Gestión multiparcela y multiusuario, que permite a las cooperativas organizar múltiples áreas agrícolas y trabajar de forma colaborativa con distintos miembros del equipo.

#### 1.2.2.4. Lean UX Canvas. 
Figura 1
Lean UX Canvas — SkyCrop

![Lean UX Canvas - SkyCrop](resources/imgs/Lean_UX_Canvas-SkyCrop.png)

## 1.3. Segmentos objetivo. 

Los segmentos se distinguen por su actividad y sus necesidades de monitoreo. Las características descritas son una propuesta inicial que se contrasta con las entrevistas del capítulo II; estas no permiten establecer la distribución demográfica o socioeconómica del mercado.

**Segmento Objetivo 1: Agricultores**

**Aspectos demográficos:**
- **Edad:** 20 - 65 años.
- **Nivel socioeconómico:** Media - Baja.
- **Tipo de productor:** Pequeños y medianos productores agrícolas, independientes o asociados a cooperativas.
- **Rubro:** Cultivo de productos agrícolas.
- **Nivel de necesidad:** Alta dependencia del monitoreo constante de sus parcelas para prevenir pérdidas.

**Aspectos geográficos:**
- **Nacionalidad:** Peruana.
- **Zona geográfica:** Rural.

**Aspectos psicográficos:**
- **Motivación:** Evitar pérdidas de cosecha por detección tardía de plagas, estrés hídrico o deficiencias de fertilizante; reducir el esfuerzo físico de la inspección manual.
- **Valores:** La productividad, el ahorro de recursos y la sostenibilidad de sus cultivos.
- **Intereses:** Adopción de tecnología accesible que no requiera grandes inversiones ni conocimientos técnicos avanzados.

---------------

**Segmento Objetivo 2: Ingenieros agrónomos**

**Aspectos demográficos:**
- **Edad:** 25 - 50 años.
- **Nivel socioeconómico:** Media - Alta.
- **Tipo de perfil:** Profesionales independientes o vinculados a cooperativas u asociaciones agrarias.
- **Rubro:** Asesoría técnica y gestión agronómica de cultivos.
- **Nivel de necesidad:** Alta demanda de herramientas de diagnóstico eficientes para atender múltiples parcelas o clientes.

**Aspectos geográficos:**
- **Nacionalidad:** Peruana.
- **Zona geográfica:** Rural / semi-urbana.


**Aspectos psicográficos:**
- **Motivación:** Optimizar su tiempo de supervisión en campo, mejorar la precisión de sus diagnósticos y la calidad de su asesoría técnica.
- **Valores:** El rigor técnico, la eficiencia y la toma de decisiones basada en datos.
- **Intereses:** Herramientas digitales que centralicen información de múltiples parcelas y faciliten diagnósticos visuales confiables.

<div style="page-break-after: always;"></div>

# Capítulo II: Requirements Elicitation & Analysis 

## 2.1. Competidores. 

Se identificaron tres empresas con ofertas similares a la propuesta de GreenTech:

- **Pix4D**: Es una empresa de software de fotogrametría, ofrece varios programas bajo licencia para usarse en varias industrias como en la agricultura. Uno de sus productos es Pix4D fields, un software híbrido de mapeo con drones para el análisis de cultivos y agricultura precisa. 
- **DJI Enterprise**: Es una empresa que ofrece drones y software para drones. Uno de sus programas es DJI Terra, el cual consiste en la reconstrucción de terrenos para la adquisición y procesamiento de datos. Este programa es aplicable a la agricultura, permitiendo programar rutas de vuelo y generar mapas de vegetación para obtener información sobre la salud y crecimiento de los cultivos.
- **Geodrone**: Es una empresa perteneciente al grupo RCP que se basa en la provisión de servicios con drones para inspecciones, limpiezas, captura de datos, agricultura, entre otros. Esta empresa además permite fabricar drones personalizados basándose en necesidades operativas. En su servicio de agricultura, la empresa ofrece análisis de cultivos para la generación de mapas NDVI, de cobertura vegetal o de elevación. Además ofrece riego, control de plagas o cosechas mediante drones.


### 2.1.1. Análisis competitivo. 

<table border="1">
  <tr>
    <th colspan="6">Competitive Analysis Landscape</th>
  </tr>
  <tr>
    <th colspan="2">¿Por qué llevar a cabo este análisis?</th>
    <td colspan="4">
      El análisis compara las ofertas de la competencia para identificar oportunidades de diferenciación y mejoras para SkyCrop. Sus resultados orientan el posicionamiento del producto en el mercado.
    </td>
  </tr>
  
  <tr>
  <tr>
    <th colspan="2" rowspan="2">Empresa</th>
    <th>SkyCrop</th>
    <th>Pix4D</th>
    <th>DJI Enterprise</th>
    <th>Geodrone</th>
  </tr>
  <tr>
    <td>
      <img src="resources/imgs/SkyCrop-Logo.png" alt="Logo SkyCrop" style="max-width: 120px;">
    </td>
    <td>
      <img src="resources/imgs/pix4d-logo.png" alt="Logo Pix4D" style="max-width: 120px;">
    </td>
    <td>
      <img src="resources/imgs/dji-logo.png" alt="Logo DJI Enterprise" style="max-width: 120px; ">
    </td>
    <td>
      <img src="resources/imgs/logo-geodrone.png" alt="Logo Geodrone" style="max-width: 120px; ">
    </td>
  </tr>
  
  <tr>
  <th rowspan = "2">Perfil</th>
    <th>Overview</th>
    <td>Plataforma de gestión y configuración de rutinas de vuelo para drones capaces de generar escaneos en terrenos agrícolas.
    </td>
    <td>Plataforma de venta de licencias de software para la obtención de datos, el análisis de cultivos, creación de mapas y guardado en la nube.
    </td>
    <td>Plataforma de venta de drones y de licencias de software apto para la agricultura, capaz de evaluar la salud de cultivos y generar mapas de vegetación.
    </td>
    <td>Plataforma de servicios de drones para la generación de mapas del terreno, seguimiento de cultivos y elaboración de informes agrícolas.
    </td>
  </tr>
  <tr>
    <th>Ventaja Competitiva</th>
    <td>Enfoque en la agricultura, compatibilidad con la mayoría de drones y almacenamiento de datos históricos y de reportes avanzados.
    </td>
    <td>Alta compatibilidad con la mayoría de drones y análisis avanzado a partir de imágenes para generar prescripciones.
    </td>
    <td>Elaboración y venta de drones especializados en la agricultura junto con un programa de análisis y procesamiento.
    </td>
    <td>Servicios realizados con operadores altamente capacitados, generando varios resultados de alta calidad.
    </td>
  </tr>

  <tr>
  <th rowspan = "2">Perfil de Marketing</th>
    <th>Mercado Objetivo</th>
    <td>Agricultores e Ingenieros agrónomos.
    </td>
    <td>Arquitectos, agricultores, topógrafos, ingenieros, entre otros.
    </td>
    <td>Personal de seguridad pública, agricultores, mineros, arquitectos, entre otros.
    </td>
    <td>Ingenieros civiles, agricultores, inspectores, personal de seguridad, entre otros.
    </td>
  </tr>
  <tr>
    <th>Estrategias de Marketing</th>
    <td>Publicación del producto en redes sociales, demostración de casos de exito y alianzas con agrónomos y empresas.
    </td>
    <td>Demostraciones del software y sus resultados, además del ofrecimiento de pruebas gratuitas.
    </td>
    <td>Presentación de casos de uso, publicación de noticias en redes sociales y ofrecimiento de pruebas gratuitas.
    </td>
    <td>Demostraciones de servicios y sus beneficios, publicación de casos de exito y participación en eventos industriales.
    </td>
  </tr>

  <tr>
  <th rowspan = "3">Perfil de Producto</th>
    <th>Productos & Servicios</th>
    <td>Plataforma que programa rutinas de vuelo, escaneos del terreno y emisión de alertas. Se acompaña de un servicio de guardado en la nube para registrar datos históricos y reportes.
    </td>
    <td>Aplicación de escaneo y mapeo del terreno para el análisis de los cultivos. Permite compartir y guardar datos o informes mediante un servicio en la nube.
    </td>
    <td>Software integrable en drones para la reconstruccion de terrenos en 3D y la generación de mapas de indices de vegetación como NDVI o NDRE.
    </td>
    <td>Servicio de análisis de cultivos, generación de mapas, riego, control de plagas o cosecha mediante drones.
    </td>
  </tr>
  <tr>
    <th>Precios & Costos</th>
    <td>suscripciones mensuales y anuales a partir de $40.
    </td>
    <td>Prueba gratuita y suscripciones mensuales o anuales a partir de $165.
    </td>
    <td>Prueba gratuita y planes anuales a partir de $300.
    </td>
    <td>Cotizable según servicio.
    </td>
  </tr>
    <tr>
    <th>Canales de Distribución</th>
    <td>Mediante aplicación web y aplicación movil
    </td>
    <td>Mediante sitio web
    </td>
    <td>Mediante sitio web y aplicación movil
    </td>
    <td>Mediante sitio web
    </td>
  </tr>

  <tr>
  <th rowspan = "4">Análisis SWOT</th>
    <th>Fortalezas</th>
    <td>Plataforma web accesible desde cualquier dispositivo, guardado de datos históricos en la nube y alta compatibilidad con drones.
    </td>
    <td>Software especializado para diferentes industrias como en la agricultura. Además, tiene un alto rango de sistemas compatibles.
    </td>
    <td>Amplio ecosistema de drones y softwares, además de programas de alta tecnología.
    </td>
    <td>Servicios de alta calidad adaptables a las necesidades de los clientes y alta experiencia en el mercado
    </td>
  </tr>
  <tr>
    <th>Debilidades</th>
    <td>Dependencia de conectividad a la nube para el procesamiento y falta de reconocimiento de la startup.
    </td>
    <td>Alto precio de la aplicación y necesidad de capacitación.
    </td>
    <td>Alto precio de la aplicación y menor enfoque en cuanto a agricultura.
    </td>
    <td>Costo recurrente para los clientes que requieran monitoreo constante.
    </td>
  </tr>
    <tr>
    <th>Oportunidades</th>
    <td>Plataforma diseñada para ser accesible y con mayor enfoque en la agricultura.
    </td>
    <td>Aprovechamiento de las funciones offline en campos de cultivo sin internet o señal, así como el uso eficiente de los insumos ante posibles subidas de precio.
    </td>
    <td>Gran reconocimiento en diferentes industrias y posibles ventas cruzadas con dron y software.
    </td>
    <td>Ahorro para el agricultor al eliminar el costo de adquisición de drones cuyo precio va en aumento.
    </td>
  </tr>
    <tr>
    <th>Amenazas</th>
    <td>Competencia con plataformas similares con mayor experiencia en el mercado.
    </td>
    <td>Las suscripciones de alto precio que ofrece pueden alejar a empresas agrícolas pequeñas.
    </td>
    <td>Sus planes de alto precio, así como la complejidad del software, pueden alejar a empresas agrícolas pequeñas.
    </td>
    <td>Posibles problemas con la disponibilidad de los proveedores de servicios.
    </td>
  </tr>
</table>

### 2.1.2. Estrategias y tácticas frente a competidores.

El análisis competitivo orienta las siguientes estrategias propuestas para SkyCrop:

- **Enfoque agrícola:** Priorizar las necesidades de monitoreo de cultivos de agricultores e ingenieros agrónomos mediante información de parcelas, diagnósticos y reportes.
- **Suscripciones diferenciadas:** Organizar las funcionalidades en planes con distintos alcances para atender las necesidades de productores, profesionales y cooperativas. Los precios y la disposición de pago deben contrastarse con el segmento objetivo.
- **Uso ante conectividad limitada:** Evaluar qué consultas y registros pueden realizarse sin conexión y cómo se sincronizarían al recuperar acceso a internet. Esta estrategia responde al contexto de trabajo en campo y no describe una capacidad acreditada por las capturas del Sprint 2.

## 2.2. Entrevistas. 

### 2.2.1. Diseño de entrevistas. 

El diseño de entrevistas comprende preguntas principales dirigidas a los segmentos objetivo y preguntas complementarias para obtener información adicional.
La entrevista incluye una presentación de la propuesta de SkyCrop para brindar contexto a los participantes.
Al comenzar la entrevista, se realizarán preguntas cortas para recaudar información básica del entrevistado, como su nombre, edad y distrito de residencia. Luego de esto, se realizarán las preguntas principales.

**Preguntas para el segmento 1: Agricultores**

1. ¿Cómo es el terreno donde cultiva? ¿Cómo lo monitorea?
2. ¿Qué herramientas suele usar para el monitoreo? ¿Qué información obtienes?
3. ¿Cuál es la mayor dificultad que enfrenta al realizar el monitoreo? ¿Qué otras dificultades encuentra? 
4. ¿Qué problemas suele encontrar en su cultivo? Cuéntenos como los suele resolver.
5. ¿Qué información de sus cultivos le gustaría conocer de forma sencilla?
6. ¿Alguna vez ha usado drones agrícolas u otras tecnologías? Cuéntenos sobre su experiencia y como las ha usado.
7. ¿Qué piensa que debería ser capaz de hacer un dron agrícola para que le sea útil en su trabajo?
8. Imagina un sistema que gestione a los drones que podría haber en tu terreno, ¿Qué espera que pudiera hacer tal sistema?
9. En este caso, el sistema obtiene información de los drones que realizan escaneos de sus cultivos, ¿Cómo le gustaría recibir y visualizar aquella información?
10. ¿Qué problemas piensa que tendría ese sistema en su terreno?
11. ¿Qué funcionalidades piensa que debería tener aquel sistema para que usted pague por ella para usarla en su trabajo?

**Preguntas para el segmento 2: Ingenieros Agrónomos**

1. ¿Qué cultivos y terrenos suele asesorar? Cuéntenos sobre ellos.
2. ¿Cómo monitorea los cultivos? ¿Qué información obtiene?
3. ¿Qué datos o indicadores considera importantes a la hora de evaluar un cultivo?
4. ¿Qué dificultades en su trabajo suele encontrar al asesorar cultivos o terrenos?
5. ¿Qué problemas del cultivo considera que se deberían detectar a tiempo? ¿Usted como los detecta?
6. ¿Qué información le gustaría obtener mediante drones agrícolas? ¿Cómo le ayudaría tal información?
7. ¿Cómo le gustaría que se le presente la información obtenida?
8. Imagine un sistema que controle a tales drones agrícolas, le ayude a planificar rutinas de vuelo y muestre la información recogida, ¿Qué factores tendría en cuenta para decidir si lo usaría en su trabajo?
9. ¿Qué trabajos dejaría que el sistema hiciera automáticamente y cuáles los haría manualmente?
10. ¿Qué funcionalidades piensa que debería tener el sistema para que pague por él y lo incorpore en su trabajo?

### 2.2.2. Registro de entrevistas. 
*Registro de entrevistas — Segmento 1*

**Entrevista 1**

| Campo | Detalle |
| :--- |:-------|
| **Nombre** | Drago Duarte  |
| **Edad** | 26 años   |
| **Distrito** | Huancayo    |
| **Duración** | 6:56 min     |
| **Timing** | Inicia 00:00 - Termina 06:56 |
| **Enlace** | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O) |

<div align="center">
<img src="resources/imgs/chapter_2/entrevista1_segmento1.png" alt="Entrevista 1 - Segmento 1" width="600">
</div>

**Resumen**:  
En esta entrevista, Drago, un agricultor que gestiona una parcela mediana en una zona rural, comparte los desafíos diarios del campo. Destaca que el mayor problema actual es el alto costo de tiempo y el gran esfuerzo físico que requiere el monitoreo manual, lo que provoca que detecte problemas críticos como el estrés hídrico, plagas y falta de fertilizantes cuando el daño ya es irreversible. También menciona que no aprovecha los drones por su falta de conocimientos en programación y porque el software comercial es muy costoso e inflexible. Explica que le gustaría visualizar la salud de su cultivo de forma rápida y comprensible desde una pantalla para evitar recorrer el terreno a ciegas. Finalmente, describe su sistema ideal y afirma que pagaría una suscripción por una plataforma que genere rutas de vuelo automatizadas y mapas visuales de anomalías, resaltando que la herramienta debe estar preparada para lidiar con la conectividad intermitente a internet propia de las zonas rurales.

---
**Entrevista 2**

| Campo | Detalle |
| :--- | :--- |
| **Nombre** | Masaru Nikaido |
| **Edad** | 27 |
| **Distrito** | Huaral |
| **Duración** | 7:20 min |
| **Timing** | Inicia 06:56 - Termina 14:16 |
| **Enlace** | [Entrevista] (https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O)|

<div align="center">
<img src="resources/imgs/chapter_2/entrevista2_segmento1.jpeg" alt="Entrevista 2 - Segmento 1" width="600">
</div>

**Resumen**:
En esta entrevista, Masaru Nikaido comparte su experiencia en el monitoreo de sus cultivos, que realiza principalmente mediante recorridos presenciales y observación directa para identificar problemas de riego, plagas y enfermedades. Señala que una de sus principales dificultades es el tiempo que requiere revisar todo el terreno y detectar los problemas antes de que se agraven. Muestra interés en el uso de drones agrícolas que recorran el terreno automáticamente, recopilen información de los cultivos e identifiquen las zonas que necesitan atención. Asimismo, considera que un sistema de gestión de drones debería permitir programar recorridos, visualizar la información en un mapa sencillo, recibir alertas y consultar un historial del estado de los cultivos. Finalmente, indica que estaría dispuesto a pagar por una solución de este tipo si le permite ahorrar tiempo, detectar problemas de manera temprana y reducir posibles pérdidas en su producción.

---
**Entrevista 3**

| Campo | Detalle |
| :--- | :--- |
| **Nombre** | Higidio Pumahualcca |
| **Edad** | 61 |
| **Distrito** | Villa Maria del Triunfo |
| **Duración** | 7:22 min |
| **Timing** | Inicia 14:16 - Termina 21:38 |
| **Enlace** | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O) |

<div align="center">
<img src="resources/imgs/chapter_2/entrevista3_segmento1.jpg" alt="Entrevista 3 - Segmento 1" width="600">
</div>

**Resumen**:
En esta entrevista, Higidio Pumahualcca comparte su experiencia y las formas que utiliza para realizar el monitoreo de sus cultivos. Actualmente, realiza principalmente recorridos presenciales y observación directa del terreno para identificar posibles problemas relacionados con las plagas y el riego. A partir de estas observaciones, verifica el estado de los cultivos y busca solucionar los problemas de acuerdo con su experiencia. Sin embargo, señala que esta actividad puede resultar cansada y que, en algunas ocasiones, presenta dificultades debido a la falta de tiempo para supervisar constantemente todo el terreno.
Asimismo, menciona que otro problema frecuente es la presencia de aves en determinadas zonas, ya que estas pueden alimentarse de los cultivos y ocasionar pérdidas en la producción. Ante esta situación, considera que sería de gran utilidad contar con un sistema que permita realizar un monitoreo constante de los cultivos mediante drones. También muestra interés en que los drones puedan contribuir a la seguridad de los cultivos, por ejemplo, detectando y ahuyentando a las aves cuando se aproximen a determinadas zonas.
Además, considera beneficioso que los drones puedan realizar otras actividades de manera automatizada, como el riego y la fumigación, especialmente cuando detecten que los cultivos requieren atención. Respecto al acceso a la información, señala que el celular sería el medio más conveniente para consultar el estado de sus cultivos y recibir información del sistema. También considera importante que los drones puedan funcionar sin conexión a Internet, debido a que en las zonas de cultivo suele existir poca o nula disponibilidad de Wi-Fi.
Finalmente, Higidio Pumahualcca manifiesta que estaría dispuesto a pagar por una solución que integre funciones de monitoreo, riego, fumigación y seguridad de los cultivos, especialmente si el sistema también permite detectar posibles pérdidas o problemas de manera anticipada. En general, muestra interés en una herramienta que le permita reducir el esfuerzo del monitoreo presencial, ahorrar tiempo y mejorar el control de sus cultivos.

---

*Registro de entrevistas — Segmento 2*

**Entrevista 1**

| Campo     | Detalle   |
|:------------|:-----|
| **Nombre**       | Yamil Tejada |
| **Edad**         | 25 años     |
| **Departamento** | Apurtimac     |
| **Duración**     | 4:53 min      |
| **Timing** | Inicia 21:38 - Termina 26:31 |
| **Enlace**       | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O)|

<div align="center">
<img src="resources/imgs/chapter_2/entrevista1_segmento2.png" alt="Entrevista 1 - Segmento 2" width="600">
</div>

**Resumen**:  
Yamil, un ingeniero agrónomo de 25 años que vive en apurimac,el  comparte sus conocimientos y desafíos al asesorar parcelas agrícolas y cooperativas. Destaca que su mayor dificultad es el tiempo que toma supervisar físicamente el campo para poder realizar diagnósticos agronómicos a tiempo, buscando identificar problemas como el estrés hídrico y las plagas. Menciona que las tecnologías modernas, como el análisis de imágenes aéreas, suelen tener precios prohibitivos o están restringidas a hardware específico, limitando su adopción. Explica que le gustaría usar un sistema que le permita trazar rutas de vuelo automáticas para drones estándar y cruzar datos visuales de las anomalías para optimizar sus tiempos de revisión. Finalmente, describe un plan ideal por el cual pagaría de forma profesional, el cual debería incluir reportes estacionales en la nube, un historial para comparar ciclos y una herramienta administrativa para gestionar el monitoreo colaborativo en múltiples terrenos.

---
**Entrevista 2**

| Campo    | Detalle      |
|:---------|:--------|
| **Nombre**       | Ana Patricio    |
| **Edad**         | 25 años        |
| **Departamento** | Cusco          |
| **Duración**     | 5:06 min       |
| **Timing** | Inicia 26:31 - Termina 31:37 |
| **Enlace**       | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O) |

<div align="center">
<img src="resources/imgs/chapter_2/entrevista2_segmento2.png" alt="Entrevista 2 - Segmento 2" width="600">
</div>

**Resumen**:  
En esta entrevista, Ana Camila Patricio, una ingeniera agrónoma de 25 años residente en Cusco, comparte sus desafíos al brindar asesoría técnica a pequeños productores y cooperativas agrarias. Destaca que su mayor frustración es la imposibilidad de estar en todas las parcelas a la vez y el gran desgaste físico que supone realizar inspecciones a pie bajo el sol, ya que solo puede procesar realmente la información cuando llega a su laptop. También menciona que, si bien conoce tecnologías para detectar problemas como el estrés hídrico o plagas a tiempo, las opciones comerciales actuales son ecosistemas cerrados con licencias carísimas. Explica que le urge una herramienta digital que funcione con drones estándar, que sea capaz de operar sin conexión a internet por la mala señal rural y que automatice la generación de mapas visuales, permitiéndole a ella enfocarse exclusivamente en tomar las decisiones. Finalmente, describe un sistema ideal por el cual pagaría un plan corporativo, el cual debe incluir un historial en la nube para comparar ciclos estacionales y una consola para gestionar colaborativamente múltiples parcelas y usuarios.

---
**Entrevista 3**

| Campo            | Detalle              |
|:-----------------|:---------------------|
| **Nombre**       | Suzy Vásquez Navarro |
| **Edad**         | 48 años              |
| **Departamento** | Ate                  |
| **Duración**     | 14:26 min            |
| **Timing** | Inicia 31:38 - Termina 46:05 |
| **Enlace**       | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O) |

<div align="center">
<img src="resources/imgs/chapter_2/entrevista3_segmento2.jpg" alt="Entrevista 2 - Segmento 2" width="600">
</div>

**Resumen**:  
Suzy Vásquez, de 48 años, es una ingeniera agrónoma que describe su trabajo en esta entrevista. En su trabajo ella asesora a productores y agroexportadores, revisando varios cultivos con diferentes hortalizas de invierno o de verano.
Ella cuenta que el monitoreo de los cultivos que realiza depende de los clientes que asesora y del cultivo, algunos procesos que realiza es la toma de muestras, recorridos por el campo en diferentes formas, el control de plantas al azar por hectárea y la colocación de trampas para plagas. Los datos que suele recolectar son la humedad del suelo, la concentración de nutrientes, el pH, la etapa de desarrollo de los cultivos y el ambiente.
Nos cuenta también sus dificultades, tales como la resistencia de los clientes agricultores por sus costumbres, los casos donde no se realiza un estudio del suelo y lo largo que puede ser un monitoreo al trabajar con varias hectáreas.
La entrevistada no trabajó mucho con drones, pero contó que le gustaría que el sistema pueda capturar imágenes del campo con gran resolución, precisión y claridad, además de que pueda moverse a través de 10 o más hectáreas para tomar imágenes automáticamente y contar con otras funciones como aplicación de fertilizantes o riego.
En tales imágenes ella espera que se noten los manchados en los cultivos generados por diversos factores como el ambiente, estrés o plagas. Además, espera que se pueda visualizar como es el desarrollo de las plantas, su densidad por hectárea y la homogeneidad del riego.

---
### 2.2.3. Análisis de entrevistas. 

El análisis se elabora a partir de los datos y resúmenes del [registro de entrevistas](#222-registro-de-entrevistas), agrupados en los dos segmentos objetivo de SkyCrop: agricultores e ingenieros agrónomos. Se identifican características demográficas, prácticas actuales, dificultades, necesidades y expectativas para sustentar los arquetipos y orientar las decisiones de diseño.

**Base de análisis y criterio de interpretación**

Se consideran seis registros con resumen: tres de agricultores y tres de ingenieros agrónomos. Esta actualización incorpora la entrevista de Higidio Pumahualcca al análisis del primer segmento. Los códigos de la siguiente tabla permiten identificar la fuente de cada hallazgo dentro de esta sección; no representan entrevistas adicionales.

| Código | Segmento y registro de origen | Participante | Edad | Ubicación consignada en el registro |
| :--- | :--- | :--- | :--- | :--- |
| A1 | Agricultores, entrevista 1 | Drago Duarte | 26 años | Huancayo |
| A2 | Agricultores, entrevista 2 | Masaru Nikaido | 27 años | Huaral |
| A3 | Agricultores, entrevista 3 | Higidio Pumahualcca | 61 años | Villa María del Triunfo |
| G1 | Ingenieros agrónomos, entrevista 1 | Yamil Tejada | 25 años | Apurímac |
| G2 | Ingenieros agrónomos, entrevista 2 | Ana Patricio | 25 años | Cusco |
| G3 | Ingenieros agrónomos, entrevista 3 | Suzy Vásquez Navarro | 48 años | Ate |

Las ubicaciones se presentan como procedencia registrada, sin asumir que todas corresponden al mismo nivel geográfico. Es necesario precisar el distrito de los registros que solo identifican un departamento.

Para cada hallazgo se cuenta una sola vez cada registro cuyo resumen lo menciona explícitamente. El porcentaje se calcula como **registros que mencionan el hallazgo / registros disponibles del segmento × 100**, redondeado a un decimal cuando corresponde. Un mismo registro puede sustentar varios hallazgos, por lo que los porcentajes de las filas no se suman. La ausencia de una mención no se interpreta como rechazo, desconocimiento o ausencia de la necesidad.

Los resultados describen únicamente estos resúmenes y no constituyen estimaciones del mercado ni una revisión directa de las grabaciones. Con la incorporación de A3 se dispone de tres registros con resumen por segmento, alcanzando el mínimo solicitado para el análisis. Esto no cierra la verificación de las evidencias: siguen pendientes metadatos, enlaces y tiempos de las grabaciones.

**Segmento 1: agricultores — tres registros disponibles**

Los participantes registrados tienen 26, 27 y 61 años y proceden de Huancayo, Huaral y Villa María del Triunfo, respectivamente. Dos de los tres registros (66,7 %) corresponden a personas de 26 y 27 años y uno de tres (33,3 %) a una persona de 61 años. La edad de A3 supera el límite de 55 años planteado inicialmente. Por ello, en 1.3 se retira ese rango como criterio de segmentación y se mantiene el énfasis en la actividad agrícola y las necesidades de monitoreo. Las edades y ubicaciones caracterizan a los participantes disponibles; no permiten establecer por sí solas el perfil demográfico de todos los agricultores a los que se dirige SkyCrop.

| Dimensión | Hallazgo identificado en los resúmenes | Registros de sustento | Frecuencia y porcentaje |
| :--- | :--- | :--- | :--- |
| Hábitos actuales | El monitoreo se realiza manualmente o mediante recorridos presenciales del terreno. | A1, A2, A3 | 3 de 3 (100 %) |
| Dificultades y frustraciones | El tiempo que requiere supervisar el terreno constituye una dificultad para el monitoreo. | A1, A2, A3 | 3 de 3 (100 %) |
| Necesidades de información | Se busca visualizar el estado del cultivo de forma sencilla para reconocer las zonas que necesitan atención. | A1, A2 | 2 de 3 (66,7 %) |
| Expectativas tecnológicas | Se expresa interés en automatizar recorridos o rutas de drones para monitorear los cultivos. | A1, A2 | 2 de 3 (66,7 %) |
| Barreras de adopción | El costo y la rigidez del software, junto con la falta de conocimientos de programación, limitan el aprovechamiento de drones. | A1 | 1 de 3 (33,3 %) |
| Conectividad | Se señala conectividad limitada en las zonas de cultivo y se solicita que la solución contemple esa condición. | A1, A3 | 2 de 3 (66,7 %) |
| Seguimiento | Se solicita recibir alertas y consultar un historial del estado de los cultivos. | A2 | 1 de 3 (33,3 %) |
| Dispositivo de consulta | Se identifica el celular como el medio más conveniente para consultar el estado de los cultivos y recibir información. | A3 | 1 de 3 (33,3 %) |
| Riesgos del cultivo | Se identifica la presencia de aves como causa de pérdidas y se propone detectarlas y ahuyentarlas con drones. | A3 | 1 de 3 (33,3 %) |
| Actividades adicionales | Se solicita automatizar riego y fumigación mediante drones. | A3 | 1 de 3 (33,3 %) |
| Disposición declarada de pago | Se manifiesta disposición a pagar por una solución con las capacidades descritas en cada resumen; en A3, la propuesta incluye monitoreo, riego, fumigación y seguridad. | A1, A2, A3 | 3 de 3 (100 %) |

El patrón compartido es la necesidad de reducir el tiempo de supervisión y conocer los problemas del cultivo oportunamente (A1, A2, A3). Para el diseño, esto orienta a presentar primero el estado de la parcela y la información que ayude a decidir dónde intervenir. A1 y A2 solicitan visualizaciones sencillas y automatización de recorridos; A3 aporta una preferencia explícita por consultar desde el celular. Su resumen no especifica mapas ni planificación de rutas, por lo que no se lo contabiliza en esas dos filas. Tampoco se puede concluir que los tres participantes sean propietarios de drones o tengan la misma experiencia tecnológica.

Las barreras de costo y conocimientos técnicos están documentadas en A1; el interés en alertas e historial, en A2. A1 y A3 mencionan problemas de conectividad, pero sus solicitudes tienen distinto alcance: A1 plantea que la herramienta contemple una conexión intermitente y A3 pide que los drones funcionen sin Internet. Esto no demuestra que exista una implementación offline ni que ambos describan el mismo funcionamiento técnico.

A3 amplía las necesidades identificadas con el control de aves, el riego y la fumigación. Estas solicitudes requieren evaluación de alcance y no se incorporan automáticamente como capacidades comprometidas de SkyCrop. Aunque los tres registros expresan disposición de pago, A3 la refiere a una solución que reúne esas funciones adicionales; no se puede asumir que pagaría por una oferta limitada al monitoreo. Ninguna de estas declaraciones acredita una compra, un precio aceptado o una tasa de conversión.

**Segmento 2: ingenieros agrónomos — tres registros disponibles**

Dos participantes tienen 25 años, equivalentes a 2 de 3 registros (66,7 %), y una participante tiene 48 años, equivalente a 1 de 3 (33,3 %). Las procedencias consignadas son Apurímac, Cusco y Ate. La edad de G3 supera el límite de 45 años planteado inicialmente. Por ello, en 1.3 se retira ese rango como criterio de segmentación y se mantiene el énfasis en la asesoría agronómica y las necesidades de información.

| Dimensión | Hallazgo identificado en los resúmenes | Registros de sustento | Frecuencia y porcentaje |
| :--- | :--- | :--- | :--- |
| Ocupación y contexto | Se asesora a productores agrícolas, cooperativas o agroexportadores en el seguimiento de cultivos. | G1, G2, G3 | 3 de 3 (100 %) |
| Dificultades de trabajo | El tiempo necesario para supervisar parcelas o extensiones de cultivo dificulta el monitoreo. | G1, G2, G3 | 3 de 3 (100 %) |
| Necesidades de información | Se expresa interés en imágenes o mapas que permitan identificar anomalías o evaluar el estado del cultivo. | G1, G2, G3 | 3 de 3 (100 %) |
| Barreras de adopción | Se señalan costos elevados o restricciones de las tecnologías disponibles para el análisis agrícola. | G1, G2 | 2 de 3 (66,7 %) |
| Automatización | Se solicita automatizar rutas, generación de mapas o captura de imágenes mediante drones. | G1, G2, G3 | 3 de 3 (100 %) |
| Seguimiento histórico | Se solicita un historial para comparar ciclos o información estacional de los cultivos. | G1, G2 | 2 de 3 (66,7 %) |
| Colaboración | Se plantea gestionar de manera colaborativa varios terrenos o usuarios. | G1, G2 | 2 de 3 (66,7 %) |
| Conectividad | Se solicita operar sin conexión ante la mala señal disponible en zonas rurales. | G2 | 1 de 3 (33,3 %) |
| Dispositivos | Se menciona el uso de laptop para procesar la información obtenida durante el trabajo de campo. | G2 | 1 de 3 (33,3 %) |
| Prácticas técnicas | Se describen toma de muestras, revisión de plantas, trampas para plagas y recolección de datos del suelo y del cultivo. | G3 | 1 de 3 (33,3 %) |
| Frustraciones de adopción | Se menciona la resistencia de algunos agricultores a modificar sus prácticas habituales. | G3 | 1 de 3 (33,3 %) |
| Disposición declarada de pago | Se expresa disposición a pagar por un plan con las capacidades descritas en el resumen. | G1, G2 | 2 de 3 (66,7 %) |

El objetivo compartido es contar con información que facilite la evaluación de cultivos atendidos profesionalmente (G1, G2, G3). Los reportes históricos y la colaboración entre usuarios reciben sustento específico de G1 y G2, por lo que orientan la propuesta de seguimiento de varias parcelas. El uso de laptop y la necesidad de operación sin conexión están documentados en G2; no se generalizan a todos los agrónomos entrevistados.

G3 aporta prácticas de observación y medición que ayudan a precisar qué información resulta útil: humedad del suelo, nutrientes, pH, etapa de desarrollo, manchas en plantas y homogeneidad del riego. Estas menciones expresan necesidades de evaluación agronómica; no prueban que todas esas variables puedan obtenerse de una imagen aérea ni que ya sean capacidades implementadas de SkyCrop. Su solicitud adicional de fertilización o riego mediante drones requiere evaluación de alcance y no se asume como un compromiso del producto.

**Relación de los hallazgos con los User Personas**

Los resultados permiten sustentar parte de las metas y dificultades de [Alfonso Román e Ignacio Rojas](#231-user-personas). Ambos son arquetipos utilizados para el diseño, no participantes adicionales de las entrevistas. La siguiente relación distingue los atributos respaldados de aquellos que todavía requieren evidencia.

| Arquetipo | Características que encuentran sustento en los registros | Fuentes | Aspectos de la ficha pendientes de sustento |
| :--- | :--- | :--- | :--- |
| Alfonso Román — agricultor | Necesidad de conocer el estado del cultivo y detectar riesgos oportunamente; dificultad por el tiempo de monitoreo; barreras de costo y conocimientos técnicos. El uso de celular para consultar información encuentra sustento en A3. | A1, A2 y A3 para monitoreo y detección; A1 para costo y conocimientos; A3 para consulta desde celular. | Edad de 36 años, procedencia de Huánuco, estado civil, composición familiar, ingreso de S/ 1500, marcas, navegadores, sistemas operativos, otros canales y puntuaciones de habilidades. La preferencia por celular está documentada solo en A3 y no valida el resto de los dispositivos o canales de la ficha. |
| Ignacio Rojas — ingeniero agrónomo | Asesoría a productores, necesidad de información para evaluar cultivos, dificultades por el tiempo de supervisión, barreras de acceso a tecnología y resistencia de algunos clientes a cambiar prácticas. | G1, G2 y G3 para asesoría e información; G1 y G2 para barreras tecnológicas; G3 para resistencia al cambio. | Edad de 26 años, procedencia de Áncash, estado civil, ingreso de S/ 2500, marcas, navegadores, sistemas operativos, preferencia general por canales y puntuaciones de habilidades. El uso de laptop solo está documentado en G2. |

Los resúmenes no permiten identificar marcas, navegadores, sistemas operativos o canales digitales predominantes en ninguno de los dos segmentos. El celular aparece como dispositivo de consulta preferido en A3 y la laptop como herramienta de trabajo en G2; ninguna mención demuestra una preferencia general del segmento ni el uso de aplicaciones concretas como WhatsApp. Tampoco se respaldan las etiquetas de personalidad ni los porcentajes de habilidades de las fichas. Esos atributos deben confirmarse mediante información recogida en las entrevistas o identificarse como decisiones de modelado pendientes de validación. La cifra «Mercado 50 %» de ambas fichas no se deriva de este análisis: disponer de tres registros por segmento tampoco demuestra una participación de mercado equivalente.

**Síntesis y actualización del análisis**

Ambos segmentos comparten dificultades por el tiempo de monitoreo e interés en obtener información del cultivo con apoyo de drones. En los registros de agricultores, el énfasis está en conocer el estado de sus cultivos y detectar problemas; A3 añade la consulta desde el celular y actividades adicionales que requieren delimitar el alcance. En los de agrónomos, se incorpora el contexto de asesorar a distintos productores y, en G1 y G2, comparar información histórica y colaborar en varios terrenos. Estas diferencias orientan la organización de las vistas y de la información, pero no bastan por sí solas para definir permisos exclusivos de cada rol.

La tercera entrevista de agricultores ya está incorporada y las frecuencias se calcularon sobre tres registros por segmento. Para cerrar la documentación de AV1 se deben completar los metadatos pendientes —entre ellos, la duración y el enlace de Masaru— y verificar los enlaces y tiempos de las grabaciones, incluido el enlace compartido por los registros de Ana y Suzy. También es necesario ampliar los resúmenes con los datos realmente recogidos que sustenten los atributos aún no respaldados de las personas. Las conclusiones se mantienen como una síntesis de los registros textuales disponibles, sin afirmar representatividad del mercado ni resultados de validación del producto.

## 2.3. Needfinding. 

### 2.3.1. User Personas. 

Se presentan los arquetipos Alfonso Román, para agricultores, e Ignacio Rojas, para ingenieros agrónomos. Su propósito es orientar las decisiones de diseño según las actividades, metas y dificultades de ambos segmentos. Son representaciones compuestas para el proyecto y no corresponden a dos entrevistados adicionales.

La trazabilidad de sus características se establece a partir del [análisis de las seis entrevistas registradas](#223-análisis-de-entrevistas). Se utilizan los códigos A1–A3 para Drago Duarte, Masaru Nikaido e Higidio Pumahualcca, y G1–G3 para Yamil Tejada, Ana Patricio y Suzy Vásquez Navarro. Las menciones individuales se mantienen identificadas para evitar atribuir a todo un segmento una preferencia expresada por una sola persona.

**Relación con el análisis de la competencia**

La comparación de Pix4D, DJI Enterprise y Geodrone documentada en [2.1.1. Análisis competitivo](#211-análisis-competitivo) y las [estrategias propuestas en 2.1.2](#212-estrategias-y-tácticas-frente-a-competidores) aportan ejes para evaluar la propuesta: enfoque agrícola, costo de acceso, complejidad de uso, información del cultivo y continuidad ante conectividad limitada. Estos ejes se contrastan con los testimonios: A1 menciona barreras de costo y conocimientos; G1 y G2, costos y restricciones tecnológicas; A1, A3 y G2, dificultades de conectividad con solicitudes de distinto alcance.

Esta relación orienta propuestas de diseño, como presentar información comprensible, explicar las capacidades de cada plan y distinguir qué operaciones requieren conexión. No demuestra que los entrevistados usen las marcas comparadas ni valida precios, compatibilidad de equipos o ventajas comerciales de SkyCrop. Las características personales se sustentan en los registros de entrevistas; la comparación competitiva ayuda a evaluar cómo responder a sus necesidades.

**Estado de las fichas**

Las capturas de UXPressia corresponden a la versión de trabajo existente. Las tablas siguientes explican qué necesidades encuentran sustento y qué decisiones se proponen a partir de ellas; estas decisiones aún deben validarse con usuarios. Los atributos sin respaldo identificados en 2.2.3 —edades y ubicaciones asignadas a los arquetipos, ingresos, estado civil, datos familiares, marcas, navegadores, sistemas operativos, personalidad y puntuaciones de habilidades— quedan pendientes de confirmación o corrección en las fichas. Las frases representativas tampoco se consideran citas textuales de los participantes sin una referencia verificable.

**La indicación «Mercado 50 %» de ambas imágenes no tiene sustento documentado y debe retirarse de su próxima versión.** Tener tres entrevistas por segmento no permite estimar su participación de mercado. Esa cifra se excluye de las conclusiones y de la priorización del producto.

**User Persona 1 - Segmento: Agricultores**

Alfonso representa al agricultor que supervisa sus cultivos y necesita reconocer problemas oportunamente, con menor esfuerzo y tiempo de revisión. Los registros A1, A2 y A3 respaldan ese contexto de trabajo. Las barreras de conocimientos técnicos se apoyan específicamente en A1 y no se generalizan a los tres agricultores.

| Necesidad representada o aporte para el arquetipo | Sustento en entrevistas | Implicación propuesta para el diseño |
| :--- | :--- | :--- |
| Conocer el estado del cultivo y detectar problemas oportunamente. | A1, A2 y A3 describen monitoreo presencial y dificultades de tiempo; A1 y A2 solicitan información visual sencilla. | Priorizar el estado de la parcela y la información que ayude a decidir qué zona revisar. |
| Acceder a herramientas comprensibles y considerar el costo de adopción. | A1 identifica limitaciones por costos, rigidez del software y falta de conocimientos de programación. | Usar lenguaje agrícola, explicar los pasos de cada tarea y comunicar las capacidades incluidas en cada plan. |
| Consultar información desde el celular. | A3 lo identifica como el medio más conveniente para conocer el estado de sus cultivos. | Diseñar una experiencia web adaptable al celular; esta mención no acredita una marca, sistema operativo o navegador preferido. |
| Dar seguimiento a cambios del cultivo. | A2 solicita alertas e historial. | Facilitar la revisión cronológica de información y distinguir las novedades que requieren atención. |

Las solicitudes de A3 sobre control de aves, riego y fumigación amplían los temas que deben evaluarse con el segmento, pero no se convierten automáticamente en funciones comprometidas de SkyCrop. Su disposición de pago está vinculada a esa propuesta más amplia.

![User Persona Agricultor](resources/imgs/user-persona-alfonso.png)

**User Persona 2 - Segmento: Ingenieros agrónomos**

Ignacio representa al profesional que asesora a productores y necesita información para evaluar cultivos y fundamentar sus decisiones. G1, G2 y G3 respaldan ese contexto. La dificultad para supervisar extensiones de cultivo orienta a organizar la información por parcela; la resistencia de algunos clientes a cambiar prácticas es un hallazgo específico de G3.

| Necesidad representada o aporte para el arquetipo | Sustento en entrevistas | Implicación propuesta para el diseño |
| :--- | :--- | :--- |
| Reunir información útil para evaluar el estado de los cultivos. | G1, G2 y G3 solicitan imágenes o mapas para apoyar la evaluación; G3 describe observaciones y mediciones de campo. | Mostrar el contexto de la parcela y los hallazgos disponibles, diferenciando observaciones, mediciones y resultados del procesamiento de imágenes. |
| Comparar información entre ciclos y coordinar el seguimiento de varios terrenos. | G1 y G2 solicitan historial y gestión colaborativa. | Proponer reportes por parcela y fecha, junto con identificación de los usuarios que participan en su seguimiento. |
| Reducir barreras para incorporar tecnología al trabajo. | G1 y G2 mencionan costos o restricciones tecnológicas; G3 describe resistencia de algunos clientes a nuevas prácticas. | Explicar el propósito y los resultados de cada función, con información comprensible que pueda comunicarse al productor. |
| Consultar y procesar información considerando el contexto de trabajo. | G2 menciona uso de laptop y necesidad de operación sin conexión. | Diseñar vistas legibles en escritorio y estados que indiquen la disponibilidad de información; no se asume que todos los agrónomos usen el mismo equipo. |

Las necesidades de estos arquetipos orientan la organización de contenidos y la evaluación posterior de los flujos. No acreditan por sí solas resultados de ahorro, precisión diagnóstica o adopción, ni sustituyen la definición de permisos por rol en los requisitos del producto.

![User Persona Ingeniero Agrónomo](resources/imgs/user-persona-ignacio.png)

### 2.3.2. User Task Matrix. 

La matriz compara las tareas del trabajo agrícola de Alfonso Román, arquetipo del segmento de agricultores, e Ignacio Rojas, arquetipo del segmento de ingenieros agrónomos. Para cada tarea se distinguen dos dimensiones: la frecuencia con la que se realiza y su importancia para los objetivos del arquetipo. Las tareas describen actividades del dominio que existen independientemente de SkyCrop.

Las categorías **Alta, Media y Baja** se presentan como valoraciones cualitativas de la propuesta de diseño, pendientes de validación. Los resúmenes disponibles no incluyen una medición uniforme de periodicidad ni una escala de importancia aplicada a todos los participantes; por ello, estos valores no se interpretan como frecuencias estadísticas ni como calificaciones expresadas directamente por los entrevistados.

El [análisis de entrevistas](#223-análisis-de-entrevistas) aporta sustento para identificar las actividades: A1 y A2 describen la supervisión de cultivos y las dificultades para detectar problemas; G1 y G2 señalan necesidades de evaluación, seguimiento histórico y gestión de varios terrenos; G3 detalla observación de plantas, evaluación de humedad y nutrientes y monitoreo de plagas. Esa evidencia respalda la selección de tareas, pero no determina por sí sola el nivel asignado a cada celda.

<table border="1">
  <tr>
    <th rowspan="2">Tareas</th>
    <th colspan="2">Alfonso Román</th>
    <th colspan="2">Ignacio Rojas</th>
  </tr>

  <tr>
    <th>Frecuencia</th>
    <th>Importancia</th>
    <th>Frecuencia</th>
    <th>Importancia</th>
  </tr>

  <tr>
    <td>Monitoreo general del campo</td>
    <td>Alta</td><td>Media</td>
    <td>Media</td><td>Media</td>
  </tr>

  <tr>
    <td>Mantenimiento de los cultivos</td>
    <td>Alta</td><td>Alta</td>
    <td>Baja</td><td>Media</td>
  </tr>

  <tr>
    <td>Evaluación de la humedad del suelo</td>
    <td>Media</td><td>Media</td>
    <td>Alta</td><td>Media</td>
  </tr>

  <tr>
    <td>Revisión del crecimiento de los cultivos</td>
    <td>Alta</td><td>Media</td>
    <td>Alta</td><td>Media</td>
  </tr>

  <tr>
    <td>Monitoreo de la presencia de plagas</td>
    <td>Alta</td><td>Alta</td>
    <td>Alta</td><td>Alta</td>
  </tr>

  <tr>
    <td>Identificación de problemas en los cultivos</td>
    <td>Baja</td><td>Alta</td>
    <td>Media</td><td>Alta</td>
  </tr>

  <tr>
    <td>Registro de información del estado de los cultivos</td>
    <td>Baja</td><td>Baja</td>
    <td>Alta</td><td>Media</td>
  </tr>

  <tr>
    <td>Planificación del uso de insumos</td>
    <td>Media</td><td>Alta</td>
    <td>Alta</td><td>Alta</td>
  </tr>

  <tr>
    <td>Análisis del cultivo y toma de decisiones</td>
    <td>Media</td><td>Media</td>
    <td>Alta</td><td>Alta</td>
  </tr>

  <tr>
    <td>Uso de tecnología para el monitoreo</td>
    <td>Baja</td><td>Media</td>
    <td>Media</td><td>Media</td>
  </tr>
</table>

**Tareas con más frecuencia**  
Para Alfonso, la matriz asigna frecuencia alta al monitoreo general del campo, mantenimiento de los cultivos, revisión de su crecimiento y monitoreo de plagas. Para Ignacio, la frecuencia alta corresponde a la evaluación de humedad del suelo, revisión del crecimiento, monitoreo de plagas, registro de información, planificación de insumos y análisis del cultivo para la toma de decisiones. La revisión del crecimiento y el monitoreo de plagas son las tareas que ambos comparten con frecuencia alta.

**Tareas con más importancia**  
Ambos arquetipos tienen importancia alta en el monitoreo de plagas, la identificación de problemas y la planificación del uso de insumos. Además, el mantenimiento de los cultivos tiene importancia alta para Alfonso y media para Ignacio, mientras que el análisis del cultivo y la toma de decisiones tienen importancia alta para Ignacio y media para Alfonso. La importancia debe leerse separadamente de la frecuencia: por ejemplo, identificar problemas tiene importancia alta para ambos, aunque su frecuencia está clasificada como baja para Alfonso y media para Ignacio.

**Principales diferencias**  
La propuesta distingue el seguimiento operativo de Alfonso del trabajo de evaluación y asesoría de Ignacio. Alfonso presenta mayor frecuencia en el monitoreo general del campo y el mantenimiento de los cultivos. Ignacio presenta mayor frecuencia en evaluación de humedad, identificación de problemas, registro de información, planificación de insumos, análisis para tomar decisiones y uso de tecnología. En importancia, las diferencias se concentran en mantenimiento, registro de información y análisis del cultivo: el primero tiene mayor valoración para Alfonso; los dos últimos, para Ignacio. Estas diferencias describen la matriz propuesta y deben contrastarse con los participantes antes de generalizarse a los segmentos.

**Coincidencias encontradas**  
El monitoreo de plagas es la única tarea con frecuencia e importancia altas para ambos arquetipos. La revisión del crecimiento también tiene frecuencia alta en ambos, pero su importancia es media. Coinciden asimismo en la importancia alta de identificar problemas y planificar insumos, aunque con frecuencias diferentes. El monitoreo general, la evaluación de humedad y el uso de tecnología tienen importancia media para ambos. Por tanto, la matriz no asigna importancia alta a todas las actividades de monitoreo y permite distinguir las prioridades propuestas de cada arquetipo.

### 2.3.3. User Journey Mapping. 

Los siguientes mapas As-Is representan las actividades de Alfonso e Ignacio al revisar y atender sus cultivos o los de sus clientes. Se relacionan con las necesidades descritas en el [análisis de entrevistas](#223-análisis-de-entrevistas) y permiten reconocer dificultades durante el monitoreo y el seguimiento.

**User Journey Map 1 - Alfonso - Segmento: Agricultores**

![User Journey Map Agricultores](resources/imgs/journey-map-agricultores.png)

El recorrido de Alfonso comprende monitoreo, detección, acción y seguimiento. La principal dificultad es el tiempo y esfuerzo que requiere recorrer el terreno, una situación mencionada por Drago, Masaru e Higidio. Drago y Masaru también señalan la necesidad de identificar problemas a tiempo y consultar información sencilla sobre sus cultivos. Para SkyCrop, estos hallazgos orientan la presentación del estado de cada parcela y de las zonas que requieren atención. El interés de Masaru en alertas e historial también respalda la propuesta de consultar cómo cambia el cultivo entre revisiones.

**User Journey Map 2 - Ignacio - Segmento: Ingenieros agrónomos**

![User Journey Map Ingenieros Agrónomos](resources/imgs/journey-map-ingenieros-agronomos.png)

El recorrido de Ignacio comprende monitoreo, análisis, prescripción y evaluación. El mapa destaca el trabajo de recoger información, interpretarla y explicar recomendaciones al agricultor. Las entrevistas de Yamil, Ana y Suzy describen dificultades por el tiempo de supervisión; Suzy añade la toma de muestras y la resistencia de algunos clientes a cambiar sus prácticas. Por su parte, Yamil y Ana solicitan información histórica para comparar cultivos. Esto orienta la propuesta de organizar reportes por parcela y fecha, facilitando la evaluación y el seguimiento profesional.

Los mapas son una síntesis de los arquetipos. Sus pensamientos y emociones son interpretaciones del escenario, no citas textuales ni resultados medidos. El orden exacto de las actividades y los detalles de las intervenciones representadas todavía deben contrastarse con usuarios.

### 2.3.4. Empathy Mapping. 

Los mapas de empatía organizan las necesidades y el contexto de Alfonso e Ignacio en lo que ven, escuchan, dicen, hacen, piensan y sienten. Las dificultades se agrupan como *Pains* y los beneficios que buscan como *Gains*. Para explicar estos puntos, se relaciona el contenido de los mapas con los resúmenes del [análisis de entrevistas](#223-análisis-de-entrevistas). Las frases y emociones atribuidas a los arquetipos son interpretaciones que aún requieren validación.

**Empathy Map 1 - Alfonso - Segmento: Agricultores**

![Empathy Map Agricultores](resources/imgs/empathy-map-agricultor.png)

En Alfonso destacan el esfuerzo del monitoreo manual y la dificultad de detectar problemas a tiempo. Drago, Masaru e Higidio describen limitaciones de tiempo para supervisar sus terrenos; Drago también menciona barreras de costo y conocimientos para aprovechar la tecnología. Estos puntos se relacionan con el interés del mapa en acceder a herramientas asequibles y conocer el estado del cultivo de forma sencilla. La mejora de ingresos que aparece entre sus *Gains* representa una expectativa, no un resultado comprobado.

**Empathy Map 2 - Ignacio - Segmento: Ingenieros Agrónomos**

![Empathy Map Ingenieros Agronomos](resources/imgs/empathy-map-agronomo.png)

En Ignacio destacan el tiempo dedicado a supervisar parcelas y la necesidad de información útil para evaluar cultivos. Yamil, Ana y Suzy mencionan estas dificultades, mientras que Yamil y Ana señalan costos y restricciones de las herramientas disponibles. La toma de muestras descrita por Suzy se relaciona con las actividades del mapa. Sus *Gains* apuntan a apoyar las decisiones y mejorar el seguimiento de los cultivos; para SkyCrop, esto orienta la consulta de reportes e información histórica como apoyo al trabajo del agrónomo.

## 2.4. Big Picture EventStorming. 

En esta sección se presenta el tablero del Big Picture EventStorming elaborado por el equipo GreenTech, el cual servirá como una vista general del dominio del negocio. Se presentarán los pasos seguidos para su elaboración.

**1- Colocación de eventos del dominio**  
En esta primera fase los integrantes del equipo colocaron eventos que se relacionen al dominio del negocio, denotados por tarjetas naranjas.

![Big Picture Event Storming - Eventos](resources/imgs/chapter_2/big-picture-eventstorming-1.jpg)

**2- Ordenamiento de los eventos**  
En esta fase los integrantes del equipo ordenaron los eventos hasta formar una secuencia cronológica.

![Big Picture Event Storming - Orden](resources/imgs/chapter_2/big-picture-eventstorming-2.jpg)

**3- Colocación de actores y sistemas externos**  
En esta fase los integrantes del grupo agregaron a los eventos unas tarjetas de color amarillo que representan a los actores de algunas series de eventos y otras tarjetas azules que representan a los sistemas externos involucrados.

![Big Picture Event Storming - Actores y Sistemas](resources/imgs/chapter_2/big-picture-eventstorming-3.jpg)

**4- Identificación de problemas en la secuencia**  
En esta última fase los integrantes identificaron problemas que podrían ocurrir durante la secuencia de eventos y representaron tales problemas mediante tarjetas rosadas.

![Big Picture Event Storming - Problemas](resources/imgs/chapter_2/big-picture-eventstorming-4.jpg)

A partir de este proceso, se identificaron los siguientes aspectos:

**Procesos clave:**

- Creación de cuenta y perfil de los usuarios de la plataforma
- Selección de suscripción y pago
- Configuración y planificación del vuelo de los drones
- Recolección y envío de datos
- Procesamiento y presentación de datos
- Envío de notificaciones a partir de lo procesado

**Problemas:**

- La mala conexión a internet puede afectar a varios usuarios con mala conectividad, dificultando la recepción de notificaciones importantes.
- Puede haber dependencia en la calidad de las imágenes capturadas por el dron para el análisis de los cultivos.
- Los drones pueden verse limitados por su batería o alcance, lo cual pone en riesgo la recolección y envío de imágenes capturadas.

**Oportunidades:**

- La automatización de vuelos de drones para la recolección de información.
- La generación de notificaciones y reportes puede resultar convenientes para los agricultores.
- Contar con un sistema de perfiles puede facilitar el traslado de la configuración de un dron a otro.

## 2.5. Ubiquitous Language. 

|Término    |Definición             |
|:----------|:----------------------|
|User (Usuario)                       |Persona en general que haga uso de la plataforma SkyCrop y de sus servicios|
|Farmer (Agricultor)                  |Persona perteneciente al segmento de agricultores que haya creado una cuenta de agricultor en la plataforma SkyCrop|
|Agronomist (Agrónomo)                |Persona perteneciente al segmento de ingenieros agrónomos que haya creado una cuenta de agrónomo en la plataforma SkyCrop|
|Subscription (suscripción)          |Licencia de uso de la aplicación y servicios de la plataforma SkyCrop|
|Agricultural Plot (Parcela Agrícola) |Zona registrada en la plataforma SkyCrop y monitoreada por cuentas de agricultores y agrónomos con los permisos suficientes|
|Drone (Dron)                         |Equipo registrado en la plataforma SkyCrop y gestionado por cuentas de agricultores y agrónomos con los permisos suficientes|
|Crop (Cultivo) |Tipo o variedad de planta registrada en una parcela para su monitoreo.|
|Monitoring (Monitoreo) |Seguimiento del estado de los cultivos mediante observaciones, imágenes y datos de la parcela.|
|Flight Route (Ruta de vuelo) |Recorrido planificado que sigue un dron para capturar imágenes de una parcela.|
|Anomaly (Anomalía) |Señal de un posible problema en el cultivo que requiere evaluación para determinar su causa.|
|Diagnosis (Diagnóstico) |Resultado del análisis de la información de una parcela que describe su estado y los problemas identificados.|
|Report (Reporte) |Documento que reúne resultados del monitoreo de una parcela para su consulta, seguimiento o comparación.|
|Alert (Alerta) |Aviso que comunica una condición que requiere atención, como una anomalía en el cultivo o un fallo del dron.|

<div style="page-break-after: always;"></div>

# Capítulo III: Requirements Specification 

## 3.1. User Stories

A continuación se presentan las User Stories que indicarán las funcionalidades que SkyCrop deberá cumplir. La tabla sigue el orden de contextos core, de soporte y genéricos definido en el catálogo de la sección 4.6.1. Conserva los identificadores y la relación con las épicas; las historias de una misma épica pueden aparecer en distintos contextos. Los contratos de EP-09 acompañan a la funcionalidad correspondiente y las historias de registro e inicio de sesión cierran el contexto IAM. La landing y la épica transversal del API se presentan después de los contextos. EP-01 comprende perfiles e IAM; sus historias conservan esa relación en ambos grupos.

Los criterios se expresan mediante escenarios Given/When/Then: precondición, acción y resultado esperado. Incluyen caminos alternativos según la funcionalidad y describen requisitos del producto; su inclusión no acredita que estén implementados o validados en el sprint actual.

**Core — Diagnoses Generation**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-05** | Diagnósticos | El usuario requiere que el sistema realice un diagnóstico de la información que recolecta y envíe una notificación de los puntos más importantes. |- Creación de un diagnóstico.<br>- Manejo de diagnósticos|-----|
| US-23 | Generación de diagnóstico | El usuario con acceso a una parcela requiere que se analicen las imágenes de un vuelo y se guarde el diagnóstico para consultar los resultados del monitoreo. | **Scenario: Diagnóstico generado** <br> *Given* que las imágenes de un vuelo están disponibles y asociadas a una parcela <br> *When* el procesamiento finaliza correctamente <br> *Then* el sistema guarda el diagnóstico con sus resultados, la parcela, el vuelo y la fecha del monitoreo. <br> **Scenario: Procesamiento fallido** <br> *Given* que se ha iniciado el análisis de las imágenes de un vuelo <br> *When* ocurre un error que impide completarlo <br> *Then* el sistema registra el fallo e informa que el diagnóstico no pudo generarse, sin modificar el estado de la parcela ni sus diagnósticos anteriores. <br> **Scenario: Imágenes no disponibles** <br> *Given* se solicita generar un diagnóstico de una parcela <br> *When* no hay imágenes disponibles asociadas al vuelo indicado <br> *Then* el sistema informa que faltan imágenes y no registra un diagnóstico como finalizado. | EP-05 |
| US-24 | Generación de mapa según diagnóstico | El usuario con acceso a una parcela requiere contar con un mapa de los resultados del diagnóstico para ubicar las zonas que requieren atención. | **Scenario: Mapa generado** <br> *Given* que un diagnóstico finalizado contiene resultados con ubicación en la parcela <br> *When* el sistema genera el mapa del diagnóstico <br> *Then* representa las zonas analizadas y sus resultados con una leyenda. <br> **Scenario: Ubicación insuficiente** <br> *Given* que el diagnóstico no contiene información suficiente para ubicar los resultados <br> *When* el sistema intenta generar el mapa <br> *Then* informa que el mapa no está disponible y conserva el diagnóstico para su consulta. | EP-05 |
| US-25 | Historial de diagnósticos | El usuario con acceso a una parcela requiere consultar sus diagnósticos anteriores para revisar la evolución del cultivo. | **Scenario: Consulta del historial** <br> *Given* que el usuario tiene acceso a una parcela con diagnósticos registrados <br> *When* consulta su historial <br> *Then* obtiene los diagnósticos ordenados del más reciente al más antiguo y puede consultar la fecha y los resultados de cada uno. <br> **Scenario: Historial vacío** <br> *Given* que el usuario tiene acceso a una parcela sin diagnósticos registrados <br> *When* consulta su historial <br> *Then* el sistema informa que todavía no existen diagnósticos. <br> **Scenario: Acceso no permitido** <br> *Given* que el usuario no tiene acceso a una parcela <br> *When* intenta consultar sus diagnósticos <br> *Then* el sistema rechaza la consulta sin mostrar sus resultados. | EP-05 |
| US-26 | Actualización de una parcela mediante diagnóstico | El usuario con acceso a una parcela requiere que su estado refleje el diagnóstico más reciente para consultar información actualizada del cultivo. | **Scenario: Actualización del estado** <br> *Given* que finaliza un diagnóstico de una parcela con datos de monitoreo más recientes que los del estado actual <br> *When* el sistema registra sus resultados <br> *Then* actualiza el estado de la parcela con esos resultados y la fecha del monitoreo, conservando los diagnósticos anteriores en el historial. <br> **Scenario: Resultado de un monitoreo anterior** <br> *Given* que finaliza un diagnóstico cuyos datos de monitoreo son anteriores a los del estado actual <br> *When* el sistema registra sus resultados <br> *Then* lo incorpora al historial sin reemplazar el estado más reciente de la parcela. <br> **Scenario: Diagnóstico sin finalizar** <br> *Given* el diagnóstico está pendiente o ha fallado <br> *When* el sistema evalúa si debe actualizar el estado de la parcela <br> *Then* conserva el último estado registrado y no lo reemplaza con resultados incompletos. | EP-05 |
| TS-05 | Solicitud de procesamiento de imágenes | El desarrollador requiere solicitar el análisis de imágenes mediante la API para iniciar el diagnóstico de una parcela. | **Scenario: Solicitud de análisis** <br> *Given* que las imágenes de un vuelo están disponibles y la aplicación cliente tiene permiso sobre la parcela <br> *When* solicita el procesamiento de esas imágenes <br> *Then* la API registra la solicitud y devuelve un identificador para consultar su estado. | EP-09 |

**Core — Report Management**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-07** | Generación de reportes | El usuario requiere recibir un reporte de todos los diagnósticos realizados y un informe estacional, todo esto disponible para descargar como un archivo PDF. |- Creación de un reporte de cada diagnóstico.<br>- Creación de un reporte de cada diagnóstico según la estación del año. <br>- Botón para descargar cada diagnóstico y reporte como un PDF.|-----|
| US-31 | Creación de reporte según la estación | El usuario requiere que se cree un reporte estacional utilizando los diversos reportes generados | **Scenario: Se crea un reporte estacional** <br> *Given* Que se generen suficientes reportes durante una estación (mínimo 5) <br> *When* El calendario estacional indique que se está a mitad de una estación <br> *Then* Se crea el reporte estacional <br> **Scenario: Reportes insuficientes** <br> *Given* la estación tiene menos de cinco reportes disponibles <br> *When* se alcanza la fecha prevista para generar el informe estacional <br> *Then* el sistema no genera el informe con datos insuficientes e informa esa condición. | EP-07 |
| US-32 | Compartir reportes | El usuario de la plataforma SkyCrop requiere compartir los reportes generados mediante un enlace o correo electrónico para comunicarse con entidades externas. | **Scenario: Compartir reporte exitosamente** <br> *Given* el usuario visualiza un reporte o informe estacional <br> *When* presiona el botón "Compartir" e ingresa el correo del destinatario <br> *Then* el sistema envía un enlace de acceso seguro para visualizar el documento. <br> **Scenario: Destinatario no válido** <br> *Given* el usuario tiene acceso al reporte que desea compartir <br> *When* intenta enviarlo con un correo vacío o de formato incorrecto <br> *Then* el sistema solicita corregir el destinatario y no envía el enlace. <br> **Scenario: Envío fallido** <br> *Given* el destinatario es válido <br> *When* el servicio de correo rechaza o no puede completar el envío <br> *Then* el sistema informa el fallo sin confirmar la entrega. | EP-07 |
| US-33 | Guardado de reportes en la nube| El usuario de SkyCrop requiere que los reportes se almacenen automáticamente en la nube para acceder al histórico de diagnósticos en cualquier momento sin perder información. | **Scenario: Almacenamiento automático en la nube** <br> *Given* que el sistema finaliza la consolidación de un reporte <br> *When* se genera el archivo definitivo <br> *Then* el sistema lo aloja en el almacenamiento en la nube del usuario. <br> **Scenario: Almacenamiento fallido** <br> *Given* el archivo del reporte ha sido generado <br> *When* el proveedor de almacenamiento no puede guardarlo <br> *Then* el sistema registra el fallo y no marca el reporte como almacenado en la nube. | EP-07 |
| US-34 | Comparación entre reportes| El usuario de la plataforma SkyCrop requiere seleccionar dos reportes distintos para comparar los valores entre ambos. | **Scenario: Comparación gráfica de evolución** <br> *Given* el usuario se encuentra en el historial de reportes <br> *When* selecciona dos reportes distintos *And* presiona "Comparar" <br> *Then* la plataforma genera una vista dividida mostrando los dos reportes uno al lado del otro. <br> **Scenario: Selección incompleta** <br> *Given* el usuario está en el historial de reportes <br> *When* solicita comparar sin seleccionar dos reportes distintos <br> *Then* el sistema solicita corregir la selección y no genera una comparación. | EP-07 |
| US-35 | Guardado de reportes como PDF | El usuario requiere descargar cada uno de los reportes como un archivo PDF. | **Scenario: Se descarga un reporte** <br> *Given* Que se tenga un reporte ya generado <br> *When* El usuario presione el botón de "descargar" al lado del reporte <br> *Then* Se descarga automáticamente ese reporte como un PDF en el dispositivo del usuario. <br> **Scenario: Archivo no disponible** <br> *Given* el usuario tiene acceso al reporte <br> *When* solicita descargarlo cuando su PDF no está disponible <br> *Then* el sistema informa que la descarga no puede completarse y no entrega un archivo vacío como reporte. | EP-07 |
| TS-03 | Manejo de reportes | El desarrollador requiere consultar y descargar reportes mediante la API para utilizarlos en otras aplicaciones. | **Scenario: Descarga de reporte** <br> *Given* que la aplicación cliente tiene acceso a una parcela con un reporte disponible <br> *When* solicita la descarga del reporte por su identificador <br> *Then* la API devuelve el archivo correspondiente. | EP-09 |

**Soporte — Agricultural Plot Management**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-03** | Gestión de parcelas agrícolas| El usuario de la plataforma SkyCrop requiere un sistema de registro y gestión que le permita registrar sus parcelas agrícolas para poder gestionarlas y monitorearlas. |- Registro de un terreno.<br>- Revisión del estado del terreno y sus cultivos.|-----|
| US-11 | Registro de parcela | El usuario requiere registrar el terreno por el cual el dron va a volar | **Scenario: Registrar el tamaño del terreno** <br> *Given* El usuario registra las dimensiones del terreno en una pestaña <br> *When* el usuario presiona el botón de "registrar terreno" <br> *Then* el sistema guarda la parcela con las dimensiones ingresadas y muestra la confirmación "Terreno registrado" <br> **Scenario: Dimensiones no válidas** <br> *Given* el usuario está en el formulario de registro de parcelas <br> *When* envía dimensiones vacías, no numéricas o que no representan una superficie positiva <br> *Then* el sistema señala los datos incorrectos y no registra la parcela. | EP-03 |
| US-12 | Consulta de estado de una parcela| El usuario de la plataforma SkyCrop requiere consultar el estado de una parcela para conocer los niveles de salud e hidratación del suelo detectados por el dron. | **Scenario: Consulta de estado de parcela exitoso** <br>  *Given* el usuario tiene parcelas registradas <br> *When* selecciona una parcela específica de la lista <br> *Then* el sistema despliega el panel de telemetría con los datos de humedad, temperatura y salud del suelo. <br> **Scenario: Sin monitoreo disponible** <br> *Given* el usuario tiene acceso a una parcela sin mediciones registradas <br> *When* consulta su estado <br> *Then* el sistema indica que no hay datos de monitoreo y no presenta valores inventados. <br> **Scenario: Sin acceso** <br> *Given* el usuario no tiene permiso sobre una parcela <br> *When* solicita consultar su estado <br> *Then* el sistema rechaza la consulta sin exponer los datos de esa parcela. | EP-03 |
| US-13 | Visualización del mapa de una parcela| El usuario de la plataforma SkyCrop requiere visualizar el mapa de su parcela para identificar zonas de anomalías visualmente. | **Scenario: Visualizar mapa de calor** <br> *Given* el usuario se encuentra en el detalle de la parcela <br> *When* activa la pestaña de 'Mapa' <br> *Then* el sistema renderiza el mapa satelital con zonas rojas para indicar las zonas de riesgo. <br> **Scenario: Mapa sin resultados** <br> *Given* el usuario tiene acceso a una parcela sin resultados georreferenciados <br> *When* abre la vista del mapa <br> *Then* el sistema informa que no hay resultados para representar y no muestra zonas de riesgo sin evidencia. | EP-03 |
| US-14 | Registro de cultivos en una parcela| El usuario de la plataforma SkyCrop requiere registrar el tipo de cultivo de su parcela para que el sistema adapte las alertas a las necesidades específicas de su planta. | **Scenario: Asignación de cultivo a parcela** <br> *Given* el usuario edita los detalles de una parcela <br> *When* selecciona una variedad de cultivo de la lista *And* guarda los cambios <br> *Then* la plataforma confirma que el cultivo fue enlazado exitosamente. <br> **Scenario: Cultivo no seleccionado** <br> *Given* el usuario puede editar una parcela <br> *When* intenta guardar la asignación sin seleccionar un cultivo válido <br> *Then* el sistema solicita una selección válida y conserva la asignación anterior. | EP-03 |
| US-15 | Consulta de información de los cultivos| El usuario de la plataforma SkyCrop requiere acceder a la ficha técnica de sus cultivos asignados para entender el ciclo de crecimiento y alertas sugeridas. | **Scenario: Ver detalles técnicos del cultivo** <br> *Given* el usuario visualiza el estado de una parcela <br> *When* selecciona el nombre del cultivo activo <br> *Then* el sistema despliega información agronómica relevante y los umbrales ideales de humedad. <br> **Scenario: Sin cultivo asignado** <br> *Given* el usuario consulta una parcela sin cultivos registrados <br> *When* solicita información del cultivo <br> *Then* el sistema informa que debe registrarse un cultivo y no muestra una ficha ajena a la parcela. | EP-03 |
| US-16 | Invitación de compañeros| El administrador de una cuenta de SkyCrop requiere invitar a compañeros de trabajo o agrónomos a sus parcelas para compartir el monitoreo de los campos. | **Scenario: Enviar invitación por correo** <br> *Given* el usuario está en el panel de configuración de la parcela <br> *When* ingresa el correo de su compañero *And* presiona 'Enviar invitación' <br> *Then* el sistema despacha un enlace de acceso al invitado *And* muestra el estado de la invitación como 'Pendiente'. <br> **Scenario: Correo de invitación no válido** <br> *Given* el usuario tiene permiso para invitar colaboradores <br> *When* envía una invitación con un correo vacío o de formato incorrecto <br> *Then* el sistema solicita corregirlo y no crea ni envía la invitación. <br> **Scenario: Invitación sin autorización** <br> *Given* el usuario no tiene permiso para administrar colaboradores de la parcela <br> *When* intenta invitar a otra persona <br> *Then* el sistema rechaza la operación y conserva los accesos existentes. | EP-03|
| TS-02 | Manejo de datos de parcelas | El desarrollador requiere registrar y actualizar parcelas mediante la API para mantener su información desde una aplicación cliente. | **Scenario: Registro de parcela** <br> *Given* que la aplicación cliente está autenticada y tiene permiso para registrar parcelas <br> *When* envía una solicitud con los datos obligatorios y válidos de una parcela <br> *Then* la API guarda la parcela y devuelve su identificador. | EP-09 |

**Soporte — Drone Management**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-04** | Gestión de drones| El usuario de la plataforma SkyCrop requiere un sistema de registro y configuración de drones para conectar su dron y configurar una rutina de vuelo. |-Conexión del dron.<br>- Gestión de la rutina de vuelo.||
| US-17 | Conectar el dron | El usuario requiere conectar la aplicación con su dron | **Scenario 1: La conexión es exitosa** <br> *Given* El usuario presiona el botón "Conectar Dron" <br> *When* El dron funciona adecuadamente y está suficientemente cerca del dispositivo con el aplicativo <br> *Then* Se mostrará el mensaje "Conexión exitosa" <br> **Scenario 2: La conexión es no exitosa** <br> *Given* El usuario presiona el botón "Conectar Dron" <br> *When* El dron no funciona adecuadamente y/o está lejos del dispositivo con el aplicativo <br> *Then* Se mostrará el mensaje "Conexión fallida" | EP-04 |
| US-18 | Gestionar la rutina de vuelo | El usuario requiere gestionar la rutina de vuelo que el dron va a patrullar | **Scenario 1: Se ingresa la rutina dentro de los parámetros permitidos** <br> *Given* el usuario ingresa la rutina de vuelo <br> *When* la rutina de vuelo se encuentra dentro de los parámetros <br> *Then* Se mostrará el mensaje "Rutina registrada exitosamente". <br> **Scenario 2: La rutina no se encuentra dentro de los parámetros permitidos** <br> *Given* el usuario ingresa la rutina de vuelo <br> *When* la rutina de vuelo no se encuentra dentro de los parámetros <br> *Then* Se mostrará el mensaje "Rutina debe encontrarse en los parámetros permitidos". <br>  **Scenario 3: Asignación de un dron al vuelo de la parcela** <br> *Given* que el usuario tiene permiso para gestionar vuelos sobre la parcela y dispone de un plan válido y de un dron accesible y disponible <br> *When* confirma la selección del dron para ese plan <br> *Then* el sistema registra un vuelo planificado con los identificadores del plan y del dron. <br> **Scenario 4: Selección no válida** <br> *Given* que el usuario selecciona un dron para un plan de vuelo <br> *When* el sistema detecta falta de permisos, un plan no válido o un dron no disponible <br> *Then* informa el motivo y no registra el vuelo. <br> **Scenario 5: Cancelación** <br> *Given* que la selección no ha sido confirmada <br> *When* el usuario cancela la operación <br> *Then* no se registra un vuelo ni se modifica el plan. | EP-04 |
| US-19 | Captura de imágenes mediante dron | El usuario de la plataforma SkyCrop requiere que el dron capture imágenes automáticamente durante su rutina para recolectar datos visuales de la parcela. | **Scenario 1: Captura automática de imágenes** <br> *Given* el dron se encuentra ejecutando una rutina de vuelo activa <br> *When* alcanza un punto de control (waypoint) programado <br> *Then* la cámara del dron captura una imagen de alta resolución. <br> **Scenario: Captura fallida** <br> *Given* el dron ejecuta un vuelo y alcanza un punto de captura <br> *When* la cámara no puede obtener la imagen <br> *Then* el sistema registra el fallo asociado al vuelo y no registra una imagen como capturada correctamente. | EP-04 |
| US-20 | Parametrización de vuelo del dron | El usuario de la plataforma SkyCrop requiere configurar los parámetros técnicos de vuelo para optimizar la toma de capturas. | **Scenario 1: Guardar parámetros válidos** <br>  *Given* el usuario se encuentra en el panel de parametrización <br> *When* ingresa valores de altura y velocidad permitidos *And* presiona "Guardar" <br> *Then* el sistema actualiza la configuración del dron. <br> **Scenario 2: Parámetros fuera de rango** <br> *Given* el usuario ingresa una altura que excede el límite legal o técnico <br> *When* intenta guardar la configuración <br> *Then* el sistema muestra la alerta "Valor fuera de rango permitido". | EP-04 |
| US-21 | Envío de imágenes tomadas por el dron | El usuario de la plataforma SkyCrop requiere que el dron envíe las imágenes capturadas al servidor para que puedan ser procesadas por el sistema. | **Scenario 1: Envío exitoso con buena señal** <br> *Given* el dron ha finalizado la captura de imágenes <br> *When* detecta una conexión a internet o enlace estable <br> *Then* transfiere las imágenes al servidor *And* muestra el progreso en el aplicativo. <br> **Scenario 2: Pérdida de conexión durante el envío** <br> *Given* el dron está enviando las imágenes <br> *When* la conexión se interrumpe <br> *Then* el sistema pausa la transferencia *And* la reanuda automáticamente al recuperar la señal. | EP-04 |
| US-22 | Visualización de imágenes tomadas por el dron | El usuario de la plataforma SkyCrop requiere visualizar la galería de imágenes tomadas por el dron para verificar la calidad del patrullaje antes del procesamiento. | **Scenario 1: Visualización correcta de galería** <br> *Given* las imágenes del vuelo ya se han sincronizado <br> *When* el usuario ingresa al historial de vuelos y selecciona la galería <br> *Then* el sistema despliega el carrete de imágenes ordenadas cronológicamente y por geolocalización. <br> **Scenario: Galería vacía** <br> *Given* el usuario tiene acceso a un vuelo sin imágenes sincronizadas <br> *When* abre su galería <br> *Then* el sistema muestra el estado sin imágenes y no presenta capturas de otros vuelos. | EP-04 |
| TS-04 | Manejo de datos de drones | El desarrollador requiere registrar el estado de los drones mediante la API para consultar su información actualizada. | **Scenario: Actualización del estado de un dron** <br> *Given* que el dron está registrado y la aplicación cliente tiene permiso para actualizarlo <br> *When* envía una solicitud con el identificador del dron y datos de estado válidos <br> *Then* la API guarda el estado y confirma la actualización. | EP-09 |

**Soporte — Subscriptions and Payment Management**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-02** | Pago de suscripción| El usuario de la plataforma SkyCrop requiere de un sistema de pagos que le permita ingresar sus datos bancarios de manera segura, para pagar su suscripción de la plataforma |- Pago por medio de diversos procesadores de pago.<br>- Verificación del estado del pago.|-----|
| US-06 | Adquisición de suscripciones | El usuario registrado en la plataforma SkyCrop requiere adquirir una suscripción en la plataforma para tener acceso a las funcionalidades pagadas que ofrece | **Scenario: Adquirir una suscripción** <br> *Given* El usuario ha elegido una suscripción. <br> *When* Ingresa los datos necesarios para realizar el pago *And* La transacción es aprobada. <br> *Then* El sistema asigna la suscripción a la cuenta del usuario *And* Permite que se acceda a las funcionalidades de pago. <br> **Scenario: Pago rechazado** <br> *Given* el usuario ha seleccionado una suscripción <br> *When* el proveedor rechaza el pago <br> *Then* el sistema informa el rechazo y no activa la suscripción ni concede funciones de pago. | EP-02 |
| US-07 | Pagar la suscripción con tarjeta | El usuario registrado en la plataforma SkyCrop requiere pagar su suscripción con tarjeta, para renovar su suscripción de manera rápida y segura | **Scenario: Pago exitoso** <br> *Given* El usuario ha ingresado sus datos bancarios <br> *When* El usuario presiona el botón de realizar pago *And* El procesador de pagos aprueba el pago. <br> *Then* La página mostrará el mensaje "El pago fue exitoso" <br> **Scenario: Se ingresan datos bancarios no válidos** <br> *Given* El usuario ha ingresado datos bancarios no válidos <br> *When* El usuario presiona el botón de realizar pago *And* el procesador de pago rechaza el pago. <br> *Then* La página mostrará el mensaje "Error al realizar el pago" *And* Brindará más detalles del error. <br> **Scenario: Confirmación pendiente** <br> *Given* se ha enviado una solicitud de pago <br> *When* el proveedor todavía no confirma su resultado <br> *Then* el sistema muestra el pago como pendiente y no confirma una renovación aprobada. | EP-02 |
| US-08 | Confirmación de pagos| El usuario registrado en la plataforma SkyCrop requiere recibir una confirmación del pago de una suscripción para tener un registro de las transacciones realizadas. | **Scenario: Recepción de comprobación tras pago** <br> *Given* El usuario ha realizado un pago de una suscripción. <br> *When* El sistema verifica la realización del pago. <br> *Then* Envía un comprobante del pago al correo del usuario. <br> **Scenario: Pago sin aprobación** <br> *Given* una transacción está pendiente o ha sido rechazada <br> *When* el sistema verifica su estado <br> *Then* no envía un comprobante de pago aprobado. <br> **Scenario: Entrega del comprobante fallida** <br> *Given* el pago está aprobado y su comprobante está generado <br> *When* falla el envío del correo <br> *Then* el sistema registra el fallo de entrega y conserva el pago aprobado. | EP-02 |
| US-09 | Consulta de detalles de la suscripción actual | El usuario suscrito en la plataforma SkyCrop requiere consultar los detalles de su suscripción actual para conocer hasta cuándo está vigente y a qué funciones tiene acceso | **Scenario: Consulta de suscripción activa** <br> *Given* El usuario cuenta con una suscripción vigente *And* Se encuentra en su perfil. <br> *When* El usuario ingresa a la sección de suscripciones. <br> *Then* El sistema muestra el tipo de suscripción vigente *And* Muestra detalles como la fecha de vigencia y funcionalidades disponibles. <br> **Scenario: Sin suscripción vigente** <br> *Given* el usuario ha iniciado sesión y no tiene una suscripción activa <br> *When* consulta la sección de suscripciones <br> *Then* el sistema informa que no existe una suscripción vigente y no muestra funcionalidades de pago como habilitadas. | EP-02|
| US-10 | Cancelación de suscripciones| El usuario suscrito en la plataforma SkyCrop requiere ser capaz de cancelar su suscripción en la plataforma para evitar gastos accidentales. | **Scenario: Cancelación de suscripción vigente** <br> *Given* El usuario se encuentra en la sección de suscripciones en su perfil. <br> *When* Solicita la cancelación de una suscripción. <br> *Then* El sistema marca a la suscripción como cancelada *And* Revoca al usuario los permisos asociados a tal suscripción <br> **Scenario: Cancelación no confirmada** <br> *Given* el usuario tiene una suscripción activa <br> *When* abandona la solicitud antes de confirmarla <br> *Then* el sistema conserva la suscripción y sus permisos. <br> **Scenario: Sin suscripción activa** <br> *Given* el usuario no tiene una suscripción activa <br> *When* solicita cancelarla <br> *Then* el sistema informa esa condición y no genera otra cancelación. | EP-02|

**Soporte — Profiles and Preferences Management**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-01** | Gestión de cuentas y autenticación| El usuario de la plataforma SkyCrop requiere registrar una cuenta, iniciar sesión en ella, mantener su perfil actualizado y cerrar sesión, para acceder de manera segura a la plataforma. |- Registro con validación de correo y contraseña. <br> - Actualización de información del perfil. <br> - Cierre de sesión seguro.|-----|
| US-03 | Cambiar la información del perfil | El usuario registrado en la plataforma SkyCrop requiere ser capaz de cambiar la información de su perfil para corregir datos incorrectos o desactualizados | **Scenario: Perfil actualizado** <br> *Given* el usuario accede a su perfil <br> *When* edita su información *And* guarda los cambios <br> *Then* el sistema actualiza los datos de su perfil y los muestra al volver a consultarlo <br> **Scenario: Datos de perfil no válidos** <br> *Given* el usuario ha accedido a su perfil <br> *When* intenta guardar datos que incumplen las validaciones de los campos <br> *Then* el sistema señala los campos incorrectos y conserva la información anterior. <br> **Scenario: Actualización fallida** <br> *Given* el usuario ha enviado cambios válidos del perfil <br> *When* el servicio no puede guardarlos <br> *Then* el sistema informa el error y no confirma la actualización. | EP-01 |
| TS-01 | Manejo de datos de usuarios | El desarrollador requiere consultar y actualizar datos de usuarios mediante la API para integrar la gestión de perfiles. | **Scenario: Consulta autorizada de un usuario** <br> *Given* que la aplicación cliente dispone de credenciales válidas y permiso para consultar un usuario <br> *When* envía una solicitud con el identificador del usuario <br> *Then* la API devuelve los datos del perfil sin exponer contraseñas. | EP-09 |

**Genérico — Notification Service**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-06** | Notificaciones | El usuario requiere que el sistema le envíe notificaciones cuando ocurran eventos importantes para informarse a tiempo sobre lo ocurrido |- Notificación de resultados obtenidos.<br>- Notificación especial en el caso de una anomalía.|-----|
| US-27 | Notificación de diagnóstico realizado | El usuario con acceso a una parcela requiere recibir una notificación cuando su diagnóstico esté disponible para revisar los resultados. | **Scenario: Diagnóstico disponible** <br> *Given* que el diagnóstico se ha generado y guardado correctamente <br> *When* el sistema prepara la notificación para el usuario con acceso a la parcela <br> *Then* envía un aviso que identifica la parcela y permite consultar el diagnóstico. <br> **Scenario: Diagnóstico no disponible** <br> *Given* que el procesamiento sigue pendiente o ha fallado <br> *When* el sistema verifica su resultado <br> *Then* no envía una notificación de diagnóstico realizado. | EP-06 |
| US-28 | Notificación de anomalía detectada | El usuario requiere que se le envíe una notificación especial en el caso de que se detecte una anomalía | **Scenario: Se envía la notificación de emergencia** <br> *Given* Que se detecte una anomalía <br> *When* Se realiza el diagnóstico <br> *Then* Se envía una notificación acerca de la anomalía <br> **Scenario: Sin anomalías** <br> *Given* un diagnóstico ha finalizado sin anomalías <br> *When* el sistema evalúa sus resultados <br> *Then* no genera una alerta de anomalía para ese diagnóstico. | EP-06 |
| US-29 | Notificación de fallo del dron| El usuario de la plataforma SkyCrop requiere recibir una alerta inmediata si el dron sufre alguna falla | **Scenario: Notificación de error crítico** <br> *Given* el dron se encuentra ejecutando una ruta aérea <br> *When* el hardware detecta una falla <br> *Then* el sistema envía una notificación push de alta prioridad al dispositivo <br> **Scenario: Identificación del fallo** <br> *Given* se ha recibido un fallo de un dron asociado a un vuelo <br> *When* el sistema genera el aviso <br> *Then* la notificación identifica el dron y el vuelo afectados y se dirige al usuario correspondiente. | EP-06 |
| US-30 | Recordatorio de renovación de suscripción| El usuario registrado requiere recibir un aviso días antes del vencimiento de su suscripción | **Scenario: Envío de recordatorio de pago** <br> *Given* la suscripción del usuario expira en 5 días o menos <br> *When* el sistema verifica los estados de cuenta diariamente <br> *Then* se despacha una notificación al dispositivo y un correo electrónico con el enlace directo de renovación. <br> **Scenario: Fuera del período de aviso** <br> *Given* la suscripción vence en más de cinco días <br> *When* el sistema realiza la verificación diaria <br> *Then* no envía el recordatorio de vencimiento próximo. <br> **Scenario: Suscripción renovada** <br> *Given* la suscripción fue renovada y su nuevo vencimiento está fuera del período de aviso <br> *When* el sistema realiza la verificación diaria <br> *Then* utiliza la nueva fecha y no envía un recordatorio por el vencimiento anterior. | EP-06 |
| TS-06 | Gestión de notificaciones | El desarrollador requiere solicitar notificaciones mediante la API para comunicar eventos a los usuarios correspondientes. | **Scenario: Solicitud de notificación** <br> *Given* que la aplicación cliente tiene permiso para enviar notificaciones y el destinatario cuenta con un canal registrado <br> *When* envía una solicitud con un evento, destinatario y contenido válidos <br> *Then* la API registra la solicitud de envío y devuelve una confirmación de recepción. | EP-09 |

**Genérico — IAM — Identity and Access Management**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| US-04 | Recuperación de acceso| El usuario registrado en la plataforma SkyCrop requiere tener opciones para recuperar el acceso a su cuenta para no perder el acceso a su información en caso olvide su contraseña | **Scenario: Recuperación de acceso a una cuenta** <br> *Given* El usuario se encuentra en la página de inicio de sesión. <br> *When* Selecciona la opción de 'Recuperar acceso'. *And* Ingresa su correo electrónico. <br> *Then* El sistema envía un código de recuperación al correo ingresado. <br> **Scenario: Código válido** <br> *Given* se ha emitido un código de recuperación para la cuenta <br> *When* se presenta el código vigente y una nueva contraseña válida <br> *Then* el sistema actualiza la contraseña e invalida el código utilizado. <br> **Scenario: Código no válido** <br> *Given* se ha solicitado recuperar el acceso <br> *When* se presenta un código incorrecto, vencido o ya utilizado <br> *Then* el sistema rechaza el cambio y conserva la contraseña anterior. <br> **Scenario: Correo sin cuenta** <br> *Given* el correo ingresado no tiene una cuenta asociada <br> *When* se solicita recuperar el acceso <br> *Then* el sistema muestra una respuesta que no revela si el correo está registrado y no emite un código para una cuenta inexistente. | EP-01 |
| US-05 | Autenticación de dos factores | El usuario registrado en la plataforma SkyCrop requiere tener la capacidad de activar la autenticación de dos factores en su cuenta para tener una segunda capa de seguridad. | **Scenario: Autenticación de dos factores** <br> *Given* El usuario ha activado la autenticación de dos factores en su cuenta *And* Se encuentra en la página de inicio de sesión. <br> *When* Ingresa sus credenciales *And* Presiona el botón de iniciar sesión. <br> *Then* El sistema evalúa las credenciales *And* Envía un código de un solo uso al correo del usuario. <br> **Scenario: Código aceptado** <br> *Given* las credenciales son válidas y existe un código de segundo factor vigente <br> *When* el usuario ingresa el código correcto <br> *Then* el sistema permite el acceso e invalida el código utilizado. <br> **Scenario: Código rechazado** <br> *Given* el sistema ha solicitado el segundo factor <br> *When* el usuario presenta un código incorrecto, vencido o ya utilizado <br> *Then* el sistema rechaza la verificación y no inicia la sesión. | EP-01 |
| TS-07 | Servicio de autenticación | El desarrollador requiere autenticar usuarios mediante la API para acceder a las operaciones autorizadas desde una aplicación cliente. | **Scenario: Autenticación válida** <br> *Given* que la aplicación cliente dispone de las credenciales de un usuario registrado <br> *When* envía una solicitud de autenticación con credenciales válidas <br> *Then* la API devuelve una credencial de acceso y restringe las operaciones a los permisos del usuario. <br> **Scenario: Credenciales incorrectas** <br> *Given* que la solicitud contiene credenciales incorrectas <br> *When* la API valida la solicitud <br> *Then* rechaza la autenticación sin emitir una credencial de acceso. | EP-09 |
| US-01 | Registro de cuenta de usuario| El usuario de la plataforma SkyCrop requiere registrarse en la plataforma para poder acceder a las funcionalidades que ofrece | **Scenario: Registro exitoso de un usuario**<br> *Given* el usuario está en el formulario de registro <br>*When* ingresa su nombre, correo y contraseña (≥ 8 caracteres) *And* acepta los términos <br> *Then* el sistema guarda la información *And* envía una confirmación por correo <br> **Scenario: Datos de registro no válidos** <br> *Given* el formulario de registro está disponible <br> *When* se envía sin nombre o correo válido, con contraseña de menos de ocho caracteres o sin aceptar los términos <br> *Then* el sistema identifica los campos que requieren corrección y no crea la cuenta. <br> **Scenario: Correo ya registrado** <br> *Given* existe una cuenta asociada al correo indicado <br> *When* se solicita otro registro con ese correo <br> *Then* el sistema rechaza el registro sin crear una cuenta duplicada. | EP-01|
| US-02 | Inicio de sesión | El usuario registrado en la plataforma SkyCrop requiere iniciar sesión a la plataforma usando sus credenciales para volver a tener acceso a su cuenta | **Scenario: Inicio de sesión exitoso** <br> *Given* El usuario ha ingresado los datos correctos <br> *When* Presiona el botón de iniciar sesión <br> *Then* El usuario ingresa a su cuenta dentro de la plataforma. <br> **Scenario: El usuario ingresa datos erróneos**<br> *Given* El usuario ingresa datos erróneos <br> *When* Presiona el botón de iniciar sesión <br> *Then* La página mostrará el mensaje de "Usuario o contraseña incorrecto" <br> **Scenario: Campos incompletos** <br> *Given* el formulario de inicio de sesión está disponible <br> *When* se intenta continuar sin correo o contraseña <br> *Then* el sistema solicita completar los campos y no inicia una sesión. <br> **Scenario: Segundo factor habilitado** <br> *Given* la cuenta tiene autenticación de dos factores activa y las credenciales son válidas <br> *When* se solicita iniciar sesión <br> *Then* el sistema solicita el código de verificación y permite el acceso únicamente después de validarlo. | EP-01|

**Presentación pública — Landing Page**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-08** | Landing Page | El visitante requiere conocer lo que la plataforma SkyCrop ofrece y los beneficios que puede brindarle para decidir si debería registrarse |- Visualización del proposito de la plataforma.<br>- Visualización de las funcionalidades y beneficios que ofrece.<br>- Visualización de los planes y precios.|-----|
| US-36 | Presentación de SkyCrop | El visitante de la Landing Page requiere ver una introducción clara con la propuesta de valor de SkyCrop para entender rápidamente qué hace el software. | **Scenario: Carga de la sección de Presentación** <br> *Given* que el visitante ingresa a la URL principal <br> *When* la página termina de cargar <br> *Then* se muestra el eslogan principal, una breve descripción y el botón para registrarse. <br> **Scenario: Acceso al registro** <br> *Given* la sección de presentación está visible <br> *When* el visitante selecciona el botón de registro <br> *Then* se abre la ruta de registro de la aplicación. | EP-08|
| US-37 | Demostración de funcionalidades de SkyCrop | El visitante requiere ver una sección interactiva de características de la plataforma para comprender las herramientas con las que cuenta el aplicativo. | **Scenario: Interacción con características** <br> *Given* el visitante hace scroll hasta la sección de funcionalidades <br> *When* visualiza los bloques interactivos de mapeo, telemetría y drones <br> *Then* puede ver animaciones o capturas de pantalla reales del panel interno. <br> **Scenario: Recurso visual no disponible** <br> *Given* la sección de funcionalidades incluye una imagen o animación <br> *When* el recurso no puede cargarse <br> *Then* la descripción textual de la funcionalidad permanece disponible. | EP-08 |
| US-38 | Muestra de beneficios para agricultores | El productor agrícola visitante requiere identificar de qué forma SkyCrop mejora el rendimiento de sus parcelas para evaluar la rentabilidad de su inversión. | **Scenario: Visualización de valor para agricultores** <br> *Given* el visitante está explorando la sección de beneficios <br> *When* filtra por el perfil 'Agricultor' <br> *Then* el sistema destaca métricas como el ahorro de agua, prevención de plagas y facilidad de uso. <br> **Scenario: Cambio de segmento** <br> *Given* la sección muestra beneficios para agrónomos <br> *When* el visitante selecciona el perfil Agricultor <br> *Then* se muestran los beneficios correspondientes a agricultores. | EP-08 |
| US-39 | Muestra de beneficios para agrónomos | El ingeniero agrónomo visitante requiere conocer el tipo de analítica y datos técnicos que recolecta el sistema para ver si se adapta a sus consultorías profesionales. | **Scenario: Visualización de valor para agrónomos** <br> *Given* el visitante está explorando la sección de beneficios <br> *When* filtra por el perfil 'Agrónomo' <br> *Then* la página muestra los gráficos detallados de índices de vegetación, automatización de reportes estacionales y gestión multi-parcela. <br> **Scenario: Cambio de segmento** <br> *Given* la sección muestra beneficios para agricultores <br> *When* el visitante selecciona el perfil Agrónomo <br> *Then* se muestran los beneficios correspondientes a agrónomos. | EP-08 |
| US-40 | Planes de suscripciones y precios| El visitante interesado requiere ver de forma transparente los planes y tarifas disponibles para seleccionar la opción que mejor se ajuste a sus necesidades. | **Scenario: Comparación de precios** <br> *Given* el visitante navega a la sección de tarifas <br> *When* revisa la cuadrícula de planes <br> *Then* el sistema detalla el costo mensual, características incluidas y un botón para suscribirse. <br> **Scenario: Selección de plan** <br> *Given* el visitante consulta los planes publicados <br> *When* selecciona la opción de suscribirse de un plan <br> *Then* la página dirige al acceso o registro de la aplicación sin presentar la suscripción como adquirida antes del pago. | EP-08 |
| US-41 | Opción de contacto| El visitante requiere tener una manera de comunicarse con personal de soporte de la plataforma para aclarar sus dudas. | **Scenario: Contacto mediante la plataforma** <br> *Given* el visitante lee la sección "Contáctanos" <br> *When* Llena el formulario *And* envía el mensaje <br> *Then* El sistema envía el mensaje al personal de soporte *And* Se guarda el correo del remitente para enviar una respuesta pronto. <br> **Scenario: Formulario no válido** <br> *Given* el visitante accede al formulario de contacto <br> *When* intenta enviarlo con campos obligatorios vacíos o correo de formato incorrecto <br> *Then* la página identifica los campos que requieren corrección y no envía el mensaje. <br> **Scenario: Servicio de contacto no disponible** <br> *Given* el visitante envía un formulario válido <br> *When* el servicio no puede recibir el mensaje <br> *Then* la página informa el fallo y no muestra una confirmación de envío. | EP-08 |
| US-42 | Navegación rápida por la Landing Page | El visitante requiere contar con una barra de navegación fija en la parte superior para saltar directamente a las secciones que le interesan sin perder tiempo. | **Scenario: Uso de la barra de navegación** <br> *Given* el visitante se encuentra en cualquier parte de la Landing Page <br> *When* hace clic en un elemento del menú <br> *Then* la pantalla realiza un desplazamiento suave hasta la sección correspondiente. <br> **Scenario: Navegación en pantalla pequeña** <br> *Given* el visitante utiliza un dispositivo de pantalla pequeña <br> *When* abre el menú y selecciona una sección <br> *Then* la página permite acceder a la sección elegida sin que el menú oculte su contenido. | EP-08 |
| US-43 | Pie de página informativo | El visitante requiere ver un footer con enlaces institucionales, términos de servicio y redes sociales para consultar información institucional y los canales de contacto. | **Scenario: Visualización del Footer** <br> *Given* el visitante llega al final de la página web <br> *When* revisa el pie de página <br> *Then* encuentra los accesos a políticas de privacidad, canales de soporte técnico y derechos reservados de SkyCrop. <br> **Scenario: Acceso a enlaces del pie** <br> *Given* el pie de página presenta enlaces institucionales, legales y de contacto <br> *When* el visitante selecciona uno de esos enlaces <br> *Then* se abre el destino correspondiente al texto del enlace. | EP-08 |

**Contratos transversales — RESTful API**

|Epic / Story ID|Título|Descripción|Criterios de aceptación|Relacionado con|
|:--------------|:-----|:----------|:----------------------|:--------------|
| **EP-09** | RESTful API | El desarrollador requiere que el proyecto cuente con una RESTful API para permitir la manipulación de datos y el acceso a otras funciones desde otros sistemas |  -Consulta de datos de la plataforma. <br>- Actualización de datos de la plataforma. <br>- Procesamiento de datos ingresados. |-----|



## 3.2. Impact Mapping. 
**SEGMENTO 1: AGRICULTORES**
<div align="center">
<img src="resources/imgs/IMSeg1.png" alt="IMSeg1" width="600">
</div>

**SEGMENTO 2: INGENIEROS AGRONOMOS**
<div align="center">
<img src="resources/imgs/IMSeg2.png" alt="IMSeg2" width="600">
</div>

## 3.3. Product Backlog.

El Product Backlog de SkyCrop reúne las User Stories y Technical Stories identificadas para el desarrollo del producto. El orden de presentación agrupa primero los contextos core, después los de soporte y finalmente los genéricos; registro e inicio de sesión cierran el contexto IAM. Las historias de la landing se presentan al final, fuera de la clasificación de Bounded Contexts. Los contratos del API acompañan a cada contexto. Este orden expresa la importancia del negocio y no sustituye las dependencias técnicas ni modifica el alcance histórico del Sprint 1, dedicado a la landing. La planificación de los siguientes sprints deberá considerar ambos criterios.

Los Story Points utilizan la escala de Fibonacci y representan una estimación relativa del esfuerzo necesario para implementar cada User Story. En las historias de la landing, las secciones informativas simples se estiman en 1 punto; la integración de contenido, los planes y la navegación adaptable, en 2 puntos; y el contacto con validación y envío a un servicio externo, en 3 puntos. Estas estimaciones consideran complejidad e incertidumbre y no equivalen a horas de trabajo.

**Product backlog desarrollado en Trello**
<div align="center">
<img src="resources/imgs/product-backlog-greentech.png" alt="Product Backlog - Trello" width="700">
</div>

Enlace al tablero: [Product Backlog en Trello](https://trello.com/b/L5lihF6B)

| # Orden | User Story ID | Título | Descripción | Story Points |
|:---:|:---:|---|---|:---:|
| 01 | US-23 | Generación de diagnóstico | El usuario con acceso a una parcela requiere que las imágenes sean analizadas y que el diagnóstico sea almacenado. | 3 |
| 02 | US-24 | Generación de mapa según diagnóstico | El usuario requiere contar con un mapa de los resultados del diagnóstico para ubicar las zonas que requieren atención. | 8 |
| 03 | US-25 | Historial de diagnósticos | El usuario requiere consultar diagnósticos anteriores para revisar la evolución del cultivo. | 2 |
| 04 | US-26 | Actualización de una parcela mediante diagnóstico | El usuario requiere que el estado de una parcela refleje los resultados de su diagnóstico más reciente. | 3 |
| 05 | TS-05 | Llamados para procesamientos | El desarrollador requiere solicitar el análisis de imágenes mediante la API para iniciar el diagnóstico de una parcela. | 5 |
| 06 | US-31 | Creación de reporte según la estación | El usuario requiere generar un reporte estacional utilizando los reportes obtenidos durante el monitoreo. | 3 |
| 07 | US-32 | Compartir reportes | El usuario requiere compartir los reportes generados mediante un enlace o correo electrónico. | 2 |
| 08 | US-33 | Guardado de reportes en la nube | El usuario requiere que los reportes se almacenen automáticamente para acceder al historial de diagnósticos. | 3 |
| 09 | US-34 | Comparación entre reportes | El usuario requiere seleccionar dos reportes para comparar los resultados entre ambos. | 3 |
| 10 | US-35 | Guardado de reportes como PDF | El usuario requiere descargar los reportes generados como archivos PDF. | 2 |
| 11 | TS-03 | Manejo de reportes | El desarrollador requiere consultar y descargar reportes mediante la API para utilizarlos en otras aplicaciones. | 5 |
| 12 | US-11 | Registro de parcela | El usuario requiere registrar el terreno por el cual el dron va a volar. | 2 |
| 13 | US-12 | Consulta de estado de una parcela | El usuario requiere consultar el estado de una parcela para conocer la información detectada durante su monitoreo. | 1 |
| 14 | US-13 | Visualización del mapa de una parcela | El usuario requiere visualizar el mapa de su parcela para identificar zonas de anomalías visualmente. | 3 |
| 15 | US-14 | Registro de cultivos en una parcela | El usuario requiere registrar el tipo de cultivo de su parcela para asociarlo al monitoreo realizado. | 2 |
| 16 | US-15 | Consulta de información de los cultivos | El usuario requiere acceder a la información de los cultivos asignados a sus parcelas. | 1 |
| 17 | US-16 | Invitación de compañeros | El administrador de una cuenta requiere invitar compañeros o agrónomos para compartir el monitoreo de las parcelas. | 3 |
| 18 | TS-02 | Manejo de datos de parcelas | El desarrollador requiere registrar y actualizar parcelas mediante la API para mantener su información desde una aplicación cliente. | 5 |
| 19 | US-17 | Conectar el dron | El usuario requiere conectar la aplicación con su dron. | 5 |
| 20 | US-18 | Gestionar la rutina de vuelo | El usuario requiere gestionar la rutina de vuelo que el dron va a realizar. | 5 |
| 21 | US-19 | Captura de imágenes mediante dron | El usuario requiere que el dron capture imágenes automáticamente durante su rutina. | 5 |
| 22 | US-20 | Parametrización de vuelo del dron | El usuario requiere configurar parámetros técnicos de vuelo para optimizar la captura de imágenes. | 3 |
| 23 | US-21 | Envío de imágenes tomadas por el dron | El usuario requiere que el dron envíe las imágenes capturadas para que puedan ser procesadas por el sistema. | 3 |
| 24 | US-22 | Visualización de imágenes tomadas por el dron | El usuario requiere visualizar las imágenes capturadas para verificar la calidad del patrullaje. | 2 |
| 25 | TS-04 | Manejo de datos de drones | El desarrollador requiere registrar el estado de los drones mediante la API para consultar su información actualizada. | 5 |
| 26 | US-06 | Adquisición de suscripciones | El usuario registrado requiere adquirir una suscripción para acceder a las funcionalidades pagadas de la plataforma. | 3 |
| 27 | US-07 | Pagar la suscripción con tarjeta | El usuario registrado requiere pagar su suscripción con tarjeta de manera rápida y segura. | 5 |
| 28 | US-08 | Confirmación de pagos | El usuario registrado requiere recibir una confirmación de pago para mantener un registro de sus transacciones. | 2 |
| 29 | US-09 | Consulta de detalles de la suscripción actual | El usuario suscrito requiere consultar los detalles de su suscripción y las funcionalidades disponibles. | 1 |
| 30 | US-10 | Cancelación de suscripciones | El usuario suscrito requiere cancelar su suscripción para evitar gastos accidentales. | 1 |
| 31 | US-03 | Cambiar la información del perfil | El usuario registrado requiere cambiar la información de su perfil para corregir datos incorrectos o desactualizados. | 1 |
| 32 | TS-01 | Manejo de datos de usuarios | El desarrollador requiere consultar y actualizar datos de usuarios mediante la API para integrar la gestión de perfiles. | 5 |
| 33 | US-27 | Notificación de diagnóstico realizado | El usuario requiere recibir una notificación cuando el diagnóstico de una parcela esté disponible. | 2 |
| 34 | US-28 | Notificación de anomalía detectada | El usuario requiere recibir una notificación especial cuando se detecte una anomalía. | 2 |
| 35 | US-29 | Notificación de fallo del dron | El usuario requiere recibir una alerta inmediata si el dron presenta una falla durante una ruta. | 2 |
| 36 | US-30 | Recordatorio de renovación de suscripción | El usuario registrado requiere recibir un aviso antes del vencimiento de su suscripción. | 1 |
| 37 | TS-06 | Gestión de notificaciones | El desarrollador requiere solicitar notificaciones mediante la API para comunicar eventos a los usuarios correspondientes. | 3 |
| 38 | US-04 | Recuperación de acceso | El usuario registrado requiere recuperar el acceso a su cuenta en caso olvide su contraseña. | 3 |
| 39 | US-05 | Autenticación de dos factores | El usuario registrado requiere activar la autenticación de dos factores para contar con una segunda capa de seguridad. | 2 |
| 40 | TS-07 | Servicio de autenticación | El desarrollador requiere autenticar usuarios mediante la API para acceder a las operaciones autorizadas desde una aplicación cliente. | 3 |
| 41 | US-01 | Registro de cuenta de usuario | El usuario de la plataforma SkyCrop requiere registrarme en la plataforma para poder acceder a las funcionalidades que ofrece. | 2 |
| 42 | US-02 | Inicio de sesión | El usuario registrado requiere iniciar sesión usando sus credenciales para volver a tener acceso a su cuenta. | 2 |
| 43 | US-36 | Presentación de SkyCrop | El visitante requiere ver una introducción clara con la propuesta de valor de SkyCrop para entender rápidamente qué hace el software. | 1 |
| 44 | US-37 | Demostración de funcionalidades de SkyCrop | El visitante requiere conocer las características de la plataforma para comprender las herramientas disponibles. | 2 |
| 45 | US-38 | Muestra de beneficios para agricultores | El productor agrícola visitante requiere conocer los beneficios de SkyCrop para evaluar su utilidad en sus parcelas. | 1 |
| 46 | US-39 | Muestra de beneficios para agrónomos | El ingeniero agrónomo visitante requiere conocer la analítica e información que ofrece el sistema para evaluar su utilidad profesional. | 1 |
| 47 | US-40 | Planes de suscripciones y precios | El visitante interesado requiere conocer los planes y tarifas para seleccionar una opción adecuada a sus necesidades. | 2 |
| 48 | US-41 | Opción de contacto | El visitante requiere poder comunicarse con el personal de soporte para aclarar sus dudas. | 3 |
| 49 | US-42 | Navegación rápida por la Landing Page | El visitante requiere contar con una barra de navegación fija para acceder rápidamente a las diferentes secciones. | 2 |
| 50 | US-43 | Pie de página informativo | El visitante requiere ver un footer con información institucional, términos y medios de contacto. | 2 |

**Technical Stories**

Las siguientes Technical Stories complementan las funcionalidades del producto mediante la RESTful API. La columna de orden remite a su posición en la tabla principal y sigue el mismo orden de contextos. Las estimaciones corresponden a las registradas en la tabla principal del Product Backlog.

| # Orden | Technical Story ID | Título | Descripción | Story Points |
|:---:|:---:|---|---|:---:|
| 05 | TS-05 | Solicitud de procesamiento de imágenes | El desarrollador requiere solicitar el análisis de imágenes mediante la API para iniciar el diagnóstico de una parcela. | 5 |
| 11 | TS-03 | Manejo de reportes | El desarrollador requiere consultar y descargar reportes mediante la API para utilizarlos desde otras aplicaciones. | 5 |
| 18 | TS-02 | Manejo de datos de parcelas | El desarrollador requiere registrar y actualizar parcelas mediante la API para mantener su información desde una aplicación cliente. | 5 |
| 25 | TS-04 | Manejo de datos de drones | El desarrollador requiere registrar el estado de los drones mediante la API para consultar información actualizada. | 5 |
| 32 | TS-01 | Manejo de datos de usuarios | El desarrollador requiere consultar y actualizar datos de usuarios mediante la API para integrar la gestión de perfiles. | 5 |
| 37 | TS-06 | Gestión de notificaciones | El desarrollador requiere solicitar notificaciones mediante la API para comunicar eventos a los usuarios correspondientes. | 3 |
| 40 | TS-07 | Servicio de autenticación | El desarrollador requiere autenticar usuarios mediante la API para acceder a operaciones autorizadas. | 3 |


<div style="page-break-after: always;"></div>

# Capítulo IV: Product Design 

## 4.1. Style Guidelines. 
### 4.1.1. General Style Guidelines. 
Las guías generales de estilo de SkyCrop establecen la identidad visual y los principios de diseño que guiarán la experiencia en la plataforma web y dispositivos móviles. Su propósito es democratizar el acceso a la agricultura de precisión mediante un diseño que transmita confianza y accesibilidad, asegurando la eficiencia en la interacción para los usuarios principales: agricultores e ingenieros agrónomos.

**Paleta de colores**
- **Primarios y Secundarios:** Se priorizarán tonos verdes (que representan los cultivos y la salud vegetal), combinados con tonos azules o grises tecnológicos (que representan el cielo, el agua y los drones) para reflejar la fusión entre agricultura y tecnología AgTech.
- **Contraste:** Se emplearán colores con un alto nivel de contraste visual. Esto es fundamental porque los agricultores e ingenieros agrónomos utilizarán la aplicación en exteriores, bajo la luz solar intensa propia de las zonas rurales.
- **Alertas y Semaforización:** Se utilizará un sistema de semaforización (rojo, amarillo, verde) sobre los mapas visuales para identificar y resaltar de manera temprana anomalías críticas, tales como el estrés hídrico, las plagas o la deficiencia de fertilizantes.

**Tipografía**
- **Fuente principal:** Se utilizarán fuentes Sans-Serif limpias y modernas, como Roboto o Open Sans.
- **Legibilidad:** Estas fuentes garantizan una alta legibilidad en pantallas de dispositivos móviles y tablets, que son las herramientas que los usuarios llevarán consigo a las parcelas.

**Iconografía y gráficos**
- Interfaces amplias con botones y controles de mapas lo suficientemente grandes para poder ser operados con total facilidad durante el trabajo físico en el campo.
- Las interfaces deben destacar visualmente de forma rápida y comprensible las anomalías encontradas tras el procesamiento de las imágenes aéreas.

**Estilo de interacción**
- **Feedback visual rápido:** Integración de enlaces directos o atajos (navegación contextual) dentro de los mapas visuales generados.
- **Transiciones orientadas a la acción:** Al detectar un área con anomalías, el sistema debe permitir al usuario saltar directamente desde esa alerta hacia el historial de reportes de esa misma ubicación geográfica exacta para realizar comparaciones rápidas de los ciclos.

**Accesibilidad**
- **Lenguaje y Tono de Voz:** La comunicación debe ser profesional, clara y educativa, utilizando estrictamente el lenguaje ubicuo y agronómico familiar para el usuario. Se debe evitar por completo el uso de tecnicismos informáticos complejos o de programación, ya que el segmento objetivo carece de estos conocimientos.
- **Modo Offline First:** La interfaz debe indicar de forma clara e inequívoca qué herramientas, mapas y reportes están disponibles sin conexión a internet. Esto prevé los problemas de conectividad intermitente que caracterizan a los campos de cultivo y zonas rurales.

### 4.1.2. Web Style Guidelines. 
La versión web de SkyCrop está diseñada para ofrecer una experiencia simple, confiable e intuitiva, enfocada en democratizar el acceso a la agricultura de precisión para los principales usuarios: agricultores e ingenieros agrónomos. Su diseño visual y funcional está pensado para operar eficientemente tanto en la planificación desde un escritorio como durante el trabajo físico en los campos de cultivo.
- **Diseño responsivo e interfaces amplias:** La plataforma se adapta de manera óptima a navegadores web, así como a dispositivos móviles y tablets, que son las herramientas principales que los usuarios llevarán a las parcelas. Es un requisito estricto que los botones, tarjetas y controles de mapas sean lo suficientemente grandes para poder ser operados con total facilidad en el campo y bajo condiciones de movilidad.
- **Feedback visual y semaforización (Hover & Alerts):** Los elementos interactivos proporcionarán retroalimentación inmediata para confirmar acciones. Sobre los mapas visuales del terreno, se implementará un sistema de semaforización (rojo, amarillo, verde) que resaltará visualmente y de forma rápida las anomalías detectadas por los drones, alertando tempranamente sobre problemas críticos como estrés hídrico, presencia de plagas o deficiencia de fertilizantes.
- **Navegación principal y contextual:** La navegación principal se ubicará en un menú lateral (sidebar) colapsable, asegurando el acceso rápido a módulos vitales como: Mis Parcelas, Planificar Vuelo (Rutas Automatizadas), Mapas de Salud, Historial de Cultivos y Configuración de Suscripción. Adicionalmente, se habilitará una navegación contextual directamente sobre los mapas: al interactuar con un área marcada con anomalías, el usuario podrá saltar directamente hacia el historial de reportes de esa misma ubicación geográfica.
- **Adaptabilidad Offline (Modo Offline First):** A diferencia de aplicaciones convencionales, la interfaz de SkyCrop debe indicar de manera clara e inequívoca mediante iconos o cambios de estado qué herramientas, mapas y reportes se encuentran disponibles para su uso sin conexión a internet. Esto es vital para mitigar el problema de conectividad intermitente que caracteriza a las zonas rurales y agrícolas.
- **Paneles modulares y organización cronológica:** El contenido informativo clave, como el módulo de historial de cultivos y los reportes almacenados en la nube, se presentará mediante paneles modulares ordenados cronológicamente. Este diseño facilita la lectura cruzada de datos, permitiendo a los ingenieros agrónomos comparar visualmente distintos ciclos estacionales y tomar decisiones rápidas sin necesidad de conocimientos técnicos en programación.

## 4.2. Information Architecture. 
En esta sección se definen las decisiones de arquitectura de información que guiarán la organización del contenido en la experiencia web y móvil de SkyCrop, incluyendo la Landing Page y las futuras interfaces de gestión agrícola.
El objetivo principal es garantizar que los segmentos objetivo, conformados por agricultores e ingenieros agrónomos, se adapten de manera intuitiva a la funcionalidad del producto. Se busca que los usuarios encuentren fácilmente lo que necesitan, como la planificación de rutas de vuelo, la visualización de mapas de salud del terreno y el historial de reportes, disfrutando de una navegación fluida y satisfactoria incluso en entornos de campo con conectividad limitada.
Las propuestas de arquitectura están diseñadas siguiendo principios de usabilidad, claridad, adaptabilidad offline y el uso estricto del lenguaje ubicuo del sector agrícola, considerando los siguientes componentes estructurales:

- Organization Systems
- Labeling Systems
- SEO Tags and Meta Tags
- Searching Systems
- Navigation Systems

### 4.2.1. Organization Systems. 
**Jerarquía Visual (Visual Hierarchy)**
Se aplicará una jerarquía visual clara en todas las páginas e interfaces de la plataforma, priorizando los accesos más críticos para el flujo de trabajo agrícola diario:

- "Mis Parcelas"
- "Planificar Vuelo" (Rutas Automatizadas)
- "Mapas de Salud"
- "Historial de Cultivos"
- "Gestión de Cooperativa"

El tamaño, contraste y peso de los elementos gráficos guiarán la atención del usuario hacia la información más relevante, utilizando especialmente el sistema de semaforización (rojo, amarillo, verde) para alertar de inmediato sobre anomalías detectadas en los mapas, así como destacar los botones primarios para guardar rutas o iniciar vuelos.

**Organización Secuencial (Sequential Organization)**
En procesos clave o que requieren precisión técnica por parte del usuario, se implementará una organización estructurada paso a paso. Esto facilitará que los agricultores completen acciones complejas de forma lógica y sin errores:

- “Configuración de Rutas de Vuelo Automatizadas”
- “Registro de Nuevas Parcelas”
- “Gestión de Suscripciones (Básico, Profesional, Corporativo)”

Ejemplo del proceso de configuración de vuelo automatizado:

- Seleccionar la parcela específica a monitorear dentro de la consola de gestión.
- Delimitar visualmente el área de cobertura sobre el mapa interactivo.
- Confirmar los parámetros de vuelo (altura, velocidad, solapamiento) adaptados al tipo de cultivo.
- Guardar la rutina para vuelos recurrentes o ejecutar la misión de inmediato con el dron compatible.

**Organización Matricial (Matricial Organization)**
Para los módulos de visualización de parcelas y análisis de reportes, se aplicará un modelo matricial que permita a los ingenieros agrónomos y gestores comparar múltiples opciones y terrenos en un mismo nivel jerárquico.
Los filtros paramétricos avanzados incluirán:

- Estado general de la parcela (saludable, en riesgo, crítica).
- Tipo de anomalía detectada (estrés hídrico, plagas, deficiencia de nutrientes).
- Fechas de escaneo (últimos 30 días, ciclo estacional anterior).

Esto facultará a los ingenieros agrónomos a cruzar datos visuales de forma automatizada y tomar decisiones rápidas e informadas para mitigar pérdidas económicas.

**Esquemas de Categorización**
Según el tipo de contenido y el módulo de la plataforma, se aplicarán distintos esquemas de organización para garantizar un acceso eficiente:

- **Jerárquico (Estructural):** Orientado principalmente a las suscripciones Corporativas, donde la información fluye desde la entidad administradora hacia los equipos de trabajo, luego a las parcelas asignadas y finalmente a los reportes individuales.
- **Cronológico:** Implementado de manera estricta en el módulo de "Historial de cultivos", ordenando los reportes por fechas para permitir la lectura cruzada y comparación de las condiciones de las plantas a lo largo de los diferentes ciclos estacionales.
- **Por Tópicos (Diagnósticos):** Categorizando los mapas y alertas visuales según variables agronómicas precisas, tales como "Mapas NDVI", "Niveles de humedad" o "Presencia de maleza".
- **Alfabético:** Para el listado de miembros del equipo de trabajo o la búsqueda rápida de parcelas guardadas por nombre dentro de la barra de búsqueda global.

### 4.2.2. Labeling Systems. 
La representación de los datos en la plataforma SkyCrop busca ser clara, intuitiva y sin ambigüedades, empleando el lenguaje ubicuo recopilado de los usuarios. Para ello se establecen las siguientes directrices de etiquetado:

**Principios de Etiquetado**
- Utilizar un mínimo número de palabras para agilizar la lectura, especialmente en exteriores.
- Preferir términos comunes en el ámbito agronómico y fáciles de comprender, evitando tecnicismos informáticos o de programación.
- Mantener consistencia en la terminología a lo largo de toda la aplicación web y móvil.

**Etiquetas principales propuestas**

| Área                    | Etiqueta asignada          | Propósito                           |
| ----------------------- | -------------------------- | ----------------------------------- |
| Gestión de terrenos     |      "Mis Parcelas"        | Visualizar y administrar las áreas de cultivo registradas en el sistema.|
| Vuelos automatizados    |    "Planificar Vuelo"      | Configurar las rutas de los drones adaptadas al tipo de cultivo.|
| Visor de resultados     |     "Mapas de Salud"       | Visualizar el terreno escaneado y la semaforización de anomalías detectadas. |
| Reportes en la nube     |  "Historial de Cultivos"   | Ver diagnósticos y cruzar datos de diferentes ciclos agrícolas estacionales.|
| Equipo y cuentas        |  "Gestión de Cooperativa"  | Administrar múltiples usuarios, permisos y suscripciones (Básico, Profesional, Corporativo).|

Dentro de los filtros (especialmente en los módulos de mapas y reportes) se emplearán palabras clave simples y técnicas del sector como:
- "Estado" (saludable, en riesgo, crítica).
- "Anomalía" (estrés hídrico, plagas, deficiencia de nutrientes, maleza).
- "Fecha de escaneo" (últimos 30 días, ciclo estacional anterior).
- "Índice de vegetación" (NDVI, NDRE).

Esto facilita que tanto agricultores como ingenieros agrónomos interpreten de inmediato la información de sus terrenos y las opciones de la interfaz, agilizando la toma de decisiones para mitigar pérdidas económicas sin necesidad de explicaciones adicionales.

### 4.2.3. SEO Tags and Meta Tags 
Para optimizar la visibilidad y accesibilidad de SkyCrop en motores de búsqueda, se establecen los siguientes SEO Tags y Meta Tags que serán implementados tanto en la Landing Page como en la Web Application:

| Página                           | Title                                            | Meta Description            | Meta Keywords            | Author         |
| -------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------------- |
| Landing Page                     | Agricultura de Precisión y Automatización de Drones - SkyCrop         | SkyCrop es la plataforma digital de GreenTech para automatizar vuelos de drones y monitorear cultivos. Detecta a tiempo plagas, estrés hídrico y deficiencias mediante mapas NDVI accesibles y precisos. | agricultura de precisión, software AgTech, drones agrícolas, automatización de vuelos, monitoreo de cultivos, fotogrametría agrícola, mapas NDVI, estrés hídrico | Equipo GreenTech |
| Web Application - Home           | SkyCrop App - Gestión de Parcelas a tu Alcance | Con SkyCrop administra tus terrenos, gestiona de forma colaborativa los equipos de tu cooperativa y supervisa el estado general de múltiples cultivos en un solo lugar.| gestión de parcelas, monitoreo agrícola online, cooperativas agrarias, software agrícola, administración de cultivos, AgTech | Equipo GreenTech |
| Web Application - Historial y Mapas | SkyCrop - Mapas de Salud y Reportes Agrícolas| Visualiza mapas de salud del terreno, cruza datos visuales y compara diferentes ciclos agrícolas estacionales almacenados de forma segura en la nube.| mapas de salud agrícola, diagnóstico agronómico, historial de cultivos, detección de plagas, análisis de cultivos en la nube|Equipo GreenTech|
| Página de reporte de parcela | Reporte de Salud: [[Nombre de la Parcela]] - [[Fecha]] - SkyCrop | Revisa el diagnóstico detallado de la parcela [[Nombre de la Parcela]]. Identifica tempranamente áreas con [[Tipo de Anomalía]] y optimiza el uso de recursos para evitar pérdidas. | reporte agrícola [[Nombre de la Parcela]], análisis NDVI [[Cultivo]], anomalías agrícolas, reporte agronómico, mapa visual de terreno|Equipo GreenTech|
| Web Application - Login | Iniciar sesión - SkyCrop | Accede a tu cuenta de SkyCrop para gestionar tus parcelas, drones, diagnósticos y reportes agrícolas desde un solo lugar. | iniciar sesión SkyCrop, acceso plataforma agrícola, gestión de parcelas, monitoreo agrícola online | Equipo GreenTech |
| Web Application - Register | Crear cuenta - SkyCrop | Regístrate en SkyCrop como agricultor o ingeniero agrónomo y comienza a monitorear tus cultivos con vuelos de drones, diagnósticos y mapas de salud. | registro SkyCrop, crear cuenta agrícola, software AgTech, monitoreo de cultivos, agricultura de precisión | Equipo GreenTech |
| Web Application - Planes y Suscripciones | Planes y Suscripciones - SkyCrop | Compara los planes de suscripción de SkyCrop, elige el que se ajusta al tamaño de tus parcelas y de tu equipo de trabajo y paga de forma segura con PayPal. | planes SkyCrop, suscripción agrícola, precios software agrícola, pago con PayPal, monitoreo de parcelas | Equipo GreenTech |


### 4.2.4. Searching Systems. 
Para optimizar la capacidad de búsqueda dentro de la plataforma web y móvil de SkyCrop, se implementarán sistemas directos y basados en filtros paramétricos, diseñados para agilizar el flujo de trabajo diario de agricultores, ingenieros agrónomos y gestores de cooperativas.  

**Tipos de búsqueda ofrecidos**
- Búsqueda Directa Global (Header Search Box):

  - Visible en la cabecera de todas las vistas principales de la consola de gestión.
  - Permite ubicar rápidamente parcelas específicas, rutinas de vuelo automatizadas previamente guardadas o perfiles de los miembros del equipo de la cooperativa.
  - Incluye autocompletado con sugerencias relevantes al contexto agrícola (ejemplo: "Parcela Norte", "Historial Octubre", "Juan Pérez").
  
- Sistema de Filtros Avanzados (Módulo de Historial y Mapas): Dentro del módulo de historial de cultivos y reportes en la nube, los ingenieros agrónomos contarán con filtros paramétricos para cruzar datos y refinar la búsqueda de diagnósticos:

  - Estado de la parcela: Saludable, en riesgo, crítica.
  - Tipo de anomalía detectada: Presencia de plagas, estrés hídrico, deficiencia de nutrientes.
  - Fechas de escaneo: "Últimos 30 días", "Ciclo estacional anterior" o rangos de fechas personalizados.
 
- Búsqueda específica en "Gestión de Cooperativa":
  - Por nombre del ingeniero o agricultor asignado.
  - Por rol dentro del equipo de trabajo.
 
**Presentación de resultados**
- Resultados dinámicos e integrados al modo Offline: El listado se actualizará en tiempo real al aplicar filtros. Si el usuario está en el campo con conectividad intermitente, el sistema priorizará mostrar los reportes y mapas cacheados disponibles sin conexión.

- Organización matricial (Tarjetas/Cards): Cada resultado de parcela o reporte se mostrará en forma de tarjeta incluyendo:

  - Miniatura del mapa visual o mapa NDVI generado.
  - Nombre de la parcela, fecha del escaneo y métricas clave.
  - Indicador visual de semaforización (rojo, amarillo, verde) resaltando la salud general del cultivo.
  - Botón de acción principal ("Ver diagnóstico detallado", "Ejecutar ruta de vuelo").

- Resultados ordenables: Los usuarios podrán ordenar el listado por:
  - Fecha del reporte (cronológico).
  - Nivel de criticidad del estado de la parcela (de mayor a menor riesgo).
  - Nombre de la parcela (alfabético).

Con este sistema, SkyCrop garantiza búsquedas rápidas, comparaciones claras entre ciclos agrícolas y filtros relevantes que permiten a los agricultores identificar problemas en sus terrenos de forma inmediata y sin complicaciones técnicas.  

### 4.2.5. Navigation Systems. 
El sistema de navegación de SkyCrop está diseñado para guiar a los usuarios (agricultores, ingenieros agrónomos y gestores de cooperativas) de manera fluida. El objetivo es asegurar que encuentren las herramientas que buscan de forma natural, rápida e intuitiva, considerando especialmente el uso de la aplicación en el campo.

**Principios de navegación**

- Navegación principal fija: Un menú lateral (sidebar) colapsable o fijo estará presente en todo momento. Este será accesible desde cualquier parte de la consola de gestión, tanto en web como en móvil.
- Accesos rápidos: Se priorizarán los accesos a las secciones principales y de mayor uso: Mis Parcelas, Planificar Vuelo, Mapas de Salud y Gestión de Cooperativa.
- Navegación contextual (Cross-linking): Se colocarán atajos directamente dentro de los mapas visuales del terreno. Esto permitirá al usuario saltar de un "área anómala detectada" directamente hacia el historial de reportes de esa ubicación exacta para hacer comparaciones rápidas.
- Pistas visuales: Se utilizará un sistema de semaforización (rojo, amarillo, verde) y estados activos en los menús para indicar claramente la sección actual y resaltar alertas críticas urgentes.
- Breadcrumbs (Navegación estructural): Se implementarán en procesos secuenciales y módulos profundos para que el usuario siempre sepa en qué nivel del sistema está. Se utilizarán esquemas como: Inicio > Mis Parcelas > Parcela Norte > Reporte Estacional Octubre.

**Flujo de navegación en la Landing Page**

- El visitante accede a la Landing Page de SkyCrop.

- Puede navegar rápidamente a:

  - Conocer más sobre la tecnología AgTech y la compatibilidad con drones comerciales estándar.
  - Explorar las opciones de suscripción (Básico, Profesional, Corporativo).
  - Registrarse como productor independiente o como entidad cooperativa.

- Se invita a la acción con CTA (Call to Action) claros como:

  - "Optimiza tus cultivos con SkyCrop".
  - "Inicia tu prueba gratuita".  

**Flujo de navegación en la Web / Mobile Application**

- Menú principal: Organizado con íconos de gran tamaño y texto claro para facilitar la operación en exteriores (Mis Parcelas, Planificar Vuelo, Mapas de Salud, Historial de Cultivos, Gestión de Cooperativa).
- En Mis Parcelas: Se visualiza el listado de terrenos registrados y se revisa rápidamente su estado general de salud.
- En Planificar Vuelo: El usuario configura de manera secuencial las rutas automatizadas de los drones delimitando áreas sobre el mapa.
- En Mapas de Salud: Se revisan los resultados de los escaneos fotogramétricos (mapas NDVI) y las alertas visuales por estrés hídrico, plagas o falta de nutrientes.
- En Historial de Cultivos: Se cruzan y comparan datos visuales de diferentes ciclos agrícolas estacionales mediante paneles organizados cronológicamente y almacenados en la nube.
- En Gestión de Cooperativa: El administrador delega tareas, supervisa múltiples equipos de trabajo y administra los permisos de su suscripción.  

## 4.3. Landing Page UI Design. 

### 4.3.1. Landing Page Wireframe. 

Los wireframes de la landing page utilizan una estructura simple para presentar sus secciones, de acuerdo con la heurística de diseño estético y minimalista. La barra de navegación ofrece accesos directos a las secciones y responde a la heurística de flexibilidad y eficiencia de uso.

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-landing-1.jpg" alt="Landing Page Wireframe - Parte 1" width="600">
</div>


<div align="center">
<img src="resources/imgs/chapter_4/wireframe-landing-2.jpg" alt="Landing Page Wireframe - Parte 2" width="600">
</div>


<div align="center">
<img src="resources/imgs/chapter_4/wireframe-landing-3.jpg" alt="Landing Page Wireframe - Parte 3" width="600">
</div>



### 4.3.2. Landing Page Mock-up. 

A partir de los wireframes realizados para la Landing Page, se elaboraron los Mock-ups. La paleta de colores sigue las pautas definidas previamente en la sección 'General Style Guidelines'. 


<div align="center">
<img src="resources/imgs/chapter_4/mockup-landing-1.jpg" alt="Landing Page Mock-up - Parte 1" width="600">
</div>

<div align="center">
<img src="resources/imgs/chapter_4/mockup-landing-2.jpg" alt="Landing Page Mock-up - Parte 2" width="600">
</div>

<div align="center">
<img src="resources/imgs/chapter_4/mockup-landing-3.jpg" alt="Landing Page Mock-up - Parte 3" width="600">
</div>


## 4.4. Web Applications UX/UI Design. 

La propuesta visual de la aplicación web SkyCrop se desarrolla en Figma para los segmentos de agricultores e ingenieros agrónomos. Como primer avance, se crearon fundamentos visuales editables: paleta de colores, variables semánticas, estilos tipográficos Roboto, espaciado, radios y elevaciones. Estos recursos se incorporaron en una página nueva para preservar los diseños existentes del equipo.

El diseño adopta Material Design como referencia, los verdes y azules definidos para SkyCrop, controles amplios y una jerarquía de información orientada al monitoreo de cultivos. Las pantallas previstas cubrirán acceso, parcelas, drones, reportes, diagnósticos y colaboración, con adaptación a escritorio y móvil e inglés predeterminado con soporte para español latinoamericano.

**Estado del avance:** fundamentos creados; componentes reutilizables, pantallas, flujos y prototipos pendientes. No se presenta este avance como un prototipo terminado.

- [Fundamentos visuales en Figma](https://www.figma.com/design/1nlenowk3dSY0qdNiG6hYD/Diseno-UX-UI---SkyCrop?node-id=45-3).
- [Detalle de la entrega incremental y sus verificaciones](resources/design/web-app/README.md).

### 4.4.1. Web Applications Wireframes. 

Los wireframes de la aplicación web incluyen encabezados que permiten identificar la sección actual y las acciones disponibles, de acuerdo con la heurística de visibilidad del estado del sistema. La navegación superior y lateral mantiene una estructura común entre las secciones para facilitar su uso.

**Página de inicio de sesión:**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-1.jpg" alt="Web App Wireframe 1" width="600">
</div>

**Página de pago de suscripción:**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-2.jpg" alt="Web App Wireframe 2" width="600">
</div>

**Página de inicio**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-3.jpg" alt="Web App Wireframe 3" width="600">
</div>

**Página de parcelas agrícolas registradas**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-4.jpg" alt="Web App Wireframe 4" width="600">
</div>

**Página de drones registrados**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-5.jpg" alt="Web App Wireframe 5" width="600">
</div>

**Sección de registro de parcelas agrícolas**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-6.jpg" alt="Web App Wireframe 6" width="600">
</div>

**Sección de información de un dron registrado**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-7.jpg" alt="Web App Wireframe 7" width="600">
</div>

**Historial de reportes por estación generados**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-8.jpg" alt="Web App Wireframe 8" width="600">
</div>

**Dashboard de reporte de estación**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-9.jpg" alt="Web App Wireframe 9" width="600">
</div>

**Historial de diagnósticos generados**

<div align="center">
<img src="resources/imgs/chapter_4/wireframe-desktop-10.jpg" alt="Web App Wireframe 10" width="600">
</div>

### 4.4.2. Web Applications Wireflow Diagrams. 

Antes de elaborar los diagramas de wireflow, se definieron los siguientes objetivos de usuario:

- Los agricultores e ingenieros agrónomos requieren acceder a la plataforma mediante una cuenta.
- Los agricultores requieren registrar sus parcelas agrícolas en la plataforma.
- Los ingenieros agrónomos requieren monitorear el estado de los drones agrícolas desde la plataforma.
- Los agricultores e ingenieros agrónomos requieren consultar reportes estacionales de sus parcelas agrícolas.
- Los agricultores e ingenieros agrónomos requieren consultar diagnósticos sobre el estado de sus cultivos.

A partir de estos objetivos, se elaboraron los siguientes wireflows:

Wireflow 1: Acceso a la plataforma

<div align="center">
<img src="resources/imgs/chapter_4/wireflow-1.png" alt="Wireflow 1" width="600">
</div>

Wireflow 2: Registro de parcela agrícola

<div align="center">
<img src="resources/imgs/chapter_4/wireflow-2.png" alt="Wireflow 2" width="600">
</div>

Wireflow 3: Gestión de drones

<div align="center">
<img src="resources/imgs/chapter_4/wireflow-3.png" alt="Wireflow 3" width="600">
</div>

Wireflow 4: Visualización de reportes

<div align="center">
<img src="resources/imgs/chapter_4/wireflow-4.png" alt="Wireflow 4" width="600">
</div>

Wireflow 5: Lectura de diagnósticos

<div align="center">
<img src="resources/imgs/chapter_4/wireflow-5.png" alt="Wireflow 5" width="600">
</div>

### 4.4.3. Web Applications Mock-ups.

A partir de los wireframes elaborados, se realizaron los Mock-ups de la aplicación web. Estos diseños siguen la misma paleta de colores definida en las pautas y usada en la Landing Page, lo cual fortalece la consistencia entre diseño.

**Página de inicio de sesión:**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-1.jpg" alt="Web App Mock-up 1" width="600">
</div>

**Página de pago de suscripción:**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-2.jpg" alt="Web App Mock-up 2" width="600">
</div>

**Página de inicio**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-3.jpg" alt="Web App Mock-up 3" width="600">
</div>

**Página de parcelas agrícolas registradas**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-4.jpg" alt="Web App Mock-up 4" width="600">
</div>

**Página de drones registrados**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-5.jpg" alt="Web App Mock-up 5" width="600">
</div>

**Sección de registro de parcelas agrícolas**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-6.jpg" alt="Web App Mock-up 6" width="600">
</div>

**Sección de información de un dron registrado**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-7.jpg" alt="Web App Mock-up 7" width="600">
</div>

**Historial de reportes por estación generados**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-8.jpg" alt="Web App Mock-up 8" width="600">
</div>

**Dashboard de reporte de estación**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-9.jpg" alt="Web App Mock-up 9" width="600">
</div>

**Historial de diagnósticos generados**

<div align="center">
<img src="resources/imgs/chapter_4/mockup-desktop-10.jpg" alt="Web App Mock-up 10" width="600">
</div>

### 4.4.4. Web Applications User Flow Diagrams.

Los User Flow Diagrams representan los recorridos de la aplicación a partir de los wireflows y mock-ups.

Userflow 1: Acceso a la plataforma

<div align="center">
<img src="resources/imgs/chapter_4/userflow-1.png" alt="Wireflow 1" width="600">
</div>

Userflow 2: Registro de parcela agrícola

<div align="center">
<img src="resources/imgs/chapter_4/userflow-2.png" alt="Wireflow 2" width="600">
</div>

Wireflow 3: Gestión de drones

<div align="center">
<img src="resources/imgs/chapter_4/userflow-3.png" alt="Wireflow 3" width="600">
</div>

Userflow 4: Visualización de reportes

<div align="center">
<img src="resources/imgs/chapter_4/userflow-4.png" alt="Wireflow 4" width="600">
</div>

Userflow 5: Lectura de diagnósticos

<div align="center">
<img src="resources/imgs/chapter_4/userflow-5.png" alt="Wireflow 5" width="600">
</div>


## 4.5. Web Applications Prototyping. 

El prototipo de la aplicación web utiliza la estructura de los mock-ups y los recorridos definidos en los User Flow Diagrams para representar la navegación entre las funciones principales.

Enlace del prototipo realizado en Figma: [https://www.figma.com/proto/1nlenowk3dSY0qdNiG6hYD/Dise%C3%B1o-UX-UI---SkyCrop?node-id=85-266&p=f&t=3mUFit5D9c68mFrX-1&scaling=min-zoom&content-scaling=fixed&page-id=5%3A2&starting-point-node-id=85%3A266](https://www.figma.com/proto/1nlenowk3dSY0qdNiG6hYD/Dise%C3%B1o-UX-UI---SkyCrop?node-id=85-266&p=f&t=3mUFit5D9c68mFrX-1&scaling=min-zoom&content-scaling=fixed&page-id=5%3A2&starting-point-node-id=85%3A266)

Enlace al video de presentación del prototipo: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDnRI9W8acKTphuXimXgKQZAZwHkoPGAoMBGMpwR7lqt9Y?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=o1bQkf](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDnRI9W8acKTphuXimXgKQZAZwHkoPGAoMBGMpwR7lqt9Y?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=o1bQkf)

<div align="center">
<img src="resources/imgs/chapter_4/prototype-navigation-image.jpg" alt="Captura de pantalla del video de presentación" width="600">
</div>

## 4.6. Domain-Driven Software Architecture. 

### 4.6.1. Design-Level EventStorming. 

El Design-Level EventStorming detalla los eventos identificados en el Big Picture EventStorming. El proceso incorpora comandos, actores, políticas y modelos de lectura para organizar las responsabilidades del dominio.

Paso 1: Agregar eventos de dominio

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-1.png" alt="Eventstorming paso 1" width="600">
</div>

Paso 2: Agregar comandos

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-2.png" alt="Eventstorming paso 2" width="600">
</div>

Paso 3: Agregar actores y políticas

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-3.png" alt="Eventstorming paso 3" width="600">
</div>

Paso 4: Agregar Read Models

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-4.png" alt="Eventstorming paso 4" width="600">
</div>

Paso 5: Agregar sistemas externos

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-5.png" alt="Eventstorming paso 5" width="600">
</div>

Paso 6: Generar Aggregates

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-6.png" alt="Eventstorming paso 6" width="600">
</div>

Paso 7: Bounded Contexts

<div align="center">
<img src="resources/imgs/chapter_4/design-level-eventstorming-7.png" alt="Eventstorming paso 7" width="600">
</div>

**Catálogo de Bounded Contexts**

El refinamiento distingue las responsabilidades del dominio y ordena su presentación por importancia para el negocio: primero los contextos core, después los de soporte y finalmente los genéricos. Esta clasificación es una decisión de diseño de SkyCrop basada en su propuesta de monitoreo agrícola; no representa una validación de todas las reglas de negocio ni un orden obligatorio de implementación.

| Orden | Tipo | Bounded Context | Responsabilidad y límites | Historias relacionadas |
|:---:|---|---|---|---|
| 1 | Core | Diagnoses Generation | Analizar las imágenes del monitoreo, conservar diagnósticos y anomalías y producir mapas de resultados. Consume referencias a parcelas y vuelos; no administra sus registros ni genera documentos de reportes. | US-23–US-26, TS-05 |
| 2 | Core | Report Management | Consolidar, comparar, compartir y exportar los resultados del monitoreo. Utiliza diagnósticos por su identificador; no realiza el análisis de imágenes. | US-31–US-35, TS-03 |
| 3 | Soporte | Agricultural Plot Management | Registrar parcelas y cultivos, consultar su información y administrar la colaboración sobre una parcela. Solicita a IAM la comprobación de acceso y recibe resultados de diagnósticos; no autentica usuarios. | US-11–US-16, TS-02 |
| 4 | Soporte | Drone Management | Registrar drones, configurar rutas y parámetros de vuelo y gestionar la captura y el envío de imágenes. Relaciona el monitoreo con la parcela por su identificador; no interpreta el estado agronómico del cultivo. | US-17–US-22, TS-04 |
| 5 | Soporte | Subscriptions and Payment Management | Administrar planes, suscripciones, renovaciones, cancelaciones y transacciones. Determina las funcionalidades contratadas; no mantiene credenciales ni datos del perfil. | US-06–US-10; US-40 presenta los planes en la landing |
| 6 | Soporte | Profiles and Preferences Management | Mantener los datos del perfil del usuario. El nombre contempla las preferencias según el enunciado; las historias actuales solo especifican la edición del perfil. Referencia la identidad de IAM sin administrar contraseñas, sesiones ni pagos. | US-03, TS-01 |
| 7 | Genérico | Notification Service | Registrar y comunicar avisos de diagnósticos, anomalías, fallos y vencimientos. Recibe el evento y el destinatario del contexto responsable; no decide el resultado del diagnóstico ni el estado de una suscripción. | US-27–US-30, TS-06 |
| 8 | Genérico | IAM — Identity and Access Management | Gestionar el registro de identidades, inicio de sesión, recuperación de acceso, autenticación de dos factores y autorización. No administra perfiles ni suscripciones. | US-01, US-02, US-04, US-05, TS-07 |

Los nombres mantienen las denominaciones del EventStorming para el monitoreo agrícola y adoptan las denominaciones del enunciado para IAM, perfiles y suscripciones. La landing (US-36–US-43) es un producto de presentación pública que comunica estas capacidades; no constituye por sí misma un Bounded Context. Las épicas agrupan requisitos y tampoco equivalen necesariamente a los límites de un contexto: EP-01 comprende historias de IAM y de perfiles, y EP-09 reúne contratos de varios contextos.

En la captura del paso 7, la agrupación `Account management` comprende operaciones de identidad y de perfil. El modelo distingue estas responsabilidades mediante IAM y Profiles and Preferences Management. La agrupación `Subscriptions and payment` corresponde a Subscriptions and Payment Management.

### 4.6.2. Software Architecture Context Diagram. 

<img src="resources/imgs/Software Architecture Diagram/Context_Diagram_new.png"
alt="Context-Diagram">

### 4.6.3. Software Architecture Container Diagrams.

La arquitectura propuesta de SkyCrop comprende una Landing Page desarrollada con HTML5, CSS3 y JavaScript, una aplicación web de página única (Single Page Application o SPA) basada en Vue y PrimeVue, y un RESTful API con C# y ASP.NET Core. Entity Framework Core proporciona el acceso a la base de datos relacional, para la cual se consideran MySQL Server o PostgreSQL. La landing presenta el producto y contempla llamados a la acción hacia las vistas de la aplicación correspondientes a cada segmento. La SPA se ejecuta en el navegador y utiliza Vue Router para la navegación del lado del cliente. Consume el API mediante solicitudes HTTPS con datos en formato JSON, mientras que el backend concentra las operaciones del dominio y las integraciones externas.

<img src="resources/imgs/Software Architecture Diagram/Container-Diagram.png" alt="Diagrama de contenedores de SkyCrop">

### 4.6.4. Software Architecture Components Diagrams.

Las vistas C4 de componentes describen la estructura interna de la landing, la aplicación web y el backend RESTful API de la arquitectura propuesta. Cada componente incluye su tecnología y responsabilidad; las relaciones indican las operaciones o los protocolos de comunicación. Los Bounded Contexts agrupan responsabilidades dentro de cada contenedor y no representan unidades de despliegue independientes. La notación conserva la paleta C4: personas en azul oscuro (`#08427b`), sistemas en azul (`#1168bd`), contenedores en azul claro (`#438dd5`), componentes en celeste (`#85bbf0`) y sistemas externos en gris (`#999999`). Los componentes utilizan texto negro; los demás elementos coloreados, texto blanco. Los límites de capas y contextos mantienen fondo blanco para distinguir las agrupaciones de los elementos arquitectónicos.

**Landing Page**

Los componentes organizan la navegación, las funcionalidades y beneficios, los planes, el formulario de contacto y el pie de página. El cambio de idioma proporciona los textos de la interfaz y los llamados a la acción contemplan la redirección hacia la aplicación.

<img src="resources/imgs/Software Architecture Diagram/Components-Landing.png" alt="Componentes de la Landing Page de SkyCrop">

**Frontend Web Application: vista general**

La vista general organiza el frontend en Presentation, Application, Domain e Infrastructure. Presentation reúne el layout y las vistas de los ocho contextos, en el orden del catálogo del dominio. Los stores de Application coordinan las acciones y el estado; los modelos de Domain representan los datos del cliente; los clientes del API, assemblers y el cliente HTTP pertenecen a Infrastructure. La propuesta utiliza Vue, JavaScript y PrimeVue, con soporte para inglés y español, diseño adaptable y atributos ARIA. La vista agrupa los componentes de cada capa en core, soporte y genéricos; Crops pertenece a Agricultural Plot Management y Shared reúne componentes transversales, sin constituir un Bounded Context. El API RESTful representa el destino de la arquitectura propuesta; la implementación actual del frontend consume la mock API.

<img src="resources/imgs/Software Architecture Diagram/Components-Frontend.png" alt="C4: vista general de componentes del frontend de SkyCrop">

**Backend RESTful API: vista general**

La vista general separa Interfaces / Presentation, Application, Domain e Infrastructure. Los controladores reciben solicitudes HTTP y delegan los casos de uso a los servicios de aplicación. Domain conserva las reglas de los ocho contextos y los contratos de repositorio. Application define los contratos de integración que necesita. Los repositorios de Infrastructure implementan la persistencia mediante Entity Framework Core y los adaptadores implementan la comunicación con proveedores y dispositivos. El diseño utiliza C# y ASP.NET Core; la documentación de los contratos HTTP se representa mediante OpenAPI y Swagger.

<img src="resources/imgs/Software Architecture Diagram/Components-Backend-updated.png" alt="C4: vista general de componentes del backend de SkyCrop">

**Vistas de componentes por Bounded Context**

Las vistas individuales agrupan los componentes por capa dentro de cada Bounded Context. Las flechas continuas representan relaciones de uso; las discontinuas con triángulo indican que una implementación satisface un contrato.

| Capa | Frontend | Backend |
|---|---|---|
| Presentation / Interfaces | Vistas y componentes de interacción. | Controladores, entrada de solicitudes y respuesta HTTP. |
| Application | Stores que coordinan acciones, datos, carga y errores. | Servicios de aplicación y contratos de integración. |
| Domain | Modelos de datos utilizados por el cliente. | Agregados, entidades, objetos de valor, reglas y contratos de repositorio. |
| Infrastructure | Clientes del API, assemblers y transporte HTTP compartido. | Repositorios con Entity Framework Core y adaptadores externos. |

En el frontend, las vistas delegan las acciones al store del contexto. El store invoca el cliente del API y solicita al assembler la conversión de los recursos de entrada y salida. El cliente del API utiliza el transporte HTTP compartido; el assembler construye los modelos sin efectuar solicitudes HTTP. Estos modelos facilitan la interacción del cliente; las reglas de negocio y su validación autoritativa permanecen en el backend.

En el backend, los servicios de aplicación utilizan contratos de repositorio e integración, cuyas implementaciones pertenecen a Infrastructure. El dominio no depende de Entity Framework Core ni de los proveedores externos. Las vistas describen la arquitectura propuesta y complementan el diseño de clases de la sección 4.7.1.

**Diagnoses Generation**

En el frontend se organizan las vistas de diagnósticos, mapa de resultados e historial. En el backend, el contexto solicita análisis y conserva diagnósticos y anomalías. La integración utiliza `ImageAnalysisAdapter` para resultados y anomalías.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/diagnoses-frontend-components.png" alt="C4: componentes del frontend de Diagnoses Generation" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/diagnoses-backend-components.png" alt="C4: componentes del backend de Diagnoses Generation" width="700">
</div>

**Report Management**

En el frontend se organizan las vistas de reportes, comparación y descarga de documentos. En el backend, el contexto consolida diagnósticos y genera documentos. La integración utiliza `CloudReportStorage` para archivos de reportes.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/reports-frontend-components.png" alt="C4: componentes del frontend de Report Management" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/reports-backend-components.png" alt="C4: componentes del backend de Report Management" width="700">
</div>

**Agricultural Plot Management**

En el frontend se organizan las vistas de registro, detalles, cultivos y colaboración en parcelas. En el backend, el contexto administra parcelas, cultivos y acceso colaborativo. La integración utiliza `PlotMapAdapter` para representación geográfica.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/plots-frontend-components.png" alt="C4: componentes del frontend de Agricultural Plot Management" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/plots-backend-components.png" alt="C4: componentes del backend de Agricultural Plot Management" width="700">
</div>

**Drone Management**

En el frontend se organizan las vistas de registro de drones, configuración y vuelos. En el backend, el contexto administra dispositivos, planes y ejecuciones de vuelo. La integración utiliza `DroneGatewayAdapter` para configuración y telemetría.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/drones-frontend-components.png" alt="C4: componentes del frontend de Drone Management" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/drones-backend-components.png" alt="C4: componentes del backend de Drone Management" width="700">
</div>

**Subscriptions and Payment Management**

En el frontend se organizan las vistas de planes, pagos y estado de suscripción. En el backend, el contexto administra vigencia y transacciones de suscripción. La integración utiliza `PaymentGatewayAdapter` para autorización de transacciones.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/subscriptions-frontend-components.png" alt="C4: componentes del frontend de Subscriptions and Payment Management" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/subscriptions-backend-components.png" alt="C4: componentes del backend de Subscriptions and Payment Management" width="700">
</div>

**Profiles and Preferences Management**

En el frontend se organizan las vistas de consulta y edición de datos del perfil. En el backend, el contexto administra datos de contacto del usuario.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/profiles-frontend-components.png" alt="C4: componentes del frontend de Profiles and Preferences Management" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/profiles-backend-components.png" alt="C4: componentes del backend de Profiles and Preferences Management" width="700">
</div>

**Notification Service**

En el frontend se organizan las vistas de avisos, detalle y estado de lectura. En el backend, el contexto registra avisos y coordina su entrega. La integración utiliza `MessageDeliveryAdapter` para entrega de avisos.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/notifications-frontend-components.png" alt="C4: componentes del frontend de Notification Service" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/notifications-backend-components.png" alt="C4: componentes del backend de Notification Service" width="700">
</div>

**IAM — Identity and Access Management**

En el frontend se organizan las vistas de registro, inicio de sesión y recuperación de acceso. En el backend, el contexto administra identidades, credenciales y autorización. La integración utiliza `PasswordHashVerifier` para verificación de credenciales. Tras una autenticación correcta, el controlador utiliza `AccessTokenIssuer` para producir la credencial de acceso en la capa de presentación.

Frontend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/iam-frontend-components.png" alt="C4: componentes del frontend de IAM — Identity and Access Management" width="700">
</div>

Backend:

<div align="center">
<img src="resources/imgs/Software Architecture Diagram/contexts/iam-backend-components.png" alt="C4: componentes del backend de IAM — Identity and Access Management" width="700">
</div>

## 4.7. Software Object-Oriented Design. 

### 4.7.1. Class Diagrams. 

El diseño de clases representa las entidades, los objetos de valor y los servicios del dominio de SkyCrop alineados con la implementación real del backend (`GreenTech.SkyCrop.Platform` en la rama `develop`) y las propuestas pendientes para los contextos aún no implementados. Las raíces de agregado se identifican mediante `<<aggregate root>>` y las referencias a objetos de otros contextos mediante `<<external reference>>`. Los objetos de valor (`<<value object>>`) carecen de identificador propio o encapsulan validaciones e igualdad estructural; la composición representa pertenencia al agregado o entidad y las dependencias expresan relaciones por identificador o uso de contratos de dominio.

En el backend implementado en .NET, los contextos delimitados activos son `IAM`, `Plots`, `Crops` (desacoplado como contexto independiente), `Drones`, `Diagnoses` y `Reports`, mientras que `Subscriptions and Payment Management`, `Profiles and Preferences Management` y `Notification Service` permanecen como diseño propuesto alineado con las convenciones del proyecto (identificadores `int`, servicios CQRS y `AppDbContext`).

| Value Object | Contexto / Uso | Invariantes e igualdad |
|---|---|---|
| `EmailAddress` | Validación de correo en `User` (`IAM`). | Dirección de correo válida normalizada en minúsculas (máximo 254 caracteres). |
| `CropId` | Identificador fuertemente tipado de `Crop` (`Crops`). | Entero positivo (`int`) que encapsula la clave del cultivo. |
| `DroneSerialNumber` | Número de serie de `Drone` (`Drones`). | Texto no vacío (`Value`) con clave normalizada (`Key`) para validar unicidad. |
| `BatteryLevel` | Nivel de batería de `Drone` (`Drones`). | Valor decimal en porcentaje (`0` a `100`). |
| `FlightParameters` | Parámetros operativos de `FlightRoute` (`Drones`). | Altitud (`AltitudeMeters`) y velocidad (`SpeedMetersPerSecond`) positivas en formato decimal. |
| `Ndvi` | Índice de vegetación promedio en `Diagnosis` (`Diagnoses`). | Valor numérico acotado al rango válido de NDVI (`-1.0` a `1.0`). |
| `ReportId`, `ReportTitle`, `PersonName`, `DroneName` | Identidad y metadatos de `Report` (`Reports`). | Tipos de valor con validación de rango (`int > 0`) y longitudes máximas (`100` / `150` caracteres). |
| `ReportMetrics`, `NdviEvolutionItem`, `ReportPerformanceItem` | Métricas consolidadas y series de `Report` (`Reports`). | Métricas agregadas (`flights`, `alerts`, `averageNdvi`, `areaHectares`) y colecciones propiedad del agregado. |
| `DateOnly` / `DateTimeOffset` | Fechas e instantes en los contextos implementados. | Fechas de siembra/cosecha (`DateOnly`) y marcas de tiempo UTC (`DateTimeOffset`). |

Para los contextos planificados (`Profiles`, `Subscriptions` y `Notifications`) se mantienen los objetos de valor propuestos compatibles con el diseño general:

| Value Object (propuesto) | Uso previsto | Invariantes e igualdad |
|---|---|---|
| `Money` | Importe y moneda de `Payment`. | Importe decimal y código de moneda; suma y resta requieren la misma moneda. |
| `PhoneNumber` | Teléfono opcional de `UserProfile`. | Formato internacional con `+` y hasta 15 dígitos sin separadores. |
| `PostalAddress` | Dirección opcional de `UserProfile`. | Texto no vacío después de quitar espacios externos. |
| `CalendarDate` | Límites de vigencia en `SubscriptionPeriod`. | Fecha de calendario válida sin hora ni zona horaria. |
| `SubscriptionPeriod` | Vigencia de `Subscription`. | Fechas válidas con fin posterior al inicio; renovar sustituye el objeto completo. |

Los agregados delimitan las entidades cuya consistencia se mantiene a través de una raíz. La composición indica pertenencia al mismo agregado; las relaciones entre agregados y entre Bounded Contexts se expresan mediante identificadores (`int` o Value Objects de ID como `CropId` y `ReportId`).

| Contexto | Estado | Raíces de agregado y entidades internas | Referencias por identificador |
|---|---|---|---|
| Diagnoses Generation | Implementado | `Diagnosis` contiene la colección de `Anomaly` y el valor `Ndvi`. | `plotId`, `flightId` e `imageIds`. |
| Report Management | Implementado | `Report` contiene `ReportMetrics`, `NdviEvolutionItem` y `ReportPerformanceItem`. | `ReportPerformanceItem.plotId`. |
| Agricultural Plot Management | Implementado | `AgriculturalPlot` (agregado independiente de parcelas). | — |
| Crop Management | Implementado | `Crop` encapsula `CropId` y `CropStatus` (`Active`, `In_Progress`, `Completed`). | — (contexto independiente en el backend actual). |
| Drone Management | Implementado | `Drone`, `FlightRoute` (con `FlightParameters` y `RouteWaypoint`), `Flight` y `AerialImage`. | `FlightRoute.plotId`, `Flight.droneId`, `Flight.flightRouteId`, `Flight.plotId`, `Flight.activeDroneId` y `AerialImage.flightId`. |
| IAM | Implementado | `User` (validado mediante `EmailAddress`). | — |
| Subscriptions and Payment Management | Propuesto | `Subscription` y `Payment`. | `Subscription.userId` y `Payment.subscriptionId`. |
| Profiles and Preferences Management | Propuesto | `UserProfile`. | `UserProfile.userId`. |
| Notification Service | Propuesto | `Notification`. | `recipientId`, `diagnosisId` y `anomalyId`. |

Las tres vistas generales siguientes agrupan los contextos para mostrar sus relaciones. La primera combina diagnósticos y reportes (core) con notificaciones (genérico propuesto). Las vistas individuales de «Diseño de clases por capas» presentan cada contexto siguiendo el catálogo arquitectónico.

**Diagnoses Generation, Report Management y Notification Service**

Esta vista muestra a `Diagnosis` como raíz del agregado que contiene las anomalías (`Anomaly`) y el índice promedio `Ndvi`, utilizando los contratos `IImageAnalysis`, `IMonitoringDataSource` e `IPlotAccessService`. `Report` consolida las métricas (`ReportMetrics`), la evolución NDVI (`NdviEvolutionItem`) y el rendimiento por parcela (`ReportPerformanceItem`). `Notification` (diseño propuesto) relaciona los avisos con `recipientId`, `diagnosisId` y `anomalyId`.

<div align="center">
<img src="resources/imgs/Diagrams/ClassDiagram3-updated.png" alt="Agregados de diagnósticos, reportes y notificaciones" width="1200">
</div>

**Agricultural Plot Management, Crop Management y Drone Management**

`AgriculturalPlot` y `Crop` se representan como agregados independientes en sus respectivos Bounded Contexts (`Plots` y `Crops`), reflejando la separación implementada en el backend. `Drone` encapsula `DroneSerialNumber` y `BatteryLevel`; `FlightRoute` referencia la parcela mediante `plotId` y posee `FlightParameters` y `RouteWaypoint`; `Flight` vincula `droneId`, `flightRouteId` y `plotId`; y `AerialImage` referencia el vuelo mediante `flightId`.

<div align="center">
<img src="resources/imgs/Diagrams/ClassDiagram2-updated.png" alt="Agregados de parcelas, cultivos y drones" width="1200">
</div>

**Subscriptions and Payment Management, Profiles and Preferences Management e IAM**

En `IAM`, el agregado implementado es `User` junto con el objeto de valor `EmailAddress` y los contratos `IHashingService` e `ITokenService`. `UserProfile`, `Subscription` y `Payment` permanecen como diseño propuesto alineado con identificadores `int` vinculados mediante `userId` y `subscriptionId`.

<div align="center">
<img src="resources/imgs/Diagrams/ClassDiagram1-updated.png" alt="Agregados de suscripciones, perfiles e IAM" width="1200">
</div>

**Diseño de clases por capas**

Las siguientes vistas reflejan la arquitectura por capas del backend RESTful API en ASP.NET Core bajo un enfoque CQRS (`CommandService` / `QueryService`) y persistencia con `AppDbContext` sobre Entity Framework Core.

| Capa | Responsabilidad | Clases y contratos |
|---|---|---|
| Interfaces / Presentation | Recibir solicitudes HTTP, validar recursos DTO y devolver respuestas JSON. | Controladores REST (`*Controller`), recursos (`*Resource`) y assemblers (`*Assembler`). |
| Application | Orquestar casos de uso de escritura/lectura, transacciones y fachadas ACL. | Servicios CQRS (`I*CommandService`, `I*QueryService`), comandos, queries, fachadas y contratos de integración. |
| Domain | Mantener el estado y las reglas de negocio del agregado y definir repositorios. | Raíces de agregado, entidades, objetos de valor, enumeraciones e interfaces `I*Repository`. |
| Infrastructure | Implementar persistencia en MySQL y adaptadores hacia servicios/simulación. | Repositorios concretos, `AppDbContext`, `UnitOfWork`, servicios de seguridad y adaptadores. |

Los controladores reciben objetos `*Resource`, los transforman en comandos o consultas mediante assemblers y delegan la ejecución a los servicios de aplicación, los cuales devuelven resultados (`Result<T>`) o colecciones de entidades antes de proyectarlas nuevamente a recursos HTTP.

**Diagnoses Generation**

`DiagnosesController` expone el listado, consulta por ID, mapa de anomalías (`/map`) y generación de diagnósticos (`GenerateDiagnosisResource`). `DiagnosisCommandService` coordina el agregado `Diagnosis` usando `IImageAnalysis` (implementado por `SimulatedImageAnalysis`) e `IDiagnosisRepository`, junto con los contratos `IMonitoringDataSource` e `IPlotAccessService`.

<div align="center">
<img src="resources/imgs/Diagrams/layers/diagnoses-layered-classes.png" alt="Diseño de clases por capas de Diagnoses Generation" width="1200">
</div>

**Report Management**

`ReportsController` delega las operaciones en `ReportCommandService` y `ReportQueryService`, utilizando `IReportRepository` y `AppDbContext` para persistir reportes con sus métricas, evolución NDVI y rendimiento por parcela.

<div align="center">
<img src="resources/imgs/Diagrams/layers/reports-layered-classes.png" alt="Diseño de clases por capas de Report Management" width="700">
</div>

**Agricultural Plot Management**

`PlotsController` coordina el registro y consulta de parcelas mediante `AgriculturalPlotCommandService` y `AgriculturalPlotQueryService`, exponiendo `PlotsContextFacade` como fachada ACL hacia otros contextos y persistiendo con `IAgriculturalPlotRepository`.

<div align="center">
<img src="resources/imgs/Diagrams/layers/plots-layered-classes.png" alt="Diseño de clases por capas de Agricultural Plot Management" width="700">
</div>

**Drone Management**

Los controladores `DronesController`, `FlightRoutesController`, `FlightsController` y `AerialImagesController` delegan en `IDroneCommandService` e `IDroneQueryService`, coordinando los agregados `Drone`, `FlightRoute`, `Flight` y la entidad `AerialImage` mediante sus cuatro repositorios y `DroneUnitOfWork`.

<div align="center">
<img src="resources/imgs/Diagrams/layers/drones-layered-classes.png" alt="Diseño de clases por capas de Drone Management" width="1200">
</div>

**Subscriptions and Payment Management**

Diseño por capas propuesto (pendiente de implementación en el backend) alineado con las convenciones CQRS del proyecto: `SubscriptionsController` delega en `ISubscriptionCommandService` / `ISubscriptionQueryService` y utiliza `IPaymentGateway` para autorización de pagos.

<div align="center">
<img src="resources/imgs/Diagrams/layers/subscriptions-layered-classes.png" alt="Diseño de clases por capas de Subscriptions and Payment Management" width="700">
</div>

**Profiles and Preferences Management**

Diseño por capas propuesto (pendiente de implementación en el backend): `UserProfilesController` delega en `IUserProfileCommandService` / `IUserProfileQueryService` para administrar datos complementarios de perfil sin gestionar credenciales.

<div align="center">
<img src="resources/imgs/Diagrams/layers/profiles-layered-classes.png" alt="Diseño de clases por capas de Profiles and Preferences Management" width="700">
</div>

**Notification Service**

Diseño por capas propuesto (pendiente de implementación en el backend): `NotificationsController` delega en `INotificationCommandService` / `INotificationQueryService` e interactúa con `INotificationDelivery` para el envío de avisos.

<div align="center">
<img src="resources/imgs/Diagrams/layers/notifications-layered-classes.png" alt="Diseño de clases por capas de Notification Service" width="700">
</div>

**IAM — Identity and Access Management**

`AuthenticationController` (`sign-up`, `sign-in`) y `UsersController` (`GetAll`, `GetById`, `GetCurrentUser`) delegan en `UserCommandService` y `UserQueryService`, utilizando `HashingService` (`IHashingService`), `TokenService` (`ITokenService`), `JwtAuthenticationHandler` e `IamContextFacade` sobre `UserRepository` y `AppDbContext`.

<div align="center">
<img src="resources/imgs/Diagrams/layers/iam-layered-classes.png" alt="Diseño de clases por capas de IAM — Identity and Access Management" width="1200">
</div>

## 4.8. Database Design.

El diseño de base de datos de SkyCrop define el esquema relacional en MySQL gestionado por Entity Framework Core mediante `AppDbContext` (`AppDbContextModelSnapshot`). Cada Bounded Context mantiene sus tablas con claves primarias enteras (`INT`), restricciones de unicidad (`users.email`, `drones.serial_number_key`, `flights.active_drone_id`), columnas de auditoría y tipos temporales adecuados (`DATE`, `DATETIME`, `DATETIME(6)`).

Las relaciones dentro de un mismo contexto utilizan claves foráneas físicas cuando corresponde (`diagnosis_anomalies`, `flight_route_waypoints`, `flights`, `aerial_images`, `ndvi_evolution_items`, `report_performance_items`), mientras que las referencias entre contextos distintos (como `plot_id` en `flight_routes`, `flights` o `diagnoses`) se modelan como referencias lógicas por identificador para preservar el desacoplamiento entre agregados.

### 4.8.1. Database Diagrams. 

**Diagnoses Generation, Report Management y Notification Service**

<div align="center">
<img src="resources/imgs/Diagrams/DataBaseDiagram3.png" alt="DataBaseDiagram3" width="600">
</div>

Esta vista reúne las tablas implementadas de Diagnoses Generation y Report Management junto con la tabla propuesta para Notification Service. En `diagnoses` se registran el escenario, origen, fechas de monitoreo/generación, observaciones, `average_ndvi` y la lista serializada `image_ids`, poseyendo sus anomalías en `diagnosis_anomalies`. Por su parte, `reports` almacena los metadatos y métricas globales del reporte (`flights`, `alerts`, `average_ndvi`, `area_hectares`), y posee las tablas de detalle `ndvi_evolution_items` y `report_performance_items`. La tabla `notifications` permanece planificada para avisos asociados a diagnósticos y anomalías.

**Agricultural Plot Management, Crop Management y Drone Management**

<div align="center">
<img src="resources/imgs/Diagrams/DataBaseDiagram2.png" alt="DataBaseDiagram2" width="600">
</div>

Esta vista muestra el esquema implementado para `Plots`, `Crops` y `Drones`. `agricultural_plots` y `crops` residen como tablas independientes en sus respectivos contextos. En el módulo de drones, `drones` conserva las unidades y su número de serie único (`serial_number_key`), `flight_routes` almacena los parámetros de vuelo y posee sus puntos geográficos en `flight_route_waypoints`, `flights` relaciona `drone_id` y `flight_route_id` con `plot_id` (lógico) y `active_drone_id`, y `aerial_images` registra las capturas asociadas a cada vuelo.

**Subscriptions and Payment Management, Profiles and Preferences Management e IAM**

<div align="center">
<img src="resources/imgs/Diagrams/DataBaseDiagram1.png" alt="DataBaseDiagram1" width="600">
</div>

Esta vista reúne la tabla `users` implementada en `IAM` (`id`, `name`, `email`, `password_hash`, `created_at`, `updated_at`) junto con las tablas propuestas pendientes de implementación para perfiles (`user_profiles`) y suscripciones/pagos (`subscription_plans`, `subscriptions`, `payments`), todas estandarizadas con claves `INT` para mantener compatibilidad referencial con `users`.


<div style="page-break-after: always;"></div>

# Capítulo V: Product Implementation, Validation & Deployment  

## 5.1. Software Configuration Management. 

### 5.1.1. Software Development Environment Configuration. 

**Project Management**

Para la administración del proyecto, se utilizaron varias herramientas para la comunicación, la planificación y el control de versiones.

| Plataforma                   | Descripción                                                                                                                                                                                             | Enlace               |
| :--------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------- |
| Trello                       | Esta plataforma de gestión de proyectos ofrece el seguimiento detallado del progreso de cada tarea, además de permitir la designación de responsables para cada actividad dentro del equipo de trabajo. | https://trello.com   |
| Herramientas de Comunicación | La comunicación interna del equipo se gestionó a través de Discord y WhatsApp para reuniones y mensajes rápidos, respectivamente.                                                                       | https://discord.com/ |
| GitHub                       | Se creó una organización para centralizar el código fuente y su versionado, lo que permitió un control de versiones eficiente y una gestión ordenada.                                                   | https://github.com   |

**Requirement Management**

En la fase inicial, se emplearon herramientas para la recolección y organización de los requisitos del proyecto, lo que aseguró una base sólida para el desarrollo.

| Plataforma | Descripción                                                                                                                                                                                                     | Enlace                 |
| :--------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------- |
| UXPressia | Se utilizó para elaborar las User Personas, los Journey Maps y los Empathy Maps incluidos en el capítulo II. | https://uxpressia.com/ |
| Miro       | Esta herramienta se usó para visualizar y desarrollar los escenarios "As-Is" (estado actual) y "To-Be" (estado futuro), lo que ayudó a planificar la evolución del proyecto.                                    | https://miro.com/es/   |

**Product UX/UI Design**

Para el diseño de la experiencia y la interfaz de usuario, se usó una plataforma colaborativa que simplificó el flujo de trabajo.

| Plataforma | Descripción | Enlace |
| :--------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------- |
| Figma | Herramienta de diseño para wireframes, mockups y prototipos. El avance de fundamentos visuales de SkyCrop y los diseños pendientes se documentan en 4.4. | https://www.figma.com |

**Software Development**

El desarrollo se realizó utilizando un conjunto de lenguajes y entornos de programación que garantizan la estructura, el estilo y la interactividad del producto.

| Plataforma          | Descripción                                                                                                                                    | Link                                       |
|---------------------| :--------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------- |
| HTML                | Sirve para definir la estructura y el contenido de una página web.                                                                             | https://www.w3schools.com/html/default.asp |
| CSS                 | Se encarga de la presentación visual y el estilo de la página web.                                                                             | https://www.w3schools.com/css/default.asp  |
| JS                  | Añade interactividad y dinamismo a la página web.                                                                                              | https://www.w3schools.com/js/default.asp   |
| Visual Studio Code  | Entorno de desarrollo que facilita la escritura, edición, depuración y gestión de código para una amplia gama de lenguajes y proyectos.        | https://code.visualstudio.com              |
| JetBrains ToolBox   | Aplicación de gestión que contiene IDEs como IntelliJ IDEA, WebStorm y Rider (cada miembro del equipo trabajó en alguna de estas herramientas) | https://www.jetbrains.com/toolbox-app/     |

**Software Documentation**

La documentación y la publicación del proyecto se manejaron con herramientas que optimizan la colaboración y el despliegue final.

| Plataforma | Descripción                                             | Link                                                              |
|------------|---------------------------------------------------------|-------------------------------------------------------------------|
| GitHub     | Gestión de la documentación en función a repositorios y organizaciones | https://github.com      |
| Markdown   | Formato base para la presentación y documentación del proyecto | https://markdown.es/                     |

El equipo sigue el esquema GitFlow descrito en 5.1.2. Los cambios del informe se trabajan en ramas específicas y se integran en `develop`; GitHub aloja el repositorio y su historial de versiones.
Para el despliegue de la Landing Page se utilizó GitHub Pages, un servicio para publicar sitios web estáticos.

<br>
### 5.1.2. Source Code Management.

En esta sección, el equipo establece los medios y esquemas de organización para el seguimiento de modificaciones durante el ciclo de vida del proyecto. Para ello, se utiliza **GitHub** como plataforma y sistema de control de versiones.

**Repositorios del Proyecto:**
*   **Organización:** https://github.com/upc-pre-202620-1asi0730-8093-greentech
*   **Informe (skycrop-report):** https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-report
*   **Landing Page (skycrop-website):** https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website
*   **Aplicación web (skycrop-webapp):** https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp
*   **Backend RESTful API (skycrop-platform):** https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform
*   **Mock API (skycrop-mock-api):** https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-mock-api

**Flujo de Trabajo (Workflow): GitFlow**
Se adopta como referencia el modelo [GitFlow de Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/) como esquema de control de versiones, definiendo las siguientes ramas principales para proteger el código de producción:
*   `main`: Contiene el código de producción final. Siempre estable y listo para el público.
*   `develop`: Rama de integración o desarrollo. Aquí se une todo el código nuevo de las características terminadas antes de preparar un lanzamiento.

**Convenciones de Nomenclatura de Ramas (En inglés):**
Para las ramas de apoyo temporales que se derivan de `develop` o `main`, se aplican las siguientes convenciones:

| Tipo | Prefijo | Formato | Ejemplo |
| :--- | :--- | :--- | :--- |
| **Característica (Feature)** | `feature/` | `feature/descriptive-name` | `feature/hero-section` |
| **Lanzamiento (Release)** | `release/` | `release/x.y.z` | `release/1.0.0` |
| **Corrección urgente (Hotfix)** | `hotfix/` | `hotfix/x.y.z-description` | `hotfix/1.0.1-navbar-fix` |

**Versionado de releases:**

Los releases de software seguirán [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html), con el formato `MAJOR.MINOR.PATCH`. Una vez establecida la API pública en `1.0.0`, se incrementará `MAJOR` ante cambios incompatibles, `MINOR` al agregar funcionalidades compatibles y `PATCH` al corregir errores sin romper compatibilidad. Durante el desarrollo inicial se utilizará `0.y.z`. Estos números corresponden a releases de software; el registro de versiones del informe identifica sus revisiones mediante commits.

**Convenciones de Commits (Conventional Commits 1.0.0):**
Para asegurar la trazabilidad y mantener un historial estructurado, se aplica el estándar [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) para los mensajes de los commits en todos los repositorios, utilizando el idioma inglés de forma predeterminada. Como referencia para la convención de mensajes, se emplean los siguientes prefijos estandarizados:

*   `feat:` Introduce una nueva característica a la base de código.
*   `fix:` Corrige un error (bug) en el código.
*   `docs:` Actualizaciones exclusivas de documentación.
*   `style:` Cambios que no afectan el significado del código (espacios, formato, etc.).
*   `refactor:` Cambio de código que ni corrige un error ni añade una característica.
*   `perf:` Mejora de rendimiento.
*   `test:` Adición o corrección de pruebas.
*   `build:` Cambios en el sistema de construcción o dependencias externas.
*   `ci:` Cambios en archivos de configuración y scripts de CI.
*   `chore:` Mantenimiento general, sin cambios en el código de producción.

### 5.1.3. Source Code Style Guide & Conventions.

El equipo utilizará nombres en inglés para archivos, variables, funciones, clases y componentes. Los nombres describirán su propósito dentro del dominio, como `plotId`, `flightRoute` o `DiagnosisReport`. Estas convenciones se aplicarán durante el desarrollo y la revisión de cambios.

**HTML y CSS.** Se utilizará indentación de dos espacios, etiquetas y atributos HTML en minúsculas y elementos semánticos según su función. Las clases CSS tendrán nombres descriptivos separados por guiones, como `plot-card`. La estructura, los estilos y el comportamiento se mantendrán separados. Se toma como referencia la [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html).

**JavaScript y Vue.** Se utilizará indentación de dos espacios, `camelCase` para variables y funciones y `PascalCase` para clases. Se preferirá `const` y se usará `let` cuando sea necesario reasignar un valor. Los componentes Vue tendrán nombres de varias palabras y archivos como `PlotCard.vue`; sus propiedades se declararán explícitamente y las listas usarán una clave estable. Se toman como referencia la [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html) y las reglas de nomenclatura y componentes de la [Vue Style Guide](https://vuejs.org/style-guide/), cuya documentación advierte que requiere actualización.

**C# y ASP.NET Core.** Se utilizará indentación de cuatro espacios y llaves en líneas separadas. Las clases, métodos y propiedades usarán `PascalCase`; los parámetros y variables locales, `camelCase`; y las interfaces tendrán el prefijo `I`, como `IReportService`. Los archivos se nombrarán según su tipo principal, como `ReportService.cs`. Para la nomenclatura se seguirá la [guía de identificadores de C# de Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names); la indentación y organización indicadas se adoptan como reglas del proyecto.

**Gherkin.** Los criterios describirán una condición inicial con `Given`, una acción o evento con `When` y un resultado comprobable con `Then`. Se usarán `And` y `But` para continuar los pasos sin mezclar escenarios distintos. El informe mantendrá las palabras clave en inglés y las descripciones en español, conforme al formato de sus historias. La referencia será la [documentación de Gherkin](https://cucumber.io/docs/gherkin/reference/).

### 5.1.4. Software Deployment Configuration.
La publicación de la landing page utiliza GitHub Pages para alojar el sitio web estático desde su repositorio.

El despliegue en GitHub Pages requiere que los archivos estén organizados de una manera particular para que la plataforma los reconozca y los sirva correctamente.

**1. Organización del Repositorio:**

- Los archivos principales deben estar en la carpeta raíz del repositorio.

- Los nombres de los archivos deben seguir la convención establecida: index.html para la página principal, styles.css para los estilos, y script.js para los scripts.

- Las imágenes se guardan en una carpeta llamada assets/images.


**2. Subida de Archivos:**

- Una vez que los archivos están correctamente organizados, se suben al repositorio a través de un commit.

**3. Configuración en GitHub Pages:**

- Se navega a Settings > Pages dentro del repositorio.

- Se selecciona la rama main como la fuente de despliegue.

- Se configura la carpeta raíz (/root) para el origen de la página.

**4. Despliegue Automático:**

- GitHub Pages inicia un proceso de verificación y despliegue automático.

- Al finalizar, se genera una URL pública para acceder a la landing page.

**Direcciones públicas verificadas el 20 de octubre de 2026:**

| Producto | Dirección | Resultado HTTP |
|---|---|---|
| Landing page | [SkyCrop en GitHub Pages](https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/) | 200 |
| Aplicación web | [SkyCrop en Vercel](https://skycrop-website.vercel.app/home) | 200 |

La URL de la landing utiliza el identificador actual de la organización y el repositorio `skycrop-website`. La dirección anterior, `https://upc-greentech.github.io/skycrop-platform/`, devuelve HTTP 404 en esta comprobación. La aplicación web conserva su dominio de Vercel aunque su repositorio se denomine `skycrop-webapp`. Los registros del 9 de octubre documentan las direcciones vigentes en aquella fecha.


**Mock API de SkyCrop en Azure App Service**

La mock API utiliza Node.js y JSON Server 0.17.4 para exponer los recursos de integración del frontend. El proyecto se encuentra en [skycrop-mock-api](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-mock-api). El comando de inicio es `npm start`; `server.js` utiliza `PORT` para el puerto y `JSON_SERVER_DB_PATH` para la ubicación del archivo de datos cuando esta variable está definida.

La URL base utilizada por el frontend es `https://skycrop-fake-api-fre4gthff0hudyew.chilecentral-01.azurewebsites.net/api/v1`, configurada mediante `VITE_SKYCROP_API_URL`. La mock API ofrece operaciones de consulta y modificación sobre sus colecciones. Esta integración no sustituye las reglas de dominio ni acredita la implementación de análisis de imágenes, pagos o autenticación del backend propuesto.

**Capturas de configuración**

Las capturas siguientes documentan el proceso inicial de creación del servicio. En ellas figuran la organización anterior `GreenTech-upc`, el repositorio `Fake-Api` y la región Central US. Estos datos corresponden a esa configuración histórica, no a la ubicación actual del repositorio ni a una comprobación del estado operativo del servicio.

| Evidencia | Contenido |
|---|---|
| Configuración básica | Aplicación `skycrop-fake-api`, publicación de código, Node 24 LTS, Linux y plan Basic B1. |
| Despliegue continuo | Integración de GitHub Actions con el repositorio y la rama `main` de la organización anterior. |
| Revisión previa | Resumen de la configuración antes de crear el recurso. |

<div align="center">
<img src="resources/imgs/chapter_5/azure-mock-api/03-web-app-configuracion-basica-node-linux.png" alt="Configuración inicial de Node.js y Linux en Azure App Service" width="700">
</div>

<div align="center">
<img src="resources/imgs/chapter_5/azure-mock-api/04-despliegue-continuo-github-fake-api.png" alt="Configuración histórica de despliegue continuo con GitHub Actions" width="700">
</div>

<div align="center">
<img src="resources/imgs/chapter_5/azure-mock-api/08-revision-configuracion-antes-de-crear.png" alt="Revisión de parámetros antes de crear el App Service" width="700">
</div>

**Comprobación del servicio: 9 de octubre de 2026**

La consulta HTTP del servicio permitió comprobar la disponibilidad de los endpoints siguientes. El [registro de verificación](resources/deployment/mock-api-verification-2026-10-09.json) conserva los códigos de respuesta y el inventario de recursos, sin incluir datos personales de las colecciones.

| Endpoint | Resultado | Alcance de la comprobación |
|---|---|---|
| `GET /api/v1/health` | HTTP 200; `status: ok`. | Respuesta del endpoint de salud de la aplicación. |
| `GET /` | HTTP 200; 29 recursos. | Inventario de colecciones expuestas por la mock API. |
| `GET /api/v1/plots` | HTTP 200; respuesta JSON de tipo arreglo. | Disponibilidad de consulta de parcelas desde la ruta utilizada por el frontend. |

Estas consultas comprueban disponibilidad y formato de respuesta en la fecha indicada. No comprueban el funcionamiento de todas las operaciones de escritura ni la persistencia de datos tras un reinicio.

**Aplicación web de SkyCrop en Vercel**

La aplicación web utiliza Vue y Vite y se publica desde el [repositorio skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp). La importación en Vercel selecciona la rama `main` y la raíz del repositorio (`./`). La instalación de dependencias se realiza con `npm ci`; la compilación utiliza `npm run build` y genera los archivos estáticos en `dist`.

El archivo [vercel.json](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/blob/main/vercel.json), incorporado en el [commit a15cab3](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/a15cab3), define el framework Vite, el comando de compilación, el directorio de salida y la reescritura de las rutas hacia `/index.html`. Esta regla permite abrir directamente rutas de la aplicación, como `/plots`, y mantener la navegación de Vue Router al recargar la página.

La configuración utiliza las siguientes variables de entorno para Production y Preview:

| Variable | Servicio configurado |
|---|---|
| `VITE_SKYCROP_API_URL` | Recursos de SkyCrop en la mock API de Azure. |
| `VITE_GEOCODING_URL` | Búsqueda de ubicaciones de las parcelas. |
| `VITE_MAP_TILE_URL` | Imágenes del mapa mediante la plantilla de coordenadas `{z}`, `{x}` y `{y}`. |

Los valores se incorporan durante la compilación del frontend. La URL de producción de la aplicación es [https://skycrop-website.vercel.app/home](https://skycrop-website.vercel.app/home). Las capturas de configuración y la comprobación de las rutas se presentan en la sección 5.2.2.7.

## 5.2. Landing Page, Services & Applications Implementation. 

### 5.2.1. Sprint 1 

#### 5.2.1.1. Sprint Planning 1. 

El Sprint Planning 1 se enfoca en el desarrollo e implementación de la primera versión funcional de la Landing Page de SkyCrop. El objetivo principal de esta iteración es establecer la presencia digital del producto, comunicando su propuesta de valor a los agricultores y a los ingenieros agrónomos, e integrando la presentación de sus funcionalidades, los beneficios para cada segmento, los planes de suscripción y un canal de contacto.

| **Sprint #** | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | |
| **Date** | 2026-09-19 |
| **Time** | 01:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Landa Sanchez, Sunio Danilo |
| **Attendees (to planning meeting)** | Landa Sanchez, Sunio Danilo / Cano Gomez, Yam Antony Gabriel / Jonseck Choque, Oliver / Rubio Ortiz, Luis Sebastián / Pumahualcca Garcia, Diego Rodrigo |
| **Sprint 0 Review Summary** | Este es el primer sprint del proyecto. |
| **Sprint 0 Retrospective Summary** | Este es el primer sprint del proyecto. |
| **Sprint Goal & User Stories** | |
| **Sprint 1 Goal** | **Nuestro enfoque está en** implementar la landing page de SkyCrop con su propuesta de valor, funcionalidades, beneficios por segmento, planes de suscripción y contacto.<br>**Creemos que esto entrega** una presentación organizada que facilitará la comprensión de la plataforma a agricultores e ingenieros agrónomos.<br>**Esto será confirmado cuando** el visitante pueda acceder a las secciones desde la navegación y visualizar la página en móvil y escritorio sin desbordes ni elementos cortados. |
| **Sprint 1 Velocity** | 14 Story Points (estimación inicial revisada) |
| **Sum of Story Points** | 14 Story Points |

La capacidad estimada de 14 Story Points sirve como referencia para la planificación. Las ocho historias seleccionadas son: US-36 (1), US-37 (2), US-38 (1), US-39 (1), US-40 (2), US-41 (3), US-42 (2) y US-43 (2), que suman 14 Story Points. Al tratarse del primer sprint, este valor corresponde a una referencia de planificación y no a una velocidad histórica medida. Las estimaciones de tareas expresan esfuerzo en horas-persona y se mantienen separadas de los Story Points.

**Resumen de estimaciones del Sprint 1**

| Concepto | Valor | Interpretación |
|---|---|---|
| Capacidad inicial estimada | 14 Story Points | Referencia de planificación del primer sprint. |
| Historias seleccionadas | 8: US-36 a US-43 | Alcance de la landing, correspondiente a EP-08. |
| Suma del alcance seleccionado | 14 Story Points | 1 + 2 + 1 + 1 + 2 + 3 + 2 + 2. |
| Bloques de tareas | 11 | Agrupan los 20 identificadores UT-01 a UT-20. |
| Esfuerzo estimado | 53 horas-persona | Suma de las estimaciones de tareas de 5.2.1.3; no representa tiempo ejecutado. |

Los Story Points expresan esfuerzo relativo y las horas-persona estiman dedicación. La coincidencia entre capacidad y alcance en esta planificación no establece una equivalencia entre ambas unidades. Los estados de tareas consignados en el backlog son registros de seguimiento; la revisión del resultado utiliza las evidencias de desarrollo, ejecución y despliegue.

#### 5.2.1.2. Aspect Leaders and Collaborators. 

A continuación, se detalla la matriz de liderazgo y colaboración (LACX) para los aspectos clave abordados en este sprint.  

| Team Member (Last Name, First Name) | GitHub Username | Landing Page (HTML/CSS/JS)<br>Leader (L) / Collaborator (C) | UX/UI & Prototyping<br>Leader (L) / Collaborator (C) | Project Documentation<br>Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: |
| Landa Sanchez, Sunio Danilo  | DanLandio | C | L | C |
| Cano Gomez, Yam Antony  | Yam-1CG  | C | C | L |
| Jonseck Choque, Oliver | Olizzy-upc| C | C | L |
| Rubio Ortiz, Luis Sebastián | notoriussxd | L | C | C |
| Pumahualcca Garcia, Diego Rodrigo | DiegoPumahualcca | L | C | C |

#### 5.2.1.3. Sprint Backlog 1. 


El objetivo principal de este Sprint es implementar la primera versión funcional de la Landing Page de SkyCrop. Para ello, se toman las User Stories de la épica EP-08 (US-36 a US-43) y se descomponen en tareas, junto con tareas generales de diseño, despliegue y documentación que no dependen de una User Story en particular. El seguimiento del Sprint se realiza en Trello; a continuación se presenta una captura del tablero y su enlace público.

Enlace: https://trello.com/b/v9IDjQLu/sprint-backlog-1


![Sprint 1 Backlog - Trello](resources/imgs/chapter_5/sprint-1-backlog-trello.png)

Cada historia se descompone en al menos dos tareas. Para US-39, US-40, US-42 y US-43 se presenta un desglose documental de las tareas originales UT-07, UT-08, UT-11 y UT-12 mediante identificadores con sufijos. Las estimaciones se distribuyen entre las subtareas sin incrementar el esfuerzo original. La tabla suma 53 horas-persona: 32 asociadas a historias y 21 correspondientes a tareas generales. Estas horas son estimaciones, no registros de tiempo ejecutado.

Los responsables originales se mantienen. Las subtareas remiten al estado registrado de su tarea de origen; no constituyen nuevos registros de ejecución ni acreditan por separado el cumplimiento de criterios de aceptación. La captura de Trello conserva la organización anterior y no se modifica en esta revisión.


<div align="center">
<table border="1">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 1</th>
  </tr>

  <tr>
    <th colspan="2">User Story</th>
    <th colspan="6">Work Item / Task</th>
  </tr>

  <tr>
    <th>Story ID</th>
    <th>Story Title</th>
    <th>Task ID</th>
    <th>Task Title</th>
    <th>Task Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>


  <tr>
    <td rowspan="2">US-36</td>
    <td rowspan="2">Presentación de SkyCrop</td>
    <td>UT-01</td>
    <td>Preparar la base</td>
    <td>Configurar el repositorio y la estructura de archivos</td>
    <td>2</td>
    <td>Diego Pumahualcca</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-02</td>
    <td>Preparar la presentación de la página</td>
    <td>Maquetar la sección Hero con descripción y botón de acceso provisional</td>
    <td>3</td>
    <td>Diego Pumahualcca</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-37</td>
    <td rowspan="2">Demostración de funcionalidades de SkyCrop</td>
    <td>UT-03</td>
    <td>Implementar la sección de funcionalidades</td>
    <td>Maquetar los bloques de mapeo, telemetría y drones.</td>
    <td>2</td>
    <td>Oliver Jonseck</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-04</td>
    <td>Agregar imágenes de funcionalidades</td>
    <td>Incorporar imágenes a la sección de funcionalidades</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-38</td>
    <td rowspan="2">Muestra de beneficios para agricultores</td>
    <td>UT-05</td>
    <td>Implementar las tarjetas agrícolas</td>
    <td>Maquetar los beneficios para agricultores</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-06</td>
    <td>Implementar los filtros por perfil</td>
    <td>Implementar el filtro de Agricultor y Agrónomo</td>
    <td>2</td>
    <td>Diego Pumahualcca</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-39</td>
    <td rowspan="2">Muestra de beneficios para agrónomos</td>
    <td>UT-07.1</td>
    <td>Maquetar los beneficios para agrónomos</td>
    <td>Redactar y estructurar las tarjetas de beneficios del segmento Agrónomo.</td>
    <td>3</td>
    <td>Oliver Jonseck</td>
    <td>Ver UT-07</td>
  </tr>

  <tr>
    <td>UT-07.2</td>
    <td>Integrar los beneficios con el filtro compartido</td>
    <td>Integrar el contenido del segmento Agrónomo y comprobar su visualización al cambiar de perfil.</td>
    <td>2</td>
    <td>Oliver Jonseck</td>
    <td>Ver UT-07</td>
  </tr>

  <tr>
    <td rowspan="2">US-40</td>
    <td rowspan="2">Planes de suscripciones y precios</td>
    <td>UT-08.1</td>
    <td>Maquetar la información de los planes</td>
    <td>Presentar el costo mensual y las características de cada plan en una cuadrícula.</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Ver UT-08</td>
  </tr>

  <tr>
    <td>UT-08.2</td>
    <td>Incorporar los botones de suscripción</td>
    <td>Añadir los botones de acceso de cada plan y relacionarlos con la navegación prevista.</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Ver UT-08</td>
  </tr>

  <tr>
    <td rowspan="2">US-41</td>
    <td rowspan="2">Opción de contacto</td>
    <td>UT-09</td>
    <td>Implementar el diseño del formulario</td>
    <td>Crear los campos de nombre, correo electrónico y mensaje del formulario de contacto.</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-10</td>
    <td>Implementar el envío del formulario</td>
    <td>Validar los datos de formulario e integrar el servicio externo</td>
    <td>3</td>
    <td>Oliver Jonseck</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-42</td>
    <td rowspan="2">Navegación rápida por la Landing Page</td>
    <td>UT-11.1</td>
    <td>Estructurar el menú de secciones</td>
    <td>Crear el menú fijo y sus enlaces a las secciones de la landing.</td>
    <td>1</td>
    <td>Diego Pumahualcca</td>
    <td>Ver UT-11</td>
  </tr>

  <tr>
    <td>UT-11.2</td>
    <td>Implementar el desplazamiento entre secciones</td>
    <td>Configurar el desplazamiento a las secciones desde los enlaces del menú.</td>
    <td>2</td>
    <td>Diego Pumahualcca</td>
    <td>Ver UT-11</td>
  </tr>

  <tr>
    <td rowspan="2">US-43</td>
    <td rowspan="2">Pie de página informativo</td>
    <td>UT-12.1</td>
    <td>Maquetar el contenido del pie de página</td>
    <td>Organizar la información institucional y los medios de contacto en el pie de página.</td>
    <td>1</td>
    <td>Yam Cano</td>
    <td>Ver UT-12</td>
  </tr>

  <tr>
    <td>UT-12.2</td>
    <td>Incorporar los enlaces legales y de contacto</td>
    <td>Añadir los enlaces a las políticas y los canales de contacto del pie de página.</td>
    <td>1</td>
    <td>Yam Cano</td>
    <td>Ver UT-12</td>
  </tr>


  <tr>
    <td rowspan="6">-</td>
    <td rowspan="6">-</td>
    <td>UT-13</td>
    <td>Definir fundamentos visuales y wireframes</td>
    <td>Establecer paleta, tipografía y espaciados en Figma y elaborar los wireframes de la landing para escritorio y móvil.</td>
    <td>5</td>
    <td>Sebastián Rubio</td>
    <td>Done</td>
  </tr>


  <tr>
    <td>UT-14</td>
    <td>Diseñar los mock-ups de la landing</td>
    <td>Elaborar los mock-ups de las secciones en Figma.</td>
    <td>5</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-15</td>
    <td>Verificar el diseño adaptable y publicar la landing</td>
    <td>Revisar la visualización en móvil y escritorio, corregir desbordes</td>
    <td>2</td>
    <td>Oliver Jonseck</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-16</td>
    <td>Publicar la landing</td>
    <td>Configurar GitHub Pages con verificación de la URL pública.</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-17</td>
    <td>Documentar la planificación del sprint</td>
    <td>Registrar planificación, responsabilidades, backlog, commits, ejecución, despliegue e insights</td>
    <td>5</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-18</td>
    <td>Documentar las evidencias del sprint</td>
    <td>Registrar evidencias de lo logrado en el sprint</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

</table>
</div>



**Estado original de las tareas desglosadas**

| Tarea de origen | Subtareas documentadas | Estimación original (horas-persona) | Estado original |
|---|---|---:|---|
| UT-07 | UT-07.1, UT-07.2 | 5 | Done |
| UT-08 | UT-08.1, UT-08.2 | 4 | Done |
| UT-11 | UT-11.1, UT-11.2 | 3 | Done |
| UT-12 | UT-12.1, UT-12.2 | 2 | Done |

Esta tabla conserva los estados de origen; sus estimaciones ya están distribuidas en la tabla principal y no se suman nuevamente. El desglose presenta 16 tareas asociadas a ocho historias y seis tareas generales. Las tareas generales UT-13 y UT-14, relacionadas con Figma, se conservan sin cambios.

#### 5.2.1.4. Development Evidence for Sprint Review. 

La columna de repositorio identifica la ubicación actual de la landing page en `upc-GreenTech/skycrop-platform`. Los hashes y mensajes de la tabla se conservan como registro histórico de los aportes anteriores a la migración. Los catorce commits referenciados están presentes en el clon del repositorio de la landing page.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | develop | 8e8ed5b | Merge pull request #3 from GreenTech-upc/feature/landing-contact-footer | Integra en `develop`, mediante el Pull Request #3, la rama `feature/landing-contact-footer` con el formulario de contacto validado y el pie de página. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/landing-contact-footer | 1f43784 | feat(landing): add contact validation and footer (US-41 UT-08, US-43 UT-11) | Ajusta la indentación a dos espacios en el menú de navegación y en las listas de beneficios de `index.html`, según la convención de la sección 5.1.3, con un cambio menor en `style.css`. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | develop | 47f4734 | Merge pull request feature/landing-contact-footer | Integra en `develop` los cambios de contacto y pie de página, ya combinados con los de planes y precios. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/landing-contact-footer | db891db | merge: resolve conflicts with develop | Incorpora en la rama de la funcionalidad los cambios de `develop`, incluida la sección de planes, y resuelve los conflictos de integración. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/landing-contact-footer | 947818e | feat(landing): add contact validation and footer (US-41 UT-08, US-43 UT-11) | Agrega la sección de contacto con formulario (nombre, correo y mensaje) y validación en el cliente con mensajes de error accesibles; incorpora el pie de página con los diálogos de privacidad y términos. Modifica `index.html`, `style.css` y `main.js`. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | develop | b9efc89 | Merge branch 'feature/plans-and-pricing' into develop | Integra en `develop` la sección de planes y precios. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/plans-and-pricing | 41eb331 | feat(styles): add styles to pricing cards | Agrega en `style.css` los estilos de las tarjetas de precios y su cuadrícula adaptable a pantallas pequeñas. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/plans-and-pricing | 145c749 | feat(index): add plans structure | Agrega en `index.html` la sección de planes con las tarjetas Basic, Professional y Corporate, su costo mensual y sus características. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | develop | b0f411f | Merge branch 'feature/landing-features-benefits' into develop | Integra en `develop` las secciones de funcionalidades y beneficios. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/landing-features-benefits | 05a0644 | feat: add landing features and benefits. | Agrega la sección de funcionalidades (parcelas, rutas de dron, diagnóstico de cultivos y reportes estacionales) y la de beneficios para agricultores y agrónomos, con sus estilos. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | develop | df5c8d4 | Merge branch 'feature/landing-foundation' into develop | Integra en `develop` la base de la landing y la sección Hero. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | feature/landing-foundation | 76136a6 | feat: build landing foundation and hero. | Construye la base de la página: cabecera con navegación fija y menú móvil, sección Hero, mensaje informativo del botón «Access Platform», hojas de estilo adaptables, imágenes e íconos SVG, y el script `main.js`. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | develop | eb6c793 | chore: add landing page gitignore. | Agrega el archivo `.gitignore` del proyecto. | 20/09/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-website | main | cc4445c | chore: initial commit | Crea el repositorio con `README.md`, un `index.html` inicial, las carpetas `assets/images`, `assets/scripts` y `assets/styles`, el favicon y los logotipos de SkyCrop. | 20/09/2026 |

#### 5.2.1.5. Execution Evidence for Sprint Review. 

**Inicio**
Muestra el logo, el menú de navegación, el selector de idioma y el botón de acceso
a la plataforma, junto con la propuesta de valor principal y el llamado a la acción.

![Inicio_Landing](resources/imgs/chapter_5/Inicio_Landing.png)

**Benefits**
Explica los beneficios diferenciados para agricultores y agrónomos.

![Benefits_Landing](resources/imgs/chapter_5/Benefits_Landing.png)

**Pricing**
Detalla los planes Basic, Professional y Corporate, con sus alcances y precios
ilustrativos.

![Pricing_Landing](resources/imgs/chapter_5/Pricing_Landing.png)


#### 5.2.1.6. Services Documentation Evidence for Sprint Review.

El alcance del Sprint 1 corresponde a la landing page (US-36 a US-43). No incluye la entrega de los contratos RESTful API de EP-09. La documentación de la mock API se presenta en la configuración de despliegue de la sección 5.1.4 como un avance de integración distinto del alcance de este sprint.



#### 5.2.1.7. Software Deployment Evidence for Sprint Review. 


**Inicio**

![Inicio_Landing](resources/imgs/chapter_5/Inicio_Landing.png)

**Features**

![Features_Landing](resources/imgs/chapter_5/Features_Landing.png)

**Benefits**

![Benefits_Landing](resources/imgs/chapter_5/Benefits_Landing.png)

**Pricing**

![Pricing_Landing](resources/imgs/chapter_5/Pricing_Landing.png)

**Contact us**

![Contact_us_Landing](resources/imgs/chapter_5/Contact_us_Landing.png)

**Cambio de idioma**

![Español_Landing](resources/imgs/chapter_5/Español_Landing.png)

**Diseño responsive**

![Responsive_Landing](resources/imgs/chapter_5/Responsive_Landing.png)

**Publicación de la landing page:** [SkyCrop en GitHub Pages](https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/). La consulta del 20 de octubre de 2026 a la dirección actual devolvió HTTP 200 y el documento con título SkyCrop | Smarter crop monitoring. El código fuente se encuentra en [skycrop-website](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website). La aplicación web se publica por separado en [Vercel](https://skycrop-website.vercel.app/home).

#### 5.2.1.8. Team Collaboration Insights during Sprint.

La captura de Pulse del repositorio de la Landing Page corresponde al período del 13 al 20 de septiembre de 2026. Muestra cinco pull requests integrados, cuatro autores y nueve commits, excluyendo merges. Estas cifras describen la actividad registrada durante el intervalo seleccionado.

![Insights-LP.png](resources/imgs/chapter_5/Insights-LP.png)

---

La captura de Contributors presenta aportes de notoriussxd, DanLandio, DiegoPumahualcca y Yam-1CG, con tres, tres, dos y un commit, respectivamente. El período del filtro no aparece en la imagen, por lo que estos valores se describen de forma independiente del intervalo de Pulse. La evidencia de ejecución y las responsabilidades del sprint complementan estas métricas para evaluar la calidad, el cumplimiento y la participación del equipo.

![Contributors.png](resources/imgs/chapter_5/Contributors.png)

### 5.2.2. Sprint 2

#### 5.2.2.1. Sprint Planning 2.

El Sprint Planning 2 se enfoca en el desarrollo y despliegue de la primera versión de la aplicación web de SkyCrop, con integración a la mock API.

| **Sprint #** | Sprint 2 |
| :--- | :--- |
| **Sprint Planning Background** | |
| **Date** | 2026-10-01 |
| **Time** | 14:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Landa Sanchez, Sunio Danilo |
| **Attendees (to planning meeting)** | Landa Sanchez, Sunio Danilo / Cano Gomez, Yam Antony Gabriel / Jonseck Choque, Oliver / Rubio Ortiz, Luis Sebastián / Pumahualcca Garcia, Diego Rodrigo |
| **Sprint 1 Review Summary** | Durante el Sprint 1 se implementó la primera versión de la landing page para presentar SkyCrop. La revisión identificó ajustes de diseño para mejorar su presentación. |
| **Sprint 1 Retrospective Summary** | La retrospectiva del Sprint 1 destacó la coordinación del equipo y la organización del trabajo mediante GitHub. Estos aspectos orientan la distribución de tareas y la integración de cambios del frontend durante el Sprint 2. |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | **Nuestro enfoque está en** implementar y publicar la primera versión de la aplicación web de SkyCrop, con registro y consulta de parcelas, cultivos y drones, planificación de vuelos y visualización de diagnósticos y reportes mediante una mock API. <br>**Creemos que esto entrega** una version integrada y funcional de nuestra plataforma donde los usuarios son capaces de realizar operaciones fundamentales de nuestro negocio. <br>**Esto será confirmado cuando** la plataforma sea accesible desde cualquier navegador y los usuarios puedan completar tareas básicas dentro de ella sin complicaciones|
| **Sprint 2 Velocity** | 14 |
| **Sum of Story Points** | 24 |

La estimación inicial de story points cubre nueve historias seleccionadas: US-11 (2), US-12 (1), US-14 (2), US-15 (1), US-17 (5), US-18 (5), US-23 (3), US-25 (2), US-31 (3) que suman 24 Story Points. La suma de 24 Story Points representa el alcance seleccionado. El valor de 14 registrado como Sprint 2 Velocity corresponde a la referencia de capacidad utilizada en la planificación; no equivale a la suma de historias ni acredita una velocidad completada. La selección supera esa referencia en 10 Story Points. Las estimaciones de tareas expresan esfuerzo en horas-persona y se mantienen separadas de los Story Points.

#### 5.2.2.2. Aspect Leaders and Collaborators.

A continuación, se detalla la matriz de liderazgo y colaboración (LACX) para los aspectos clave abordados durante el sprint 2.

| Team Member (Last Name, First Name) | GitHub Username | Frontend (Vue)<br>Leader (L) / Collaborator (C) | Mock API<br>Leader (L) / Collaborator (C) | Project Documentation<br>Leader (L) / Collaborator (C) | Software deployment<br>Leader (L) / Collaborator (C)|
| :--- | :--- | :---: | :---: | :---: | :----:|
| Landa Sanchez, Sunio Danilo  | DanLandio | C | C | L | C |
| Cano Gomez, Yam Antony  | Yam-1CG  | L | C | L | C |
| Jonseck Choque, Oliver | Olizzy-upc| C | L | C | C |
| Rubio Ortiz, Luis Sebastián | notoriussxd | L | L | C | L |
| Pumahualcca Garcia, Diego Rodrigo | DiegoPumahualcca | C | C | L | C |

#### 5.2.2.3. Sprint Backlog 2.

El Sprint Backlog 2 reúne las tareas de la primera versión del frontend de SkyCrop. Las historias seleccionadas cubren parcelas, cultivos, drones, planificación de vuelos, diagnósticos y reportes. La mock API proporciona los recursos utilizados por las vistas durante este avance.

**Tablero en trello del Sprint Backlog 2:** [https://trello.com/b/Vt1ncJsa](https://trello.com/b/Vt1ncJsa)

<div align="center">
<img src="resources/imgs/sprintbacklog-2-greentech.jpg" width="700" alt="Sprint backlog 2">
</div>

La tabla relaciona cada historia de usuario con dos tareas diferenciadas: una prepara la interfaz o la estructura de información y otra integra el registro o la consulta de datos. Se conservan los identificadores, las estimaciones y los responsables registrados. La expresión «No registrado» señala que el documento original no especifica un estado; no equivale a Done ni a una evaluación del avance.


<div align="center">
<table border="1">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 2</th>
  </tr>

  <tr>
    <th colspan="2">User Story</th>
    <th colspan="6">Work Item / Task</th>
  </tr>

  <tr>
    <th>Story ID</th>
    <th>Story Title</th>
    <th>Task ID</th>
    <th>Task Title</th>
    <th>Task Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>

  <tr>
    <td rowspan="2">US-11</td>
    <td rowspan="2">Registro de parcela</td>
    <td>UT-19</td>
    <td>Diseñar el formulario de la parcela</td>
    <td>Diseñar la estructura y los campos que se tomarán en cuenta para el registro</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-20</td>
    <td>Guardar el registro de parcela</td>
    <td>Registrar una nueva parcela a partir de los datos ingresados</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-12</td>
    <td rowspan="2">Consulta de estado de una parcela</td>
    <td>UT-21</td>
    <td>Diseño de la vista de detalles</td>
    <td>Diseñar y elaborar la vista con los detalles de la parcela</td>
    <td>2</td>
    <td>Sebastián Rubio</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-22</td>
    <td>Presentación de datos de la parcela</td>
    <td>Mostrar los datos registrados de la parcela en el diseño de la vista</td>
    <td>3</td>
    <td>Oliver Jonseck</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-14</td>
    <td rowspan="2">Registro de cultivos en una parcela</td>
    <td>UT-23</td>
    <td>Diseño de formulario de cultivos</td>
    <td>Diseñar e implementar el formulario de registro de cultivos</td>
    <td>1</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-24</td>
    <td>Registro de cultivos</td>
    <td>Generar registros de cultivos mediante el formulario diseñado</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-15</td>
    <td rowspan="2">Consulta de información de los cultivos</td>
    <td>UT-25</td>
    <td>Estructurar la vista de detalles</td>
    <td>Diseñar la vista de detalles de cultivos y definir los campos que incluirá</td>
    <td>1</td>
    <td>Diego Pumahualcca</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-26</td>
    <td>Presentar datos de los cultivos</td>
    <td>Mostrar los datos de los cultivos mediante la vista diseñada</td>
    <td>2</td>
    <td>Yam Cano</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-17</td>
    <td rowspan="2">Conectar el dron</td>
    <td>UT-27</td>
    <td>Diseñar el registro del dron</td>
    <td>Estructurar y elaborar la interfaz de registro de dron</td>
    <td>3</td>
    <td>Oliver Jonseck</td>
    <td>No registrado</td>
  </tr>

  <tr>
    <td>UT-28</td>
    <td>Registrar drones</td>
    <td>Generar registros de drones mediante la interfaz de registro</td>
    <td>3</td>
    <td>Oliver Jonseck</td>
    <td>No registrado</td>
  </tr>

  <tr>
    <td rowspan="2">US-18</td>
    <td rowspan="2">Gestionar la rutina de vuelo</td>
    <td>UT-29</td>
    <td>Diseñar interfaz de planificación</td>
    <td>Estructurar y elaborar la interfaz para la planificación de los vuelos</td>
    <td>3</td>
    <td>Sebastián Rubio</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-30</td>
    <td>Registrar datos de planificación</td>
    <td>Guardar y mostrar en la plataforma los datos de la planificación realizada</td>
    <td>2</td>
    <td>Oliver Jonseck</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-23</td>
    <td rowspan="2">Generación de diagnóstico</td>
    <td>UT-31</td>
    <td>Estructurar el diagnóstico</td>
    <td>Definir los campos y datos que se tomarán en cuenta para un diagnóstico</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-32</td>
    <td>Registrar diagnósticos</td>
    <td>Guardar un historial de diagnósticos generados para una parcela</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-25</td>
    <td rowspan="2">Historial de diagnósticos</td>
    <td>UT-33</td>
    <td>Diseñar la vista del historial</td>
    <td>Definir la estructura visual del historial y los campos a considerar</td>
    <td>1</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-34</td>
    <td>Vista de datos del historial</td>
    <td>Visualizar los datos registrados de los diagnósticos en el historial</td>
    <td>2</td>
    <td>Sunio Landa</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-31</td>
    <td rowspan="2">Creación de reporte según la estación</td>
    <td>UT-35</td>
    <td>Estructurar el reporte</td>
    <td>Diseñar y desarrollar la vista del reporte</td>
    <td>2</td>
    <td>Diego Pumahualcca</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-36</td>
    <td>Generar el reporte</td>
    <td>Usar datos históricos de los diagnósticos para registrar un reporte con ellos</td>
    <td>3</td>
    <td>Diego Pumahualcca</td>
    <td>Done</td>
  </tr>

</table>
</div>

**Trazabilidad y esfuerzo estimado del Sprint 2**

Las nueve historias seleccionadas se descomponen en dieciocho tareas, con una estimación total de 38 horas-persona. Esta cifra representa esfuerzo estimado y se mantiene separada de los 24 Story Points del alcance seleccionado y de la referencia de capacidad de 14 puntos.

| Historia | Tareas | Estimación (horas-persona) | Módulo de la aplicación |
|---|---|---:|---|
| US-11 | UT-19, UT-20 | 4 | Registro de parcelas. |
| US-12 | UT-21, UT-22 | 5 | Detalles de parcelas. |
| US-14 | UT-23, UT-24 | 3 | Registro de cultivos. |
| US-15 | UT-25, UT-26 | 3 | Detalles de cultivos. |
| US-17 | UT-27, UT-28 | 6 | Registro de drones y representación de su estado de conexión. |
| US-18 | UT-29, UT-30 | 5 | Planificación y registro de vuelos. |
| US-23 | UT-31, UT-32 | 4 | Generación de diagnósticos con datos simulados. |
| US-25 | UT-33, UT-34 | 3 | Historial de diagnósticos. |
| US-31 | UT-35, UT-36 | 5 | Reportes estacionales. |
| **Total** | **18 tareas** | **38** | **9 historias** |

La selección de historias identifica las funcionalidades abordadas durante el sprint. El estado de las tareas del backlog no acredita por sí solo el cumplimiento de todos los criterios de aceptación del producto. En este avance, la conexión de drones se representa mediante registros de la aplicación y los diagnósticos utilizan resultados simulados. Las secciones 5.2.2.4, 5.2.2.5 y 5.2.2.6 relacionan el desarrollo, las capturas de ejecución y las operaciones de la mock API con estos módulos.

#### 5.2.2.4. Development Evidence for Sprint Review.

Durante el Sprint 2, el equipo de GreenTech desarrolló e integró nuevas funcionalidades para la aplicación web SkyCrop. Las actividades comprendieron la implementación de la estructura de navegación, gestión de parcelas y cultivos, registro de drones, generación de diagnósticos y reportes, así como la preparación del despliegue de la aplicación.

Como evidencia del trabajo realizado, se presentan los commits más representativos registrados en el repositorio de GitHub, los cuales permiten verificar los avances alcanzados durante el sprint.

**Tabla. Development Evidence for Sprint Review - Sprint 2**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|------------|--------|-----------|----------------|---------------------|---------------------|
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/layout | [12f26759](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/12f26759ff76801418650b5590478992fcc4b7ed) | feat(shared): add layout component | Implementa el componente base de distribución de la aplicación web, estableciendo la estructura visual reutilizable para las diferentes vistas del sistema. | 06/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/routing-and-layout | [d8297b43](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/d8297b434fd3c6bc7fc74fee41f3981065074743) | feat: implement Vue Router and basic routing structure | Implementa Vue Router y la estructura inicial de rutas, permitiendo la navegación entre las diferentes secciones de la plataforma SkyCrop. | 06/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/routing-and-layout | [1b01038b](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/1b01038b1adc821bf20d3d9ae6d1462f8dbc7937) | feat(shared): add header and sidebar layout | Incorpora los componentes Header y Sidebar, proporcionando una estructura de navegación consistente para acceder a los distintos módulos de la aplicación. | 06/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/parcel-registration-details | [9b44d4fd](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/9b44d4fda59650cad0812897290385bb63b989d6) | feat(plots): add registration and detail views. | Desarrolla las interfaces de registro y visualización de detalles de parcelas agrícolas, facilitando la gestión de los terrenos registrados en SkyCrop. | 07/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/parcel-registration-details | [5fedc829](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/5fedc8293bc705024c8994bae3fa745a1d4e438b) | feat(i18n): add English and Spanish support for plots. | Agrega soporte de internacionalización en inglés y español para las funcionalidades relacionadas con parcelas, mejorando la accesibilidad de la plataforma. | 07/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-management | [4aa846ad](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/4aa846ad9faacb6c17c05f5ccbae28fa8d1a4eab) | feat: add initial crop list view | Implementa la vista inicial del listado de cultivos, permitiendo visualizar los cultivos registrados dentro de la plataforma. | 08/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-management | [e08e99fd](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/e08e99fde1f196c35285d7085276940467e627b9) | feat: connect crop list to store and API | Conecta el listado de cultivos con el almacenamiento de estado y la API, permitiendo obtener y administrar la información utilizada por la interfaz. | 08/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-registration | [62f7fadb](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/62f7fadba2ec5f6c33e4635d27397dc1b0a6fe95) | feat: implement crop registration | Implementa la funcionalidad de registro de cultivos, permitiendo ingresar nuevos cultivos y sus datos correspondientes en la plataforma. | 08/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-registration | [526f89a9](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/526f89a90ec40e0dddb90c265e024f55950d01e0) | feat: add additional crop registration fields | Incorpora campos adicionales al formulario de registro de cultivos, ampliando la información que puede proporcionar el usuario. | 08/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-details | [42c7157a](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/42c7157ae92fd39b8169f10592e070e37e866abd) | feat: implement crop details view | Implementa la vista de detalles de cultivos, permitiendo consultar información específica de cada cultivo registrado. | 08/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-details | [e8092343](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/e809234320a29099c846eff888ba568f068e6501) | feat: implement crop editing | Desarrolla la funcionalidad de edición de cultivos, permitiendo actualizar la información previamente registrada. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/plot-wireframe-aligment | [473bcadf](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/473bcadf4203e692ec6689503be000f7fcc88dbb) | feat(plots): align registration and details with wireframes. | Ajusta las interfaces de registro y detalles de parcelas para mantener coherencia visual con los wireframes definidos durante el diseño del producto. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/drone-registration-details-routes | [90602cce](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/90602ccefdb4950591b71aa7d73e4a4d76029de4) | feat(drones): implement registration details and flight routes. | Implementa las funcionalidades de registro y consulta de detalles de drones, además de la visualización de rutas de vuelo dentro de la plataforma. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/report-list-details | [b67a2117](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/b67a21178874f426d0051de3b5864ab5cad32ff9) | feat(reports): implement history details seasonal generation and PDF export. | Implementa el historial y la consulta de detalles de reportes, incorpora la generación estacional y permite exportar los resultados en formato PDF. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/diagnoses | [64ce98c9](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/64ce98c9d406f8d14a83fedcca471c2961660579) | feat(diagnoses): add diagnoses api | Incorpora la capa de comunicación con la API de diagnósticos, estableciendo la estructura necesaria para gestionar la información de diagnósticos desde la aplicación. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/diagnoses-generation-details | [053244a4](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/053244a43d6eafb4af8c4ce252508a4e0577533d) | feat(diagnoses): complete simulated generation history and details. | Completa las funcionalidades de generación simulada de diagnósticos, consulta de historial y visualización de sus detalles. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | feature/crop-details | [d88f83db](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/d88f83db743711eea54a7cd30c72b1d8df274edd) | feat(crops): add variety autocomplete | Incorpora el autocompletado de variedades de cultivos, facilitando el ingreso de información y mejorando la experiencia de usuario durante el registro o edición. | 09/10/2026 |
| [upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | develop | [a15cab30](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/a15cab30842051d4976801b44d582862a791f8fe) | feat(vercel): add vercel.json. | Incorpora el archivo de configuración de Vercel, preparando la aplicación web para su despliegue en la plataforma. | 09/10/2026 |

**Repositorio de evidencia:** https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp

Los commits seleccionados evidencian el desarrollo progresivo de las funcionalidades del Sprint 2. Asimismo, reflejan la distribución del trabajo en distintas ramas de desarrollo, la incorporación de nuevos módulos y los ajustes realizados para integrar las funcionalidades de la plataforma SkyCrop.

Estas evidencias permiten sustentar los avances presentados durante el Sprint Review mediante registros verificables del control de versiones del proyecto.



#### 5.2.2.5. Execution Evidence for Sprint Review.

Las capturas del 9 de octubre de 2026 presentan los listados y formularios de la aplicación web de SkyCrop durante su ejecución. En todas se observa la estructura compartida de navegación, con el encabezado, el selector de idioma, el menú lateral y el área de contenido correspondiente al módulo seleccionado.

**Listado de parcelas agrícolas**

La vista Registered Agricultural Plots muestra un total de una parcela. La tarjeta de Sector Las Palmas presenta la imagen de referencia, el cultivo Maíz Amarillo, las coordenadas de ubicación, una superficie de 6 ha, suelo arcilloso, cero alertas activas y estado Active. También se observan los controles de búsqueda y filtro por estado, junto con los accesos Add plot, Details y View crops.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/01-listado-parcelas.png" alt="Listado de parcelas con el registro Sector Las Palmas" width="900">
</div>

**Listado de drones**

La vista Registered Drones muestra un registro denominado Drone, con modelo DJI Agras T30, cámara 48 MP FR, estado Disconnected, batería de 100 % y autonomía de 30 minutos. Los campos de última parcela asignada y último vuelo muestran Not available. La pantalla incluye búsqueda por nombre, modelo o número de serie, filtro por estado y los accesos Add drone y Details.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/02-listado-drones.png" alt="Listado de drones con un DJI Agras T30 en estado desconectado" width="900">
</div>

**Historial de diagnósticos**

La vista Diagnoses History presenta el diagnóstico `diag_001`, con resultado Water stress y estado Completed. La columna Plot muestra Not available. Se observan la búsqueda por identificador, parcela o resultado, el filtro por estado, el acceso Generate diagnosis y el botón Details. La paginación muestra cinco filas por página y una única página para el registro visible. Los resultados del módulo corresponden a datos simulados utilizados en el sprint.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/03-historial-diagnosticos.png" alt="Historial con el diagnóstico diag_001 de estrés hídrico" width="900">
</div>

**Historial de reportes estacionales**

La vista Seasonal Report History presenta un total de cero reportes y el mensaje No reports recorded. La captura evidencia la presentación del estado vacío, con el campo de búsqueda por título, estación o año, el selector de estación y el acceso Generate.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/04-historial-reportes-vacio.png" alt="Historial de reportes estacionales sin registros" width="900">
</div>

**Formulario de registro de parcelas**

La pantalla Agricultural Plot Registration presenta los campos de nombre, responsable, tipo de cultivo, tipo de suelo, fecha de siembra y superficie. La sección Location incluye búsqueda de ubicación, mapa, descripción, latitud y longitud. También se observa el campo opcional de URL de imagen y los controles Cancel y Register plot. En la captura los campos están vacíos y el botón de registro aparece deshabilitado.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/05-formulario-registro-parcela.png" alt="Formulario de registro de parcelas" width="900">
</div>

**Formulario de registro de drones**

La pantalla Register drone contiene campos para nombre, modelo, número de serie, cámara, autonomía, batería y URL de imagen opcional. La autonomía presenta el valor inicial de 30 minutos y la batería el de 100 %. Los campos de identificación están vacíos; se observan el acceso Back to drones y los controles Cancel y Register drone.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/06-formulario-registro-dron.png" alt="Formulario de registro de drones" width="900">
</div>

**Panel de generación de diagnósticos**

El historial muestra el panel Generate diagnosis con selectores de parcela, vuelo completado y escenario de simulación. La captura presenta Without flight y Water stress, sin parcela seleccionada, y el botón Generate and save deshabilitado. El mensaje informativo indica que el diagnóstico utiliza datos de demostración y no analiza imágenes del vuelo ni evalúa el cultivo real. Debajo permanece visible el registro diag_001 del historial.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/07-panel-generacion-diagnostico.png" alt="Panel de generación de diagnósticos" width="900">
</div>

**Formulario de generación de reportes**

El panel Generate presenta campos para título, año, estación y fechas de inicio y fin. En la captura figuran el año 2026 y la estación Spring; el título y las fechas están vacíos y el botón Generate report aparece deshabilitado. El mensaje del panel indica que el reporte consolida al menos cinco reportes de monitoreo del período seleccionado. El historial conserva el estado No reports recorded.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/08-formulario-generacion-reporte.png" alt="Formulario de generación de reportes" width="900">
</div>

**Confirmación de registro y detalle de parcela**

La vista Parcela 2 presenta el mensaje Terreno Registrado y la información del registro: responsable Sebastian, cultivo Maiz, suelo Fertil, tierra, fecha de siembra 13 de octubre de 2026, superficie de 10 ha, estado Activa y fecha de registro 9 de octubre de 2026. La sección Ubicación muestra el mapa y las coordenadas; la pantalla incluye el acceso Ver cultivos. Esta captura evidencia la confirmación del registro y la presentación de sus detalles.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/09-parcela-registrada-detalles.png" alt="Confirmación de registro y detalle de parcela" width="900">
</div>

**Consulta de información del dron**

La pestaña Resumen de Información del dron muestra el registro Drone 1, modelo DJI, cámara 48 MP FR, estado Desconectado, batería de 100 % y autonomía de 30 minutos. La última parcela asignada figura como No disponible y la actividad reciente indica que no hay vuelos registrados. Se observan las pestañas Detalles, Análisis, Archivos y Opciones, además del acceso para volver al listado.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/10-detalle-dron-registrado.png" alt="Consulta de información del dron" width="900">
</div>

**Consulta del resultado de un diagnóstico simulado**

La vista Detalles del diagnóstico muestra un resultado asociado a Sector Las Palmas, con fecha y hora del 9 de octubre de 2026, estado Completado, Sin vuelo y NDVI promedio de 0,55. Las observaciones describen indicadores simulados de plagas. La sección Anomalías presenta Plagas con severidad Alta y el mapa incluye un marcador y la leyenda de severidades. El aviso de la pantalla identifica los datos como demostración predefinida y delimita su alcance respecto del análisis de imágenes y de la evaluación del cultivo real.

<div align="center">
<img src="resources/imgs/chapter_5/website-execution/11-detalle-diagnostico-simulado.png" alt="Consulta del resultado de un diagnóstico simulado" width="900">
</div>

Las evidencias presentan listados, formularios de registro, paneles de generación, la confirmación y el detalle de una parcela, el resumen de un dron y el detalle de un diagnóstico simulado. Las operaciones de la mock API utilizadas por los módulos se describen en la sección 5.2.2.6.

#### 5.2.2.6. Services Documentation Evidence for Sprint Review.

La aplicación web consume la mock API de SkyCrop desplegada en Azure. El servidor utiliza `json-server`, recibe cuerpos JSON y expone las colecciones de `db.json` mediante el prefijo `/api/v1`. El frontend obtiene la dirección base desde `VITE_SKYCROP_API_URL`.

**URL base:** `https://skycrop-fake-api-fre4gthff0hudyew.chilecentral-01.azurewebsites.net/api/v1`.

La siguiente tabla describe las operaciones utilizadas por los adaptadores HTTP del frontend. Las rutas se expresan respecto de la URL base y `{id}` identifica el registro consultado o modificado.

| Recurso | Operaciones utilizadas | Aplicación en las vistas |
|---|---|---|
| `/plots` | `GET`, `POST`; `GET /plots/{id}` | Listar y registrar parcelas; consultar sus detalles y seleccionarlas en otros módulos. |
| `/crops` | `GET`, `POST`; `GET` y `PUT /crops/{id}` | Consultar, registrar y editar cultivos; relacionarlos con las parcelas. |
| `/drones` | `GET`, `POST`; `GET` y `PATCH /drones/{id}` | Registrar drones, consultar sus detalles y actualizar su información. |
| `/flightRoutes` | `GET`, `POST`; `PATCH /flightRoutes/{id}` | Consultar, guardar y modificar las rutas de vuelo. |
| `/flights` | `GET`, `POST`; `PATCH /flights/{id}` | Consultar y registrar vuelos; actualizar su estado a `CANCELLED` al cancelarlos. |
| `/aerialImages` | `GET` | Consultar los registros de imágenes asociados a los vuelos. |
| `/diagnoses` | `GET`, `POST`; `GET /diagnoses/{id}` | Listar diagnósticos, registrar resultados simulados y consultar sus detalles. |
| `/reports` | `GET`, `POST`; `GET /reports/{id}` | Listar, registrar y consultar los reportes de seguimiento. |
| `/health` | `GET` | Consultar el estado del servicio; devuelve `status` y `time`. |

Las consultas de colecciones devuelven arreglos JSON y las consultas por identificador devuelven un objeto. Las solicitudes de registro y modificación envían el recurso mediante un cuerpo JSON. `PUT` reemplaza el registro indicado y `PATCH` modifica los campos enviados. Las relaciones entre recursos se representan mediante identificadores almacenados en los registros.

El servidor también contiene colecciones para perfiles, suscripciones, pagos, notificaciones y otros elementos del modelo. Su disponibilidad como recursos de la mock API no acredita que sus vistas ni las reglas de negocio correspondientes estén implementadas.

**Trazabilidad con el código**

El [repositorio de la mock API](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-mock-api) contiene `mock-api-server.js`, que configura el middleware JSON, el endpoint de salud y la reescritura de rutas, y `db.json`, que declara las colecciones. En el [repositorio del frontend](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp), los adaptadores `plots-api.js`, `crops-api.js`, `drones-api.js`, `diagnoses-api.js` y `reports-api.js` concentran las llamadas descritas en la tabla.

La mock API permite almacenar y consultar registros para las vistas del sprint. Los diagnósticos utilizan datos simulados; el registro de un vuelo no ejecuta una conexión física con un dron. La evidencia de disponibilidad del servicio en Azure se presenta en la sección 5.1.4 y la configuración del frontend publicado en la sección 5.2.2.7.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review.

El proceso de publicación parte del repositorio `upc-GreenTech/skycrop-website`. Vercel compila el proyecto Vue con Vite y publica el contenido del directorio `dist`. Las siguientes capturas registran la importación y los parámetros utilizados para la aplicación web.

**Importación del repositorio**

En la opción de importación de Git se selecciona la organización `upc-GreenTech` y el repositorio `skycrop-website`.

<div align="center">
<img src="resources/imgs/chapter_5/vercel-website/02-importacion-repositorio-skycrop-website.png" alt="Selección del repositorio skycrop-website en Vercel" width="700">
</div>

**Configuración de la aplicación y compilación**

El proyecto se denomina `skycrop-website`. La captura muestra la importación desde `main`, el directorio raíz `./`, el preset Vite, el comando `npm run build`, la salida `dist` y la instalación con `npm ci`. Los parámetros de framework y compilación se encuentran definidos en `vercel.json`.

<div align="center">
<img src="resources/imgs/chapter_5/vercel-website/03-configuracion-vite-build-output.png" alt="Configuración de Vite, compilación, instalación y directorio de salida" width="600">
</div>

**Configuración de servicios externos**

Se incorporan `VITE_SKYCROP_API_URL`, `VITE_GEOCODING_URL` y `VITE_MAP_TILE_URL` en los entornos Production y Preview. Estas variables permiten configurar la mock API, la búsqueda de ubicaciones y el mapa desde el entorno de publicación. La captura mantiene ocultos sus valores.

<div align="center">
<img src="resources/imgs/chapter_5/vercel-website/04-variables-entorno-production-preview.png" alt="Variables de entorno del frontend en Production y Preview" width="550">
</div>

**Verificación de la publicación**

El 9 de octubre de 2026 se consultaron las rutas de producción siguientes. Ambas respondieron con HTTP 200 y el documento HTML de SkyCrop, que contiene el punto de montaje de Vue y las referencias a los archivos compilados.

| Ruta | Resultado | Comprobación |
|---|---|---|
| [Inicio](https://skycrop-website.vercel.app/home) | HTTP 200 | Disponibilidad del documento de entrada de la aplicación. |
| [Mis parcelas](https://skycrop-website.vercel.app/plots) | HTTP 200 | Disponibilidad de una ruta interna mediante acceso directo. |

El [registro de verificación del frontend](resources/deployment/website-verification-2026-10-09.json) conserva las direcciones, los códigos de respuesta y el título del documento recibido. Esta comprobación corresponde al acceso HTTP de las rutas publicadas; las funcionalidades de las vistas se evalúan mediante sus evidencias de ejecución.

**Actualización de la landing page para TB1**

La landing page se publica en [SkyCrop en GitHub Pages](https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/) desde el repositorio [skycrop-website](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website). La actualización del 9 de octubre de 2026 incorpora accesos a la aplicación web publicada en Vercel. El [commit c5e9a53](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website/commit/c5e9a53578ef371c5d92b7df5dca8da909464991) modifica los controles de acceso y añade el manejador que dirige a `https://skycrop-website.vercel.app/home`.

El cambio se integra en `main` mediante el [commit c3249b5](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website/commit/c3249b5), correspondiente al cierre de la rama `release/2.0.0`. La consulta HTTP del 9 de octubre de 2026 devuelve HTTP 200 para la landing y para su archivo `assets/scripts/main.js`; el script publicado contiene el selector `data-open-platform` y la dirección del frontend. Esta evidencia registra una actualización del contenido publicado respecto de la versión anterior de la landing.

#### 5.2.2.8. Team Collaboration Insights during Sprint.


Durante el Sprint 2, se realizó el seguimiento de la colaboración y participación de los integrantes del equipo mediante las herramientas de análisis proporcionadas por GitHub. Estas permitieron visualizar las contribuciones individuales, la frecuencia de los commits y la evolución del repositorio a lo largo del sprint.

A través de la sección **Contributors**, se identificaron las aportaciones realizadas por cada integrante del equipo, permitiendo evaluar su participación en el desarrollo del proyecto.

<div align="center">
  <img src="resources/imgs/chapter_5/Contributors-website.png" alt="Contributors Website - Sprint 2" style="max-width: 90%;">
</div>

Asimismo, mediante la sección **Insights**, se analizó la actividad general del repositorio, incluyendo la frecuencia de los commits y los cambios realizados durante el Sprint 2. Esta información permitió realizar un seguimiento del progreso del equipo y del trabajo colaborativo desarrollado.

<div align="center">
  <img src="resources/imgs/chapter_5/Insights-website.png" alt="Insights Website - Sprint 2" style="max-width: 90%;">
</div>

En conclusión, las herramientas de GitHub facilitaron el monitoreo de las contribuciones y la evolución del proyecto durante el Sprint 2, proporcionando información relevante sobre la participación del equipo y el avance de las actividades de desarrollo.


<div style="page-break-after: always;"></div>

### 5.2.3. Sprint 3 

#### 5.2.3.1. Sprint Planning 3. 

El sprint 3 se enfocará en el desarrollo del backend de SkyCrop así como su integración al frontend.

| **Sprint #** | Sprint 3 |
| :--- | :--- |
| **Sprint Planning Background** | |
| **Date** | 2026-10-19 |
| **Time** | 13:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Landa Sanchez, Sunio Danilo |
| **Attendees (to planning meeting)** | Landa Sanchez, Sunio Danilo / Cano Gomez, Yam Antony Gabriel / Jonseck Choque, Oliver / Rubio Ortiz, Luis Sebastián / Pumahualcca Garcia, Diego Rodrigo |
| **Sprint 2 Review Summary** | Durante el Sprint 2 se desarrolló y desplegó la primera versión del frontend de la aplicación SkyCrop y la redirección del landing page a esta. Entre los aspectos a mejorar destacó la ampliación de nuevas secciones en la aplicación y una distribución más equilibrada del trabajo. |
| **Sprint 2 Retrospective Summary** | Luego de haber completado el sprint 2, los integrantes del grupo coordinaron en realizar el proximo avance del proyecto con mayor antelación. Además, se pusieron de acuerdo en distribuir el trabajo de una manera más equilibrada para que se evidencie el trabajo en equipo y el desarrollo de cada integrante. |
| **Sprint Goal & User Stories** | |
| **Sprint 3 Goal** | **Nuestro enfoque está en** habilitar el almacenamiento y la gestión real de la información de parcelas, cultivos, drones, vuelos, diagnósticos y reportes dentro de la plataforma SkyCrop.<br>**Creemos que esto entrega** una herramienta confiable y centralizada para que los agricultores e ingenieros agrónomos registren y consulten los datos de sus campos con continuidad y respaldo.<br>**Esto será confirmado cuando** los usuarios puedan crear, guardar y revisar la información real de sus parcelas, cultivos, drones, diagnósticos y reportes directamente desde la aplicación web. |
| **Sprint 3 Velocity** | 24 |
| **Sum of Story Points** | 24 |

#### 5.2.3.2. Aspect Leaders and Collaborators. 

A continuación, se detalla la matriz de liderazgo y colaboración (LACX) para los aspectos clave abordados durante el sprint 3.

| Team Member | GitHub Username | Reports<br>Leader (L) / Collaborator (C) | Plots<br>Leader (L) / Collaborator (C)  | Drones<br>Leader (L) / Collaborator (C)  | IAM & Notifications<br>Leader (L) / Collaborator (C) | Diagnoses<br>Leader (L) / Collaborator (C) | Project Documentation<br>Leader (L) / Collaborator (C) | Software deployment<br>Leader (L) / Collaborator (C)|
| :--- | :--- | :---: | :---: | :---: | :----:| :----:| :----:| :----:| 
| Landa Sanchez, Sunio Danilo  | DanLandio | L | C | C | C | L | C | C |
| Cano Gomez, Yam Antony  | Yam-1CG  | C | L | C | C | C | C | C | 
| Jonseck Choque, Oliver | Olizzy-upc| C | C | C | L | C | C | C |
| Rubio Ortiz, Luis Sebastián | notoriussxd | C | C | L | C | C | C | L |
| Pumahualcca Garcia, Diego Rodrigo | DiegoPumahualcca | C | C | C | C | L | C | C |

#### 5.2.3.3. Sprint Backlog 3. 

El sprint backlog 3 muestra las tareas que el equipo va a realizar para el desarrollo del backend de SkyCrop, incluyendo la creación de endpoints para acceder y registrar información de parcelas, drones, reportes, cultivos o diagnosticos.

Enlace al tablero en Trello del Sprint Backlog 3: [https://trello.com/b/VkrnAQuf](https://trello.com/b/VkrnAQuf)

<div align="center">
<img src="resources/imgs/chapter_5/sprint-3-backlog-trello.png" alt="Sprint 3 Backlog - Trello" width="700">
</div>

A continuación se presenta la tabla del sprint backlog 3 con cada tarea relacionada a las User Stories seleccionadas.

El Sprint 3 seleccionó diez User Stories de los Bounded Contexts principales del backend. Las historias suman **24 Story Points**, igual que la velocidad del sprint, y la suma del esfuerzo estimado asciende a **71 horas-persona** (65 en tareas de historias y 6 en tareas generales).

| Bounded Context | User Stories | Story Points |
| :--- | :--- | :---: |
| Reports | US-31 (3) | 3 |
| Diagnoses | US-23 (3), US-25 (2) | 5 |
| Plots | US-11 (2), US-12 (1) | 3 |
| Crops | US-14 (2), US-15 (1) | 3 |
| Drones | US-18 (5), US-20 (3), US-22 (2) | 10 |
| **Total** | | **24** |

<div align="center">
<table border="1">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 3</th>
  </tr>

  <tr>
    <th colspan="2">User Story</th>
    <th colspan="6">Work Item / Task</th>
  </tr>

  <tr>
    <th>Story ID</th>
    <th>Story Title</th>
    <th>Task ID</th>
    <th>Task Title</th>
    <th>Task Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>

  <tr>
    <td rowspan="3">US-31</td>
    <td rowspan="3">Creación de reporte según la estación</td>
    <td>T3-01</td>
    <td>Implementar servicios de comandos y consultas de reportes</td>
    <td>Crear los servicios de comandos y consultas del Bounded Context <code>Reports</code> para generar y obtener reportes agrícolas.</td>
    <td>6</td>
    <td>Landa Sanchez, Sunio Danilo</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>T3-02</td>
    <td>Exponer el controlador REST y los mensajes i18n de reportes</td>
    <td>Agregar <code>ReportsController</code> con sus recursos y los archivos de mensajes para internacionalización.</td>
    <td>4</td>
    <td>Landa Sanchez, Sunio Danilo</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>T3-03</td>
    <td>Consultar el historial de reportes y manejar excepciones</td>
    <td>Implementar el endpoint de listado de reportes y completar el manejo de excepciones del servicio de comandos.</td>
    <td>4</td>
    <td>Landa Sanchez, Sunio Danilo</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-23</td>
    <td rowspan="2">Generación de diagnóstico</td>
    <td>T3-04</td>
    <td>Implementar el análisis simulado de imágenes</td>
    <td>Desarrollar el motor simulado con validación de escenarios en el Bounded Context <code>Diagnoses</code>.</td>
    <td>8</td>
    <td>Pumahualcca Garcia, Diego Rodrigo</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>T3-05</td>
    <td>Configurar la persistencia de diagnósticos</td>
    <td>Mapear entidades con Entity Framework Core para almacenar los diagnósticos en MySQL.</td>
    <td>4</td>
    <td>Pumahualcca Garcia, Diego Rodrigo</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="1">US-25</td>
    <td rowspan="1">Historial de diagnósticos</td>
    <td>T3-06</td>
    <td>Exponer los endpoints de generación y consulta de diagnósticos</td>
    <td>Publicar los endpoints <code>POST</code> y <code>GET</code> de diagnósticos para ejecutar análisis y revisar el historial.</td>
    <td>4</td>
    <td>Landa Sanchez, Sunio Danilo</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="1">US-11</td>
    <td rowspan="1">Registro de parcela</td>
    <td>T3-07</td>
    <td>Implementar el registro de parcelas y su evento de integración</td>
    <td>Registrar parcelas en el contexto <code>Plots</code> y publicar el evento de integración de registro.</td>
    <td>5</td>
    <td>Cano Gomez, Yam Antony Gabriel</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="1">US-12</td>
    <td rowspan="1">Consulta de estado de una parcela</td>
    <td>T3-08</td>
    <td>Exponer la consulta de parcelas y su fachada</td>
    <td>Publicar <code>GET /plots</code> y <code>GET /plots/{id}</code> y la fachada de búsqueda de parcelas para otros contextos.</td>
    <td>2</td>
    <td>Cano Gomez, Yam Antony Gabriel</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-14</td>
    <td rowspan="2">Registro de cultivos en una parcela</td>
    <td>T3-09</td>
    <td>Implementar el agregado Crop y su servicio de comandos</td>
    <td>Crear el agregado <code>Crop</code> con su estado y evento de creación, y el servicio de comandos de cultivos.</td>
    <td>6</td>
    <td>Cano Gomez, Yam Antony Gabriel</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>T3-10</td>
    <td>Registrar los servicios de cultivos en el arranque</td>
    <td>Inyectar los servicios de <code>Crops</code> en la configuración inicial de la aplicación.</td>
    <td>1</td>
    <td>Cano Gomez, Yam Antony Gabriel</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="1">US-15</td>
    <td rowspan="1">Consulta de información de los cultivos</td>
    <td>T3-11</td>
    <td>Exponer la consulta de cultivos</td>
    <td>Publicar <code>GET /crops</code> y <code>GET /crops/{CropId}</code>.</td>
    <td>2</td>
    <td>Cano Gomez, Yam Antony Gabriel</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-18</td>
    <td rowspan="2">Gestionar la rutina de vuelo</td>
    <td>T3-12</td>
    <td>Implementar rutas de vuelo y vuelos</td>
    <td>Crear los recursos <code>/flightroutes</code> y <code>/flights</code> con consulta, programación y actualización parcial de estado.</td>
    <td>8</td>
    <td>Rubio Ortiz, Luis Sebastián</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>T3-13</td>
    <td>Implementar el registro y la consulta de drones</td>
    <td>Crear el recurso <code>/drones</code> con <code>GET</code>, <code>POST</code> y <code>PATCH</code>.</td>
    <td>6</td>
    <td>Rubio Ortiz, Luis Sebastián</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="1">US-20</td>
    <td rowspan="1">Parametrización de vuelo del dron</td>
    <td>T3-14</td>
    <td>Configurar los parámetros técnicos de las rutas de vuelo</td>
    <td>Incorporar altitud, velocidad y puntos de ruta en las rutas de vuelo.</td>
    <td>3</td>
    <td>Rubio Ortiz, Luis Sebastián</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="1">US-22</td>
    <td rowspan="1">Visualización de imágenes tomadas por el dron</td>
    <td>T3-15</td>
    <td>Exponer la consulta de imágenes aéreas</td>
    <td>Publicar <code>GET /aerialimages</code> y <code>GET /aerialimages/{id}</code>.</td>
    <td>2</td>
    <td>Rubio Ortiz, Luis Sebastián</td>
    <td>Done</td>
  </tr>

  <tr>
    <td colspan="2">Tarea general</td>
    <td>T3-16</td>
    <td>Documentar los endpoints con OpenAPI y Scalar</td>
    <td>Habilitar la documentación interactiva de la API y registrar los endpoints del sprint en el informe.</td>
    <td>3</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td colspan="2">Tarea general</td>
    <td>T3-17</td>
    <td>Preparar el release v1.0.0 y el CHANGELOG</td>
    <td>Crear la rama <code>release/v1.0.0</code>, documentar el <code>CHANGELOG.md</code> e integrar a <code>main</code>.</td>
    <td>3</td>
    <td>Rubio Ortiz, Luis Sebastián</td>
    <td>Done</td>
  </tr>

</table>
</div>

#### 5.2.3.4. Development Evidence for Sprint Review. 

Durante el desarrollo del backend, el equipo de GreenTech implementó e integró los servicios principales y la lógica de negocio para la plataforma SkyCrop. Las actividades comprendieron la gestión de parcelas, cultivos, generación de diagnósticos mediante análisis simulado, emisión de reportes, manejo de excepciones, internacionalización y la preparación del despliegue de la API.

Como evidencia del trabajo realizado, se presentan los commits más representativos registrados en el repositorio de GitHub, los cuales permiten verificar los avances alcanzados durante el sprint.

**Tabla. Development Evidence for Sprint Review 3 - Backend**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/create-report` | `c738645` | feat(reports): implement report command and query services | Implementa los servicios de comandos y consultas para el módulo de reportes, permitiendo la creación y obtención estructurada de información agrícola. | 10/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/create-report` | `90bd080` | feat(reports): add reports controller | Agrega el controlador REST para la gestión de reportes, exponiendo los endpoints necesarios para la comunicación con la aplicación cliente. | 10/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/create-report` | `48b6eaa` | feat(i18n): add reports message resource files | Incorpora los archivos de recursos de mensajes para soportar la internacionalización en las respuestas y notificaciones del módulo de reportes. | 10/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/get-reports` | `a99a6dc` | feat(reports): add get all reports endpoint | Implementa el endpoint para consultar el listado completo de reportes registrados en el sistema, facilitando su visualización en la plataforma. | 11/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/plots-integration` | `0509f75` | feat(plots): expose parcel lookup facade | Expone la fachada de búsqueda de parcelas para permitir la consulta e integración de datos de terrenos entre distintos contextos delimitados. | 11/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/plots-integration` | `de7eb6c` | feat(plots): publish plot registration integration event | Implementa la publicación del evento de integración al registrar una parcela, asegurando la sincronización de datos en la arquitectura del backend. | 11/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/diagnoses` | `649441c` | feat(diagnoses): add simulated image analysis with scenario checks | Desarrolla el motor simulado de análisis de imágenes con validación de escenarios para generar diagnósticos fitosanitarios de los cultivos. | 12/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/diagnoses` | `4629b52` | feat(diagnoses): configure EF Core persistence mappings | Configura el mapeo de entidades y persistencia mediante Entity Framework Core para almacenar los diagnósticos en la base de datos. | 12/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/diagnoses` | `8089b78` | feat(diagnoses): expose generation and query endpoints | Expone los endpoints de generación y consulta de diagnósticos, permitiendo ejecutar análisis y revisar el historial desde el frontend. | 13/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/crops` | `94da121` | feat(crops): add Crop aggregate, with its crop status and created event. | Implementa el agregado principal de cultivos junto con sus estados y eventos de dominio para gestionar el ciclo de vida de cada siembra. | 13/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/crops` | `9b92666` | feat(crops): add crop command service. | Desarrolla el servicio de comandos para la gestión de cultivos, encapsulando las reglas de negocio para su registro y actualización. | 13/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/report-errors` | `113a9c2` | fix(reports): add missing exception handling to report command service | Incorpora el manejo de excepciones en el servicio de comandos de reportes, mejorando la estabilidad y control de errores de la API. | 14/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `feature/crops` | `f94be03` | feat(crops): wire crops services into program startup. | Registra e inyecta las dependencias de los servicios de cultivos en la configuración inicial de la aplicación para su correcta ejecución. | 14/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `release/v1.0.0` | `3dde811` | docs: add CHANGELOG.md | Incorpora el archivo CHANGELOG.md documentando los hitos, nuevas funcionalidades y cambios relevantes de la versión inicial del sistema. | 15/11/2026 |
| upc-pre-202620-1asi0730-8093-greentech/skycrop-backend | `main` | `26ebcd9` | Merge branch 'release/v1.0.0' into main | Integra la rama de lanzamiento `release/v1.0.0` hacia `main`, consolidando el código estable para el despliegue de la versión 1.0.0 del backend. | 15/11/2026 |

#### 5.2.3.5. Execution Evidence for Sprint Review. 

En el Sprint 3 se implementó el backend de SkyCrop y se integró con la aplicación web para que esta consulte y registre información de parcelas, cultivos, drones, diagnósticos y reportes mediante la API RESTful. Las capturas siguientes muestran la aplicación web consumiendo el backend; fueron tomadas con la versión integrada más reciente de la aplicación, que incluye la sesión autenticada incorporada en el Sprint 4. Los módulos mostrados corresponden a los Bounded Contexts implementados en este sprint.

La pantalla principal presenta las tarjetas resumen de parcelas y los accesos directos a los módulos de gestión:

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-vista-01-home-autenticado.png" alt="Evidencia de ejecución Sprint 3 - Vista Home de skycrop-webapp con datos del backend" width="900">
</div>

El módulo *Mis parcelas* consulta los registros persistidos en el backend (`/api/v1/plots`) y presenta el buscador, el filtro por estado, el botón *Añadir parcela* y el listado:

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-vista-02-parcelas-crud.png" alt="Evidencia de ejecución Sprint 3 - Listado de parcelas obtenido del backend" width="900">
</div>

#### 5.2.3.6. Services Documentation Evidence for Sprint Review. 

El servicio backend de SkyCrop implementa una API RESTful desarrollada en .NET bajo una arquitectura orientada al dominio (DDD) y organizada en Bounded Contexts. El servidor recibe y responde cuerpos en formato JSON, exponiendo los endpoints mediante el prefijo `/api/v1` (documentados mediante OpenAPI / Scalar) y persistiendo la información en una base de datos relacional MySQL mediante Entity Framework Core.

La siguiente tabla describe los recursos y operaciones implementadas en los controladores del backend durante el Sprint 3. Las rutas se expresan respecto a la URL base de la API y `{id}` (o su identificador específico) representa la clave primaria del recurso consultado o modificado.

| Recurso | Operaciones implementadas | Descripción y aplicación en el sistema |
| :--- | :--- | :--- |
| `/plots` | `GET`, `POST`, `GET /plots/{id}` | Listar y registrar parcelas agrícolas, además de consultar sus detalles específicos e integrar su información con otros contextos delimitados. |
| `/crops` | `GET`, `POST`, `GET /crops/{CropId}` | Consultar el listado de cultivos, registrar nuevas siembras vinculadas a parcelas y obtener el detalle individual mediante su identificador. |
| `/drones` | `GET`, `POST`, `GET /drones/{id}`, `PATCH /drones/{id}` | Registrar drones en la flota, listar las unidades disponibles, consultar sus especificaciones y actualizar parcialmente su información o estado. |
| `/flightroutes` | `GET`, `PATCH /flightroutes/{id}` | Consultar las rutas de vuelo configuradas y modificar parcialmente sus parámetros operativos. |
| `/flights` | `GET`, `POST`, `GET /flights/{id}`, `PATCH /flights/{id}` | Programar y listar vuelos de monitoreo, consultar su detalle individual y actualizar parcialmente su estado (por ejemplo, ejecución o cancelación). |
| `/aerialimages` | `GET`, `GET /aerialimages/{id}` | Listar y consultar los registros de imágenes aéreas capturadas durante los vuelos de monitoreo. |
| `/diagnoses` | `GET`, `POST`, `GET /diagnoses/{id}`, `GET /diagnoses/{id}/map` | Generar diagnósticos fitosanitarios mediante análisis simulado de imágenes, listar diagnósticos, consultar su detalle y obtener su representación georreferenciada (`/map`). |
| `/reports` | `GET`, `POST`, `GET /reports/{reportId}` | Emitir reportes consolidados de seguimiento agrícola, listar el historial generado y consultar el detalle de un reporte específico. |

Las consultas de colecciones devuelven arreglos JSON y las consultas por identificador retornan un objeto detallado con códigos de estado HTTP estandarizados (`200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found`). Las solicitudes de registro (`POST`) y modificación parcial (`PATCH`) reciben las cargas útiles mediante objetos DTO en formato JSON, aplicando validaciones de dominio y reglas de negocio antes de su persistencia.

**Trazabilidad con el código**

En el repositorio del backend, cada recurso corresponde a su respectivo Bounded Context (`Plots`, `Crops`, `Drones` / `Monitoring`, `Diagnoses` y `Reports`), estructurado en capas de *Interfaces (REST Controllers y Assemblers)*, *Application (Command y Query Services)*, *Domain (Aggregates, Value Objects, Events y Repositories)* e *Infrastructure (EF Core Persistence)*. Asimismo, el proyecto incorpora soporte de internacionalización (`i18n`) para mensajes de respuesta y manejo centralizado de excepciones.

El motor de diagnósticos ejecuta un análisis simulado con validación de escenarios y control de acceso por parcela, mientras que la integración entre contextos se gestiona mediante fachadas (*Facades*) y eventos de dominio e integración. La evidencia de despliegue y disponibilidad del servicio en la nube se presenta en la sección correspondiente de infraestructura.

La interfaz de Scalar permite probar de forma interactiva los recursos de los Bounded Contexts implementados. La captura siguiente corresponde a la documentación de la API (`GreenTech.SkyCrop.Platform | v1`), con los controladores expuestos:

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-scalar-openapi.png" alt="Interacción con Scalar OpenAPI - Sprint 3" width="900">
</div>

#### 5.2.3.7. Software Deployment Evidence for Sprint Review. 

Durante el Sprint 3 se preparó el lanzamiento de la primera versión del backend. La rama `release/v1.0.0` incorporó el archivo `CHANGELOG.md` (`3dde811`, 15/11/2026) y se integró a `main` (`26ebcd9`, 15/11/2026), consolidando el código estable de la versión `v1.0.0`. El despliegue del backend en la nube se documenta en la sección 5.2.4.7.

#### 5.2.3.8. Team Collaboration Insights during Sprint.

Durante el Sprint 3, se realizó el seguimiento de la colaboración y participación de los integrantes del equipo mediante las herramientas de análisis proporcionadas por GitHub. Estas permitieron visualizar las contribuciones individuales, la frecuencia de los commits y la evolución del repositorio a lo largo del sprint.

A través de la sección **Contributors**, se identificaron las aportaciones realizadas por cada integrante del equipo, permitiendo evaluar su participación en el desarrollo del proyecto.

<div align="center">
  <img src="resources/imgs/Sprint3-teamCollaborationInsight2.png" alt="Contributors Website - Sprint 3" style="max-width: 90%;">
</div>

Asimismo, mediante la sección **Insights**, se analizó la actividad general del repositorio, incluyendo la frecuencia de los commits y los cambios realizados durante el Sprint 3. Esta información permitió realizar un seguimiento del progreso del equipo y del trabajo colaborativo desarrollado.

<div align="center">
  <img src="resources/imgs/Sprint3-teamCollaborationInsight.png" alt="Insights Website - Sprint 3" style="max-width: 90%;">
</div>

En conclusión, las herramientas de GitHub facilitaron el monitoreo de las contribuciones y la evolución del proyecto durante el Sprint 3, proporcionando información relevante sobre la participación del equipo y el avance de las actividades de desarrollo.

<div style="page-break-after: always;"></div>

### 5.2.4. Sprint 4

#### 5.2.4.1. Sprint Planning 4.

El Sprint 4 se enfoca en consolidar la plataforma SkyCrop para la entrega TB2 (Release Review), incorporando el Bounded Context de **IAM** con autenticación JWT Bearer en el backend `.NET 10`, el Bounded Context de **Subscriptions** con pasarela de pagos **PayPal Sandbox REST API v2**, su integración en la aplicación web Vue (`skycrop-webapp`) mediante `@paypal/paypal-js`, la expansión completa de operaciones CRUD (`PUT`, `PATCH`, `DELETE`) y reglas de transición de estado en todos los contextos implementados de `skycrop-platform`, el soporte de diagnósticos simulados autónomos y la preparación del despliegue contenedorizado con documentación OpenAPI / Scalar.

| **Sprint #** | Sprint 4 |
| :--- | :--- |
| **Sprint Planning Background** | |
| **Date** | 2026-11-16 |
| **Time** | 14:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Jonseck Choque, Oliver |
| **Attendees (to planning meeting)** | Jonseck Choque, Oliver / Castillo Guevara, Mathias Alejandro |
| **Sprint 3 Review Summary** | Durante el Sprint 3 se publicó la versión inicial `v1.0.0` del backend (`skycrop-platform`) bajo arquitectura DDD/CQRS con Entity Framework Core y MySQL para los contextos `Plots`, `Crops`, `Drones`, `Diagnoses` y `Reports`, así como la versión `v2.0.0` de la aplicación web (`skycrop-webapp`) con vista `Home`, manejo de ruta `404`, `BaseApi` y vistas adicionales de perfil, suscripciones, notificaciones y colaboradores. Para el cuarto sprint se planificó incorporar el contexto `IAM` en el backend con tokens JWT, la gestión de suscripciones y pasarela de pagos, su integración con el frontend, la cobertura completa de operaciones de actualización y eliminación (`PUT`/`PATCH`/`DELETE`) en los controladores REST y la configuración contenedorizada para despliegue productivo. |
| **Sprint 3 Retrospective Summary** | La retrospectiva destacó la coherencia estructural lograda con DDD, CQRS, Conventional Commits y GitFlow. Como oportunidades de mejora se acordó incorporar el contexto `IAM` y el módulo transaccional de `Subscriptions` al inicio del sprint para consolidar la integración cliente-servidor, uniformizar los contratos de actualización y eliminación en todos los recursos REST, habilitar la documentación interactiva OpenAPI/Scalar para entornos desplegados y sincronizar los diagramas y evidencias del informe con el código implementado. |
| **Sprint Goal & User Stories** | |
| **Sprint 4 Goal** | **Nuestro enfoque está en** incorporar el registro e inicio de sesión de usuarios, la gestión y pago en línea de planes de suscripción, la actualización y eliminación completa de la información agrícola, los diagnósticos independientes y la publicación final de la plataforma SkyCrop.<br>**Creemos que esto entrega** una solución segura, integral y lista para su uso comercial que permite a agricultores e ingenieros agrónomos administrar sus campos, suscripciones y diagnósticos de principio a fin.<br>**Esto será confirmado cuando** los usuarios puedan crear su cuenta e iniciar sesión de forma segura, contratar o cancelar un plan de suscripción mediante pagos en línea, editar o eliminar sus registros de parcelas, cultivos, drones, vuelos, diagnósticos y reportes sin inconvenientes y acceder al producto publicado en línea. |
| **Sprint 4 Velocity** | 24 Story Points (referencia del Sprint 3) |
| **Sum of Story Points** | 40 Story Points |

La selección del Sprint 4 comprende diez historias del Product Backlog (Sección 3.3): `US-01` (2), `US-02` (2), `US-06` (3), `US-07` (5), `TS-07` (3), `TS-01` (5), `TS-02` (5), `TS-04` (5), `TS-05` (5) y `TS-03` (5), que totalizan **40 Story Points**. El valor de **24 Story Points** registrado como *Sprint 4 Velocity* corresponde a la referencia de capacidad proveniente del Sprint 3; el alcance seleccionado supera dicha referencia debido al cierre integral de operaciones CRUD, autenticación JWT y pasarela de pagos requeridas para la entrega final.

**Resumen de estimaciones del Sprint 4**

| Concepto | Valor | Interpretación |
| :--- | :--- | :--- |
| Capacidad de referencia | 24 Story Points | Referencia heredada de la planificación del Sprint 3. |
| Historias seleccionadas | 10 (`US-01`, `US-02`, `US-06`, `US-07`, `TS-01` a `TS-05`, `TS-07`) | Cobertura de autenticación JWT, usuarios, suscripciones/pagos PayPal y contratos CRUD completos del API. |
| Suma del alcance seleccionado | 40 Story Points | 2 + 2 + 3 + 5 + 3 + 5 + 5 + 5 + 5 + 5. |
| Tareas planificadas | 23 (`UT-01` a `UT-19` y `TG-01` a `TG-04`) | 19 tareas vinculadas a historias y 4 tareas transversales de despliegue, landing y documentación. |
| Esfuerzo estimado | 87 horas-persona | 75 horas-persona en historias y 12 en tareas generales; no equivale a tiempo cronometrado. |

#### 5.2.4.2. Aspect Leaders and Collaborators.

A continuación, se detalla la matriz de liderazgo y colaboración (LACX) para los aspectos clave abordados durante el Sprint 4.

| Team Member (Last Name, First Name) | GitHub Username | Frontend (Vue)<br>Leader (L) / Collaborator (C) | Backend (.NET RESTful API)<br>Leader (L) / Collaborator (C) | Integración & Pruebas<br>Leader (L) / Collaborator (C) | Project Documentation<br>Leader (L) / Collaborator (C) | Software Deployment<br>Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Jonseck Choque, Oliver | Olizzy-upc | C | L | L | L | L |
| Castillo Guevara, Mathias Alejandro | mathias9939 | L | L | L | C | C |

#### 5.2.4.3. Sprint Backlog 4.

El Sprint Backlog 4 descompone las User Stories y Technical Stories seleccionadas en tareas técnicas concretas que trazan directamente los cambios implementados en `skycrop-platform`, `skycrop-webapp`, `skycrop-website` y `skycrop-report`.

**Enlace al tablero general del Product Backlog en Trello:** [https://trello.com/b/L5lihF6B](https://trello.com/b/L5lihF6B)

<!-- Si el equipo creó un tablero específico para el Sprint 4 en Trello, reemplazar el enlace anterior y habilitar la captura siguiente:
<div align="center">
<img src="resources/imgs/chapter_5/sprint-4-backlog-trello.png" alt="Sprint 4 Backlog - Trello" width="700">
</div>
-->

A continuación, se presenta la tabla de control de estado del Sprint Backlog 4. La suma del esfuerzo estimado asciende a **87 horas-persona** (75 horas-persona en tareas `UT-01` a `UT-19` y 12 horas-persona en tareas generales `TG-01` a `TG-04`). El estado `Done` remite a los entregables verificables en los repositorios documentados en las secciones 5.2.4.4 a 5.2.4.7.

<div align="center">
<table border="1">
  <tr>
    <th>Sprint #</th>
    <th colspan="7">Sprint 4</th>
  </tr>

  <tr>
    <th colspan="2">User Story</th>
    <th colspan="6">Work Item / Task</th>
  </tr>

  <tr>
    <th>Story ID</th>
    <th>Story Title</th>
    <th>Task ID</th>
    <th>Task Title</th>
    <th>Task Description</th>
    <th>Estimation (hours)</th>
    <th>Assigned To</th>
    <th>Status</th>
  </tr>

  <tr>
    <td rowspan="2">US-01</td>
    <td rowspan="2">Registro de cuenta de usuario</td>
    <td>UT-01</td>
    <td>Implementar dominio y comando de registro IAM</td>
    <td>Crear agregado <code>User</code>, objeto de valor <code>EmailAddress</code>, evento <code>UserRegisteredEvent</code>, catálogo <code>IamErrors</code>, comando <code>SignUpCommand</code>, servicio de hashing BCrypt y lógica de registro en <code>UserCommandService</code>.</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-02</td>
    <td>Integrar registro de usuario con la API en la webapp</td>
    <td>Conectar <code>session.store.js</code> con <code>IamApi.signUp</code> hacia <code>POST /api/v1/authentication/sign-up</code>, guardando el token JWT y mapeando errores HTTP 400 y 409.</td>
    <td>3</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-02</td>
    <td rowspan="2">Inicio de sesión</td>
    <td>UT-03</td>
    <td>Implementar comando de inicio de sesión y emisión de JWT</td>
    <td>Implementar <code>SignInCommand</code>, servicio <code>TokenService</code> para firma y validación de JWT, y controlador <code>AuthenticationController</code> (<code>POST /sign-up</code> y <code>POST /sign-in</code>).</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-04</td>
    <td>Implementar sesión con token Bearer e i18n en la webapp</td>
    <td>Crear <code>token-storage.js</code>, adjuntar automáticamente el encabezado <code>Authorization: Bearer</code> en <code>BaseApi</code>, gestionar expiración de sesión (8 h) en <code>session.store.js</code> y añadir mensajes informativos EN/ES para la opción de recuperación de contraseña.</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">TS-07</td>
    <td rowspan="2">Servicio de autenticación</td>
    <td>UT-05</td>
    <td>Configurar esquema JWT Bearer y middleware de autorización</td>
    <td>Implementar <code>TokenSettings</code>, <code>JwtAuthenticationHandler</code> y registrar autenticación/autorización e inyección de dependencias de IAM en <code>Program.cs</code>.</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-06</td>
    <td>Documentar seguridad Bearer en OpenAPI y pruebas HTTP</td>
    <td>Registrar <code>BearerSecuritySchemeTransformer</code> en OpenAPI/Scalar y actualizar <code>README.md</code> y <code>GreenTech.SkyCrop.Platform.http</code> con ejemplos de <code>sign-up</code>, <code>sign-in</code> y <code>/users/me</code>.</td>
    <td>2</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">TS-01</td>
    <td rowspan="2">Manejo de datos de usuarios</td>
    <td>UT-07</td>
    <td>Implementar persistencia de usuarios y fachada ACL</td>
    <td>Configurar mapeo EF Core de la tabla <code>users</code>, generar migración, implementar <code>UserRepository</code>, <code>UserQueryService</code> y fachada <code>IamContextFacade</code>.</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-08</td>
    <td>Exponer endpoints protegidos de usuarios y compatibilidad de perfiles</td>
    <td>Implementar <code>UsersController</code> con <code>[Authorize]</code> (<code>GET /users</code>, <code>GET /users/{id}</code>, <code>GET /users/me</code>) y proteger consultas/actualizaciones de 2FA en <code>profiles-api.js</code> frente a respuestas 404/405.</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">TS-02</td>
    <td rowspan="2">Manejo de datos de parcelas</td>
    <td>UT-09</td>
    <td>Completar actualización y eliminación en Plots</td>
    <td>Agregar <code>UpdatePlotCommand</code>, <code>DeletePlotCommand</code>, <code>UpdatePlotResource</code> y exponer <code>PUT</code>/<code>PATCH /api/v1/plots/{id}</code> y <code>DELETE /api/v1/plots/{id}</code> en <code>PlotsController</code>.</td>
    <td>4</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-10</td>
    <td>Completar CRUD, filtro por parcela y progreso de cultivos</td>
    <td>Implementar <code>PUT /api/v1/crops/{cropId}</code>, <code>PATCH /api/v1/crops/{cropId}</code> (progreso monotónico <code>Active</code> → <code>In_Progress</code> → <code>Completed</code>), <code>DELETE /api/v1/crops/{cropId}</code>, filtro <code>?plotId=</code> en <code>GET /crops</code> y mensajes localizados.</td>
    <td>5</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">TS-04</td>
    <td rowspan="2">Manejo de datos de drones</td>
    <td>UT-11</td>
    <td>Completar reemplazo y eliminación en Drones y FlightRoutes</td>
    <td>Implementar <code>PUT</code>/<code>DELETE /api/v1/drones/{id}</code> y completar <code>GET /{id}</code>, <code>POST</code>, <code>PUT</code> y <code>DELETE</code> en <code>FlightRoutesController</code> (rutas <code>/flight-routes</code> y <code>/flightRoutes</code>).</td>
    <td>5</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-12</td>
    <td>Completar ciclo de vida y CRUD en Flights</td>
    <td>Reemplazar cancelación simple por <code>ChangeFlightStatusCommand</code> (<code>PATCH /api/v1/flights/{id}</code> con estados <code>IN_PROGRESS</code>, <code>COMPLETED</code>, <code>CANCELLED</code>), agregar reprogramación <code>PUT /api/v1/flights/{id}</code> y <code>DELETE /api/v1/flights/{id}</code>.</td>
    <td>5</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">TS-05</td>
    <td rowspan="2">Solicitud de procesamiento de imágenes</td>
    <td>UT-13</td>
    <td>Habilitar diagnósticos simulados autónomos y migración EF</td>
    <td>Permitir la generación de diagnósticos simulados sin referencias obligatorias a parcela/vuelo y migrar las columnas opcionales de <code>PlotId</code> y <code>FlightId</code> en la base de datos.</td>
    <td>5</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-14</td>
    <td>Completar actualización de observaciones y eliminación de diagnósticos</td>
    <td>Implementar <code>UpdateDiagnosisCommand</code> (<code>PUT</code>/<code>PATCH /api/v1/diagnoses/{id}</code> solo para diagnósticos <code>COMPLETED</code>) y <code>DeleteDiagnosisCommand</code> (<code>DELETE /api/v1/diagnoses/{id}</code> con validación de conflicto 409 si está en proceso).</td>
    <td>4</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>TS-03</td>
    <td>Manejo de reportes</td>
    <td>UT-15</td>
    <td>Completar edición de metadatos y eliminación de reportes</td>
    <td>Implementar <code>UpdateReportCommand</code> (<code>PUT</code>/<code>PATCH /api/v1/reports/{reportId}</code> para título/propietario preservando snapshot inmutable) y <code>DeleteReportCommand</code> (<code>DELETE /api/v1/reports/{reportId}</code>).</td>
    <td>4</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-06</td>
    <td rowspan="2">Adquisición de suscripciones</td>
    <td>UT-16</td>
    <td>Implementar dominio, persistencia y endpoints de planes y suscripciones</td>
    <td>Crear agregados <code>SubscriptionPlan</code> y <code>Subscription</code>, objetos de valor <code>SubscriptionStatus</code>, configuración EF Core y semilla USD (Básico, Profesional, Corporativo), repositorios, servicios CQRS y controladores <code>SubscriptionPlansController</code> y <code>SubscriptionsController</code> (<code>GET /subscription-plans</code>, <code>GET /subscriptions</code>, <code>POST /subscriptions/{id}/cancel</code>).</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-17</td>
    <td>Migrar tablas de suscripciones y pagos y configurar DI</td>
    <td>Registrar configuración de modelo y migración EF Core para <code>subscription_plans</code>, <code>subscriptions</code> y <code>payments</code>, y habilitar el contexto <code>Subscriptions</code> en <code>Program.cs</code> y <code>ServiceCollectionExtensions</code>.</td>
    <td>3</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="2">US-07</td>
    <td rowspan="2">Pagar la suscripción con tarjeta</td>
    <td>UT-18</td>
    <td>Implementar agregado Payment, cliente PayPal REST v2 y PaymentsController</td>
    <td>Crear agregado <code>Payment</code>, <code>PaymentStatus</code>, <code>PayPalSettings</code>, <code>PayPalTokenCache</code>, cliente <code>PayPalGateway</code> REST API v2, <code>PaymentCommandService</code>, <code>PaymentQueryService</code> y <code>PaymentsController</code> (<code>GET /payments</code>, <code>POST /payments/paypal/orders</code>, <code>/capture</code>, <code>/cancel</code>).</td>
    <td>4</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>UT-19</td>
    <td>Integrar PayPal Sandbox SDK y checkout en la webapp</td>
    <td>Instalar <code>@paypal/paypal-js</code>, configurar <code>VITE_PAYPAL_CLIENT_ID</code> y rutas en <code>.env</code>, implementar <code>paypal-gateway.js</code>, actualizar <code>subscriptions-api.js</code> y <code>subscriptions.store.js</code>, renderizar los botones PayPal Smart Payment Buttons en <code>subscriptions.vue</code> y añadir traducciones EN/ES.</td>
    <td>3</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td rowspan="4">General</td>
    <td rowspan="4">Despliegue, Landing Page y Documentación</td>
    <td>TG-01</td>
    <td>Contenedorizar backend y ajustar configuración de despliegue</td>
    <td>Añadir <code>Dockerfile</code> multi-stage para .NET 10, <code>docker-compose.prod.yml</code> y actualizar <code>Program.cs</code> con <code>UseForwardedHeaders</code>, migraciones automáticas y exposición de Scalar/OpenAPI.</td>
    <td>4</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>TG-02</td>
    <td>Configurar entorno de desarrollo local en la webapp y verificar producción</td>
    <td>Configurar <code>.env.development</code> apuntando a <code>http://localhost:5231/api/v1</code> y comprobar la disponibilidad HTTP 200 de la aplicación web en Vercel.</td>
    <td>2</td>
    <td>Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>TG-03</td>
    <td>Actualizar Landing Page y publicar en GitHub Pages</td>
    <td>Incorporar íconos de redes sociales y actualizar los enlaces embebidos de videos de producto en <code>skycrop-website</code>, integrando a <code>main</code>.</td>
    <td>2</td>
    <td>Jonseck Choque, Oliver</td>
    <td>Done</td>
  </tr>

  <tr>
    <td>TG-04</td>
    <td>Actualizar diagramas y documentación del Sprint 4</td>
    <td>Sincronizar diagramas de clases/BD (secciones 4.7 y 4.8) con el backend implementado y completar las secciones 5.2.4.1 a 5.2.4.8 del informe.</td>
    <td>4</td>
    <td>Jonseck Choque, Oliver / Castillo Guevara, Mathias Alejandro</td>
    <td>Done</td>
  </tr>
</table>
</div>

#### 5.2.4.4. Development Evidence for Sprint Review.

Durante el Sprint 4 (del **16 de noviembre al 1 de diciembre de 2026**), el equipo GreenTech consolidó los tres productos de software del ecosistema SkyCrop:

- **Web Services (`skycrop-platform`):** se integraron **131 commits directos y 8 merges** posteriores al lanzamiento `v1.0.0` sobre `develop`, abarcando cinco bloques principales: (1) generación de diagnósticos simulados autónomos con migración EF Core (`feature/diagnoses-standalone`), (2) empaquetado Docker y preparación productiva en `Program.cs` (`feature/deployment`, `hotfix/azure`), (3) implementación completa del Bounded Context **IAM** con hashing BCrypt, emisión/validación de tokens JWT Bearer, `AuthenticationController`, `UsersController` protegido y seguridad Bearer en OpenAPI/Scalar, (4) expansión integral de operaciones CRUD (`PUT`, `PATCH`, `DELETE`) y validaciones de estado en `Plots`, `Crops`, `Drones`, `FlightRoutes`, `Flights`, `Diagnoses` y `Reports` (PR #6), y (5) implementación completa del Bounded Context **Subscriptions** con planes en USD (`Básico`, `Profesional`, `Corporativo`), ciclo de vida de suscripciones, cliente **PayPal Sandbox REST API v2** (`PayPalGateway` + `PayPalTokenCache`) y controladores `SubscriptionPlansController`, `SubscriptionsController` y `PaymentsController`.
- **Web Application (`skycrop-webapp`):** se incorporaron **13 commits** posteriores al release `2.0.0` sobre `develop`: 8 commits para conectar el flujo de acceso de la aplicación Vue con el backend IAM (`IamApi`, `token-storage.js`, interceptor `Authorization: Bearer` en `BaseApi`, 2FA en `profiles-api.js`, i18n EN/ES y `.env.development`) y 5 commits para integrar la pasarela de pagos **PayPal Sandbox** (`@paypal/paypal-js`, `paypal-gateway.js`, actualización de `subscriptions-api.js` y `subscriptions.store.js`, renderizado de *PayPal Smart Payment Buttons* en `subscriptions.vue` y traducciones EN/ES).
- **Landing Page (`skycrop-website`):** se integraron **4 commits** posteriores a `release/3.0.0` (PR #5 y PR #6) añadiendo íconos de redes sociales y actualizando los enlaces de videos demostrativos embebidos en `index.html`, publicados automáticamente en GitHub Pages.

**Repositorios de evidencia:**
- **Web Services (Backend):** [https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform)
- **Web Application (Frontend):** [https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp)
- **Landing Page:** [https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website)

**Tabla. Development Evidence for Sprint Review - Sprint 4**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :--- | :---: | :--- | :--- | :---: |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `feature/diagnoses-standalone` | [`cdd5c94`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/cdd5c940349e2c87dee16cfbce91d065a8814655) | `feat(diagnoses): generate standalone simulations without external references` | Permite generar diagnósticos simulados independientes indicando únicamente el escenario (`HEALTHY`, `WATER_STRESS`, `PEST`), sin exigir referencias previas a parcela o vuelo. | `15/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `feature/diagnoses-standalone` | [`33071cd`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/33071cd8153735a38f47f028adb48706cd2124dd) | `feat(diagnoses): migrate optional plot and flight references` | Añade la migración de Entity Framework Core que vuelve opcionales las referencias `PlotId` y `FlightId` en la tabla de diagnósticos (integrada a `develop` el 18/11/2026 en `b45bd33`). | `15/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `feature/deployment` | [`d7c410f`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/d7c410ff1a8faf8e880caeb95d308ea563848172) | `fix: update program cs for deployment` | Actualiza `Program.cs` incorporando `UseForwardedHeaders`, migración automática al arrancar, expansión de variables de entorno en la cadena de conexión y exposición de `/openapi/v1.json` y `/scalar`. | `18/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `feature/deployment` | [`d4a8830`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/d4a883002e55f708ad0bd569bd32395bbd0a1bc4) | `feat: add dockerfile` | Agrega el `Dockerfile` multi-stage con `mcr.microsoft.com/dotnet/sdk:10.0` y `aspnet:10.0`, compilando en modo Release y exponiendo el puerto `8080`. | `18/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `feature/deployment` | [`e779648`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/e779648062fef549cb54a03f267b5dc7f0042945) | `feat: add docker compose production file` | Incorpora `docker-compose.prod.yml` definiendo el servicio `api` (`skycrop-platform-wa:1.0.0`) y la inyección de variables de entorno de MySQL y JWT (integrado en `61b28cd` el 19/11/2026). | `18/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`1edd19d`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/1edd19df76d6676dc16f918f47dd5f745a5ecc90) | `feat(iam): add User aggregate root with validation and domain event` | Implementa el agregado raíz `User` del Bounded Context IAM con validaciones de nombre/correo/hash y emisión del evento de dominio `UserRegisteredEvent`. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`fd178e0`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/fd178e06fa98adbb1a52a70d180354920b5a4edd) | `feat(iam): implement BCrypt password hashing service` | Implementa el servicio de cifrado y verificación de contraseñas con BCrypt para evitar el almacenamiento en texto plano. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`1fe1fa7`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/1fe1fa795940a4dad6a653f79d5b8d081608f000) | `feat(iam): implement JWT TokenService for signing and validating tokens` | Implementa la generación y validación de tokens JWT firmados simétricamente con clave configurable mediante `TokenSettings`. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`41ab0b2`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/41ab0b2df98e9d595900e65de49c42a549f2fe94) | `feat(iam): add JwtAuthenticationHandler bearer authentication scheme` | Agrega el manejador de autenticación Bearer JWT para validar encabezados `Authorization` y construir el `ClaimsPrincipal` del usuario autenticado. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`a09d463`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/a09d463af2cf28864493d6c993797ee09db6fee1) | `feat(iam): add AuthenticationController with sign-up and sign-in endpoints` | Expone los endpoints públicos `POST /api/v1/authentication/sign-up` y `POST /api/v1/authentication/sign-in` devolviendo `AuthenticatedUserResource` con token JWT. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`7bf9a5d`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/7bf9a5dbe7bea49729e7e1f279ef361f789615fb) | `feat(iam): add UsersController with authorized user query endpoints` | Expone `GET /api/v1/users`, `GET /api/v1/users/{id}` y `GET /api/v1/users/me` protegidos mediante `[Authorize]` y respuestas ProblemDetails ante `401`/`404`. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`86454ef`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/86454ef4006030dac2af6d66b8dd426b4cd9460e) | `feat(iam): wire IAM DI registration, DbContext mapping and EF migration` | Registra los servicios de IAM en el contenedor de dependencias, añade la entidad `User` a `AppDbContext` y crea la migración de base de datos para la tabla `users`. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`ffb05da`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/ffb05daf52fcb0f0fb5c00fc573c1571aa5a4b12) | `feat(iam): enable IAM context and auth middleware in Program and dev settings` | Activa `AddIamContext`, `BearerSecuritySchemeTransformer`, `UseAuthentication()` y `UseAuthorization()` en `Program.cs` junto con configuración de desarrollo. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`a16be89`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/a16be89d11b68727acaca1e6668b80a46dc51b8a) | `docs(iam): document IAM endpoints in README and HTTP test file` | Documenta los endpoints de autenticación y usuarios en `README.md` y agrega solicitudes de prueba listas para ejecutar en `GreenTech.SkyCrop.Platform.http`. | `27/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `hotfix` | [`9bf879a`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/9bf879a66afa82d1a7deeecb758a152e2016b9d0) | `feat(plots): updated plot command from resource and plots controller.` | Incorpora las operaciones `PUT`/`PATCH /api/v1/plots/{id}` y `DELETE /api/v1/plots/{id}` con manejo estructurado de errores de dominio. | `29/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `hotfix` | [`cc41ca8`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/cc41ca825e91314d4196f3acd5144844159f96b2) | `feat(crops): updated crop resources, assemblers and controller.` | Completa `PUT`, `PATCH` (avance de etapa y estado `Active` → `In_Progress` → `Completed`), `DELETE` y filtro `?plotId=` en `CropsController`. | `29/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `hotfix` | [`0de943a`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/0de943a0d6feaaf61fd3a8209880857e822180db) | `feat(diagnosis): update controller.` | Agrega `PUT`/`PATCH /api/v1/diagnoses/{id}` (edición de observaciones en diagnósticos `COMPLETED`) y `DELETE /api/v1/diagnoses/{id}` con validación de estado en curso (`409 Conflict`). | `29/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `hotfix` | [`e099e27`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/e099e276cd59fb5e414f29ec59f7c319e4359e70) | `feat(reports): update reports controller.` | Incorpora `PUT`/`PATCH /api/v1/reports/{reportId}` para modificar título/propietario sin alterar el snapshot consolidado y `DELETE /api/v1/reports/{reportId}`. | `29/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `hotfix` | [`f8a912b`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/f8a912b870a9b68c19ba1fbeb09fbb3bd9699efa) | `feat(drones): update drones, flight routes and flights controller.` | Completa `PUT` y `DELETE` en drones, rutas de vuelo y vuelos, además de transiciones de estado `PATCH` (`IN_PROGRESS`, `COMPLETED`, `CANCELLED`) en `FlightsController`. | `29/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`13b2a79`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/13b2a79783c7266140860d469b815bbe3967d0ad) | `Merge pull request #6 from .../hotfix` | Consolida en `develop` la expansión completa de operaciones CRUD en los cinco contextos de negocio (79 archivos modificados, +1 413 / -129 líneas). | `29/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`315d2e2`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/315d2e2fb10f9947c10e988927004308a7c7abee) | `feat(crops): add crop plot_id migration` | Agrega la migración EF Core para la clave foránea opcional `plot_id` en la tabla de cultivos (`crops`). | `30/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`d52c7d1`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/d52c7d16b690e200df39dc14443dc6138b89a701) | `fix(program): enable OpenAPI in production` | Habilita la generación de OpenAPI/Scalar y configuración Docker Compose (`b70d41d`, integrados vía PR #7 y PR #11) en entornos productivos. | `30/11/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`d25d063`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/d25d0639fecd2e49d9fb97c95e21bb3f4b7b9d14) | `feat(subscriptions): add Subscription aggregate root` | Implementa los agregados raíz `SubscriptionPlan`, `Subscription` (`d25d063`) y `Payment` (`427b38c`) junto con sus objetos de valor y eventos de ciclo de vida. | `01/12/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`40f8f62`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/40f8f62d108176c5649ecdb67f5778d3e832d755) | `feat(subscriptions): implement PayPalGateway REST API v2 client` | Implementa el cliente HTTP hacia PayPal Sandbox REST API v2 con caché singleton de tokens OAuth (`f2a4b71`) y servicios `SubscriptionCommandService` (`ef4f5e1`) y `PaymentCommandService` (`0cb6d49`). | `01/12/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`ed2d630`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/ed2d630a3393f141dda042fc52fae51ae6a05d8a) | `feat(subscriptions): add EF Core entity configuration and USD plan seed` | Configura las tablas `subscription_plans`, `subscriptions` y `payments` en MySQL con datos semilla USD (`Básico`, `Profesional`, `Corporativo`) y su migración EF Core (`cbe3dbe`). | `01/12/2026` |
| [skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform) | `develop` | [`64a6c47`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/64a6c477ee2c7a1149c411651ec3115ddbe17327) | `feat(subscriptions): add PaymentsController` | Expone `SubscriptionPlansController` (`72a0e8b`), `SubscriptionsController` (`efa5bf7`) y `PaymentsController` (`64a6c47`) y registra el contexto en `Program.cs` (`62a0223`). | `01/12/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`a68c8f9`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/a68c8f9d6d4553d41c25612c98a0ed79ed859bca) | `feat(iam): add session token storage helpers` | Crea `token-storage.js` para leer, escribir y depurar de forma segura la sesión y el token JWT en el almacenamiento del navegador. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`a4ea61c`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/a4ea61c995561851125ca97754b0240bb77a3580) | `feat(iam): add IAM API client for authentication and users` | Implementa `IamApi` (`src/iam/infrastructure/iam-api.js`) consumiendo `/authentication/sign-up`, `/authentication/sign-in`, `/users/me` y `/users/{id}`. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`893a12a`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/893a12a53dbe74fc01feee7f0aa8dcb6687763e2) | `feat(shared): attach bearer token in BaseApi requests` | Añade un interceptor de solicitudes en Axios dentro de `BaseApi` que adjunta automáticamente `Authorization: Bearer <token>` cuando existe sesión activa. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`3c7f67a`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/3c7f67a6f3b50de055ec61331d23c5748f6873fc) | `feat(iam): integrate IAM API and token-based session in store` | Conecta `useSessionStore` con `IamApi`, incorpora expiración automática de sesión (8 h), validación de correo/contraseña y manejo de respuestas `400`/`401`/`409`. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`b62b580`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/b62b580688b884639fb798e94a1069d48d67da91) | `fix(profiles): handle two-factor endpoints safely against backend API` | Maneja de forma segura las respuestas `404`/`405` en `profiles-api.js` cuando se consulta o actualiza el indicador 2FA frente al backend `.NET`. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`6eed571`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/6eed5712cf6621b9e1e210eef7d1b5274de1c9cd) | `feat(i18n): add Spanish message for unavailable password recovery` | Incorpora el mensaje informativo localizado en español (complementando `34fb2a1` en inglés) para orientar al usuario desde la opción de recuperación de contraseña en la interfaz. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`e0e8bcc`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/e0e8bcc442d68c0d1050180ee03685c124aa25ff) | `chore(env): configure local backend API URL for development` | Configura `.env.development` con `VITE_SKYCROP_API_URL=http://localhost:5231/api/v1` para pruebas integradas entre la webapp Vue y `skycrop-platform`. | `27/11/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`7b4675b`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/7b4675bc38164dd47f3407a1e3e0893b1c42b2fb) | `chore(deps): add @paypal/paypal-js SDK dependency` | Instala el SDK oficial `@paypal/paypal-js` y configura `VITE_PAYPAL_CLIENT_ID` y rutas de suscripciones/pagos en `.env` (`b11fc54`). | `01/12/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`f4fdb94`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/f4fdb94fc309ccc962eea1755bcdf02031de35fb) | `feat(subscriptions): integrate PayPal Sandbox gateway, API client, and store` | Crea `paypal-gateway.js` y conecta `SubscriptionsApi` (heredando de `BaseApi`) y `useSubscriptionsStore` con órdenes PayPal (`create`, `capture`, `cancel`) y cancelación de suscripciones. | `01/12/2026` |
| [skycrop-webapp](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp) | `develop` | [`486eca0`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-webapp/commit/486eca0fbe28dee1ba347fb18ef5c49a9d7f76d4) | `feat(ui): render PayPal Smart Payment Buttons in subscription checkout` | Renderiza los *PayPal Smart Payment Buttons* en `subscriptions.vue` con confirmación de plan e importe, y añade traducciones EN/ES para el flujo de checkout (`6ee01c9`). | `01/12/2026` |
| [skycrop-website](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website) | `hotfix` | [`21b4954`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website/commit/21b49541358a7276c37522887eb03496283c1c91) | `feat: add social media logos` | Incorpora íconos oficiales de redes sociales en la landing page institucional de SkyCrop. | `28/11/2026` |
| [skycrop-website](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website) | `hotfix` | [`84dc7e7`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website/commit/84dc7e79c46c95e86e1cd7ae2396fb46f047e42e) | `feat: add new video links.` | Actualiza los enlaces de YouTube embebidos en `index.html` con las versiones vigentes de los videos demostrativos del producto. | `30/11/2026` |
| [skycrop-website](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website) | `main` | [`c0b96dd`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-website/commit/c0b96dda26bf2dbc5c3b393cd9c77fbbc0e47a43) | `Merge pull request #6 from .../develop` | Integra en `main` los ajustes finales de la landing page y dispara su publicación en GitHub Pages. | `30/11/2026` |

#### 5.2.4.5. Execution Evidence for Sprint Review.

En el Sprint 4 se verificaron los flujos funcionales integrados entre la aplicación web Vue (`skycrop-webapp`), el servicio RESTful `.NET 10` (`skycrop-platform`) y la Landing Page (`skycrop-website`). La navegación de la aplicación web está controlada por `router.js` y `sessionRedirect` (`navigation-policy.js`), restringiendo el acceso al espacio de trabajo (`/home`, `/plots`, `/plots/:id/crops`, `/drones`, `/diagnoses`, `/reports`, `/profiles`, `/settings`, `/notifications`, `/subscriptions`) hasta contar con una sesión JWT válida emitida por el backend IAM.

**Flujo de registro e inicio de sesión con IAM JWT (`/register` y `/login`)**

La vista `access.vue` consume `useSessionStore` (`session.store.js`) y `IamApi` (`iam-api.js`) para invocar `POST /api/v1/authentication/sign-up` y `POST /api/v1/authentication/sign-in`. Al autenticarse correctamente, el token JWT recibido se almacena mediante `token-storage.js` con una vigencia de sesión de 8 horas y el interceptor de `BaseApi` (`base-api.js`) adjunta automáticamente `Authorization: Bearer <token>` en las peticiones posteriores. Ante credenciales incorrectas (`401`), correo duplicado (`409`) o solicitudes desde la opción de recuperación de contraseña, la interfaz muestra mensajes internacionalizados en inglés y español (`account.invalidCredentials`, `account.duplicateEmail`, `account.recoveryUnavailable`).

<div align="center">
<!-- Insertar captura de ejecución del flujo de acceso / login integrado con JWT -->
<!-- <img src="resources/imgs/chapter_5/sprint4-vista-01-iam-access.png" alt="Evidencia de ejecución - Flujo de acceso e inicio de sesión JWT" width="900"> -->
</div>

**Panel principal y operación CRUD de parcelas, cultivos, drones, diagnósticos y reportes**

Una vez iniciada la sesión, el usuario accede a `/home` (con carriles rápidos de parcelas y diagnósticos) y a los módulos de gestión agrícola (`/plots`, `/plots/:id/crops`, `/drones`, `/diagnoses`, `/reports`) respaldados por operaciones completas `GET`, `POST`, `PUT`, `PATCH` y `DELETE` en `skycrop-platform`. En particular:
- **Cultivos (`Crops`):** admite filtrado por parcela (`GET /api/v1/crops?plotId={id}`), edición completa (`PUT`) y avance monotónico de estado (`PATCH` de `Active` a `In_Progress` y `Completed`).
- **Drones y vuelos (`Drones`, `FlightRoutes`, `Flights`):** soporta edición/reemplazo de drones y rutas, reprogramación de vuelos en estado `PLANNED` (`PUT`) y transición explícita del ciclo de vida del vuelo (`PATCH` hacia `IN_PROGRESS`, `COMPLETED` o `CANCELLED`).
- **Diagnósticos (`Diagnoses`):** permite generar simulaciones autónomas (`HEALTHY`, `WATER_STRESS`, `PEST`) sin requerir referencias externas, actualizar observaciones de diagnósticos `COMPLETED` (`PUT`/`PATCH`) y consultar el mapa georreferenciado (`GET /api/v1/diagnoses/{id}/map`).
- **Reportes (`Reports`):** permite actualizar metadatos editables (`title`, `owner`) preservando inmutable la fotografía consolidada de métricas, evolución NDVI y desempeño por parcela.

En la siguiente captura se evidencia la pantalla principal (`/home`) de `skycrop-webapp` tras autenticar la sesión del usuario `mathias` mediante token JWT contra `skycrop-platform`, mostrando el selector de idioma `EN`/`ES` en la cabecera, las tarjetas resumen en *Revisa tus parcelas* (`Sector Las Palmas`, `Parcela 2`, `Parcela`) y los accesos directos en *Acciones Rápidas*:

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-vista-01-home-autenticado.png" alt="Evidencia de ejecución Sprint 4 - Vista Home con sesión autenticada en skycrop-webapp" width="900">
</div>

Asimismo, al navegar hacia el módulo *Mis parcelas* (`/plots`), la aplicación web consulta en tiempo real los registros persistidos en el backend (`/api/v1/plots`), presentando el buscador por nombre o ubicación, el filtro por estado, el botón *Añadir parcela* y el listado completo (`Total: 7`), incluyendo *Sector Las Palmas*, *Parcela 2*, *Parcela* y *Parcela Agrícola Los Olivos*:

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-vista-02-parcelas-crud.png" alt="Evidencia de ejecución Sprint 4 - Listado integrado de parcelas agrícolas registradas en skycrop-webapp" width="900">
</div>

**Pasarela de pagos con PayPal Sandbox y gestión de suscripciones (`/subscriptions`)**

Desde el módulo *Suscripciones* (`/subscriptions`), el usuario autenticado consulta los planes vigentes en dólares estadounidenses (`Básico`, `Profesional`, `Corporativo`) provistos por `GET /api/v1/subscription-plans`, verifica su suscripción activa e historial de pagos y accede a la vista **Adquirir una suscripción**. Mediante `paypal-gateway.js` (`@paypal/paypal-js`) y `SubscriptionsApi`, la aplicación web renderiza los *PayPal Smart Payment Buttons* (*PayPal* y *Tarjeta de débito o crédito*) previa confirmación del plan e importe mensual; al aprobar la orden se invoca `POST /api/v1/payments/paypal/orders` y `POST /api/v1/payments/paypal/orders/{orderId}/capture`, mientras que si el usuario abandona la ventana de pago se ejecuta `POST /api/v1/payments/paypal/orders/{orderId}/cancel` mostrando el mensaje localizado de cancelación (*«El pago con PayPal fue cancelado antes de completarse»*), tal como se evidencia en la siguiente captura:

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-vista-03-pasarela-paypal.png" alt="Evidencia de ejecución Sprint 4 - Pasarela de pagos PayPal Sandbox en skycrop-webapp" width="900">
</div>

**Actualización de Landing Page (`skycrop-website`)**

La Landing Page publicada en GitHub Pages incorpora los nuevos íconos de redes sociales (`21b4954`) y los videos embebidos actualizados (`84dc7e7`), manteniendo la redirección directa hacia la aplicación web desplegada en Vercel (`https://skycrop-website.vercel.app/home`).

<div align="center">
<!-- Insertar captura de la Landing Page actualizada en GitHub Pages -->
<img src="resources/imgs/chapter_5/sprint4-vista-03-landing-page.png" alt="Evidencia de ejecución - Landing Page actualizada en Sprint 4" width="900">
</div>

**Video de navegación del producto (Product Navigation - Sprint 4)**

- **Nomenclatura esperada:** `upc-pre-202620-1asi0730-8093-greentech-productnavigation-sprint-4.mp4`
- **Duración (timing):** 00:00:36
- **Enlace en Microsoft Stream:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQB0ukzymNPxTYyfJXaoqAB7AYzY1HfPFaAa0jA4AXVlORY?e=45WwtC](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQB0ukzymNPxTYyfJXaoqAB7AYzY1HfPFaAa0jA4AXVlORY?e=45WwtC)

<div align="center">
<!-- <img src="resources/imgs/chapter_5/sprint4-product-navigation-video.png" alt="Captura del video de navegación del producto - Sprint 4" width="700"> -->
</div>

#### 5.2.4.6. Services Documentation Evidence for Sprint Review.

El servicio backend **SkyCrop Platform** (`.NET 10`, ASP.NET Core Web API, Entity Framework Core + MySQL, Cortex.Mediator) genera automáticamente la especificación **OpenAPI** en `/openapi/v1.json` y expone la interfaz interactiva **Scalar** en `/scalar` (la ruta raíz `/` redirige a `/scalar`). Durante el Sprint 4 se incorporó `BearerSecuritySchemeTransformer` (`ffb05da`) para probar directamente endpoints protegidos con tokens JWT Bearer desde la interfaz interactiva, se habilitó la publicación de OpenAPI/Scalar independientemente del entorno (`d7c410f`, `d52c7d1`) y se documentaron todos los recursos CRUD y transaccionales en sus trece controladores REST bajo el prefijo `/api/v1` (incluyendo los siete Bounded Contexts implementados: `IAM`, `Plots`, `Crops`, `Drones`/`Monitoring`, `Diagnoses`, `Reports` y `Subscriptions`).

- **Repositorio de Web Services:** [https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform)
- **Rutas de documentación OpenAPI / Scalar:**
  - Interfaz interactiva (Scalar): `https://localhost:7172/scalar` (local HTTPS) / `http://localhost:8080/scalar` (contenedor Docker) / `{BASE_URL}/scalar`
  - Esquema OpenAPI JSON: `{BASE_URL}/openapi/v1.json`
- **Archivo de colección HTTP de pruebas:** [`GreenTech.SkyCrop.Platform.http`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/blob/develop/GreenTech.SkyCrop.Platform/GreenTech.SkyCrop.Platform.http)
- **Commits relacionados con documentación y contratos REST:** [`d7c410f`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/d7c410ff1a8faf8e880caeb95d308ea563848172) (`feature/deployment`), [`ffb05da`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/ffb05daf52fcb0f0fb5c00fc573c1571aa5a4b12) (`develop`), [`a16be89`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/a16be89d11b68727acaca1e6668b80a46dc51b8a) (`develop`), [`13b2a79`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/13b2a79783c7266140860d469b815bbe3967d0ad) (`develop`), [`d52c7d1`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/d52c7d16b690e200df39dc14443dc6138b89a701) (`develop`) y [`64a6c47`](https://github.com/upc-pre-202620-1asi0730-8093-greentech/skycrop-platform/commit/64a6c477ee2c7a1149c411651ec3115ddbe17327) (`develop`).

**Catálogo consolidado de endpoints RESTful implementados (Sprint 4)**

| Endpoint | Método HTTP | Sintaxis de llamada | Parámetros | Ejemplo y explicación del Response | Referencia OpenAPI / Scalar |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `/api/v1/authentication/sign-up` | `POST` | `POST /api/v1/authentication/sign-up` | Body JSON (`SignUpResource`): `name`, `email`, `password` (mín. 8 caracteres). Público (`AllowAnonymous`). | `201 Created`: `{"id":1,"name":"Ana Perez","email":"ana.perez@greentech.pe","token":"eyJ..."}`. Devuelve el usuario registrado y su JWT Bearer (`400` inválido, `409` correo duplicado). | `{BASE_URL}/scalar#tag/authentication` |
| `/api/v1/authentication/sign-in` | `POST` | `POST /api/v1/authentication/sign-in` | Body JSON (`SignInResource`): `email`, `password`. Público (`AllowAnonymous`). | `200 OK`: `{"id":1,"name":"Ana Perez","email":"ana.perez@greentech.pe","token":"eyJ..."}`. Autentica credenciales contra BCrypt y emite JWT (`401` credenciales inválidas). | `{BASE_URL}/scalar#tag/authentication` |
| `/api/v1/users` | `GET` | `GET /api/v1/users?email={email}` | Header `Authorization: Bearer <token>`. Query opcional: `email`. | `200 OK`: `[{"id":1,"name":"Ana Perez","email":"ana.perez@greentech.pe"}]`. Lista usuarios sin exponer `passwordHash` (`401` sin token válido). | `{BASE_URL}/scalar#tag/users` |
| `/api/v1/users/{id}` / `/me` | `GET` | `GET /api/v1/users/{id}` <br> `GET /api/v1/users/me` | Header `Authorization: Bearer <token>`. Path `id` entero ≥ 1 (para `/{id}`). | `200 OK`: `{"id":1,"name":"Ana Perez","email":"ana.perez@greentech.pe"}`. Consulta un usuario por ID o el perfil asociado al token actual (`404` si no existe). | `{BASE_URL}/scalar#tag/users` |
| `/api/v1/plots` | `GET`, `POST` | `GET /api/v1/plots` <br> `POST /api/v1/plots` | `POST` body (`RegisterPlotResource`): `name`, `personInCharge`, `cropType`, `soilType`, `sowingDate`, `areaHectares`, `location`, `latitude`, `longitude`, `imageUrl`. | `200 OK` (lista de `AgriculturalPlotResource`) / `201 Created` (parcela creada con `id`, `status`, `createdAt`). | `{BASE_URL}/scalar#tag/plots` |
| `/api/v1/plots/{id}` | `GET`, `PUT`, `PATCH`, `DELETE` | `GET` / `PUT` / `PATCH` / `DELETE /api/v1/plots/{id}` | Path `id` ≥ 1. Body `PUT`/`PATCH` (`UpdatePlotResource`): campos opcionales de la parcela y `status`. | `200 OK` (`AgriculturalPlotResource` consultado o actualizado) / `204 No Content` al eliminar (`400` error de validación, `404` no encontrada). | `{BASE_URL}/scalar#tag/plots` |
| `/api/v1/crops` | `GET`, `POST` | `GET /api/v1/crops?plotId={id}` <br> `POST /api/v1/crops` | Query opcional `plotId` > 0; Header opcional `Accept-Language`. Body `POST` (`CreateCropResource`): `name`, `variety`, `plantingDate`, `plantedAreaHectares`, `sowingMethod`, `irrigationType`, `soilType`, `notes`, `imageUrl`, `growthStage`, `idealHumidityMin`, `idealHumidityMax`, `plotId?`. | `200 OK` (arreglo de `CropResource`) / `201 Created` (cultivo registrado con estado inicial `Active`). | `{BASE_URL}/scalar#tag/crops` |
| `/api/v1/crops/{cropId}` | `GET`, `PUT`, `PATCH`, `DELETE` | `GET` / `PUT` / `PATCH` / `DELETE /api/v1/crops/{cropId}` | Path `cropId` (int). `PUT` (`UpdateCropResource`) edita atributos o reasigna `plotId`; `PATCH` (`ChangeCropProgressResource`) actualiza `growthStage` y/o `status` (`Active` → `In_Progress` → `Completed`). | `200 OK` (`CropResource` actualizado) / `204 No Content` en `DELETE` (`409 Conflict` si se intenta retroceder estado). | `{BASE_URL}/scalar#tag/crops` |
| `/api/v1/drones` y `/api/v1/drones/{id}` | `GET`, `POST`, `PATCH`, `PUT`, `DELETE` | `GET` / `POST /api/v1/drones` <br> `GET` / `PATCH` / `PUT` / `DELETE /api/v1/drones/{id}` | `POST` (`CreateDroneResource`), `PATCH` (`UpdateDroneResource`), `PUT` (`ReplaceDroneResource`): `name`, `model`, `serialNumber`, `camera`, `autonomyMinutes`, `battery`, `imageUrl?`, `status?`. | `200 OK` / `201 Created` (`DroneResource`) / `204 No Content` en `DELETE` (`409 Conflict` por número de serie duplicado o restricción de estado). | `{BASE_URL}/scalar#tag/drones` |
| `/api/v1/flight-routes` *(alias `/flightRoutes`)* | `GET`, `POST`, `PATCH`, `PUT`, `DELETE` | `GET` / `POST /api/v1/flight-routes` <br> `GET` / `PATCH` / `PUT` / `DELETE /api/v1/flight-routes/{id}` | Body (`Create`/`Update`/`ReplaceFlightRouteResource`): `name`, `plotId`, `altitudeMeters`, `speedMetersPerSecond`, `waypoints` (mín. 2 puntos `latitude`/`longitude`). | `200 OK` / `201 Created` (`FlightRouteResource`) / `204 No Content` en `DELETE`. | `{BASE_URL}/scalar#tag/flightroutes` |
| `/api/v1/flights` y `/api/v1/flights/{id}` | `GET`, `POST`, `PATCH`, `PUT`, `DELETE` | `GET` / `POST /api/v1/flights` <br> `GET` / `PATCH` / `PUT` / `DELETE /api/v1/flights/{id}` | `POST` (`PlanFlightResource`): `droneId`, `flightRouteId`, `plotId`; `PATCH` (`ChangeFlightStatusResource`): `status` (`IN_PROGRESS`, `COMPLETED`, `CANCELLED`); `PUT` (`ReplaceFlightResource`) reprograma un vuelo `PLANNED`. | `200 OK` / `201 Created` (`FlightResource` con `status`, `createdAt`, `startedAt`, `durationMinutes`) / `204 No Content` en `DELETE`. | `{BASE_URL}/scalar#tag/flights` |
| `/api/v1/aerial-images` *(alias `/aerialImages`)* | `GET` | `GET /api/v1/aerial-images` <br> `GET /api/v1/aerial-images/{id}` | Path `id` ≥ 1 (para consulta individual). | `200 OK` (`AerialImageResource` o lista de imágenes asociadas a vuelos) / `404 Not Found`. | `{BASE_URL}/scalar#tag/aerialimages` |
| `/api/v1/diagnoses` y `/{id}` / `/{id}/map` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | `GET /api/v1/diagnoses?plotId={id}` <br> `GET /api/v1/diagnoses/{id}/map` <br> `POST` / `PUT` / `PATCH` / `DELETE` | `POST` (`GenerateDiagnosisResource`): `scenario` (`HEALTHY`, `WATER_STRESS`, `PEST`) y opcionalmente el trío `plotId`, `flightId`, `imageIds`. `PUT`/`PATCH` (`UpdateDiagnosisResource`): `observations`. | `201 Created` (`DiagnosisResource` con `status`, `averageNdvi`, `anomalies`); `GET /{id}/map` devuelve `DiagnosisMapResource` (`AVAILABLE`, `PARTIAL` o `UNAVAILABLE`); `204 No Content` en `DELETE` (`409` si está en proceso). | `{BASE_URL}/scalar#tag/diagnoses` |
| `/api/v1/reports` y `/{reportId}` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | `GET` / `POST /api/v1/reports` <br> `GET` / `PUT` / `PATCH` / `DELETE /api/v1/reports/{reportId}` | Header opcional `Accept-Language`. `POST` (`CreateReportResource`): metadatos, métricas, `ndviEvolution`, `performance`; `PUT`/`PATCH` (`UpdateReportResource`): `title`, `owner`. | `200 OK` / `201 Created` (`ReportResource` con `metrics`, `ndviEvolution` y `performance`) / `204 No Content` en `DELETE`. | `{BASE_URL}/scalar#tag/reports` |
| `/api/v1/subscription-plans` | `GET` | `GET /api/v1/subscription-plans` | Público (`AllowAnonymous`). Sin parámetros obligatorios. | `200 OK`: arreglo de `SubscriptionPlanResource` (`id`, `name`, `price`, `currency: "USD"`, `features`) para `Básico` ($19.00), `Profesional` ($49.00) y `Corporativo` ($99.00). | `{BASE_URL}/scalar#tag/subscription-plans` |
| `/api/v1/subscriptions` y `/{id}/cancel` | `GET`, `POST` | `GET /api/v1/subscriptions` <br> `POST /api/v1/subscriptions/{id}/cancel` | Header `Authorization: Bearer <token>`. Path `id` ≥ 1 en `/cancel`. | `200 OK`: lista de `SubscriptionResource` del usuario autenticado o la suscripción cancelada (`404` no encontrada, `409` si no está activa). | `{BASE_URL}/scalar#tag/subscriptions` |
| `/api/v1/payments` y `/paypal/orders/*` | `GET`, `POST` | `GET /api/v1/payments` <br> `POST /api/v1/payments/paypal/orders` <br> `POST /api/v1/payments/paypal/orders/{orderId}/capture` <br> `POST /api/v1/payments/paypal/orders/{orderId}/cancel` | Header `Authorization: Bearer <token>`. Body `POST /orders` (`CreatePayPalOrderResource`): `planId`. Path `orderId` (PayPal Order ID) en `/capture` y `/cancel`. | `200 OK`: `PaymentResource[]` en `GET`; `PayPalOrderCreatedResource` (`orderId`, `subscriptionId`, `paymentId`, `amount`, `currency`, `status`) en creación; `PayPalOrderOutcomeResource` (`payment`, `subscription` activa por 1 mes o cancelada) en `/capture` y `/cancel` (`400`/`404`/`409`/`422`/`502`). | `{BASE_URL}/scalar#tag/payments` |

Todos los endpoints utilizan el formato estándar **RFC 7807 ProblemDetails** (`ProblemDetailsFactory` y `GlobalExceptionHandler`) para respuestas de error (`400`, `401`, `403`, `404`, `409`, `422`, `502`, `503`) y soportan localización mediante el encabezado `Accept-Language` con las culturas `en-US`, `en`, `es-419` y `es`.

**Evidencia de interacción con Scalar / OpenAPI**

La interfaz de Scalar permite autenticar la sesión ingresando el token Bearer obtenido desde `POST /api/v1/authentication/sign-in` y probar de forma interactiva los recursos de los Bounded Contexts implementados.

En la siguiente captura de la documentación desplegada localmente sobre `http://localhost:5231` (`GreenTech.SkyCrop.Platform | v1`, especificación `OAS 3.1.1`) se observa el panel lateral izquierdo con los controladores expuestos (`Reports`, `Plots`, `Authentication`, `Users`, `AerialImages`, `Drones`, `FlightRoutes`, `Flights`, `Diagnoses`, `Crops` y esquemas `Models`), incorporando posteriormente los tags `Subscription Plans`, `Subscriptions` y `Payments` al registrar el módulo de suscripciones y pagos PayPal (`62a0223`). En particular, el módulo `Reports` aparece desplegado con las operaciones completas del Sprint 4 (`Get report by Id`, `Update report metadata` por `PATCH` y `PUT`, `Delete a report`, `Create a Report` y `Get all reports`), junto con la descarga del esquema OpenAPI, la selección de autenticación (`Auth Type`) y los ejemplos listos en bibliotecas cliente (`Shell`, `Ruby`, `Node.js`, `PHP` y `Python`):

<div align="center">
  <img src="resources/imgs/chapter_5/sprint4-scalar-openapi.png" alt="Interacción con Scalar OpenAPI (GreenTech.SkyCrop.Platform v1) - Sprint 4" width="900">
</div>

#### 5.2.4.7. Software Deployment Evidence for Sprint Review.

Durante el Sprint 4 se verificó la disponibilidad pública de la Landing Page y de la Aplicación Web, y se incorporó la infraestructura de empaquetado Docker y configuración de variables de entorno para el despliegue productivo del backend `.NET 10` (`skycrop-platform`), incluyendo las credenciales de autenticación JWT y pasarela PayPal Sandbox.

| Producto | Plataforma / Proveedor | URL de despliegue | Estado / Verificación |
| :--- | :--- | :--- | :--- |
| Landing Page (`skycrop-website`) | GitHub Pages | [https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/](https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/) | **HTTP 200** — Verificado el `30/11/2026` tras publicar PR #6 (`c0b96dd`). |
| Web Application (`skycrop-webapp`) | Vercel | [https://skycrop-website.vercel.app/home](https://skycrop-website.vercel.app/home) (y `/login`) | **HTTP 200** — Verificado el `30/11/2026` para las rutas `/home` y `/login` con reescritura SPA (`vercel.json`). |
| Web Services (`skycrop-platform`) | Azure App Service (`.NET 10`, contenedor Docker) + MySQL | Local / Contenedor: `http://localhost:8080/scalar` (`https://localhost:7172/scalar`) <br> Nube: [https://skycrop-wa-hvawdudufzggd0d5.westus3-01.azurewebsites.net/scalar/](https://skycrop-wa-hvawdudufzggd0d5.westus3-01.azurewebsites.net/scalar/) | Contenedorizado mediante `Dockerfile` (`d4a8830`) y `docker-compose.prod.yml` (`e779648`, `b70d41d`); migraciones EF Core automáticas al iniciar (incluyendo `users`, `crops.plot_id`, `subscription_plans`, `subscriptions` y `payments`). |

**Pasos y configuración del despliegue en Sprint 4**

1. **Web Services (`skycrop-platform`):**
   - **Construcción multi-stage (`Dockerfile`):** utiliza `mcr.microsoft.com/dotnet/sdk:10.0` para restaurar y publicar `GreenTech.SkyCrop.Platform` en modo `Release`, y empaqueta los binarios en la imagen ligera `mcr.microsoft.com/dotnet/aspnet:10.0` exponiendo el puerto `8080` (`ASPNETCORE_HTTP_PORTS=8080`).
   - **Orquestación (`docker-compose.prod.yml`):** define el servicio `api` con la imagen `skycrop-platform-wa:1.0.0`, mapeando `8080:8080` e inyectando las variables de entorno `ASPNETCORE_ENVIRONMENT`, `DATABASE_URL`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_SCHEMA`, `TokenSettings__Secret` y las credenciales de PayPal Sandbox (`PayPal__ClientId`, `PayPal__ClientSecret`, `PayPal__BaseUrl`).
   - **Ajustes productivos (`Program.cs`):** habilita `UseForwardedHeaders` para operar detrás de balanceadores/proxies inversos, ejecuta `context.Database.Migrate()` automáticamente en el arranque para aplicar las migraciones del esquema de base de datos (incluyendo las tablas y columnas de `users`, `diagnoses`, `crops`, `subscription_plans`, `subscriptions` y `payments`), expande variables de entorno en la cadena de conexión y publica `/openapi/v1.json` y `/scalar` en todos los entornos (`d52c7d1`).
2. **Web Application (`skycrop-webapp`):**
   - Mantiene la publicación continua en Vercel desde `main` con `npm ci`, `npm run build` (salida `dist`) y reescritura de rutas SPA en `vercel.json`.
   - En desarrollo local, los commits `e0e8bcc` y `b11fc54` configuran `.env.development` y `.env` con `VITE_SKYCROP_API_URL=http://localhost:5231/api/v1`, las rutas `/subscription-plans`, `/subscriptions`, `/payments` y `VITE_PAYPAL_CLIENT_ID` para el SDK `@paypal/paypal-js`. En el entorno de producción en Vercel, la variable `VITE_SKYCROP_API_URL` se configura con la URL pública del backend desplegado.
3. **Landing Page (`skycrop-website`):**
   - Despliegue automático mediante GitHub Pages desde la rama `main` tras la integración de los pull requests #5 y #6 (`c0b96dd`), verificado con respuesta `HTTP 200` el 30/11/2026.

<div align="center">
<!-- Insertar capturas del despliegue en nube / ejecución del contenedor Docker y panel de Vercel -->
<img src="resources/imgs/sprint4-deployment-01.png" alt="Evidencia de despliegue - Sprint 4" width="900">
</div>

#### 5.2.4.8. Team Collaboration Insights during Sprint.

Durante el Sprint 4 (período del **16 de noviembre al 1 de diciembre de 2026**, incluyendo los commits de `feature/diagnoses-standalone` integrados a `develop` el 18/11/2026), el trabajo colaborativo se concentró en la consolidación del backend `skycrop-platform` (**131 commits directos y 8 merges** en `v1.0.0..develop`), la integración de autenticación JWT y pasarela de pagos PayPal Sandbox en `skycrop-webapp` (**13 commits** en `2.0.0..develop`) y los ajustes finales de la Landing Page `skycrop-website` (**2 commits directos y 2 merges** en `20b2f42..main`).

**Contributors**

La siguiente tabla resume las contribuciones de los integrantes que participaron en el Sprint 4 dentro del historial Git de los repositorios de producto (conteo de commits no-merge por repositorio).

| Team Member | GitHub Username | Commits `skycrop-platform` | Commits `skycrop-webapp` | Commits `skycrop-website` | Descripción de aportes principales en Sprint 4 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Jonseck Choque, Oliver | `Olizzy-upc` | 59 *(+4 merges)* | 0 | 2 *(+2 merges)* | Expansión completa CRUD (`PUT`/`PATCH`/`DELETE`) en `Plots`, `Crops`, `Drones`, `FlightRoutes`, `Flights`, `Diagnoses` y `Reports` (PR #6), ajustes Docker Compose, habilitación de OpenAPI en producción (`d52c7d1`, PR #7/#9/#11, `+1 495 / -143` líneas en `skycrop-platform`); íconos de redes sociales y actualización de enlaces de video en `skycrop-website`. |
| Castillo Guevara, Mathias Alejandro | `mathias9939` | 64 | 13 | 0 | Implementación completa del Bounded Context `IAM` (BCrypt, JWT Bearer, `AuthenticationController`, `UsersController`, migración EF), migración `crop.plot_id` (`315d2e2`) e implementación íntegra del Bounded Context `Subscriptions` con pasarela **PayPal Sandbox REST API v2**, semilla USD y controladores REST en `skycrop-platform` (`+6 007 / -2` líneas); integración JWT (`IamApi`, `token-storage.js`, interceptor `BaseApi`, `session.store.js`, 2FA) e integración completa de **PayPal Sandbox SDK** (`@paypal/paypal-js`, `paypal-gateway.js`, `subscriptions-api.js`, `subscriptions.store.js`, `subscriptions.vue` e i18n EN/ES) en `skycrop-webapp` (`+672 / -223` líneas). |

<div align="center">
<img src="resources/imgs/Contributors-TB2.png.png" alt="GitHub Contributors - Sprint 4" width="900">
</div>

La captura corresponde al repositorio `skycrop-platform`, donde se concentra la mayor parte del trabajo del sprint. Los aportes en `skycrop-webapp` y `skycrop-website` se indican en la tabla anterior.

**Insights / Pulse**

El análisis del historial de ramas y pull requests durante el Sprint 4 refleja una actividad sostenida de integración hacia `develop` y `main`:
- **`skycrop-platform` (`v1.0.0..develop`):** **131 commits no-merge** y **8 commits de integración** (`feature/diagnoses-standalone`, `feature/deployment`, **PR #6**, **PR #7**, **PR #9** y **PR #11**), con **+8 439 adiciones** y **-2 270 eliminaciones** acumuladas en el sprint.
- **`skycrop-webapp` (`2.0.0..develop`):** **13 commits enfocados** en la integración de autenticación JWT Bearer y pasarela de pagos PayPal Sandbox contra la API `.NET 10` (**+672 adiciones** y **-223 eliminaciones**).
- **`skycrop-website` (`release/3.0.0..main`):** **2 pull requests integrados** (**PR #5** `hotfix` → `develop` y **PR #6** `develop` → `main`) publicando los ajustes finales en GitHub Pages.

<div align="center">
<img src="resources/imgs/Insights-TB2.png" alt="GitHub Insights - Sprint 4" width="900">
</div>

La captura corresponde al repositorio `skycrop-platform`; la actividad de `skycrop-webapp` y `skycrop-website` se resume en los puntos anteriores.

<div style="page-break-after: always;"></div>


## 5.3. Validation Interviews. 

### 5.3.1. Diseño de Entrevistas. 

Para llevar a cabo las entrevistas de validación, se mostrarán los artefactos desarrollados durante nuestro proyecto a personas pertenecientes a los segmentos objetivos definidos previamente. Durante la entrevista se mostrará la Landing Page y la Aplicación Web Frontend de SkyCrop, siguiendo varios flujos comunes distintos por segmento y realizando preguntas luego de la demostración:

**1- Agricultores**, productores agrícolas medianos o pequeños, independientes o asociados a cooperativas, y dependan del monitoreo constante de sus parcelas para prevenir pérdidas.

**Flujos a seguir**

- Lectura del Landing Page y la propuesta de la solución
- Ingreso a la Aplicación Web desde la Landing Page e introducción a las secciones de la aplicación
- Registro de una parcela agrícola y vista de sus detalles
- Registro de cultivos y miembros de una parcela
- Vista de los detalles e imagenes de los drones
- Consulta de los diagnosticos de los cultivos
- Consulta de los reportes estacionales 

**Preguntas a realizar**

- ¿Cuales fueron tus primeras impresiones al ver la aplicación?
- ¿Lograste entender facilmente lo que la pagina de introducción (Landing page) quiso presentar?
- ¿Consideras que las funcionalidades de la aplicación pueden ayudarte a monitorear tus cultivos?
- Al revisar los diagnosticos, ¿Crees que la información es lo suficientemente clara para tomar una decisión?
- ¿Hay alguna función que crees que se debería agregar dentro de la aplicación para facilitar tu trabajo?
- ¿Consideras que las operaciones dentro de la aplicación son faciles de realizar? 
- ¿Qué partes de la aplicación te parecieron confusas? ¿Por qué?
- ¿Qué consideras que se podría mejorar en la aplicación?
- ¿Comprarías una subscripción para el uso de nuestra aplicación como apoyo en el monitoreo de tus cultivos y parcelas? ¿Por qué?

**2- Ingenieros Agronomos**, que sean profesionales independientes o vinculados a cooperativas u asociaciones agrarias y necesiten herramientas de diagnóstico eficientes para atender múltiples parcelas o clientes.

**Flujos a seguir**

- Lectura del Landing Page y la propuesta de la solución
- Ingreso a la Aplicación Web desde la Landing Page e introducción a las secciones de la aplicación
- Vista de los detalles de una parcela agrícola
- Registro y vista de los detalles de los drones
- Configuración de rutas de vuelo de los drones
- Consulta de los diagnosticos de los cultivos
- Consulta de los reportes estacionales 

**Preguntas a realizar**

- ¿Cuales fueron tus primeras impresiones al ver la aplicación?
- ¿Lograste entender facilmente lo que la pagina de introducción (Landing page) quiso presentar?
- ¿Consideras que las funcionalidades de la aplicación pueden ayudarte a asesorar parcelas agrícolas?
- En cuanto a diagnosticos y reportes, ¿Aquello mostrado en la aplicación es algo que usted espera ver al analizar un campo?
- ¿Hay alguna función que crees que se debería agregar dentro de la aplicación para facilitar tu trabajo?
- ¿Consideras que las operaciones dentro de la aplicación son faciles de realizar? 
- ¿Qué partes de la aplicación te parecieron confusas? ¿Por qué?
- ¿Qué consideras que se podría mejorar en la aplicación?
- ¿Comprarías una subscripción para el uso de nuestra aplicación como apoyo en el asesoramiento de parcelas y cultivos? ¿Por qué?

### 5.3.2. Registro de Entrevistas. 

Los timings indican el minuto de inicio y de fin de cada entrevista dentro del video de su segmento.

*Registro de entrevistas — Segmento 1: Agricultores*

**Entrevista 1**

| Campo | Detalle |
| :--- | :--- |
| **Nombre** | Drago Duarte |
| **Edad** | 26 años |
| **Distrito** | Huancayo |
| **Duración** | 12:35 min |
| **Timing** | 00:00 - 12:35 |
| **Enlace** | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423775_upc_edu_pe/IQAv6ekgiIqjSLblth-icr1aAS6y-3jaw_dPwZHmMoQwaCg?e=Vo7WUJ) |

<div align="center">
<img src="resources/imgs/chapter_5/entrevista1_segmento1_validacion.png" alt="Entrevista de validación 1 - Segmento 1: Drago Duarte" width="600">
</div>

**Resumen**:
Drago, un agricultor de 26 años de Huancayo, evalúa la página principal y la plataforma web de SkyCrop tras una demostración de sus funciones para el monitoreo de cultivos. Destaca como punto positivo poder ingresar a la sección de parcelas para visualizar el terreno y sus cultivos, además de consultar los diagnósticos para identificar resultados que requieren revisión. Señala que la página inicial le resultó dinámica y fácil de entender, y que tanto el registro de parcelas en el mapa como el ingreso de datos de siembra son operaciones sencillas. Respecto a los diagnósticos, comenta que el ejemplo de estrés hídrico le permite ubicar la anomalía y su severidad para saber por dónde empezar en el campo, aunque sugiere añadir una indicación breve sobre qué hacer con el cultivo y un acceso directo al último diagnóstico desde la ficha de cada parcela. Como punto confuso, menciona que el reporte muestra gráficos con las siglas NDVI pero no explica qué significan los cambios de valores para su terreno, por lo que recomienda agregar una frase corta debajo del gráfico que oriente cómo interpretar los números. Finalmente, indica que adquiriría el plan Básico como prueba, ya que cubre hasta cinco parcelas e incluye diagnósticos y reportes estacionales.

---

*Registro de entrevistas — Segmento 2: Ingenieros agrónomos*

**Entrevista 1**

| Campo | Detalle |
| :--- | :--- |
| **Nombre** | Yamil Tejada |
| **Edad** | 25 años |
| **Departamento** | Apurímac |
| **Duración** | 11:54 min |
| **Timing** | 00:00 - 11:54 |
| **Enlace** | [Entrevista](https://upcedupe-my.sharepoint.com/personal/u202423775_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202423775%5Fupc%5Fedu%5Fpe%2FDocuments%2FEntrevistas%20Aplicaciones%20Web%2FEntrevista%5FSegmento%20Ingeniero%20Agronomo%20%28Yamil%29%2Emp4&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E6cf0c2b2%2Da0bc%2D45de%2Dbb46%2D3041419b99a9&isDarkMode=false) |

<div align="center">
<img src="resources/imgs/chapter_5/entrevista1_segmento2_validacion.png" alt="Entrevista de validación 1 - Segmento 2: Yamil Tejada" width="600">
</div>

**Resumen**:
Yamil, un ingeniero agrónomo de 25 años que vive en Apurímac, evalúa la propuesta y facilidad de uso tanto de la página principal como de la plataforma web de SkyCrop tras ver la demostración. Destaca que el menú separa de forma clara las parcelas, los drones, los diagnósticos y los reportes, lo que le ayuda a planificar los recorridos con puntos de ruta, altitud y velocidad, así como a revisar los resultados por terreno. Señala que los diagnósticos de anomalías y los reportes con la evolución del NDVI y el área cubierta coinciden con lo que espera ver al analizar el campo, aunque sugiere indicar si faltaron mediciones en algunas fechas y añadir una estimación previa de la duración del vuelo para compararla con la autonomía del dron. Como mejora para la aplicación, recomienda colocar una breve explicación al lado de los botones de guardar ruta y planificar vuelo, ya que al inicio le generaron dudas, y mostrar claramente qué parcela y qué dron quedan asociados antes de confirmar. Finalmente, comenta que compraría el plan Profesional porque le ofrece mayor capacidad para gestionar varias parcelas y drones, además de permitirle invitar usuarios para apoyar sus asesorías.

**Entrevista 2**

| Campo | Detalle |
| :--- | :--- |
| **Nombre** | Ana Camila Patricio |
| **Edad** | 25 años |
| **Departamento** | Cusco |
| **Duración** | 8:49 min |
| **Timing** | 11:55 - 20:04 |
| **Enlace** | [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423775_upc_edu_pe/IQAILL2qLG0QR7A5mCgDwqmrAfhHBrKPh_odZtmZqfrLpio?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=TalhMa) |

<div align="center">
<img src="resources/imgs/chapter_5/entrevista2_segmento2_validacion.png" alt="Entrevista de validación 2 - Segmento 2: Ana Camila Patricio" width="600">
</div>

**Resumen**:
Ana Camila Patricio, una ingeniera agrónoma de 25 años que reside en Cusco, evalúa la página principal y la aplicación web de SkyCrop tras una demostración de sus funciones. Destaca que es fácil ubicar los diagnósticos y reportes en el menú, y señala que la sección para agrónomos le ayuda a entender el enfoque de la plataforma, diferenciando bien entre revisar un caso puntual y consultar un informe de periodo. Comenta que poder buscar diagnósticos por parcela, ver su fecha y abrir el detalle con la severidad y ubicación resulta muy útil para decidir qué terreno priorizar cuando tiene varias visitas pendientes. Respecto a los reportes, valora las alertas y el gráfico de NDVI para explicar los resultados, aunque sugiere resumir los cambios importantes en una frase y agregar una vista general que reúna el último diagnóstico de cada parcela para comparar terrenos desde una misma pantalla. Como punto confuso, menciona que al generar un reporte se pide un mínimo de cinco registros de monitoreo pero no se muestra cuántos hay disponibles en el rango elegido, por lo que recomienda mostrar ese conteo antes de generar el informe. Finalmente, indica que consideraría el plan Corporativo para trabajar con una cooperativa por los roles y permisos ofrecidos, revisando previamente que los accesos se ajusten tanto a los agrónomos como a quienes solo consultan información.


### 5.3.3. Evaluaciones según heurísticas. 

**UX Heuristics & Principles Evaluation — Usability · Inclusive Design · Information Architecture**

| Campo | Detalle |
| :--- | :--- |
| **Carrera** | Ingeniería de Software |
| **Curso** | Aplicaciones Web |
| **Sección** | 8093 |
| **Profesores** | Todos |
| **Auditor** | Equipo GreenTech |
| **Cliente(s)** | Drago Duarte (agricultor), Yamil Tejada y Ana Camila Patricio (ingenieros agrónomos) |

**Sitio o aplicación evaluada:** SkyCrop (Landing Page y Web Application).

**Tareas evaluadas**

El alcance de esta evaluación incluye la revisión de las siguientes tareas, que corresponden a los flujos de las sesiones de validación descritas en 5.3.1:

1. Lectura de la Landing Page y comprensión de la propuesta de solución.
2. Ingreso a la Web Application desde la Landing Page.
3. Registro de una parcela agrícola y consulta de sus detalles.
4. Registro de cultivos y miembros de una parcela.
5. Registro y consulta de los detalles de los drones.
6. Configuración de rutas de vuelo y planificación de un vuelo.
7. Consulta de los diagnósticos de los cultivos.
8. Consulta de los reportes estacionales.
9. Consulta de los planes de suscripción.

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Pago de una suscripción mediante PayPal Sandbox.
2. Invitación de colaboradores y gestión de roles y permisos de una cooperativa.
3. Conexión con drones físicos.

**Escala de severidad**

| Nivel | Descripción |
| :---: | :--- |
| 1 | Problema superficial: puede ser superado fácilmente por el usuario u ocurre con muy poca frecuencia. No necesita corregirse salvo que exista disponibilidad de tiempo. |
| 2 | Problema menor: ocurre con algo más de frecuencia o es un poco más difícil de superar. Se le asigna una prioridad baja para el siguiente release. |
| 3 | Problema mayor: ocurre con frecuencia o los usuarios no pueden resolverlo. Es importante corregirlo y se le asigna una prioridad alta. |
| 4 | Problema muy grave: impide continuar con el uso de la herramienta. Es imperativo corregirlo antes del lanzamiento. |

**Tabla resumen**

| # | Problema | Severidad | Heurística o principio violado |
| :---: | :--- | :---: | :--- |
| 1 | El gráfico de NDVI del reporte no explica cómo interpretar los valores para el terreno del usuario. | 3 | Inclusive Design: Prioritize content |
| 2 | Los botones de guardar ruta y planificar vuelo no explican su efecto y no se muestra qué parcela y qué dron quedan asociados antes de confirmar. | 3 | Usability: Visibilidad del estado del sistema |
| 3 | Al generar un reporte se exige un mínimo de cinco registros de monitoreo, pero no se muestra cuántos hay disponibles en el rango elegido. | 3 | Usability: Visibilidad del estado del sistema |
| 4 | El diagnóstico muestra la anomalía y su severidad, pero no indica qué acción tomar sobre el cultivo. | 2 | Information Architecture: Is it useful? |
| 5 | No hay un acceso directo al último diagnóstico desde la ficha de la parcela ni una vista que reúna el último diagnóstico de cada parcela. | 2 | Information Architecture: Is it findable? |
| 6 | El reporte no indica si faltaron mediciones en algunas fechas. | 2 | Information Architecture: Is it credible? |
| 7 | La planificación de vuelo no muestra una estimación de duración para compararla con la autonomía del dron. | 2 | Usability: Prevención de errores |

**Descripción de problemas**

**PROBLEMA #1: El gráfico de NDVI no explica cómo interpretar los valores**

- **Severidad:** 3
- **Heurística violada:** Inclusive Design — Prioritize content
- **Problema:** El reporte presenta gráficos con las siglas NDVI, pero no explica qué significan los cambios de valores para el terreno del usuario. Un agricultor sin formación técnica puede ver el gráfico sin poder usarlo para decidir. Fue señalado por Drago Duarte (segmento de agricultores).
- **Recomendación:** Agregar una frase corta debajo del gráfico que oriente cómo interpretar los números y una descripción breve del término NDVI.

<div align="center">
  <img src="resources/imgs/heuristica-problema-1.png" alt="Evidencia del problema #1 de la evaluación heurística" width="800">
</div>

**PROBLEMA #2: Los botones de guardar ruta y planificar vuelo no explican su efecto**

- **Severidad:** 3
- **Heurística violada:** Usability — Visibilidad del estado del sistema
- **Problema:** Al configurar una ruta de vuelo, los botones de guardar ruta y planificar vuelo generaron dudas al inicio y no se muestra de forma clara qué parcela y qué dron quedan asociados antes de confirmar. Fue señalado por Yamil Tejada (segmento de ingenieros agrónomos).
- **Recomendación:** Colocar una explicación breve junto a cada botón y mostrar un resumen de la parcela y del dron seleccionados antes de confirmar la acción.

<div align="center">
  <img src="resources/imgs/heuristica-problema-2.png" alt="Evidencia del problema #2 de la evaluación heurística" width="800">
</div>

**PROBLEMA #3: No se muestra la cantidad de registros de monitoreo disponibles al generar un reporte**

- **Severidad:** 3
- **Heurística violada:** Usability — Visibilidad del estado del sistema
- **Problema:** La generación de un reporte pide un mínimo de cinco registros de monitoreo, pero el usuario no sabe cuántos existen en el rango de fechas elegido, por lo que no puede anticipar si la acción será aceptada. Fue señalado por Ana Camila Patricio (segmento de ingenieros agrónomos).
- **Recomendación:** Mostrar el conteo de registros disponibles antes de generar el reporte y deshabilitar la acción con un mensaje explicativo cuando no se alcance el mínimo.

<div align="center">
  <img src="resources/imgs/heuristica-problema-3.png" alt="Evidencia del problema #3 de la evaluación heurística" width="800">
</div>

**PROBLEMA #4: El diagnóstico no indica qué acción tomar**

- **Severidad:** 2
- **Heurística violada:** Information Architecture — Is it useful?
- **Problema:** El diagnóstico permite ubicar la anomalía y su severidad, pero no orienta qué hacer con el cultivo. Fue señalado por Drago Duarte.
- **Recomendación:** Añadir una indicación breve de acción recomendada en el detalle del diagnóstico.

<div align="center">
  <img src="resources/imgs/heuristica-problema-4.png" alt="Evidencia del problema #4 de la evaluación heurística" width="800">
</div>

**PROBLEMA #5: No existe un acceso directo al último diagnóstico de cada parcela**

- **Severidad:** 2
- **Heurística violada:** Information Architecture — Is it findable?
- **Problema:** Para consultar el último diagnóstico, el usuario debe ir al módulo de diagnósticos y buscar por parcela. Drago Duarte sugirió un acceso directo desde la ficha de cada parcela y Ana Camila Patricio una vista general que reúna el último diagnóstico de cada parcela para comparar terrenos desde una misma pantalla.
- **Recomendación:** Incorporar en la ficha de la parcela un enlace al último diagnóstico y una vista consolidada con el último diagnóstico por parcela.

<div align="center">
  <img src="resources/imgs/heuristica-problema-5.png" alt="Evidencia del problema #5 de la evaluación heurística" width="800">
</div>

**PROBLEMA #6: El reporte no indica las fechas sin mediciones**

- **Severidad:** 2
- **Heurística violada:** Information Architecture — Is it credible?
- **Problema:** La evolución del NDVI no señala si faltaron mediciones en algunas fechas, lo que puede llevar a interpretar una tendencia sin conocer los vacíos de información. Fue señalado por Yamil Tejada.
- **Recomendación:** Marcar visualmente en el gráfico las fechas sin mediciones.

<div align="center">
  <img src="resources/imgs/heuristica-problema-6.png" alt="Evidencia del problema #6 de la evaluación heurística" width="800">
</div>

**PROBLEMA #7: La planificación de vuelo no muestra una estimación de duración**

- **Severidad:** 2
- **Heurística violada:** Usability — Prevención de errores
- **Problema:** El usuario no dispone de una estimación previa de la duración del vuelo para compararla con la autonomía del dron antes de planificarlo. Fue señalado por Yamil Tejada.
- **Recomendación:** Calcular y mostrar la duración estimada a partir de la ruta, la altitud y la velocidad, y advertir cuando supere la autonomía del dron.

<div align="center">
  <img src="resources/imgs/heuristica-problema-7.png" alt="Evidencia del problema #7 de la evaluación heurística" width="800">
</div>

**Aspectos valorados por los participantes**

Los tres participantes valoraron la claridad de la Landing Page y del menú de la aplicación, que separa parcelas, drones, diagnósticos y reportes. Drago Duarte consideró sencillo el registro de parcelas en el mapa y el ingreso de datos de siembra. Yamil Tejada y Ana Camila Patricio indicaron que los diagnósticos y los reportes coinciden con la información que esperan consultar al analizar un campo. Estos aspectos se conservan para el siguiente release.


## 5.4. Video About-the-Product. 

El Video About-the-Product tiene orientación promocional. Está dirigido a los visitantes de la Landing Page que desean conocer el modelo de negocio y las características de SkyCrop, y a los usuarios de la aplicación web que realizan tareas de monitoreo de parcelas. Resume la propuesta de valor de la plataforma, las funcionalidades principales (parcelas, cultivos, drones, rutas de vuelo, diagnósticos y reportes), los planes de suscripción y escenas de interacción con la aplicación. Incluye opiniones de usuarios de los segmentos objetivo que participaron en las entrevistas de validación, y su tono es consistente con el definido en las Style Guidelines. La versión publicada en YouTube se incrusta en la Landing Page.

| Campo | Detalle |
| :--- | :--- |
| **Nomenclatura** | `upc-pre-202620-1asi0730-8093-greentech-about-the-product-sprint-4` |
| **Duración (timing)** | 02:17 |
| **Enlace en Microsoft Stream** | [Video About-the-Product (Microsoft Stream)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQA42Sh6G4fVTLn0Q786ZWoLAXXak1ByT0zSuimjQX6axHs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=l1B09z) |
| **Enlace en YouTube (incrustado en la Landing Page)** | [https://www.youtube.com/watch?v=Ze-9J5-Buvo](https://www.youtube.com/watch?v=Ze-9J5-Buvo) |

<div align="center">
  <img src="resources/imgs/about-the-product-video.png" alt="Captura del Video About-the-Product de SkyCrop" width="700">
</div>

**Testimonios de usuarios de los segmentos objetivo**

| Segmento | Participante | Testimonio incluido en el video | Timing |
| :--- | :--- | :--- | :---: |
| Agricultores | Drago Duarte | «Registrar mis parcelas en el mapa y ver los datos de siembra es muy sencillo. Con los diagnósticos puedo ubicar rápido las anomalías como el estrés hídrico y saber exactamente por dónde empezar a revisar en el campo.» | 01:40 |
| Ingenieros agrónomos | Yamil Tejada | «La plataforma separa muy bien las parcelas, drones, diagnósticos y reportes. Me permite revisar la ficha del terreno, definir rutas con varios puntos y consultar resultados por parcela para orientar mis asesorías.» | 01:40 |
| Ingenieros agrónomos | Ana Camila Patricio | «Poder filtrar diagnósticos por parcela y abrir el detalle con la severidad y ubicación me ayuda mucho a priorizar qué terreno visitar cuando tengo varias parcelas pendientes.» | 01:40 |


<div style="page-break-after: always;"></div>

# Conclusiones 

## Conclusiones y recomendaciones

### Conclusiones

**Problem Statement.** El problema planteado fue el esfuerzo y el tiempo que demanda el monitoreo manual de parcelas para productores e ingenieros agrónomos. Las entrevistas de investigación y de validación sustentan que este monitoreo se realiza mediante recorridos presenciales y que los participantes valoran consultar parcelas, diagnósticos y reportes desde una sola aplicación. SkyCrop aborda el problema con una plataforma por suscripción que centraliza parcelas, cultivos, drones, rutas de vuelo, diagnósticos y reportes. El criterio de éxito del Problem Statement (conversión del 25 % y uso recurrente) corresponde a un plazo de seis meses posterior a la entrega y no se midió; por ello no se afirma que se haya cumplido.

**Assumptions.** Los supuestos de usuario se contrastaron parcialmente. Los agricultores entrevistados supervisan sus parcelas mediante recorridos presenciales y los ingenieros agrónomos necesitan atender varias parcelas, en coincidencia con los User Assumptions. Los supuestos de negocio (disposición a pagar, escalabilidad con drones comerciales y retención) no pueden confirmarse con tres sesiones de validación. En las sesiones, los tres participantes manifestaron una intención de compra o consideración de un plan de suscripción: Drago Duarte compraría el plan básico como prueba, Yamil Tejada el plan profesional y Ana Camila Patricio consideraría el plan corporativo. Estas manifestaciones son intenciones declaradas y no equivalen a conversiones.

**Hypothesis Statements.**

| Hipótesis | Funcionalidad | Resultado en el producto | Evidencia de validación | Estado |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Planificación automatizada de rutas de vuelo | La aplicación permite crear rutas con puntos de ruta, altitud y velocidad, y planificar vuelos con transiciones de estado en `skycrop-platform`. | Yamil Tejada indicó que le ayuda a planificar recorridos y señaló dudas con los botones de guardar ruta y planificar vuelo (problema #2). | Respaldada parcialmente; la conversión del 25 % no se midió. |
| 2 | Generación de mapas visuales del terreno | El diagnóstico incluye un mapa georreferenciado de anomalías (`GET /api/v1/diagnoses/{id}/map`). | Drago Duarte indicó que el diagnóstico le permite ubicar la anomalía y su severidad. | Respaldada parcialmente; el uso mensual del 60 % no se midió. |
| 3 | Análisis avanzado de imágenes | Los diagnósticos se generan mediante escenarios simulados (`HEALTHY`, `WATER_STRESS`, `PEST`); no se procesan imágenes reales. | Los participantes evaluaron la presentación del diagnóstico, no la precisión del análisis. | No contrastada; requiere procesamiento de imágenes reales. |
| 4 | Historial de cultivos y reportes | Los reportes presentan métricas, evolución del NDVI y desempeño por parcela. | Yamil Tejada y Ana Camila Patricio indicaron que los reportes coinciden con lo que esperan ver; ambos sugirieron mejoras (problemas #1, #3 y #6). | Respaldada parcialmente; la retención del 70 % no se midió. |
| 5 | Gestión multiparcela y multiusuario | La aplicación incluye gestión de múltiples parcelas y vistas de colaboradores. | Ana Camila Patricio consideraría el plan corporativo por los roles y permisos ofrecidos. | Respaldo limitado a una entrevista. |

**Producto.** El producto final integra la Landing Page (`skycrop-website`), la aplicación web Vue (`skycrop-webapp`) y el servicio RESTful `.NET 10` (`skycrop-platform`), organizado en los Bounded Contexts `IAM`, `Plots`, `Crops`, `Drones`, `Diagnoses`, `Reports` y `Subscriptions`. Incorpora autenticación con JWT Bearer, operaciones CRUD completas, internacionalización en inglés y español, documentación con OpenAPI y Scalar, y la pasarela de pagos PayPal Sandbox como servicio externo de terceros.

**Proceso.** El equipo aplicó GitFlow, Conventional Commits y Semantic Versioning, organizó el trabajo en cuatro sprints y documentó la colaboración mediante los insights de GitHub y la matriz de liderazgo y colaboración de cada sprint.

**Alcance y límites.** Los diagnósticos son simulados, los pagos operan en PayPal Sandbox y el estado de un dron representa información de la aplicación, no una conexión con equipos físicos. La validación comprendió tres entrevistas (una de agricultores y dos de ingenieros agrónomos); sus resultados no se generalizan a toda la población agrícola ni acreditan mejoras de productividad.

### Recomendaciones y roadmap

1. **Corregir los problemas de usabilidad detectados** en 5.3.3, comenzando por los de severidad 3: explicación del NDVI, resumen previo a confirmar rutas y vuelos, y conteo de registros disponibles para generar reportes.
2. **Procesar imágenes reales** para sustituir los diagnósticos simulados y evaluar la precisión de las anomalías detectadas con ingenieros agrónomos.
3. **Integrar drones comerciales** para obtener imágenes y ejecutar los vuelos planificados, y validar la autonomía y las rutas en campo.
4. **Pasar los pagos a producción** con PayPal en modo live, confirmación de pagos y gestión del ciclo de vida de las suscripciones.
5. **Desplegar el servicio RESTful y la base de datos en un proveedor de nube** con monitoreo y respaldos.
6. **Ampliar la validación** con más entrevistas por segmento, incluidos agricultores de otras regiones y cooperativas, y medir las métricas de conversión, uso mensual y retención planteadas en las hipótesis.
7. **Atender la operación con conectividad limitada**, mencionada en las entrevistas de investigación, y completar las notificaciones y la gestión de perfiles previstas en el Product Backlog.

## Video About-the-Team

El Video About-the-Team resume el proceso de trabajo del equipo GreenTech durante el ciclo de vida del proyecto: la investigación con usuarios, el diseño, la implementación de la Landing Page, la aplicación web y el servicio RESTful, y el despliegue. Incluye escenas de sesiones de trabajo del equipo con narración en voz en off, una retrospectiva del grupo y el testimonio ante cámara de cada integrante sobre las actividades realizadas, el logro del outcome y las competencias desarrolladas.

| Campo | Detalle |
| :--- | :--- |
| **Nomenclatura** | `upc-pre-202620-1asi0730-8093-greentech-about-the-team-sprint-4` |
| **Duración total** | 03:37 |
| **Enlace en Microsoft Stream** | [Video About-the-Team (Microsoft Stream)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQCsgeO8TIMjSoK9oShsPX7iAZDGv_aWtWmIVgXRuN9n5ck?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=PIQQSe) |
| **Enlace en YouTube (incrustado en la Landing Page)** | [https://www.youtube.com/watch?v=oVww3F1rIII](https://www.youtube.com/watch?v=oVww3F1rIII) |

<div align="center">
  <img src="resources/imgs/about-the-team-video.jpeg" alt="Captura del Video About-the-Team de SkyCrop" width="700">
</div>

**Pauta de secuencias**

| Sección | Timing (hh:mm:ss) |
| :--- | :---: |
| Presentación del equipo | 00:00:00 - 00:00:14 |
| Proceso de trabajo (voz en off y escenas de sesiones de trabajo) | 00:00:14 - 00:00:55 |
| Testimonio de cada integrante | 00:00:55 - 00:02:36 |
| Retrospectiva del grupo | 00:02:36 - 00:03:29 |
| Cierre | 00:03:29 - 00:03:37 |


<div style="page-break-after: always;"></div>

# Bibliografía

Adzic, G. (2012). *Impact mapping: Making a big impact with software products and projects*. Provoking Thoughts.

Brandolini, A. (2021). *Introducing EventStorming: An act of deliberate collective learning*. Leanpub.

Brown, S. (s. f.). *[The C4 model for visualising software architecture](https://c4model.com/)*. Recuperado el 1 de diciembre de 2026.

Conventional Commits. (s. f.). *[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)*.

Cucumber. (2026, 15 de septiembre). *[Gherkin reference](https://cucumber.io/docs/gherkin/reference/)*.

Docker. (s. f.-a). *[Docker Compose overview](https://docs.docker.com/compose/)*. Docker Docs. Recuperado el 1 de diciembre de 2026.

Docker. (s. f.-b). *[Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)*. Docker Docs. Recuperado el 1 de diciembre de 2026.

Driessen, V. (2010, 5 de enero). *[A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)*. nvie.com.

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley Professional.

Google. (s. f.-a). *[Google HTML/CSS style guide](https://google.github.io/styleguide/htmlcssguide.html)*. Recuperado el 19 de septiembre de 2026.

Google. (s. f.-b). *[Google JavaScript style guide](https://google.github.io/styleguide/jsguide.html)*. Recuperado el 19 de septiembre de 2026.

Gothelf, J., & Seiden, J. (2021). *Lean UX: Creating great products with agile teams* (3.ª ed.). O'Reilly Media.

Jones, M., Bradley, J., & Sakimura, N. (2015). *[JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)* (RFC 7519). Internet Engineering Task Force (IETF).

Microsoft. (s. f.-a). *[C# identifier naming rules and conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names)*. Microsoft Learn. Recuperado el 19 de septiembre de 2026.

Microsoft. (s. f.-b). *[Create web APIs with ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/web-api/)*. Microsoft Learn. Recuperado el 1 de diciembre de 2026.

Microsoft. (s. f.-c). *[Overview of Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)*. Microsoft Learn. Recuperado el 1 de diciembre de 2026.

Nielsen, J. (2024, 30 de enero). *[10 usability heuristics for user interface design](https://www.nngroup.com/articles/ten-usability-heuristics/)*. Nielsen Norman Group.

Nottingham, M., & Wilde, E. (2016). *[Problem details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc7807)* (RFC 7807). Internet Engineering Task Force (IETF).

OpenAPI Initiative. (2024). *[OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html)*.

PayPal Developer. (s. f.). *[Orders v2 REST API](https://developer.paypal.com/docs/api/orders/v2/)*. Recuperado el 1 de diciembre de 2026.

Pinia. (s. f.). *[Pinia: The intuitive store for Vue.js](https://pinia.vuejs.org/)*. Recuperado el 1 de diciembre de 2026.

Preston-Werner, T. (s. f.). *[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)*.

PrimeTek Informatics. (s. f.). *[PrimeVue: UI component library for Vue.js](https://primevue.org/)*. Recuperado el 1 de diciembre de 2026.

Scalar. (s. f.). *[Scalar API references documentation](https://scalar.com/products/api-references)*. Recuperado el 1 de diciembre de 2026.

Schwaber, K., & Sutherland, J. (2020). *[The Scrum guide: The definitive guide to Scrum — The rules of the game](https://scrumguides.org/scrum-guide.html)*.

Vernon, V. (2013). *Implementing domain-driven design*. Addison-Wesley Professional.

Vue Router. (s. f.). *[The official router for Vue.js](https://router.vuejs.org/)*. Recuperado el 1 de diciembre de 2026.

Vue.js. (s. f.). *[Style guide](https://vuejs.org/style-guide/)*. Recuperado el 19 de septiembre de 2026.

Weier, J., & Herring, D. (2000, 30 de agosto). *[Measuring vegetation (NDVI & EVI)](https://earthobservatory.nasa.gov/features/MeasuringVegetation)*. NASA Earth Observatory.


<div style="page-break-after: always;"></div>

# Anexos

## Anexo A

**Enlaces importantes**

Enlace a la organización de GitHub: [https://github.com/upc-pre-202620-1asi0730-8093-greentech](https://github.com/upc-pre-202620-1asi0730-8093-greentech)

Enlace al prototipo de la aplicación realizado en Figma: [https://www.figma.com/proto/1nlenowk3dSY0qdNiG6hYD/Dise%C3%B1o-UX-UI---SkyCrop?node-id=85-266&p=f&t=3mUFit5D9c68mFrX-1&scaling=min-zoom&content-scaling=fixed&page-id=5%3A2&starting-point-node-id=85%3A266](https://www.figma.com/proto/1nlenowk3dSY0qdNiG6hYD/Dise%C3%B1o-UX-UI---SkyCrop?node-id=85-266&p=f&t=3mUFit5D9c68mFrX-1&scaling=min-zoom&content-scaling=fixed&page-id=5%3A2&starting-point-node-id=85%3A266)

Enlace a la landing page publicada en GitHub pages: [https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/](https://upc-pre-202620-1asi0730-8093-greentech.github.io/skycrop-website/)

Enlace a la documentación del backend (Scalar) desplegado en Azure: [https://skycrop-wa-hvawdudufzggd0d5.westus3-01.azurewebsites.net/scalar/](https://skycrop-wa-hvawdudufzggd0d5.westus3-01.azurewebsites.net/scalar/)

Enlace al frontend web application de SkyCrop desplegado en Vercel: [https://skycrop-website.vercel.app/home](https://skycrop-website.vercel.app/home)  
**Cuenta de prueba:** Correo: abc@gmail.com, Contraseña: 123456789

Enlace al video de entrevistas de Needfinding: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQAs_PnoTE5iRpSbVLalpTuEAXN0uFDhZLx91ilex0f1F4s?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Hz1f5O)

Enlace al video de prototype navigation: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDnRI9W8acKTphuXimXgKQZAZwHkoPGAoMBGMpwR7lqt9Y?e=Dd7Czn&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDnRI9W8acKTphuXimXgKQZAZwHkoPGAoMBGMpwR7lqt9Y?e=Dd7Czn&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) 

Enlace al video de product navigation del Sprint 2: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDhF1dMbAU1R4u6WSnbjIWYAd2SjkGT6bbca2dyF2NeBkY?e=m6YUYr](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDhF1dMbAU1R4u6WSnbjIWYAd2SjkGT6bbca2dyF2NeBkY?e=m6YUYr)

Enlace al video de product navigation del Sprint 4: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQB0ukzymNPxTYyfJXaoqAB7AYzY1HfPFaAa0jA4AXVlORY?e=45WwtC](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQB0ukzymNPxTYyfJXaoqAB7AYzY1HfPFaAa0jA4AXVlORY?e=45WwtC)

Enlace al video About-the-Product en Microsoft Stream: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQA42Sh6G4fVTLn0Q786ZWoLAXXak1ByT0zSuimjQX6axHs?e=l1B09z](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQA42Sh6G4fVTLn0Q786ZWoLAXXak1ByT0zSuimjQX6axHs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=l1B09z)

Enlace al video About-the-Product en YouTube: [https://www.youtube.com/watch?v=Ze-9J5-Buvo](https://www.youtube.com/watch?v=Ze-9J5-Buvo)

Enlace al video About-the-Team en Microsoft Stream: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQCsgeO8TIMjSoK9oShsPX7iAZDGv_aWtWmIVgXRuN9n5ck?e=PIQQSe](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQCsgeO8TIMjSoK9oShsPX7iAZDGv_aWtWmIVgXRuN9n5ck?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=PIQQSe)

Enlace al video About-the-Team en YouTube: [https://www.youtube.com/watch?v=oVww3F1rIII](https://www.youtube.com/watch?v=oVww3F1rIII)



<div style="page-break-after: always;"></div>

## Anexo B

**Videos de exposiciones**

Enlace al video de exposición AV1: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDCsoPNGUqFRprILkG3WFMaAQpymOwlq8gjK6qwOCvKCbo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=5zRtRI](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQDCsoPNGUqFRprILkG3WFMaAQpymOwlq8gjK6qwOCvKCbo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=5zRtRI)

Enlace al video de exposición TB1: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQC7-9lfjgHpQ4bt-_6qzEckAakmUPUCAoJjSVcUw-FifaQ?e=XQGhZZ](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202423973_upc_edu_pe/IQC7-9lfjgHpQ4bt-_6qzEckAakmUPUCAoJjSVcUw-FifaQ?e=XQGhZZ)

Enlace al video de exposición TB2: [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQAt7TfqARSDQr3UrGIQVUIFAY2I8oYI_FcIDJLa-cRrya0?e=Ntdd2y&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312912_upc_edu_pe/IQAt7TfqARSDQr3UrGIQVUIFAY2I8oYI_FcIDJLa-cRrya0?e=Ntdd2y&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
