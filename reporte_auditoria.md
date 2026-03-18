# Auditoría Heurística – Nequi

## 1. Resumen Ejecutivo

En esta auditoría heurística se evaluó la aplicación Nequi con el objetivo de identificar posibles problemas de usabilidad en tres flujos principales: registro, envío de dinero y consulta de movimientos. La evaluación se realizó el 17 de marzo de 2026.

En total se identificaron 10 hallazgos, distribuidos en diferentes pantallas y asociados a varias heurísticas de usabilidad. En general, la aplicación presenta una buena experiencia de usuario, con una interfaz clara, ordenada y fácil de entender. Sin embargo, se detectaron oportunidades de mejora relacionadas principalmente con la eficiencia de uso y la claridad en algunos procesos.

El hallazgo más crítico está relacionado con la falta de retroalimentación clara en ciertos momentos del flujo, lo que puede generar dudas en el usuario sobre si una acción se completó correctamente. Como recomendación principal, se sugiere mejorar los mensajes y confirmaciones en acciones clave, para brindar mayor seguridad y confianza al usuario durante la interacción.

---

## 2. Metodología

Para realizar esta auditoría, se utilizó el método de evaluación heurística basado en las 10 heurísticas de usabilidad de Nielsen. Se definieron tres flujos principales dentro de la aplicación:

- Flujo A: Registro de usuario
- Flujo B: Envío de dinero
- Flujo C: Consulta de movimientos

Cada flujo fue recorrido al menos dos veces. En la primera se evaluó la experiencia como usuario normal, y en la segunda se analizaron detalladamente las pantallas para identificar posibles problemas de usabilidad.

Se utilizaron herramientas como

- git y github
- Visual Studio
- Chrome
- capturas de pantalla (almacenadas en la carpeta `/evidencias/`) y observación directa del comportamiento de la aplicación.

---

## 3. Hallazgos por Flujo

### Flujo A – Registro

Durante el proceso de registro se identificaron algunos puntos donde la información podría ser más clara para el usuario. En ciertos campos, los mensajes de error no aparecen de inmediato o no son lo suficientemente descriptivos, lo que puede generar confusión al momento de completar el formulario.

También se evidenció que algunos requisitos no son visibles desde el inicio, obligando al usuario a corregir después de intentar avanzar.

---

### Flujo B – Envío de dinero

El proceso de envío de dinero es funcional y claro, pero presenta una oportunidad de mejora en cuanto a eficiencia. El usuario debe pasar por varios pasos antes de completar la acción, lo que puede resultar repetitivo para quienes realizan esta tarea con frecuencia.

Además, en algunos momentos del proceso, la confirmación visual podría ser más evidente para reforzar la seguridad de la acción realizada.

---

### Flujo C – Consulta de movimientos

El historial de movimientos es claro y bien organizado, mostrando información importante como montos y destinatarios. Sin embargo, se identificó que la aplicación no permite personalizar la visualización o accesos rápidos, lo que limita la eficiencia para usuarios más avanzados.

También se puede mejorar la forma en que se presentan ciertos detalles para facilitar una lectura aún más rápida.

---

## 4. Tabla de Priorización

| Prioridad | ID   | Heurística                         | Severidad | Impacto en usuario                                                       | Recomendación                                                               |
| --------- | ---- | ---------------------------------- | --------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| 1         | H1-A | Visibilidad del estado del sistema | 3         | El usuario puede no saber si una acción se completó correctamente        | Mostrar mensajes de confirmación más claros después de acciones importantes |
| 2         | H2-A | Correspondencia con el mundo real  | 3         | Algunos términos pueden no ser totalmente claros para todos los usuarios | Usar lenguaje más simple y cercano al usuario                               |
| 3         | H3-B | Control y libertad del usuario     | 2         | El usuario puede sentir falta de control en algunos pasos                | Incluir opciones más visibles para cancelar o regresar                      |
| 4         | H4-A | Consistencia y estándares          | 2         | Cambios leves en diseño pueden generar confusión                         | Mantener patrones visuales consistentes en todas las pantallas              |
| 5         | H5-A | Prevención de errores              | 2         | El usuario puede cometer errores al ingresar datos                       | Mostrar validaciones antes de avanzar                                       |
| 6         | H6-C | Reconocimiento antes que recuerdo  | 2         | El usuario debe recordar información en algunos pasos                    | Mostrar información relevante de forma visible                              |
| 7         | H7-B | Flexibilidad y eficiencia de uso   | 2         | El proceso de envío puede ser lento para usuarios frecuentes             | Reducir pasos o agregar accesos rápidos                                     |
| 8         | H7-C | Flexibilidad y eficiencia de uso   | 2         | No se pueden personalizar accesos principales                            | Permitir personalización de funciones frecuentes                            |
| 9         | H8-A | Diseño minimalista                 | 1         | Algunos elementos pueden optimizarse visualmente                         | Reducir elementos innecesarios en ciertas vistas                            |
| 10        | H9-B | Ayuda para reconocer errores       | 1         | Algunos errores no son completamente claros                              | Mejorar los mensajes de error                                               |

---

## 5. Análisis de Patrones

Durante la evaluación se identificaron dos patrones principales:

**1. Falta de optimización para usuarios frecuentes (H7):**  
En varios flujos, especialmente en el envío de dinero, se repiten pasos que podrían simplificarse. Esto afecta la eficiencia de uso para usuarios que utilizan la aplicación constantemente.

**2. Retroalimentación mejorable (H1 y H9):**  
Aunque la aplicación sí proporciona mensajes, en algunos casos estos no son lo suficientemente claros o inmediatos. Esto puede generar dudas en el usuario sobre el estado de sus acciones.

---

## 6. Conclusiones

La aplicación Nequi presenta una experiencia de usuario sólida, con una interfaz clara, moderna y fácil de usar. Cumple en gran medida con las buenas prácticas de usabilidad, especialmente en términos de diseño visual y organización de la información.
Sin embargo, existen oportunidades de mejora en aspectos clave como la eficiencia de uso y la retroalimentación al usuario. Implementar mejoras en estos puntos permitiría optimizar la experiencia, especialmente para usuarios frecuentes. En general, la aplicación se encuentra en un buen nivel de usabilidad, pero con ajustes puntuales podría alcanzar una experiencia aún más fluida y eficiente.
