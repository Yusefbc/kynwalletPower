# Investigación: Registro de cuenta

## Decisiones

### D1. Integrar Registro en la navegación local existente

**Decisión**: usar estado de composición en `App` para alternar entre Inicio de sesión y Registro, sin introducir React Router ni una ruta adicional, dado que el repositorio actual no usa enrutador.

**Rationale**: satisface el recorrido solicitado, reutiliza el flujo existente y evita una dependencia nueva. Permite que «Regístrate» abra Registro y «Iniciar sesión» vuelva al inicio.

**Alternativas consideradas**:
- React Router: rechazada por YAGNI; no existe una necesidad aprobada de rutas profundas.
- Rutas basadas en `window.location`: rechazada por añadir complejidad innecesaria al demo local.

### D2. Extender el modelo de autenticación

**Decisión**: añadir cuentas mutables en memoria a la implementación concreta de `AuthGateway`, compartida por Registro e Inicio de sesión.

**Rationale**: permite crear una cuenta y usarla inmediatamente en la misma aplicación sin persistencia. El puerto conserva el dominio desacoplado de React.

**Alternativas consideradas**:
- Estado separado en un componente: rechazada porque Inicio de sesión no podría autenticarse contra la nueva cuenta.
- Persistencia en navegador: rechazada por la especificación y por el Principio V.

### D3. Validación compartida

**Decisión**: reutilizar `normalizeEmail`, `isValidEmail` y `isValidPasswordLength` desde `domain/validation.ts`. Añadir validación específica de nombre, confirmación y aceptación de privacidad como funciones puras del dominio.

**Rationale**: elimina duplicación de reglas ya existentes y mantiene las reglas de negocio fuera de React.

**Alternativas consideradas**:
- Validación duplicada en el formulario: rechazada por DRY y por separación de responsabilidades.
- Validación HTML nativa solamente: rechazada porque no garantiza mensajes consistentes ni foco controlado.

### D4. Registro preventivo frente a dobles envíos

**Decisión**: desactivar el envío mientras el caso de uso esté pendiente y hacer la operación atómica en el almacén. Antes de agregar una cuenta, verificar el correo normalizado y rechazar duplicados. El segundo envío concurrente recibe `already-registered` o encuentra la cuenta ya creada.

**Rationale**: evita que dos clics produzcan resultados contradictorios o dos operaciones sin control.

**Alternativas consideradas**:
- Solo desactivar el botón React: insuficiente frente a doble submit o llamadas directas al caso de uso.
- Timeout entre envíos: rechazada por ser una mitigación temporal menos sólida.

### D5. Presentación visual basada en Figma

**Decisión**: reutilizar `BrandPanel`, `TextField`, `PasswordField`, `Checkbox`, `Button`, `Alert`, `Divider`, `SocialButton` y los tokens existentes. La revisión detallada de estructura y screenshot del frame «04 · Registro» queda pendiente porque `get_design_context` y `get_screenshot` no están disponibles en las herramientas remotas de esta sesión.

**Rationale**: el plan no debe inventar valores visuales que no hayan sido verificados. Conserva las dimensiones conocidas del frame y exige comparación visual antes de la integración final.

**Alternativas consideradas**:
- Implementar desde la descripción textual sin revisión visual: rechazada por el riesgo de desviación de diseño.

### D6. Seguridad de contraseñas

**Decisión**: las contraseñas existen solo en el estado transitorio del formulario y en la cuenta mutable en memoria. No se serializan, persisten ni registran en logs.

**Rationale**: cumple la especificación y la Constitución sin añadir almacenamiento persistente ni telemetría.

**Alternativas consideradas**:
- `sessionStorage`/`localStorage`: rechazadas por persistencia no autorizada.
- Logs de depuración: rechazados por exposición de datos sensibles.

## Supuestos resueltos

- La cuenta nueva existe únicamente hasta recargar o cerrar la página.
- El correo normalizado es el identificador único para Registro e Inicio de sesión.
- El diseño se implementa con CSS Modules y tokens existentes.
- El envío general se representa mediante una falla recuperable controlada por el puerto.
