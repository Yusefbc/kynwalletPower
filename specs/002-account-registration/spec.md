# Feature Specification: Account Registration

**Feature Branch**: `feature/registro-yusef-baldeon`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "Pantalla de Registro para que un nuevo cliente de KynWallet pueda crear una cuenta de demostración."

## Clarifications

### Session 2026-12-01

- Q: ¿Qué debe hacerse con contraseña y confirmación después de una falla de registro? → A: Conservarlas en errores de validación específicos y limpiarlas ante una falla general.
- Q: ¿Cómo deben abrirse las vistas de registro e inicio de sesión y qué ocurre al crear una cuenta? → A: Registro se abre desde el formulario de inicio, se valida localmente y al crearse la cuenta navega a `/login` mostrando «Cuenta creada correctamente».
- Q: ¿Qué texto debe tener el envío principal y cómo deben comportarse Google y Apple? → A: El botón principal se llama «Crear cuenta»; Google y Apple muestran «Próximamente» sin crear cuentas sociales.
- Q: ¿Qué aceptación se requiere en el registro? → A: Una casilla única para aceptar los términos y condiciones.
- Q: ¿Cómo debe adaptarse la pantalla en escritorio y móvil? → A: Escritorio muestra dos paneles; móvil oculta el panel de marca y muestra solo el formulario.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Crear una cuenta de demostración (Priority: P1)

Un nuevo cliente abre la pantalla de Registro desde el enlace «Regístrate» del inicio de sesión. Ingresa su nombre completo, correo electrónico y contraseña, confirma la contraseña y acepta crear la cuenta. El sistema crea una cuenta disponible para iniciar sesión mientras la aplicación permanezca abierta.

**Why this priority**: Es el recorrido principal que permite incorporar a un nuevo cliente y representa el valor central de la función.

**Independent Test**: Puede probarse creando una cuenta con datos válidos y luego usando ese correo y contraseña para iniciar sesión sin haber abandonado ni recargado la aplicación.

**Acceptance Scenarios**:

1. **Given** el usuario está en la pantalla de Registro, **When** completa nombre, correo, contraseña, confirmación y acepta explícitamente los términos y condiciones y selecciona «Crear cuenta», **Then** se crea la cuenta de demostración y navega a `/login` con el mensaje «Cuenta creada correctamente».
2. **Given** el registro terminó correctamente, **When** llega a `/login`, **Then** el correo registrado aparece prellenado y puede iniciar sesión inmediatamente.
3. **Given** el usuario está en la pantalla de Registro, **When** selecciona «¿Ya tienes cuenta? Inicia sesión», **Then** navega a `/login` sin crear una cuenta.

---

### User Story 2 - Corregir datos inválidos (Priority: P1)

Un cliente envía el formulario con uno o más datos incorrectos. El sistema muestra el mensaje específico junto a cada campo afectado, conserva nombre y correo, y mueve el foco al primer campo inválido.

**Why this priority**: Evita frustración y permite completar el registro sin forzar al usuario a repetir información.

**Independent Test**: Puede probarse enviando combinaciones de campos vacíos o inválidos y verificando mensajes, conservación de datos y ubicación del foco.

**Acceptance Scenarios**:

1. **Given** el nombre está vacío, **When** el usuario envía el formulario, **Then** se muestra un mensaje junto al campo de nombre y el foco pasa al campo de nombre.
2. **Given** el correo tiene formato inválido, está registrado o contiene espacios externos, **When** el usuario lo normaliza o corrige y envía, **Then** se muestra el mensaje correspondiente junto al correo.
3. **Given** la contraseña no tiene entre 8 y 128 caracteres o la confirmación no coincide, **When** el usuario envía el formulario, **Then** se muestran los mensajes junto a los campos afectados y el foco pasa primero al campo inválido más temprano.

---

### User Story 3 - Recuperarse ante una operación no disponible (Priority: P2)

Si el registro no puede completarse por una falla general, el usuario conserva nombre y correo, recibe una explicación general sin detalles internos y puede intentar nuevamente.

**Why this priority**: Permite que el usuario comprenda la situación y conserve su progreso ante fallos temporales.

**Independent Test**: Puede probarse provocando una condición general de indisponibilidad y verificando el mensaje, la conservación de campos y la posibilidad de reenviar.

**Acceptance Scenarios**:

1. **Given** el registro no está disponible al enviar datos válidos, **When** ocurre la falla, **Then** se muestra un mensaje general, el formulario conserva nombre y correo y permite volver a intentarlo.
2. **Given** el formulario muestra una falla general, **When** el usuario corrige o reenvía datos válidos, **Then** puede completar el registro si la operación vuelve a estar disponible.

---

### Edge Cases

