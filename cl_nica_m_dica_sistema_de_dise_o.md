---
name: "Clínica Salud Integral — Sistema de Diseño"
description: "Sistema de diseño clínico, limpio y accesible para la gestión de turnos médicos online en dispositivos móviles y computadoras."
---

## Overview

Clínica Salud Integral transmite confianza médica, claridad institucional y agilidad digital. La interfaz combina una estética **Corporativa Moderna y Minimalista**: superficies blancas luminosas (`#FFFFFF`), tipografía geométrica legible y acentos en azul clínico profundo (`#235284`) y azul celeste (`#46A2DA`) que guían al paciente paso a paso sin fricción ni ruido visual.

El sistema está diseñado para pacientes que buscan reservar un turno médico de forma rápida desde su teléfono móvil o computadora, priorizando la legibilidad de especialidades, profesionales, obras sociales adheridas, aranceles y confirmaciones con indicaciones previas.

## Colors

La paleta se construye estrictamente sobre los cuatro colores institucionales solicitados: azul marino clínico (`#235284`), azul celeste (`#46A2DA`), negro (`#000000`) y blanco (`#FFFFFF`), complementados con tonos neutros y de estado para garantizar contraste WCAG AA en texto, bordes y confirmaciones.

- **Brand Navy (`#235284`):** Color principal de autoridad clínica, utilizado en encabezados, botones primarios de acción y estados activos.
- **Brand Sky (`#46A2DA`):** Color de acento secundario para etiquetas de especialidad, íconos de apoyo, indicadores de selección y enlaces interactivos.
- **Brand Black (`#000000`) y White (`#FFFFFF`):** Máximo contraste para lectura rápida de horarios, DNI, aranceles y mensajes de confirmación.

```yaml
colors:
  brand-navy: "#235284"
  brand-sky: "#46A2DA"
  brand-black: "#000000"
  brand-white: "#FFFFFF"
  accent: "#46A2DA"
  on-accent: "#000000"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  light:
    primary: "#235284"
    on-primary: "#FFFFFF"
    primary-container: "#D3E4FF"
    on-primary-container: "#001C38"
    secondary: "#006491"
    on-secondary: "#FFFFFF"
    secondary-container: "#E5F2FF"
    on-secondary-container: "#00344D"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9F9"
    on-background: "#000000"
    surface: "#FFFFFF"
    surface-dim: "#EEEEEE"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F6FA"
    surface-container: "#EAF1FF"
    surface-container-high: "#E2E8F0"
    surface-container-highest: "#DEE2ED"
    on-surface: "#000000"
    surface-variant: "#EDF1FB"
    on-surface-variant: "#42474F"
    outline: "#737780"
    outline-variant: "#C2C6D0"
    inverse-surface: "#1B1B1B"
    inverse-on-surface: "#FFFFFF"
  dark:
    primary: "#A2C9FF"
    on-primary: "#00315B"
    primary-container: "#235284"
    on-primary-container: "#FFFFFF"
    secondary: "#89CEFF"
    on-secondary: "#00344D"
    secondary-container: "#004C6E"
    on-secondary-container: "#FCFCFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131313"
    on-background: "#FFFFFF"
    surface: "#1B1B1B"
    surface-dim: "#131313"
    surface-bright: "#2C3138"
    surface-container-lowest: "#0E0E0E"
    surface-container-low: "#1B1B1B"
    surface-container: "#1F242D"
    surface-container-high: "#2A2F3A"
    surface-container-highest: "#353B47"
    on-surface: "#FFFFFF"
    surface-variant: "#42474F"
    on-surface-variant: "#C2C6D0"
    outline: "#8C919A"
    outline-variant: "#42474F"
    inverse-surface: "#F1F1F1"
    inverse-on-surface: "#1B1B1B"
```

## Typography

La jerarquía tipográfica combina **Wix Madefor Display** para títulos y encabezados institucionales, **Instrument Sans** para etiquetas de formulario, tarjetas de profesionales y texto de lectura, y **Source Code Pro** para códigos de turno, DNI y referencias numéricas tabulares.

```yaml
typography:
  display-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Wix Madefor Display"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

El sistema utiliza una grilla responsiva **Mobile-First**: columna única fluida en dispositivos móviles (`390px`) con márgenes de `16px`, que se expande a un contenedor centrado de ancho máximo (`1120px`) con grilla de 12 columnas en escritorio (`1280px`). Se aplica una escala estricta de `8px` (con paso medio de `4px` para ajustes internos de formularios y chips).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Se priorizan **capas tonales limpias y bordes sutiles de bajo contraste** (`outline-variant`) sobre sombras pesadas. Las tarjetas de profesionales disponibles y el resumen de confirmación descansan sobre `surface` (`#FFFFFF`) contra un fondo `background` (`#F9F9F9`), utilizando un borde de `1px` y sombreado ambiental mínimo únicamente en estados seleccionados o contenedores principales.

## Shapes

Bordes redondeados moderados que transmiten cercanía y precisión clínica: esquinas de `8px` para inputs y botones, `12px` para tarjetas de profesionales y `16px` para contenedores principales e imagen institucional.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transiciones rápidas y sobrias que confirman la interacción del paciente sin distraer. Los cambios de estado en botones, selectores de horario y tarjetas de médicos responden en `120ms`, mientras que la aparición de paneles informativos utiliza desaceleración suave (`220ms`).

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tono de voz:** Claro, empático, profesional y directo en español rioplatense/neutro ("Solicite su turno", "Reservar turno", "Se guardó su turno").
- **Capitalización:** Tipo oración (*sentence case*) en títulos, etiquetas de campos, mensajes de confirmación y botones.
- **Terminología:** Usar siempre "turno" (no "cita"), "especialidad", "obra social" y "valor de consulta".
- **Formatos:** Fechas en formato legible (`DD/MM/YYYY` o `Martes 15 de diciembre`), horarios en 24h (`09:30 hs`, `14:15 hs`), DNI con puntos separadores (`38.452.190`) y aranceles en pesos (`$18.500`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Alert** → `@components/alert.html` — `alert-info`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Select** → `@components/select.html` — `select-native`, `select-custom`
