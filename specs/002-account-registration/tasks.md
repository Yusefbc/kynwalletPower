# Tasks: Pantalla de Registro

**Input**: Design documents from `/specs/002-account-registration/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/registration-gateway.md

**Branch**: `feature/registro-yusef-baldeon`

**Tests**: La constitución exige TDD; todas las pruebas de comportamiento se escriben y se verifican en rojo antes de la implementación.

**Organization**: Las tareas están agrupadas por historia para permitir entregas independientes y verificables.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo con otras tareas sobre archivos distintos.
- **[Story]**: Historia que entrega la tarea: US1, US2 o US3.
- Toda tarea incluye una ruta exacta dentro del repositorio.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Preparar las estructuras de código necesarias para Registro.

- [ ] T001 Crear la estructura de feature `src/ui/features/registration/` y el archivo base `src/ui/features/registration/RegistrationScreen.module.css` según `specs/002-account-registration/plan.md`.
- [ ] T002 [P] Crear el puerto de aplicación `src/application/ports/RegistrationGateway.ts` desde `specs/002-account-registration/contracts/registration-gateway.md`.
- [ ] T003 [P] Extender los tipos de registro en `src/domain/auth.ts` para `RegistrationData`, `RegistrationResult` y errores de campos vinculados a `data-model.md`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Preparar reglas, puerto compartido y textos bloqueantes antes de las historias de usuario.

**CRITICAL**: Ninguna historia puede comenzar hasta completar esta fase.

- [ ] T004 Escribir pruebas rojas de validación de nombre, confirmación y aceptación en `src/domain/validation.test.ts`, trazadas a FR-004, FR-008 y FR-017.
- [ ] T005 Escribir pruebas rojas de cuenta duplicada y normalización compartida en `src/infrastructure/InMemoryAuthGateway.test.ts`, trazadas a FR-006 y FR-010.
- [ ] T006 Implementar funciones puras de nombre, aceptación y confirmación en `src/domain/validation.ts`, reutilizando `normalizeEmail`, `isValidEmail` y `isValidPasswordLength` definidos por `data-model.md` (`RegistrationData.name`, `RegistrationData.email`, `RegistrationData.password`, `RegistrationData.confirmation`, `RegistrationData.acceptedTerms`).
- [ ] T007 Añadir los textos de nombre, confirmación, aceptación y registro a `src/domain/messages.ts`, sin datos sensibles ni detalles internos.
- [ ] T008 Crear el caso de uso `src/application/register.ts` con validación previa y delegación al puerto `RegistrationGateway`, siguiendo `contracts/registration-gateway.md`.
- [ ] T009 Extender `src/infrastructure/InMemoryAuthGateway.ts` con la colección mutable compartida y el método de registro atómico definido por `data-model.md` y `contracts/registration-gateway.md`.
- [ ] T010 Actualizar `src/main.tsx` para componer una sola instancia de `InMemoryAuthGateway`, pasarla a autenticación y registro y evitar persistencia de cuentas.
- [ ] T011 Crear pruebas rojas del caso de uso en `src/application/register.test.ts` para éxito, validación, duplicado y fallback `unavailable`.
- [ ] T012 Ejecutar las pruebas fundacionales y confirmar el ciclo rojo antes de implementar producción.

**Checkpoint**: Dominio, caso de uso y almacén compartido listos para las historias de usuario.

---

## Phase 3: User Story 1 - Crear una cuenta de demostración (Priority: P1) 🎯 MVP

**Goal**: Permitir navegar a Registro, crear una cuenta válida y volver a Inicio de sesión para autenticarla inmediatamente.

**Independent Test**: Crear una cuenta válida, volver a Inicio de sesión, iniciar sesión con el correo y contraseña antes de recargar y verificar el resultado exitoso.

### Tests for User Story 1 (TDD)

- [ ] T013 [P] [US1] Crear pruebas rojas de navegación y confirmación en `src/App.test.tsx` para login → registro → login, trazadas a FR-001, FR-002 y FR-015.
- [ ] T014 [P] [US1] Crear pruebas rojas de formulario exitoso en `src/ui/features/registration/RegistrationForm.test.tsx` para datos válidos, confirmación y cuenta disponible, trazadas a FR-003, FR-009 y FR-010.
- [ ] T015 [P] [US1] Crear pruebas rojas de integración Registro → Inicio de sesión en `src/ui/features/registration/RegistrationScreen.test.tsx` y verificar correo prellenado según FR-015.
- [ ] T016 [P] [US1] Crear pruebas rojas de doble envío y cuenta única en `src/infrastructure/InMemoryAuthGateway.test.ts`, usando el correo normalizado definido por `data-model.md` (`RegistrationAccount.email`).

### Implementation for User Story 1

- [ ] T017 [P] [US1] Crear `src/ui/features/registration/RegistrationForm.tsx` reutilizando `TextField`, `PasswordField`, `Checkbox`, `Button`, `Divider`, `Alert` y los tokens existentes.
- [ ] T018 [P] [US1] Crear `src/ui/features/registration/RegistrationScreen.tsx` reutilizando `BrandPanel` y la estructura visual de `src/ui/features/login/LoginScreen.tsx`.
- [ ] T019 [P] [US1] Crear el estado y reducer/hook de Registro en `src/ui/features/registration/useRegistrationForm.ts`, manteniendo `RegistrationData.name` y `RegistrationData.email` ante cualquier fallo según `data-model.md`.
- [ ] T020 [US1] Integrar la navegación en `src/App.tsx` para alternar Inicio de sesión, Registro y confirmación sin React Router ni nuevas rutas.
- [ ] T021 [US1] Conectar «Regístrate» en `src/ui/features/login/LoginForm.tsx` con la navegación aprobada a Registro.
- [ ] T022 [US1] Mostrar confirmación accesible y acción «Iniciar sesión» en `src/ui/features/registration/RegistrationForm.tsx`, prellenando el correo normalizado registrado.
- [ ] T023 [US1] Actualizar el estado de Inicio de sesión para aceptar el correo registrado sin persistir contraseñas en navegador.
- [ ] T024 [US1] Ejecutar las pruebas US1 y confirmar Verde antes de continuar.

**Checkpoint**: Registro exitoso, confirmación, navegación y inicio de sesión inmediato funcionan de forma independiente.

---

## Phase 4: User Story 2 - Corregir datos inválidos (Priority: P1)

**Goal**: Mostrar errores junto a cada campo, conservar datos recuperables y colocar el foco en el primer campo inválido.

**Independent Test**: Enviar nombre vacío, correo inválido/duplicado, contraseña corta/larga y confirmación distinta; verificar mensajes, conservación y foco.

### Tests for User Story 2 (TDD)

- [ ] T025 [P] [US2] Crear pruebas rojas de validación de nombre y correo en `src/ui/features/registration/RegistrationForm.test.tsx`, trazadas a FR-004, FR-005 y FR-006.
- [ ] T026 [P] [US2] Crear pruebas rojas de contraseña y confirmación en `src/ui/features/registration/RegistrationForm.test.tsx`, usando `data-model.md` (`RegistrationData.password` y `RegistrationData.confirmation`) para 8–128 caracteres y coincidencia exacta.
- [ ] T027 [P] [US2] Crear pruebas rojas de aceptación conjunta y foco en `src/ui/features/registration/RegistrationForm.test.tsx`, trazadas a FR-017 y FR-018.
- [ ] T028 [P] [US2] Crear pruebas rojas de correo normalizado duplicado en `src/infrastructure/InMemoryAuthGateway.test.ts` y `src/application/register.test.ts`, trazadas a FR-006.
- [ ] T029 [P] [US2] Crear pruebas rojas de conservación de nombre/correo y contraseñas válidas tras validación específica en `src/ui/features/registration/useRegistrationForm.test.ts`, trazadas a FR-014 y FR-019.

### Implementation for User Story 2

- [ ] T030 [P] [US2] Implementar el estado de errores por campo en `src/ui/features/registration/useRegistrationForm.ts`, sin duplicar las reglas de `src/domain/validation.ts`.
- [ ] T031 [P] [US2] Asociar `aria-invalid`, `aria-describedby` y mensajes junto a campos en `src/ui/features/registration/RegistrationForm.tsx` reutilizando `TextField`, `PasswordField` y `Checkbox`.
- [ ] T032 [US2] Implementar referencias y foco secuencial en `src/ui/features/registration/RegistrationForm.tsx`: nombre, correo, contraseña, confirmación y aceptación.
- [ ] T033 [US2] Implementar los mensajes de campo en `src/domain/messages.ts` y el mapeo de `RegistrationResult.validation-error` en el hook de Registro.
- [ ] T034 [US2] Ejecutar las pruebas US2 y confirmar Verde antes de continuar.

**Checkpoint**: Todas las entradas inválidas tienen mensajes, foco, conservación y trazabilidad verificables.

---

## Phase 5: User Story 3 - Recuperarse ante una operación no disponible (Priority: P2)

**Goal**: Mostrar un error general recuperable sin revelar detalles internos y permitir reintentar.

**Independent Test**: Provocar `unavailable`, verificar mensaje general, conservación de nombre/correo, limpieza de contraseñas y éxito al reintentar.

### Tests for User Story 3 (TDD)

- [ ] T035 [P] [US3] Crear pruebas rojas de mensaje general y reintento en `src/ui/features/registration/RegistrationForm.test.tsx`, trazadas a FR-013.
- [ ] T036 [P] [US3] Crear pruebas rojas de conservación de nombre/correo y limpieza de contraseñas en `src/ui/features/registration/useRegistrationForm.test.ts`, trazadas a FR-014 y FR-020.
- [ ] T037 [P] [US3] Crear pruebas rojas de `unavailable` en `src/application/register.test.ts` y `src/infrastructure/InMemoryAuthGateway.test.ts` sin exponer detalles internos.

### Implementation for User Story 3

- [ ] T038 [US3] Implementar el estado general `unavailable` y el botón de reintento en `src/ui/features/registration/RegistrationForm.tsx`.
- [ ] T039 [US3] Actualizar `src/ui/features/registration/useRegistrationForm.ts` para conservar `RegistrationData.name` y `RegistrationData.email` y limpiar `RegistrationData.password` y `RegistrationData.confirmation` ante falla general según `data-model.md`.
- [ ] T040 [US3] Verificar que el puerto no registre contraseñas en logs ni almacenamiento persistente y que el reintento pueda completar el registro.
- [ ] T041 [US3] Ejecutar las pruebas US3 y confirmar Verde antes de pasar a pulimento.

**Checkpoint**: Registro recupera de fallos generales sin perder datos personales permitidos ni exponer secretos.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Diseño, accesibilidad, calidad y controles finales.

- [ ] T042 [P] Revisar el frame «04 · Registro» mediante `get_design_context` y `get_screenshot`; ajustar `src/ui/features/registration/RegistrationForm.module.css`, `RegistrationScreen.module.css` y reutilización de tokens.
- [ ] T043 [P] Verificar responsividad móvil y escritorio de `src/ui/features/registration/RegistrationScreen.module.css` y `RegistrationForm.module.css`.
- [ ] T044 [P] Añadir pruebas automatizadas de navegación por teclado y reglas WCAG en `src/ui/features/registration/RegistrationForm.test.tsx` usando axe-core y Testing Library.
- [ ] T045 [P] Completar pruebas de accesibilidad y foco en `src/ui/features/login/LoginForm.test.tsx` para el enlace «Regístrate» y el retorno al inicio.
- [ ] T046 Ejecutar `npm test` y `npm run test:coverage` y corregir cobertura o pruebas fallidas según SC-001 a SC-006.
- [ ] T047 Ejecutar `npm run lint`, `npm run format`, `npm run typecheck` y `npm run build` sobre el flujo completo.
- [ ] T048 Ejecutar `npm run verify` y revisar dependencia, secretos y licencias sin introducir vulnerabilidades críticas.
- [ ] T049 Ejecutar `specs/002-account-registration/quickstart.md` y documentar resultados o diferencias visuales pendientes en el plan.
- [ ] T050 Revisar archivos modificados y confirmar que ninguna contraseña, token o secreto se escribió en logs o almacenamiento persistente.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: sin dependencias.
- **Foundational (Phase 2)**: depende de Phase 1 y bloquea todas las historias.
- **US1 (Phase 3)**: depende de Phase 2 y ofrece el MVP.
- **US2 (Phase 4)**: depende de Phase 2; puede integrarse después de US1 o en paralelo si se mantiene independiente.
- **US3 (Phase 5)**: depende del contrato fundacional y puede integrarse después de US1/US2.
- **Polish (Phase 6)**: depende de las tres historias deseadas.

### User Story Dependencies

- **US1**: no depende de US2 ni US3.
- **US2**: reutiliza componentes base de US1, pero el dominio y las pruebas pueden desarrollarse tras Foundation.
- **US3**: reutiliza el resultado `unavailable` y el estado del formulario; no modifica el flujo de autenticación existente.

### Within Each User Story

- Escribir pruebas antes del código de producción.
- Confirmar rojo.
- Implementar modelos, dominio y servicios antes de integración UI.
- Confirmar verde y refactorizar sin cambiar comportamiento.
- Completar el checkpoint antes de avanzar.

## Parallel Opportunities

- T002 y T003 pueden ejecutarse en paralelo.
- Las pruebas de cada historia marcadas [P] pueden ejecutarse juntas sobre archivos diferentes.
- T017/T018/T019 pueden desarrollarse en paralelo una vez definidos los tipos fundacionales.
- T030/T031 pueden desarrollarse en paralelo porque afectan hook y presentación, no el mismo archivo.
- T042/T043/T044/T045 pueden ejecutarse en paralelo durante pulimento.

## Parallel Example: User Story 1

```text
T013 App.test.tsx
T014 RegistrationForm.test.tsx
T015 RegistrationScreen.test.tsx
T016 InMemoryAuthGateway.test.ts
```

## Parallel Example: User Story 2

```text
T025 validación nombre/correo
T026 longitud y confirmación
T027 aceptación y foco
T028 correo normalizado duplicado
T029 conservación de datos
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Setup y Foundational.
2. Completar las pruebas y implementación de US1.
3. Validar registro → login con una cuenta nueva.
4. Detenerse y aprobar el MVP antes de US2/US3.

### Incremental Delivery

1. Foundation compartida.
2. US1: registro básico y inicio inmediato.
3. US2: validaciones, foco y conservación.
4. US3: recuperación general y reintento.
5. Polish: Figma, WCAG y `npm run verify`.

### Notes

- [P] representa archivos independientes; no indica ejecución simultánea automática.
- Cada tarea de historia usa su etiqueta US1, US2 o US3.
- Las reglas canonicalizadas citan `data-model.md` en las tareas que implementan campos restringidos.
- Los secretos y contraseñas no deben entrar en archivos de prueba, logs ni persistencia.
