# Documento Explicativo: Justificación de Metodología BEM

Este documento justifica las decisiones de diseño BEM tomadas en el proyecto "Serenidad", en cumplimiento con los criterios de evaluación.

El objetivo principal fue crear un código CSS escalable, mantenible y reutilizable, evitando conflictos de especificidad, y asegurando la independencia de los componentes.

## 1. Nomenclatura BEM Correcta (Criterio: 20 Puntos)

Se aplicó la sintaxis `bloque__elemento--modificador` en todo el proyecto.

**Bloques:** Se identificaron componentes independientes y reutilizables. Ej: `.button`, `.menu`, `.feature-card`.
**Elementos:** Partes de un bloque que no tienen sentido por sí solas. Ej: `.hero__title`, `.feature-card__icon`, `.menu__list`.
**Modificadores:** Variaciones de apariencia o estado. Ej: `.button--primary`, `.feature-card--featured`, `.contact-form__field--error`.

## 2. Independencia y Reutilización (Criterio: 15 Puntos)

La principal ventaja de BEM es la reutilización.

**Bloque `.button`:** Este bloque se define una sola vez y se reutiliza en todo el sitio (Header, Hero, Pricing, Formulario).
**Bloque `.menu`:** Este bloque se usa tanto en el `.header` (horizontal) como en el `.footer` (vertical). Esto es posible gracias al modificador `.menu--vertical`, que demuestra la independencia del componente. No se usaron selectores anidados como `.footer .menu`, lo que permite que el bloque `.menu` funcione en cualquier contexto.

## 3. Uso Apropiado de Modificadores (Criterio: 15 Puntos)

Los modificadores se usaron para gestionar variaciones y estados.

**Variación de Diseño:** `.feature-card--featured` y `.pricing-plan--featured` aplican estilos (bordes, sombras) para destacar un plan o característica sin afectar al bloque base.
**Estado de Formulario:** `.contact-form__field--error` y `.contact-form__field--success` cambian la apariencia de un campo (`border-color`) y muestran u ocultan el mensaje de error (`.contact-form__error-message`).
**Estado Interactivo:** `.menu__item--active` aplica un estilo al enlace del menú de la sección activa.

## 4. Organización del Código y Baja Especificidad (Criterio: 15 Puntos)

**Evitar Anidación:** Se evitó anidar elementos BEM (ej: `bloque__elem__subelem`). Por ejemplo, en el `.header`, el `.menu` es un bloque independiente, no un elemento `.header__menu`. Esto mantiene la especificidad baja y el CSS "plano".
**Nombres Descriptivos:** Los nombres describen el propósito, no la apariencia. Se usó `.button--primary` en lugar de `.button--green`, lo que permite cambiar el color primario en el `:root` sin romper la semántica.

## Conclusión

La metodología BEM ha permitido construir una landing page donde cada componente es modular, predecible y fácil de mantener, cumpliendo con todos los requisitos del proyecto.
