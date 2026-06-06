# Changelog

Todos los cambios notables de este proyecto se documentan aquí.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es/1.0.0/).

---

## [1.0.0] — 2026-06-06

### Lanzamiento inicial

#### Agregado
- Módulo de configuración: datos del agente, proyecto, ciudad, fechas y link de recursos visuales
- Constructor de plan de pagos con tres tipos de cuotas: puntual, periódica y crédito hipotecario
- Campo de instrucción de pago por cuota (Directo al Propietario / Girar al Encargo en Fiduciaria)
- Plan de pagos interactivo con checkboxes para marcar cuotas pagadas
- Métricas en tiempo real: total invertido, pendiente, cuotas pagadas, barra de avance
- Simulador de venta en cualquier punto del plan con modal de configuración
- Tres costos de venta independientes y editables en porcentaje:
  - Gastos administrativos de cesión
  - Penalidad de cesión (puede ser 0%)
  - Comisión del asesor inmobiliario
- Cálculo de TIR mensual y anual mediante Newton-Raphson sobre flujos reales
- Desglose de ganancia neta y retorno sobre capital propio
- Vista de cotización para el cliente final con:
  - Encabezado del cliente (nombre, teléfono, email, ciudad, notas)
  - Banner de ahorro vs constructora con porcentaje
  - Comparativa precio constructora vs precio cesión
  - Estructura de pago en 3 pasos (cedente + cuotas + crédito)
  - Tabla de cuotas restantes con instrucción de pago
  - Bloque de retorno del inversionista con TIR destacada
  - Link clickeable a recursos visuales del proyecto
  - Strip del agente responsable con iniciales avatar
- Exportación a PDF autocontenido con jsPDF:
  - Header con nombre del proyecto y ciudad
  - Bloque "Preparado para" con datos del cliente
  - Banner de ahorro
  - 4 KPIs: precio, capital, ganancia, TIR
  - Estructura de pago por pasos
  - Tabla de cuotas restantes
  - Bloque de retorno con desglose de costos
  - Link a recursos visuales
  - Footer del agente con avatar
  - Disclaimer legal
- Datos de demostración cargables (Kristal Blu — KLA2 5C, Cartagena)
- Diseño responsivo para móvil y escritorio
- Sidebar de navegación con badge contador de cuotas

---

## Próximas versiones (roadmap)

### [1.1.0] — Por planificar
- [ ] Guardar/cargar proyectos en localStorage
- [ ] Exportar plan de pagos a Excel (XLSX)
- [ ] Modo oscuro

### [1.2.0] — Por planificar
- [ ] Múltiples proyectos simultáneos
- [ ] Comparativa de rentabilidad vs CDT / bolsa / fondos
- [ ] Simulación de cuota mensual crédito hipotecario

### [2.0.0] — Por planificar
- [ ] Backend para persistencia de datos
- [ ] Historial de cotizaciones por cliente
- [ ] Logo del agente en el PDF
