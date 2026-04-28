# Plantilla de Propuesta de Tarea (GitHub Classroom)

## 1) Título de la Práctica Temática

**Diseña un título claro y específico para tu práctica pequeña.**

Ejemplos de referencia:
- Mini Toolkit en ARM64
- Asistente de Estudio en Terminal
- Reporteador de Información del Sistema
- Organizador de Archivos
- Juego de Aprendizaje en Línea de Comandos

> **Tu título propuesto:** `_________________________________________`

---

## 2) Descripción General

En esta actividad **vas a diseñar la propuesta de un proyecto pequeño**, priorizando la **documentación, planeación y justificación técnica** antes de implementar mucho código.

Debes seleccionar **un solo lenguaje principal** para tu práctica:
- ARM64 Assembly
- C
- Python
- Bash

> **Nota importante sobre ARM64 Assembly:** úsalo únicamente si tu programa será **muy pequeño** (por ejemplo: operaciones básicas, manejo simple de argumentos, lectura/escritura elemental en terminal).

La meta es que el proyecto sea viable para desarrollarse con recursos limitados (por ejemplo, uso gratuito de asistentes de IA con límites), por lo que debes evitar alcance excesivo y dependencias complejas.

---

## 3) Entregables del Estudiante

Tu repositorio debe incluir, como mínimo:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Directorios opcionales:
- `src/`
- `scripts/`
- `tests/`

---

## 4) Estructura Recomendada del Repositorio

Usa esta estructura base (ajústala solo si lo justificas):

```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

---

## 5) Instrucciones de Desarrollo de la Propuesta

### 5.1 Alcance obligatorio (proyecto pequeño)

Tu propuesta **debe ser acotada**. El resultado esperado es un prototipo funcional simple o una base mínima demostrable.

Incluye explícitamente:
- Qué **sí** va a hacer tu práctica.
- Qué **no** va a hacer (límites claros).
- Tiempo estimado de desarrollo (horas o sesiones).

### 5.2 Restricciones técnicas

Para esta actividad, **evita**:
- Frameworks grandes.
- APIs de pago.
- Bases de datos complejas.
- Servicios en la nube.
- Contenedores (Docker, Kubernetes, etc.).
- Dependencias difíciles de instalar.

### 5.3 Enfoque académico

Se evaluará más la calidad de tu **documentación y argumentación** que la cantidad de código.

---

## 6) Contenido Mínimo de Cada Documento

### `README.md`
Debe incluir:
1. Nombre del proyecto.
2. Resumen de 5–8 líneas.
3. Lenguaje principal elegido y justificación breve.
4. Instrucciones básicas de ejecución (aunque sea preliminar).
5. Estructura de carpetas (resumen).
6. Estado del proyecto (propuesta, prototipo, etc.).

---

### `docs/propuesta.md`
Debe incluir:
1. **Título del proyecto.**
2. **Problema que resuelve** (contexto real o académico).
3. **Objetivo general** y 2–4 objetivos específicos.
4. **Alcance y límites** del proyecto.
5. **Lenguaje principal** (ARM64/C/Python/Bash) y justificación técnica.
6. **Requerimientos mínimos** (SO, compilador/intérprete, versiones).
7. **Cronograma breve** (por etapas).

---

### `docs/caso_de_uso.md`
Debe incluir:
1. Actor principal (quién usa el sistema).
2. Necesidad del usuario.
3. Flujo principal paso a paso.
4. Entradas esperadas.
5. Salidas esperadas.
6. Manejo básico de errores.
7. Ejemplo narrado de ejecución.

---

### `docs/estructura_repositorio.md`
Debe incluir:
1. Árbol del repositorio (actual o planeado).
2. Propósito de cada carpeta/archivo.
3. Convenciones de nombres.
4. Estrategia de organización de scripts, código y pruebas.

---

### `docs/plan_de_pruebas.md`
Debe incluir:
1. Objetivo de pruebas.
2. Tipos de prueba (mínimo: casos funcionales manuales).
3. Tabla con al menos 5 casos de prueba:
   - ID
   - Descripción
   - Entrada
   - Resultado esperado
   - Resultado obtenido (inicialmente puede decir “pendiente”)
4. Criterios de aceptación mínimos.

---

## 7) Guía para Elegir Lenguaje Principal

- **Bash:** ideal para automatización de archivos y tareas de terminal.
- **Python:** ideal para scripts claros, parseo de texto y lógica general sencilla.
- **C:** ideal para practicar control de memoria, rendimiento básico y estructura formal.
- **ARM64 Assembly:** recomendable solo para ejercicios muy puntuales y pequeños.

> Recomendación docente: si dudas entre opciones, elige **Python o Bash** para mantener el alcance controlado.

---

## 8) Criterios de Evaluación (Rúbrica sugerida)

1. **Calidad de la propuesta (30%)**
   - Claridad del problema, objetivos y alcance.
2. **Caso de uso (20%)**
   - Coherencia del flujo, entradas/salidas y manejo de errores.
3. **Estructura del repositorio (20%)**
   - Orden, consistencia y justificación de archivos/directorios.
4. **Plan de pruebas (20%)**
   - Cobertura básica, trazabilidad y criterios de aceptación.
5. **Comunicación técnica en README (10%)**
   - Claridad, redacción y facilidad de uso para terceros.

---

## 9) Checklist de Entrega

Marca con `x` al finalizar:

- [ ] Definí un título claro y acotado.
- [ ] Elegí un lenguaje principal y lo justifiqué.
- [ ] Delimité lo que sí/no hará el proyecto.
- [ ] Completé `docs/propuesta.md`.
- [ ] Completé `docs/caso_de_uso.md`.
- [ ] Completé `docs/estructura_repositorio.md`.
- [ ] Completé `docs/plan_de_pruebas.md` con al menos 5 casos.
- [ ] Actualicé `README.md` con instrucciones básicas.
- [ ] Verifiqué que el repositorio mantiene una estructura limpia.

---

## 10) Entrega en GitHub Classroom

1. Acepta la asignación en GitHub Classroom.
2. Trabaja directamente en tu repositorio asignado.
3. Realiza commits con mensajes descriptivos.
4. Entrega en la fecha indicada por el docente.

Formato sugerido para commits:
- `docs: propuesta inicial del proyecto`
- `docs: caso de uso y flujo principal`
- `docs: plan de pruebas con casos base`

---

## 11) Ejemplos de Alcance Correcto (referencia rápida)

- Script que organiza archivos por extensión en carpetas.
- Programa que genera un reporte básico de CPU/memoria/disco.
- Herramienta de estudio en terminal con preguntas y respuestas.
- Utilidad mínima para convertir formatos simples de texto.

> Si tu idea requiere más de una semana de trabajo individual o muchas dependencias, **reduce alcance**.
