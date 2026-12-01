# Implementation Plan: Pantalla de Registro

**Branch**: `feature/registro-yusef-baldeon` | **Date**: 2026-12-01 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-account-registration/spec.md`

## Summary

Implementar la pantalla «04 · Registro» para crear cuentas de demostración en memoria, compartirlas con Inicio de sesión y permitir volver entre ambos estados. Las validaciones permanecen en el cliente y en el dominio. El diseño reutiliza los componentes, estilos y tokens existentes. La implementación seguirá TDD y mantendrá fuera de alcance backend, persistencia, cuentas reales y registro social.

## Technical Context

**Language/Version**: TypeScript 5.9, React 19

**Primary Dependencies**: React, React DOM, CSS Modules, Testing Library, Vitest, axe-core

**Storage**: Memoria de ejecución mediante una colección mutable compartida por Registro e Inicio de sesión; sin `localStorage`, `sessionStorage` ni persistencia en servidor

**Testing**: Vitest, Testing Library, jsdom y axe-core; cobertura V8

**Target Platform**: Navegadores modernos en escritorio y móvil mediante Vite

**Project Type**: Aplicación web frontend con Clean Architecture ligera

**Performance Goals**: Validación inmediata; navegación y respuestas locales sin latencia de red; doble envío bloqueado mientras la operación está pendiente

**Constraints**: WCAG 2.1 AA, diseño responsivo, foco controlado, secretos fuera de logs y almacenamiento persistente, sin nuevas dependencias salvo necesidad aprobada

**Scale/Scope**: Cuenta de demostración por correo normalizado durante una sesión del navegador

## Constitution Check

*GATE: Debe pasar antes de la fase 0 y volver a verificarse después del diseño.*

- **I. TDD**: Cumple. Las pruebas se crean antes del código de producción y se ejecutarán con los ciclos Rojo → Verde → Refactorizar.
- **II. SOLID**: Cumple. El caso de uso tiene una responsabilidad, el puerto será específico y la implementación inyectada sustituirá al adaptador.
- **III. Clean Architecture**: Cumple. Validaciones y reglas estarán en `domain`; el caso de uso en `application`; el almacén en `infrastructure`; React en `ui`.
- **IV. DRY/KISS/YAGNI**: Cumple. Se reutilizan validaciones de correo y contraseña y componentes existentes; no se introduce enrutador ni backend.
- **V. Seguridad por diseño**: Cumple. Entradas validadas, correo normalizado, contraseñas fuera de persistencia y logs, mensajes generales ante indisponibilidad.
- **VI. BRD/ARD**: Cumple. No existe BRD/ARD específico disponible; la especificación es la fuente funcional y prevalece sin contradecir la Constitución.
- **Gestión de dependencias**: Cumple. No se planean nuevas dependencias.
- **Calidad**: Cumple. Se planifican pruebas unitarias, integración y accesibilidad; `npm run verify` será obligatorio antes de integrar.
- **Accesibilidad**: Cumple. Etiquetas asociadas, errores descriptivos, foco al primer campo inválido, teclado y revisión WCAG.
- **Observabilidad**: Cumple con limitación. No se registran datos sensibles; los errores generales serán manejados mediante estados visibles.

## Project Structure

### Documentation (this feature)

```text
specs/002-account-registration/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── registration-gateway.md
├── checklists/
│   └── requirements.md
└── tasks.md
```

### Source Code (repository root)

```text
src/
├── domain/
│   ├── auth.ts                 # entidades de autenticación y registro
│   ├── validation.ts           # correo, contraseña y validaciones compartidas
│   └── messages.ts             # textos únicos visibles
├── application/
│   ├── authenticate.ts
│   ├── register.ts             # nuevo caso de uso
│   └── ports/
│       ├── AuthGateway.ts
│       └── RegistrationGateway.ts
├── infrastructure/
│   ├── InMemoryAuthGateway.ts  # comparte el almacén mutable
│   └── loadDemoAccounts.ts
├── ui/
│   ├── components/
│   ├── features/login/
│   └── features/registration/  # nuevo flujo de pantalla
└── test/

