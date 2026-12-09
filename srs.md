# Documento de Especificación de Requisitos de Software (SRS)
## Aplicación de Asistencia Docente para la Generación de Guías y Planificaciones

---

**Versión:** 1.0
**Fecha:** 2026-11-03
**Estado:** Borrador
**Estándar de referencia:** IEEE 830 / ISO/IEC/IEEE 29148

---

## Tabla de Contenidos

1. [Introducción](#1-introducción)
2. [Descripción General](#2-descripción-general)
3. [Requisitos Específicos](#3-requisitos-específicos)
4. [Requisitos de Interfaz Externa](#4-requisitos-de-interfaz-externa)
5. [Requisitos No Funcionales](#5-requisitos-no-funcionales)
6. [Restricciones, Supuestos y Dependencias](#6-restricciones-supuestos-y-dependencias)
7. [Apéndices](#7-apéndices)

---

## 1. Introducción

### 1.1 Propósito

El presente documento especifica los requisitos funcionales y no funcionales de una aplicación de asistencia docente cuyo objetivo es facilitar a los profesores la creación de **guías de aprendizaje** y **planificaciones** mediante el uso de un Modelo de Lenguaje de Gran Escala (LLM), accedido a través de la plataforma **OpenRouter**.

Este documento está dirigido a:

- **Desarrolladores** responsables de la implementación.
- **Diseñadores de producto y UX.**
- **Docentes** que participen en la validación del prototipo.
- **Interesados** en la evaluación del proyecto.

### 1.2 Alcance

La aplicación permitirá a los docentes:

- Generar **guías de aprendizaje** en formato Word, adaptadas al curso (1° básico a 4° medio) y a la unidad curricular seleccionada, con estilo y estética diferenciada según el nivel.
- Generar **planificaciones** docentes simples a partir de instrucciones libres.
- Almacenar automáticamente un **respaldo en Markdown** de cada documento generado, organizado por carpetas.

**Fuera del alcance de esta versión:**

- Gestión de usuarios y autenticación multiusuario.
- Edición colaborativa en tiempo real.
- Corrección automática de guías generadas.
- Integración con plataformas de gestión escolar (LMS).

### 1.3 Definiciones y Acrónimos

| Término | Definición |
| :--- | :--- |
| **LLM** | *Large Language Model*. Modelo de lenguaje de gran escala. |
| **OpenRouter** | Plataforma intermediaria que unifica el acceso a múltiples modelos de LLM mediante una API compatible con el SDK de OpenAI. |
| **Guía** | Documento pedagógico de trabajo para el estudiante. |
| **Planificación** | Documento pedagógico de planificación docente. |
| **Currículum** | Conjunto de contenidos oficiales definidos por el Ministerio de Educación de Chile. |
| **Prompt de sistema** | Instrucción inicial que define el rol y comportamiento del LLM. |
| **Markdown (.md)** | Formato de texto plano con marcado ligero. |
| **Tier gratuito** | Nivel de uso sin costo de un servicio, sujeto a límites. |

### 1.4 Referencias

- IEEE 830-1998: *Recommended Practice for Software Requirements Specifications*.
- ISO/IEC/IEEE 29148:2018: *Systems and software engineering — Life cycle processes — Requirements engineering*.
- Currículum Nacional del Ministerio de Educación de Chile (Bases Curriculares).
- Documentación oficial de OpenRouter: <https://openrouter.ai/docs>

### 1.5 Visión General del Documento

La Sección 2 describe el producto, sus funciones principales, los usuarios objetivo y las restricciones generales. La Sección 3 detalla los requisitos funcionales por módulo. La Sección 4 especifica las interfaces externas. La Sección 5 cubre los requisitos no funcionales. La Sección 6 resume restricciones, supuestos y dependencias. La Sección 7 incluye apéndices de apoyo.

---

## 2. Descripción General

### 2.1 Perspectiva del Producto

La aplicación es una herramienta de escritorio o web (a definir en fase de diseño técnico) orientada a docentes de educación escolar en Chile. Se apoya en un LLM accedido remotamente vía la API de **OpenRouter**, el cual actúa como motor de generación de contenido textual y estructurado.

El sistema se compone de tres capas conceptuales:

1. **Capa de presentación:** interfaz con pestañas para generación de guías y planificaciones.
2. **Capa de orquestación:** construcción de prompts, envío de solicitudes a OpenRouter, procesamiento de respuestas y generación de archivos.
3. **Capa de persistencia:** almacenamiento local de archivos `.docx` generados y sus respaldos `.md` en una estructura de carpetas.

### 2.2 Funciones Principales del Producto

| ID | Función | Descripción breve |
| :--- | :--- | :--- |
| **F-01** | Generación de guías | Crear guías Word según curso, unidad y especificaciones del docente. |
| **F-02** | Generación de planificaciones | Crear planificaciones docentes simples a partir de instrucciones libres. |
| **F-03** | Selección de curso | Escoger entre 1° básico y 4° medio. |
| **F-04** | Selección de unidad | Escoger unidad curricular según curso. |
| **F-05** | Especificaciones adicionales | Añadir indicaciones libres al proceso de generación. |
| **F-06** | Estilo por curso | Aplicar estética diferenciada según nivel (color/imágenes vs. blanco y negro). |
| **F-07** | Exportación a Word | Generar archivo `.docx` descargable. |
| **F-08** | Respaldo en Markdown | Guardar versión `.md` sin imágenes, agrupada por carpetas. |

### 2.3 Características de los Usuarios

| Tipo de usuario | Descripción | Nivel técnico esperado |
| :--- | :--- | :--- |
| **Docente de educación básica** | Profesor de 1° a 8° básico. | Básico |
| **Docente de educación media** | Profesor de 1° a 4° medio. | Básico |
| **Administrador / desarrollador** | Responsable de configuración y mantenimiento. | Avanzado |

### 2.4 Restricciones Generales

- El LLM se accede **exclusivamente** mediante la API de **OpenRouter**.
- Se utilizará **un solo modelo** durante la fase de prototipo, seleccionado del catálogo de modelos gratuitos de OpenRouter.
- El **tier gratuito** de OpenRouter impone límites: **20 peticiones por minuto** y **50 peticiones por día** (ampliable a **1,000 peticiones/día** si el usuario compra al menos **$10 USD** en créditos).
- La suscripción a ChatGPT **no otorga acceso a la API**; son productos y facturaciones independientes.
- Las guías generadas para **1° a 4° básico** deben ser **a color** con **imágenes llamativas**, aumentando la cantidad de imágenes cuanto menor sea el curso.
- Las guías para **5° básico en adelante** deben ser en **blanco y negro**, con menor presencia o ausencia de imágenes.
- Todos los documentos generados deben tener un **respaldo en Markdown** sin imágenes.

### 2.5 Supuestos y Dependencias

- El LLM tendrá acceso al **currículum de contenidos del Gobierno de Chile**, ya sea mediante documentos integrados en el prompt o mediante navegación web (**decisión pendiente**).
- El usuario dispone de conexión a Internet.
- OpenRouter mantiene disponible al menos un modelo gratuito compatible con las necesidades del proyecto.
- La generación de imágenes (si se requiere) se resolverá mediante servicios adicionales, ya que los modelos de texto de OpenRouter **no generan imágenes**.

---

## 3. Requisitos Específicos

### 3.1 Requisitos Funcionales

#### 3.1.1 Módulo: Navegación Principal

| ID | Requisito | Prioridad |
| :--- | :--- | :--- |
| **RF-01** | La aplicación debe presentar una interfaz con al menos **dos pestañas principales**: "Generar Guías" y "Hacer Planificaciones". | Alta |
| **RF-02** | El usuario debe poder alternar entre pestañas sin pérdida del estado de los formularios (salvo que se reinicie la app). | Media |

#### 3.1.2 Módulo: Generación de Guías

| ID | Requisito | Prioridad |
| :--- | :--- | :--- |
| **RF-03** | La pestaña "Generar Guías" debe incluir un **selector de curso** con las opciones: 1° básico, 2° básico, 3° básico, 4° básico, 5° básico, 6° básico, 7° básico, 8° básico, 1° medio, 2° medio, 3° medio, 4° medio. | Alta |
| **RF-04** | La pestaña debe incluir un **selector de unidad** cuyas opciones dependan del curso seleccionado. | Alta |
| **RF-05** | La pestaña debe incluir una **casilla de texto libre** para que el docente añada especificaciones adicionales (ej.: usar solo cierto contenido, agregar enlaces, etc.). | Alta |
| **RF-06** | Al presionar el botón de generación, la app debe construir y enviar un *prompt* al LLM vía OpenRouter, incorporando: curso, unidad, especificaciones del docente y las instrucciones de estilo correspondientes al curso. | Alta |
| **RF-07** | El LLM debe disponer de instrucciones específicas por curso en su **prompt de sistema** para determinar el estilo, la estética y el nivel de complejidad del contenido. | Alta |
| **RF-08** | La aplicación debe generar el documento resultante en **formato Word (.docx)**. | Alta |
| **RF-09** | Para los cursos **1° a 4° básico**, la guía debe ser **a color** e incluir **imágenes llamativas**; la cantidad de imágenes debe ser mayor cuanto menor sea el curso. | Alta |
| **RF-10** | Para los cursos **5° básico a 4° medio**, la guía debe ser en **blanco y negro**, sin imágenes o con presencia mínima. | Alta |
| **RF-11** | La generación de contenido debe basarse en el **currículum oficial del Gobierno de Chile** para la unidad seleccionada. | Alta |
| **RF-12** | La app debe mostrar al usuario un **indicador de progreso** mientras se genera el documento. | Media |
| **RF-13** | La app debe notificar al usuario en caso de error (fallo de red, límite de peticiones excedido, error del modelo) con un mensaje claro y accionable. | Alta |

#### 3.1.3 Módulo: Generación de Planificaciones

| ID | Requisito | Prioridad |
| :--- | :--- | :--- |
| **RF-14** | La pestaña "Hacer Planificaciones" debe incluir una **casilla de texto** donde el docente describa cómo desea la planificación generada. | Alta |
| **RF-15** | Al presionar el botón de generación, la app debe enviar un *prompt* al LLM vía OpenRouter con las instrucciones del docente. | Alta |
| **RF-16** | La planificación resultante debe presentarse en un formato legible (texto estructurado o documento descargable). | Alta |
| **RF-17** | El modo de planificación será **sencillo** en esta versión (una sola casilla de entrada). | Alta |

#### 3.1.4 Módulo: Persistencia

| ID | Requisito | Prioridad |
| :--- | :--- | :--- |
| **RF-18** | Cada documento generado (guía o planificación) debe guardarse como respaldo en **formato Markdown (.md)**. | Alta |
| **RF-19** | El respaldo `.md` **no debe incluir imágenes**. | Alta |
| **RF-20** | Los archivos `.md` deben organizarse en **carpetas** (por ejemplo, por curso y por tipo de documento). | Media |
| **RF-21** | Los archivos Word (.docx) y Markdown (.md) deben quedar accesibles al usuario en el sistema de archivos local. | Alta |

#### 3.1.5 Módulo: Integración con LLM (OpenRouter)

| ID | Requisito | Prioridad |
| :--- | :--- | :--- |
| **RF-22** | La aplicación debe autenticarse con OpenRouter mediante una **API Key** configurable. | Alta |
| **RF-23** | La aplicación debe permitir **seleccionar el modelo** de OpenRouter desde configuración, con un valor por defecto gratuito (ej.: `Nemotron 30B (free)`). | Media |
| **RF-24** | La aplicación debe respetar los **límites del tier gratuito** (20 RPM, 50 peticiones/día) y gestionar los errores `429` (Too Many Requests) adecuadamente. | Alta |
| **RF-25** | La aplicación debe registrar en un **log local** las peticiones realizadas para facilitar la depuración. | Media |

### 3.2 Requisitos de Datos

| ID | Requisito |
| :--- | :--- |
| **RD-01** | El sistema debe mantener un catálogo local (JSON u otro) que relacione **curso → unidades curriculares**. |
| **RD-02** | El sistema debe almacenar los **prompts de sistema por curso** en archivos de configuración editables. |
| **RD-03** | El sistema debe almacenar la **API Key** de OpenRouter de forma segura (variable de entorno o almacén de credenciales del SO). |

---

## 4. Requisitos de Interfaz Externa

### 4.1 Interfaz de Usuario

- Interfaz gráfica con dos pestañas principales.
- Controles: selectores desplegables (curso, unidad), área de texto, botón de generación, indicador de progreso y área de notificaciones.
- Idioma de la interfaz: **español (Chile)**.
- Diseño responsivo (si se implementa como web) o adaptable a distintas resoluciones (si es escritorio).

### 4.2 Interfaz de Hardware

- No se requieren dispositivos especiales.
- Se recomienda al menos **4 GB de RAM** y conexión a Internet estable.

### 4.3 Interfaz de Software

| Interfaz | Descripción |
| :--- | :--- |
| **OpenRouter API** | Endpoint HTTPS compatible con el SDK de OpenAI. Autenticación por Bearer Token. |
| **Generador de .docx** | Librería local (ej.: `python-docx`, `docx` en Node.js). |
| **Generador de .md** | Funcionalidad nativa del lenguaje de implementación. |
| **Sistema de archivos** | Escritura en carpetas locales del usuario. |
| **Servicio de imágenes** | *(Pendiente)* Servicio externo para generar imágenes cuando se requiera en guías de 1° a 4° básico. |

### 4.4 Interfaz de Comunicaciones

- Protocolo: **HTTPS**.
- Formato de intercambio: **JSON**.
- Compatibilidad con el SDK de OpenAI (`/v1/chat/completions`).

---

## 5. Requisitos No Funcionales

### 5.1 Rendimiento

| ID | Requisito |
| :--- | :--- |
| **RNF-01** | La generación de una guía o planificación debe completarse en un tiempo razonable (dependiente del modelo, típicamente bajo 60 segundos). |
| **RNF-02** | La interfaz debe responder a las interacciones del usuario en menos de **200 ms**. |
| **RNF-03** | La app debe gestionar las colas de peticiones cuando se alcance el límite de 20 RPM. |

### 5.2 Seguridad

| ID | Requisito |
| :--- | :--- |
| **RNF-04** | La API Key de OpenRouter no debe quedar expuesta en el código fuente ni en los logs. |
| **RNF-05** | No se deben enviar datos personales de estudiantes ni del docente al LLM. |
| **RNF-06** | Las comunicaciones con OpenRouter deben usar TLS. |

### 5.3 Usabilidad

| ID | Requisito |
| :--- | :--- |
| **RNF-07** | La interfaz debe ser comprensible para un docente sin formación técnica en menos de **5 minutos**. |
| **RNF-08** | Los mensajes de error deben ser claros y sugerir acciones correctivas. |

### 5.4 Fiabilidad y Disponibilidad

| ID | Requisito |
| :--- | :--- |
| **RNF-09** | La app debe manejar cortes de red con reintentos controlados y mensajes al usuario. |
| **RNF-10** | Si el modelo seleccionado no está disponible, la app debe informar y sugerir alternativas. |

### 5.5 Mantenibilidad

| ID | Requisito |
| :--- | :--- |
| **RNF-11** | Los prompts de sistema por curso deben ser **editables sin recompilar** la aplicación (archivos de configuración). |
| **RNF-12** | El código debe estar modularizado por responsabilidades (UI, orquestación, persistencia, integración LLM). |

### 5.6 Portabilidad

| ID | Requisito |
| :--- | :--- |
| **RNF-13** | La app debe poder ejecutarse en **Windows, macOS y Linux** (si es de escritorio) o en navegadores modernos (si es web). |

### 5.7 Costo

| ID | Requisito |
| :--- | :--- |
| **RNF-14** | La fase de prototipo debe operar **sin costos de API**, usando modelos gratuitos de OpenRouter. |
| **RNF-15** | La app debe advertir al usuario cuando esté próximo a agotar el límite diario gratuito. |

---

## 6. Restricciones, Supuestos y Dependencias

### 6.1 Restricciones

1. El LLM se accede únicamente vía **OpenRouter**.
2. Se utiliza **un solo modelo** durante el prototipo.
3. Límites del tier gratuito: **20 RPM** y **50 peticiones/día** (hasta 1,000 si se compran créditos).
4. El formato de salida principal es **Word (.docx)**, con respaldo **Markdown (.md)** sin imágenes.
5. La suscripción a ChatGPT **no** otorga acceso a la API.
6. Los modelos de texto de OpenRouter **no generan imágenes**; se requiere un servicio adicional si se desean ilustraciones reales.

### 6.2 Supuestos

- El usuario tiene conexión a Internet.
- El currículum chileno se podrá incorporar al prompt o consultar en línea (decisión pendiente).
- El docente comprende el propósito de los campos del formulario.

### 6.3 Dependencias

- Disponibilidad de la API de OpenRouter y de sus modelos gratuitos.
- Disponibilidad del currículum oficial del MINEDUC en formato accesible.
- Disponibilidad de un servicio externo para generación de imágenes (si se requiere).

### 6.4 Decisiones Pendientes

| ID | Decisión pendiente |
| :--- | :--- |
| **DP-01** | Mecanismo de acceso al currículum (documentos embebidos vs. navegación web). |
| **DP-02** | Servicio externo para generación de imágenes. |
| **DP-03** | Modelo exacto de OpenRouter a utilizar. |
| **DP-04** | Plataforma objetivo (escritorio vs. web). |
| **DP-05** | Estrategia de empaquetado y distribución. |

---

## 7. Apéndices

### 7.1 Apéndice A — Glosario Extendido

- **NIM:** *NVIDIA Inference Microservices*, catálogo de modelos de NVIDIA.
- **Free tier:** Nivel de uso sin costo, sujeto a límites.
- **.docx:** Formato de documento de Microsoft Word.
- **Currículum MINEDUC:** Bases Curriculares oficiales del Ministerio de Educación de Chile.

### 7.2 Apéndice B — Catálogo Inicial de Cursos y Unidades

> *A completar en fase de diseño detallado.*

| Curso | Unidad 1 | Unidad 2 | ... |
| :--- | :--- | :--- | :--- |
| 1° básico | *pendiente* | *pendiente* | ... |
| ... | ... | ... | ... |
| 4° medio | *pendiente* | *pendiente* | ... |

### 7.3 Apéndice C — Prompts de Sistema por Curso

> *A completar en fase de diseño detallado.*

- **Prompt 1° básico:** enfoque en color, abundantes imágenes, lenguaje simple, actividades concretas.
- **Prompt 4° básico:** color con imágenes, lenguaje más estructurado.
- **Prompt 5° básico:** blanco y negro, sin imágenes, mayor densidad textual.
- **Prompt 4° medio:** blanco y negro, alta densidad, foco en análisis y contenido curricular avanzado.

### 7.4 Apéndice D — Historias de Usuario

| ID | Historia | Prioridad |
| :--- | :--- | :--- |
| **HU-01** | Como docente, quiero seleccionar el curso y la unidad para generar una guía adecuada a mi clase. | Alta |
| **HU-02** | Como docente, quiero añadir indicaciones específicas para personalizar el contenido de la guía. | Alta |
| **HU-03** | Como docente, quiero descargar la guía en Word para imprimirla o compartirla. | Alta |
| **HU-04** | Como docente, quiero generar una planificación a partir de una descripción libre. | Alta |
| **HU-05** | Como administrador, quiero revisar los respaldos `.md` de las guías generadas. | Media |

### 7.5 Apéndice E — Matriz de Trazabilidad

| Requisito | Historia de Usuario | Módulo |
| :--- | :--- | :--- |
| RF-03 | HU-01 | Generación de Guías |
| RF-04 | HU-01 | Generación de Guías |
| RF-05 | HU-02 | Generación de Guías |
| RF-08 | HU-03 | Generación de Guías |
| RF-15 | HU-04 | Planificaciones |
| RF-18 | HU-05 | Persistencia |

---

**Fin del documento.**
