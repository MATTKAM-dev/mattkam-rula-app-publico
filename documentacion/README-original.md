> Documento original adaptado para exposición pública. Describe el proyecto privado; las referencias al código, archivos o despliegue no implican que estén incluidos aquí. Se omiten bloques técnicos, capturas y datos de contacto.

# MATTKAM RULA App

Implementación digital del método RULA (Rapid Upper Limb Assessment) para evaluación de riesgo ergonómico en miembros superiores, aplicada directamente en el puesto de trabajo. Sustituye la hoja de cálculo/formato en papel usado convencionalmente para este método, calculando el nivel de riesgo en el momento de la observación.

Desarrollada por Wilbis Andrés Camargo Peñaranda en el marco del proyecto de investigación de la Especialización en Seguridad y Salud en el Trabajo, Universidad de Pamplona (Cohorte XIII-1, 2026), aplicado en Productos Drucky.

**Desarrollo:** Wilbis Andrés Camargo Peñaranda

## Qué es el método RULA

RULA (Rapid Upper Limb Assessment) es un método de evaluación ergonómica que estima el nivel de riesgo de trastornos musculoesqueléticos asociado a la postura de miembros superiores durante una tarea. Se observa y puntúa la posición de brazo, antebrazo, muñeca, cuello, tronco y piernas; esas puntuaciones se combinan en dos tablas (A y B) para obtener un puntaje final que se traduce en un nivel de acción, desde "postura aceptable" hasta "se requieren cambios urgentes". Es uno de los métodos más usados en salud ocupacional para priorizar qué puestos de trabajo intervenir primero.

Esta app reemplaza el registro manual del método: el evaluador completa el formulario en el puesto de trabajo, la app calcula el puntaje y el nivel de riesgo automáticamente, y el resultado se guarda para consulta y exportación posterior.

## Estructura del proyecto

[El bloque técnico se conserva únicamente en el repositorio privado.]

## Stack técnico

| Componente | Tecnología | Justificación |
|---|---|---|
| Interfaz | React 19 + Vite 8 | Compilación rápida, sin configuración de bundler manual |
| Persistencia | Firebase Firestore | Base de datos NoSQL gestionada; capa gratuita cubre el volumen de un estudio académico sin necesidad de infraestructura propia |
| Autenticación | Firebase Authentication (Email/Password) | Restringe la consulta de evaluaciones guardadas al equipo investigador |
| Despliegue | Netlify, con integración continua desde GitHub | Cada `push` a `main` dispara build y publicación automática |

## Lógica de evaluación

El cálculo RULA sigue el árbol de puntuación estándar del método: postura de brazo, antebrazo, muñeca, cuello, tronco y piernas, combinadas en las tablas A y B para obtener el puntaje final y su nivel de acción asociado (1 a 4). El resultado queda asociado al registro y es exportable a PDF individual o en informe general.

## Arquitectura de acceso a datos

La aplicación separa dos operaciones sobre la colección `evaluaciones`:

- **Creación, lectura, actualización y borrado**: restringidos a usuarios autenticados (`request.auth != null`).
- Las reglas auditables están versionadas en `firestore.rules` y deben probarse y desplegarse en el proyecto Firebase correcto antes de usar datos reales.

## Instalación

[El bloque técnico se conserva únicamente en el repositorio privado.]

Complete `.env.local` con la configuración web del proyecto Firebase autorizado. El archivo real no se versiona; `.env.example` documenta únicamente los nombres de las variables requeridas.

## Despliegue

Configurado para build automático en Netlify:

[El bloque técnico se conserva únicamente en el repositorio privado.]

## Consideraciones de tratamiento de datos

Los datos recolectados corresponden a evaluaciones ergonómicas asociadas a trabajadores identificables y están sujetos a la Ley 1581 de 2012 (Colombia) y a los principios de la Resolución 8430 de 1993 para investigación en salud. Este repositorio contiene únicamente el código fuente de la aplicación; no incluye registros de evaluaciones reales.

## Estado para publicación y validación

El repositorio sigue en revisión. El motor RULA no debe emplearse para decisiones ergonómicas hasta resolver las diferencias documentadas en la revisión de publicación (referencia del proyecto original). Consulte también las advertencias de seguridad (referencia del proyecto original).

## Capturas de interfaz

Vistas de referencia del estado de revisión; no implican que la app esté desplegada en producción.

[Captura omitida en esta copia documental.]

[Captura omitida en esta copia documental.]