- Nombre compuesto únicamente por espacios debe considerarse vacío.
- Correo compuesto por mayúsculas o minúsculas se considera el mismo correo.
- Espacios al inicio o al final del correo deben ignorarse al validar y comparar cuentas.
- La confirmación de contraseña debe coincidir exactamente con la contraseña; diferencias de mayúsculas o caracteres cuentan como distintas.
- Una contraseña debe fallar si tiene menos de 8 caracteres o más de 128 caracteres.
- Intentar registrar un correo ya existente debe conservar nombre y correo y mostrar el error junto al correo.
- Si el envío falla por una condición general, no se deben revelar detalles internos ni limpiar nombre ni correo.
- Intentar seleccionar Google o Apple debe mostrar «Próximamente» sin llamar a autenticación social ni crear una cuenta.
- Intentar navegar por la ruta `/registro` o `/login` debe mostrar la vista correspondiente dentro de la aplicación.
- En móvil el panel de marca no debe mostrarse y los controles deben permanecer visibles y utilizables.
- El registro no debe persistir después de recargar o cerrar la aplicación.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema DEBE permitir abrir `/registro` desde el enlace «Regístrate» del inicio de sesión.
- **FR-002**: El sistema DEBE permitir navegar a `/login` mediante el enlace «¿Ya tienes cuenta? Inicia sesión» sin crear una cuenta.
- **FR-003**: El sistema DEBE mostrar los campos nombre completo, correo electrónico, contraseña y confirmar contraseña.
- **FR-004**: El sistema DEBE rechazar el envío si el nombre está vacío o contiene solo espacios.
- **FR-005**: El sistema DEBE rechazar correos con formato inválido.
- **FR-006**: El sistema DEBE rechazar correos ya registrados, comparándolos sin distinguir mayúsculas de minúsculas y después de eliminar espacios al inicio y al final.
- **FR-007**: El sistema DEBE rechazar contraseñas con menos de 8 caracteres o más de 128 caracteres.
- **FR-008**: El sistema DEBE rechazar el registro si la confirmación no coincide exactamente con la contraseña.
- **FR-009**: El sistema DEBE crear una cuenta de demostración solo cuando todas las reglas de validación sean satisfechas.
- **FR-010**: El sistema DEBE hacer disponible la nueva cuenta para iniciar sesión mientras la aplicación siga abierta.
- **FR-011**: Al enviarse el formulario, el sistema DEBE mover el foco al primer campo inválido.
- **FR-012**: El sistema DEBE mostrar mensajes junto al campo correspondiente para errores específicos de nombre, correo, contraseña y confirmación.
- **FR-013**: Ante una falla general, el sistema DEBE mostrar un mensaje general de reintento sin revelar detalles internos.
- **FR-014**: Ante cualquier validación o falla fallida, el sistema DEBE conservar los valores ingresados de nombre y correo.
- **FR-015**: Después de un registro exitoso, el sistema DEBE navegar a `/login`, mostrar «Cuenta creada correctamente» y dejar prellenado el correo registrado.
- **FR-016**: Las cuentas de demostración NO DEBEN persistirse al recargar o cerrar la aplicación.
- **FR-017**: El sistema DEBE requerir una única aceptación explícita de los términos y condiciones antes de registrar la cuenta.
- **FR-018**: El sistema DEBE rechazar el envío si no se aceptaron los términos y condiciones y colocar el foco en la casilla pendiente.
- **FR-019**: Después de una validación específica fallida, el sistema DEBE conservar los valores de contraseña y confirmación para facilitar la corrección.
- **FR-020**: Después de una falla general, el sistema DEBE limpiar los valores de contraseña y confirmación y conservar nombre y correo.
- **FR-021**: El botón principal DEBE mostrar literalmente el texto «Crear cuenta» y DEBE validar todos los campos antes de enviar.
- **FR-022**: Los botones Google y Apple DEBEN mostrar una alerta o mensaje «Próximamente» y NO DEBEN crear cuentas sociales ni autenticar usuarios.
- **FR-023**: En escritorio el sistema DEBE mostrar dos paneles y en móvil DEBE ocultar el panel de marca y mostrar solo el formulario.

### Key Entities *(include if feature involves data)*

- **Cuenta de demostración**: representa una identidad creada durante la sesión; incluye nombre completo, correo normalizado y contraseña.
- **Datos de Registro**: representa los valores temporales del formulario; incluye nombre, correo, contraseña y confirmación.
- **Resultado de Registro**: representa el resultado exitoso o fallido de la operación y determina la confirmación o los mensajes mostrados.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos el 95% de usuarios nuevos completa un registro válido en su primer intento cuando los datos son correctos.
- **SC-002**: Al menos el 95% de las cuentas válidas creadas puede iniciar sesión inmediatamente durante la misma sesión sin recargar ni cerrar la aplicación.
- **SC-003**: El 100% de los envíos con campos inválidos muestra el mensaje junto al campo correspondiente y coloca el foco en el primer campo inválido.
- **SC-004**: El 100% de los errores generales conserva nombre y correo y presenta una opción para reintentar.
- **SC-005**: El 100% de los usuarios puede regresar desde Registro al inicio de sesión sin crear una cuenta.
- **SC-006**: Los escenarios principales de Registro pueden completarse mediante teclado y sin que se pierda el contexto visual o auditivo de los errores.
- **SC-007**: El 100% de los registros exitosos navega a `/login`, muestra «Cuenta creada correctamente» y prellena el correo registrado.
- **SC-008**: El 100% de los clics en Google y Apple muestra «Próximamente» sin iniciar autenticación social.
- **SC-009**: En desktop se muestran dos paneles y en mobile se oculta el panel de marca en el 100% de las vistas evaluadas.

## Assumptions

- Se utiliza una cuenta de demostración durante la sesión actual; no existe una cuenta real ni persistencia en servidor.
- El correo válido sigue el formato estándar de una dirección de correo, sin dominios o proveedores especiales.
- El nombre completo se considera válido si contiene al menos un carácter distinto de espacio; no se exige separar nombres y apellidos.
- La contraseña se mide por caracteres ingresados y no se aplican requisitos adicionales de símbolos o mayúsculas.
- La confirmación de contraseña debe coincidir carácter por carácter.
- Cuando un registro falla por condiciones generales, el usuario puede reintentar sin necesidad de salir de la pantalla.
- Los botones Google y Apple muestran una alerta «Próximamente»; no realizan autenticación social ni crean cuentas.
- Verificación de correo, recuperación de contraseña e identidad real quedan fuera de alcance.
