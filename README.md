# TIRCesión — Calculadora de TIR para Cesión de Derechos

Herramienta web para agentes inmobiliarios que permite calcular la Tasa Interna de Retorno (TIR) real sobre inversiones en cesión de derechos fiduciarios, controlar el plan de pagos y generar cotizaciones PDF profesionales para clientes finales.

## Funcionalidades

- **Configuración del proyecto**: registra datos del agente, del inmueble, plan de pagos y link de recursos visuales del proyecto (renders, tour 360°, video)
- **Plan de pagos interactivo**: transcribe el plan de la constructora con cuotas puntuales, periódicas y crédito hipotecario. Marca cuotas pagadas en tiempo real con métricas actualizadas (total invertido, avance, cuotas pagadas)
- **Simulador de venta**: simula la cesión en cualquier mes del plan. Ingresa el precio de cesión y define los tres costos de venta de forma independiente:
  - Gastos administrativos de cesión (%)
  - Penalidad de cesión (%, puede ser 0)
  - Comisión del asesor inmobiliario (%)
- **Cálculo de TIR**: Newton-Raphson sobre flujos de caja reales (cada cuota en su mes exacto), devuelve TIR mensual y anual efectiva sobre capital propio
- **Cotización para el cliente**: vista profesional con datos del comprador, estructura de pagos, tabla de cuotas restantes, retorno del inversionista y link clickeable a recursos visuales
- **Exportar PDF**: genera PDF descargable con toda la información, listo para enviar por WhatsApp o email

## Tecnología

- HTML5 + CSS3 + JavaScript vanilla (sin frameworks)
- [jsPDF 2.5.1](https://github.com/parallax/jsPDF) para exportación a PDF (CDN)
- [Font Awesome 6.5](https://fontawesome.com) para iconografía (CDN)
- [Google Fonts](https://fonts.google.com): DM Serif Display + DM Sans
- Sin backend, sin base de datos — funciona 100% en el navegador

## Instalación y uso

### Opción 1: Abrir directamente

```bash
# Clona el repositorio
git clone https://github.com/TU_USUARIO/tir-cesion.git

# Abre el archivo en el navegador
open tir-cesion/index.html
```

### Opción 2: GitHub Pages (recomendado)

1. Sube el repositorio a GitHub
2. Ve a **Settings → Pages**
3. En **Source** selecciona `main` branch, carpeta `/root`
4. Tu herramienta estará disponible en `https://TU_USUARIO.github.io/tir-cesion`

### Opción 3: Servidor local

```bash
# Con Python
python3 -m http.server 8080

# Con Node.js (npx)
npx serve .
```

## Flujo de trabajo

```
1. Proyecto     →  Datos agente + inmueble + plan de pagos
2. Plan de pagos →  Marcar cuotas pagadas + "Simular venta"
3. Modal venta  →  Datos cliente + precio cesión + costos
4. Cotización   →  Vista cliente + link recursos visuales
5. PDF          →  Exportar y enviar
```

## Estructura del repositorio

```
tir-cesion/
├── index.html      # Aplicación completa (single file)
├── README.md       # Este archivo
└── CHANGELOG.md    # Historial de versiones
```

## Control de versiones

Este proyecto usa [Semantic Versioning](https://semver.org/lang/es/): `MAJOR.MINOR.PATCH`

- **MAJOR**: cambios que rompen compatibilidad o rediseños completos
- **MINOR**: nuevas funcionalidades compatibles
- **PATCH**: correcciones de bugs

Ver [CHANGELOG.md](CHANGELOG.md) para el historial completo.

## Contribuir

1. Haz fork del repositorio
2. Crea una rama: `git checkout -b feature/nombre-funcionalidad`
3. Haz commit con mensajes descriptivos: `git commit -m "feat: agregar comparativa con alternativas de mercado"`
4. Abre un Pull Request

### Convención de commits

```
feat:     nueva funcionalidad
fix:      corrección de bug
docs:     cambios en documentación
style:    cambios de formato/estilo
refactor: refactorización de código
```

## Licencia

MIT © 2026
