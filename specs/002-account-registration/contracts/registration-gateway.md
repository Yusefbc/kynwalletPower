# Contrato: almacenamiento y registro de cuenta

## Puerto de aplicación

```ts
export type RegistrationData = {
  name: string;
  email: string;
  password: string;
  confirmation: string;
  acceptedTerms: boolean;
};

export type RegistrationFieldErrors = Partial<{
  name: string;
  email: string;
  password: string;
  confirmation: string;
  acceptedTerms: string;
}>;

export type RegistrationResult =
  | { kind: 'success'; displayName: string; email: string }
  | { kind: 'validation-error'; fieldErrors: RegistrationFieldErrors }
  | { kind: 'already-registered' }
  | { kind: 'unavailable' };

export type Register = (data: RegistrationData) => Promise<RegistrationResult>;
```

## Contrato del almacén

El almacén debe ofrecer una operación atómica que:

1. Normalice el correo con `trim().toLowerCase()`.
2. Verifique si ya existe una cuenta con ese correo.
3. Si existe, devuelva `already-registered` sin modificar la colección.
4. Si no existe y la operación es disponible, agregue una sola cuenta inmutable y devuelva `success`.
5. Si el sistema no está disponible, devuelva `unavailable` sin revelar detalles internos.

El puerto usado por Registro e Inicio de sesión debe compartir la misma colección mutable de cuentas en memoria. Inicio de sesión debe resolver ambas cuentas iniciales y cuentas registradas usando el correo normalizado.

## Restricciones

- No usar red ni persistencia en navegador.
- No copiar contraseñas a logs, respuestas visibles o almacenamiento persistente.
- No aceptar correos duplicados diferenciados solo por mayúsculas o espacios periféricos.
- No permitir un segundo alta concurrente una vez que el correo ya existe.
- Mantener contraseña y confirmación fuera de resultados y entidades expuestas a la UI salvo el dato temporal del formulario.

## Navegación UI

- La confirmación incluye una acción para volver a Inicio de sesión.
- El correo registrado se prellena al abrir Inicio de sesión desde la confirmación.
- «Volver al inicio de sesión» conserva el comportamiento sin crear la cuenta.