tests se mantienen junto al código como *.test.ts y *.test.tsx
```

**Structure Decision**: frontend React existente. No se crean módulos paralelos ni backend: Registro se incorpora como feature dentro de `src/ui/features/registration`, con dominio y puerto reutilizando la arquitectura actual.

## Diseño y decisiones

### Flujo de navegación

El estado inicial reconoce `window.location.pathname` y muestra `/login` o `/registro`. `App` usa la History API nativa para navegar sin añadir React Router ni una dependencia nueva. «Regístrate» navega a `/registro`; «¿Ya tienes cuenta? Inicia sesión» navega a `/login`. Después de un registro exitoso se navega a `/login` y se muestra el mensaje `Cuenta creada correctamente` con el correo registrado prellenado.

El navegador debe responder a `popstate` para volver entre las rutas. Las rutas desconocidas pueden mostrarse como `/login` de forma compatible con el demo local, evitando una pantalla de error adicional.

### Dominio

- Reutilizar `normalizeEmail`, `isValidEmail` y `isValidPasswordLength`.
- Añadir validación pura para nombre, coincidencia de confirmación y aceptación de términos.
- Normalizar el correo antes de validar duplicados y antes de almacenar/autenticar.
- Mantener `name.trim()` para la cuenta, sin aceptar solo espacios.

### Caso de uso y puerto

Crear `register` como función de aplicación que valida o delega en `RegistrationGateway`. El puerto expone resultados `success`, `validation-error`, `already-registered` y `unavailable`. La implementación in-memory compartirá la colección de cuentas con autenticación.

### Concurrencia y doble envío

El estado de UI bloquea envíos simultáneos. El almacén verifica duplicados y agrega dentro de una operación síncrona atómica. Un segundo correo normalizado recibe `already-registered`. El caso de uso puede hacer una segunda validación defensiva, aunque no existan llamadas externas.

### Errores y conservación

Cada error específico se muestra junto al campo correspondiente mediante `TextField`, `PasswordField` y `Checkbox`. Al enviar se enfoca el primer campo inválido en orden: nombre, correo, contraseña, confirmación, aceptación. Nombre y correo se conservan ante todo fallo. Contraseña y confirmación se conservan ante validaciones específicas y se limpian ante `unavailable`.

### Confirmación y reintento

El éxito navega a `/login`, muestra el mensaje accesible «Cuenta creada correctamente» y deja el correo registrado prellenado. No debe existir una pantalla intermedia con botón «Iniciar sesión». Ante `unavailable`, se muestra `Alert tone="error"`, se conserva nombre/correo y se habilita otro envío.

### Figma y revisión visual

Consultar el frame «04 · Registro» requiere `get_design_context` y `get_screenshot`. Esas funciones no están disponibles en las herramientas remotas de esta sesión. La implementación conservará una verificación pendiente y usará los layouts/tokens actuales hasta recibir contexto visual directo o una captura. El plan no asumirá colores o tamaños no confirmados.

### Pruebas antes de implementación

#### Rojo

Escribir primero pruebas que fallen para:
- registro válido seguido de navegación a `/login` y inicio posterior;
- correo duplicado con mayúsculas y espacios;
- nombre vacío;
- correo inválido;
- contraseña corta/larga;
- confirmación distinta;
- aceptación pendiente;
- foco al primer campo inválido;
- conservación de nombre/correo;
- limpieza de contraseñas ante falla general;
- reintento recuperable;
- navegación entre Registro e Inicio de sesión;
- doble envío y cuenta duplicada;
- navegación por teclado y roles/errores accesibles;
- los botones Google y Apple muestran «Próximamente»;
- las rutas `/login` y `/registro` responden a navegación directa y botones;
- responsive desktop con dos paneles y móvil con solo formulario;

#### Verde

Implementar solo el mínimo de dominio, aplicación, almacén y UI requerido para superar esas pruebas.

#### Refactorizar

Consolidar normalización y mensajes únicos, reducir código duplicado, mantener componentes pequeños y conservar el comportamiento probado.

### Trazabilidad

| Requisito | Prueba prevista |
|---|---|
| FR-001/FR-002 | navegación login-registro-login |
| FR-003/FR-011/FR-012/FR-018 | formulario, errores y foco |
| FR-004/FR-005 | validación de nombre y correo |
| FR-006 | duplicado normalizado |
| FR-007/FR-008 | longitud y confirmación |
| FR-009/FR-010 | registro seguido de autenticación |
| FR-013/FR-019/FR-020 | indisponibilidad, conservación y reintento |
| FR-015 | confirmación y correo prellenado |
| FR-016 | ausencia de persistencia tras recarga |
| FR-017/FR-018 | aceptación conjunta |
| SC-003/SC-006 | accesibilidad y foco |
| FR-021/FR-022 | texto Crear cuenta y alertas Próximamente |
| FR-023/SC-009 | breakpoint móvil y composición desktop |
| FR-001/FR-002/FR-015/SC-007 | rutas `/login`, `/registro` y mensaje de éxito |

## Verificaciones antes de integrar

- `npm test`
- `npm run test:coverage`
- `npm run lint`
- `npm run format`
- `npm run typecheck`
- `npm run build`
- `npm run verify`
- revisión automatizada con axe y revisión manual de teclado
- revisión visual móvil y escritorio contra el frame «04 · Registro» cuando esté disponible

## Alcance futuro excluido

Backend, cuentas reales, persistencia después de recarga, verificación de correo, recuperación de contraseña, autenticación social real y verificación de identidad. Google y Apple permanecen en alcance como botones que muestran «Próximamente».

## Fase posterior a plan

Generar tareas dependencias, pruebas rojas y implementación incremental mediante `/speckit-tasks` e `/speckit-implement`. Antes de integración debe aprobarse el diseño visual mediante contexto y screenshot remotos.

## Complexity Tracking

No se esperan violaciones justificadas. El plan mantiene una sola colección en memoria compartida y reutiliza puertos/componentes existentes. Cualquier desviación posterior debe documentarse y aprobarse conforme a la Constitución.

### Formulario de Registro

- Campos controlados: nombre completo, correo electrónico, contraseña y confirmar contraseña.
- Checkbox único: acepta los términos y condiciones.
- Botón principal: texto exacto «Crear cuenta»; válido solo si pasan todas las validaciones.
- Botones Google y Apple: ejecutan una acción de presentación que muestra «Próximamente» y no realizan autenticación ni crean cuentas.
- Validación inline y foco al primer campo inválido; las acciones sociales no alteran los datos del formulario.

### Responsive

En escritorio, Registro conserva la composición de dos paneles: panel de marca y panel de formulario. En móvil se oculta el panel de marca y el formulario ocupa el ancho disponible. Los tamaños existentes de controles y la navegación por teclado se mantienen; el cambio responsive no altera reglas de validación ni contenido.
