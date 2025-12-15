# Guía Práctica del Taller: Creando un Agente con OpenSpec y Copilot

**Objetivo:** Construir un "Generador de Contenido Educativo" utilizando un flujo de trabajo Spec-Driven Development (SDD) simulado con el framework conceptual "OpenSpec" y ejecutado a través de un agente de IA (GitHub Copilot).

---

### **Paso 0: Preparación del Entorno (5 min)**

**Meta:** Asegurar que todos los participantes tengan la estructura de carpetas correcta.

**Acción:**
1.  Crear una carpeta raíz para el proyecto: `educaedu-content-generator`.
2.  Dentro, crear las siguientes carpetas:
    *   `specs/` (Aquí vivirán nuestras especificaciones)
    *   `src/` (Aquí irá el código generado)
    *   `tests/` (Aquí irán las pruebas)
    *   `docs/` (Para la documentación)

---

### **Paso 1: `openspec init` - Definir la Especificación Inicial (20 min)**

**Meta:** Crear el "contrato" o la especificación raíz del agente. Este es el documento más importante que guiará todo el desarrollo. Se genera solo a partir de la tarea definida.


- Revisar el `AGENT_SPEC.md` generado con el equipo. **Este es el momento de alinear expectativas.** ¿Falta algo? ¿Hay ambigüedades?

---

### **Paso 2: `/openspec-proposal` - Generar el Plan de Implementación (15 min)**

**Meta:** Traducir la especificación en un plan técnico accionable.


3.  Guardar este plan en la raíz del proyecto. Ahora tenemos una hoja de ruta clara para la codificación.

---

### **Paso 3: `/openspec-apply` - Generar el Código (25 min)**

**Meta:** Escribir el código base de la aplicación, siguiendo estrictamente el plan y la especificación.

**Acción:**
1.  Con los archivos `specs/AGENT_SPEC.md` y `IMPLEMENTATION_PLAN.md` abiertos para dar contexto al agente.
2.  Usar Copilot para generar cada archivo de código, uno por uno.

    > **Prompt para Copilot (ejemplo para un archivo):**
    > "OK, empecemos a codificar. Basándote en `IMPLEMENTATION_PLAN.md` y `AGENT_SPEC.md`, genera el código completo para el archivo `src/content_generator.py`. Asegúrate de incluir las clases, métodos, y la lógica descrita en el plan. Añade docstrings explicando qué hace cada función."

3.  Repetir este proceso para cada archivo definido en el plan de implementación (`main.py`, `source_connector.py`, etc.).
4.  Crear el archivo `requirements.txt` con las dependencias listadas en el plan.

---

### **Paso 4: `/openspec-tests` - Implementar Pruebas Automatizadas (15 min)**

**Meta:** Validar que el código generado cumple con los criterios de aceptación de la especificación.

**Acción:**
1.  Ahora, nos enfocamos en la carpeta `tests/`.
2.  Usar un prompt para generar pruebas unitarias para las funciones clave.

    > **Prompt para Copilot:**
    > "Ahora, crea pruebas automatizadas. Lee el archivo `src/content_generator.py` y la especificación en `specs/AGENT_SPEC.md`.
    >
    > Genera un archivo de pruebas `tests/test_content_generator.py` usando el framework `pytest`.
    >
    > Las pruebas deben validar los criterios de aceptación. Por ejemplo:
    > *   Una prueba que verifique que la función `generate_syllabus` retorna una estructura de diccionario correcta.
    > *   Una prueba que simule (con un mock) la entrada de un tema y verifique que el contenido generado no esté vacío.
    > *   Una prueba para manejar casos de error, como un tema inválido."

---

### **Paso 5: `/openspec-docs` - Generar Documentación (10 min)**

**Meta:** Crear documentación para el usuario final y para otros desarrolladores.

**Acción:**
1.  Finalmente, generar un `README.md` y otra documentación.

    > **Prompt para Copilot:**
    > "Tarea final: genera la documentación. Analiza todo el proyecto, incluyendo la especificación en `specs/AGENT_SPEC.md` y el código en `src/`.
    >
    > Crea un archivo `README.md` completo que explique:
    > *   Qué hace el proyecto.
    > *   Cómo instalar las dependencias (`pip install -r requirements.txt`).
    > *   Cómo ejecutar el generador (ej. `python src/main.py --topic 'IA en Marketing'`).
    > *   Una breve descripción de la arquitectura."

---

### **Anexo: Tabla Comparativa de Frameworks SDD**

A continuación, se presenta una tabla comparativa para ayudar a decidir qué enfoque de Spec-Driven Development (SDD) utilizar según el contexto del proyecto.

| Característica | Kiro | GitHub Spec-Kit | OpenSpec (Conceptual) |
| :--- | :--- | :--- | :--- |
| **Ideal para Proyectos Nuevos (Desde Cero)** | **Sí.** Permite establecer una base sólida de especificaciones desde el inicio. | **Excelente.** Es su principal caso de uso. Provee plantillas y una estructura pensada para arrancar un proyecto con SDD. | **Sí.** El flujo `/openspec-init` está diseñado para crear la especificación raíz de un proyecto nuevo. |
| **Ideal para Proyectos Existentes (Legacy / Nuevas Features)** | **Sí.** Se puede aplicar para definir especificaciones de nuevas funcionalidades o mejoras en un sistema ya existente. | **Menos ideal.** Aunque posible, su estructura está más orientada a proyectos nuevos. Adaptarlo a un legacy requiere más esfuerzo. | **Excelente.** Es su mayor fortaleza. Permite generar especificaciones "atómicas" para una tarea específica de Jira sin necesidad de redefinir todo el proyecto. |
| **Integración con Tableros (Jira, Trello, etc.)** | **Alta.** Su enfoque en documentar y validar requisitos se alinea bien con la gestión de tareas detalladas en tableros. | **Media.** No está directamente diseñado para ello, pero las especificaciones generadas pueden ser referenciadas desde las tareas. | **Alta.** El flujo de trabajo se adapta perfectamente a una tarea. Una "feature" en Jira se convierte en una nueva `AGENT_SPEC.md` a pequeña escala. |
| **Fortaleza Principal** | **Rigor y Automatización.** Enfocado en crear un "contrato" formal y exhaustivo antes de empezar. | **Estructura y Boilerplate.** Te da un esqueleto y plantillas para que no empieces de la nada. Ideal para estandarizar. | **Flexibilidad y Agilidad.** Permite aplicar SDD de forma granular y rápida a cualquier tarea, nueva o existente, usando agentes de IA. |
| **Mejor Usado Para...** | Proyectos complejos donde la alineación inicial entre negocio y desarrollo es crítica y se requiere un "contrato" muy detallado. | Estandarizar el arranque de todos los proyectos nuevos de una organización bajo los mismos principios de SDD. | Equipos que quieren adoptar SDD de forma incremental, aplicándolo a tareas específicas en proyectos nuevos o ya maduros. |

**Conclusión:**

*   Usa **GitHub Spec-Kit** cuando empieces un proyecto grande y quieras una estructura SDD robusta desde el día uno.
*   Usa **Kiro** cuando el principal problema a resolver sea la ambigüedad en los requisitos y necesites un proceso formal para validarlos antes de escribir una sola línea de código.
*   Usa el enfoque **OpenSpec** (guiado por IA) para introducir SDD en tu flujo de trabajo diario, tanto para features nuevas en proyectos legacy como para arrancar nuevos proyectos de forma ágil. Es ideal para equipos que ya usan agentes de IA y quieren darles un marco de trabajo más estructurado.