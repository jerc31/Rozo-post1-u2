# Auditoría Heurística – Aplicación Móvil Nequi

## Autor

**Nombre:** Jhoseth Esneider Rozo Carrillo  
**Código:** 02230131027  
**Programa:** Ingeniería de Sistemas  
**Unidad:** Unidad 2 – UX/UI Móvil y Diseño Centrado en Usuario  
**Actividad:** Post-Contenido 1  
**Fecha:** 17/03/2026

---

# Paso 1: Selección de la Aplicación y Definición del Alcance

## Aplicación seleccionada

La aplicación seleccionada para la auditoría heurística es **Nequi**, una billetera digital ampliamente utilizada en Colombia para la gestión de dinero desde dispositivos móviles.

- **Nombre:** Nequi
- **Versión:** 6.0.59
- **Plataforma:** Android

Elegí la app Nequi debido a su alto uso en el contexto colombiano y porque maneja operaciones sensibles como transferencias de dinero, pagos y consultas de saldo, donde la usabilidad es crítica.

---

## Flujos de usuario seleccionados

Para esta auditoría se definieron tres flujos principales que representan acciones frecuentes y críticas dentro de la aplicación:

### 🔹 Flujo A: Registro y acceso a la cuenta

Este flujo incluye:

- Ingreso de número celular
- Verificación por código o autenticación de huellas
- Creación de contraseña
- Acceso a la aplicación

**Justificación:**  
Es el primer contacto del usuario con la app. Si este proceso es confuso o presenta errores, el usuario puede abandonar la aplicación desde el inicio. Además, es clave que sea claro y seguro.

---

### 🔹 Flujo B: Envío de dinero

Este flujo incluye:

- Número de persona a enviar
- Ingreso del monto
- Mensaje del motivo de envío (opcional)
- Confirmación de la transacción

**Justificación:**  
Es una de las funciones mas importantes y utilizadas. Cualquier problema en este flujo puede generar errores graves como enviar dinero incorrectamente, lo que afecta directamente la confianza y satisfacción del usuario.

---

### 🔹 Flujo C: Consulta de saldo y movimientos

Este flujo incluye:

- Visualización del saldo disponible
- Revisión del historial de transacciones

**Justificación:**  
Los usuarios revisan constantemente su saldo y movimientos. Si la información no es clara o está mal organizada, puede generar confusión o desconfianza en la aplicación.

---

## Alcance de la auditoría

La evaluación se centrará en analizar estos tres flujos utilizando las **10 heurísticas de Nielsen**, identificando problemas de usabilidad, documentando evidencias visuales y asignando niveles de severidad.

---

## Captura de la aplicación

A continuación se presenta la pantalla principal de la aplicación:

![Pantalla principal Nequi](evidencias/home-nequi.png)

---

# Paso 2: Configuración del Entorno de Documentación

## Estructura del repositorio

Se utilizó la siguiente estructura de carpetas y archivos:

Rozo-post1-u2/
├── README.md # Descripción del proyecto y alcance
├── reporte_auditoria.md # Análisis detallado de hallazgos
├── checklist_heuristico.md # Tabla de evaluación heurística
└── evidencias/ # Capturas de pantalla de la app
