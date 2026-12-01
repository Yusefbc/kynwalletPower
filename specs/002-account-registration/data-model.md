# Modelo de datos: Registro de cuenta

## RegistrationData

Representa el estado transitorio del formulario.

| Campo | Tipo | Regla |
|---|---|---|
| `name` | `string` | debe contener al menos un carácter distinto de espacio |
| `email` | `string` | formato válido y longitud máxima de 254 tras normalizar |
| `password` | `string` | entre 8 y 128 caracteres; no se recorta |
| `confirmation` | `string` | coincide exactamente con `password` |
| `acceptedTerms` | `boolean` | debe ser `true` |

Los valores `name` y `email` se conservan ante errores de campo y errores generales. `password` y `confirmation` se conservan ante validación específica y se limpian ante falla general.

## RegistrationAccount

Extensión conceptual de `DemoAccount` existente.

| Campo | Tipo | Uso |
|---|---|---|
| `displayName` | `string` | nombre normalizado mostrado después del inicio de sesión |
| `email` | `string` | correo normalizado en minúsculas y sin espacios periféricos |
| `password` | `string` | secreto transitorio usado por el demo en memoria |

## RegistrationErrors

Errores asociados a campos:

- `name`: nombre vacío o compuesto solo por espacios.
- `email`: requerido, inválido o ya registrado.
- `password`: requerida, demasiado corta o demasiado larga.
- `confirmation`: requerida o no coincide exactamente.
- `acceptedTerms`: aceptación pendiente.

Los errores se representan sin mensajes internos ni datos sensibles.

## RegistrationResult

- `success`: cuenta registrada y disponible inmediatamente para autenticación.
- `validation-error`: existe al menos un error de campo.
- `already-registered`: correo normalizado ya existente.
- `unavailable`: falla general recuperable.

## Relación con autenticación

`InMemoryAuthGateway` pasa a administrar una colección mutable de `DemoAccount`. Tanto `register` como `authenticate` consultan y modifican esa misma colección. La operación usa el correo normalizado como llave lógica única.

## Invariante de doble envío

Una cuenta existe una sola vez para un correo normalizado. El registro verifica duplicados dentro de la operación antes de agregarla. La UI impide envíos simultáneos y el puerto puede devolver `already-registered` si el segundo envío llega después de completar el primero.

## Ciclo de vida

1. El formulario pasa de `idle` a `submitting`.
2. El caso de uso valida campos y delega en el puerto.
3. El puerto puede crear la cuenta o devolver un resultado.
4. Ante éxito, el formulario pasa a `success` y conserva un contexto mínimo con el correo normalizado.
5. Ante validación o duplicado, vuelve a `idle` y presenta errores.
6. Ante falla general, vuelve a `idle`, conserva nombre/correo y limpia contraseñas.
7. Al volver a Inicio de sesión, el correo registrado puede prellenarse.
8. Recargar o cerrar la aplicación elimina todas las cuentas creadas.
