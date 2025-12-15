# Presentación: Introducción a Spec-Driven Development (SDD)

---

## Diapositiva 1: Título

**Spec-Driven Development (SDD)**

*Un enfoque práctico para alinear negocio y tecnología*

**Ponente:** Gabriel Noguera
**Fecha:** 15/12/2025

---

## Diapositiva 2: ¿Qué es SDD? El Contrato

**SDD es un contrato exhaustivo que define cómo debe comportarse un sistema ANTES de iniciar su desarrollo.**

*   **El Problema:** Ambigüedad, malentendidos y cambios constantes.
*   **La Solución:** Un acuerdo claro y compartido entre todas las partes interesadas (negocio, desarrollo, QA).

En la práctica, especialistas de negocio y tecnología colaboran para crear especificaciones detalladas que guían todo el proceso.

---

## Diapositiva 3: ¿Cuándo necesito SDD?

**Casos de uso ideales:**

*   **Tareas vagas en Jira:** Cuando las descripciones son insuficientes para empezar a programar.
*   **Desalineación de expectativas:** Cuando lo que se entrega no es lo que negocio esperaba.
*   **Alta tasa de cambios:** Para gestionar el alcance de forma controlada.
*   **Equipos con distintos niveles de experiencia:** Para estandarizar la definición de requisitos.

---

## Diapositiva 4: Beneficios Clave

*   **Alineación Clara:** Todos (negocio, desarrollo, QA) trabajan sobre la misma definición de éxito.
*   **Reducción de Errores:** Se minimizan los malentendidos y la necesidad de rehacer trabajo.
*   **Mejora de la Calidad:** El software se construye sobre una base de requisitos sólida y validada.
*   **Colaboración Facilitada:** Proporciona un lenguaje común para equipos multidisciplinarios.
*   **Transparencia y Responsabilidad:** Las decisiones y los requisitos quedan documentados y son visibles para todos.

---

## Diapositiva 5: Ecosistema de Herramientas SDD

Existen varios frameworks para aplicar SDD, cada uno con un enfoque distinto:

*   **Kiro (`kiro.tech`):** La herramienta pionera. Enfocada en un ciclo de `preguntar -> validar -> documentar -> automatizar`. Muy rigurosa.
*   **GitHub Spec-Kit:** Un repositorio con plantillas y ejemplos. Ideal para estandarizar el arranque de proyectos nuevos desde cero.
*   **OpenSpec (`openspec.io`):** Un enfoque flexible (real o conceptual) para gestionar especificaciones tanto en proyectos nuevos como en funcionalidades dentro de proyectos ya existentes (legacy).

---

## Diapositiva 6: Pasos Previos a la Especificación

Antes de escribir la primera spec, es crucial:

1.  **Identificar a los Interesados Clave:** (Negocio, Desarrollo, QA, Usuarios Finales).
2.  **Recopilar Requisitos Iniciales:** ¿Cuál es la visión general?
3.  **Definir Objetivos Claros y Medibles:** ¿Qué significa "éxito" para este proyecto?
4.  **Establecer un Plan de Comunicación:** ¿Cómo y cuándo nos sincronizaremos?
5.  **Capacitar al Equipo:** Asegurarse de que todos entiendan la metodología SDD.

---

## Diapositiva 7: Anatomía de una Especificación (Ejemplo Real - Parte 1)

**Título:** Generador de Contenido Educativo con IA

**Descripción:** Un agente de IA que genera automáticamente material educativo.

**Requisitos Funcionales:**
*   Aceptar un tema como entrada.
*   Generar un índice/syllabus del curso.
*   Crear contenido detallado para cada lección.
*   Incluir ejercicios prácticos.

**Requisitos No Funcionales:**
*   Integrarse con fuentes externas (web, PDFs).
*   Ser escalable y seguro.

---

## Diapositiva 8: Anatomía de una Especificación (Ejemplo Real - Parte 2)

**Criterios de Aceptación (Definition of Done):**
*   El contenido generado debe ser relevante y coherente.
*   El contenido debe ser aprobado por un experto en la materia.
*   El sistema debe cumplir los estándares de calidad de la organización.

**Flujo de Trabajo (Workflow):**
1.  Usuario proporciona un tema.
2.  Sistema procesa y accede a fuentes.
3.  Sistema genera syllabus.
4.  Sistema genera contenido de lecciones y ejercicios.
5.  Usuario revisa y aprueba.

---

## Diapositiva 9: Anatomía de una Especificación (Ejemplo Real - Parte 3)

**Roles y Responsabilidades:**
*   **Usuario:** Proporciona el tema, revisa el contenido.
*   **Desarrollador:** Implementa el sistema según la spec.
*   **Experto en la Materia:** Valida la calidad del contenido.
*   **QA:** Asegura que el sistema cumple los requisitos.

**Herramientas:**
*   **Gestión de Specs:** OpenSpec / Kiro / Markdown en Git.
*   **Control de Versiones:** GitHub.
*   **Generación de Contenido:** Herramientas de IA (Modelos LLM).

---

## Diapositiva 10: Conclusión y Próximos Pasos

**SDD no es más burocracia, es una herramienta para construir mejor y más rápido, reduciendo la fricción y los errores.**

**Próximos Pasos:**
*   Seleccionar un proyecto piloto.
*   Realizar un taller práctico para definir la primera especificación.
*   Integrar el proceso de SDD en el flujo de trabajo ágil existente.

**¿Preguntas?**
