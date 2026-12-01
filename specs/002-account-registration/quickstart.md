# Guía rápida: validar Registro

## Prerequisitos

- Node.js 20 o superior.
- Dependencias instaladas: `npm install`.
- Repositorio ubicado en la raíz del proyecto.

## Ejecutar

```bash
npm run dev
```

Abrir la URL local mostrada por Vite.

## Escenarios principales

### Registro exitoso e inicio de sesión

1. Desde Inicio de sesión, seleccionar «Regístrate».
2. Completar nombre, correo válido, contraseña de 8 a 128 caracteres y confirmación coincidente.
3. Marcar la casilla de aceptación de términos y condiciones.
4. Seleccionar «Crear cuenta».
5. Verificar que la aplicación navega a `/login`, muestra «Cuenta creada correctamente» y prellena el correo.

### Acciones sociales y responsive

1. Seleccionar Google o Apple en `/registro` y verificar el mensaje «Próximamente».
2. Abrir `/registro` en escritorio y verificar dos paneles.
3. Abrir `/registro` en móvil y verificar que solo aparece el formulario.

Resultado esperado: las acciones sociales no crean cuentas y el responsive oculta el panel de marca en móvil.

### Correo duplicado normalizado

1. Registrar `Usuario@Ejemplo.com`.
2. Intentar registrar `  usuario@ejemplo.COM `.
3. Verificar el error junto al correo.

Resultado esperado: no se crea una segunda cuenta.

### Validación y foco

1. Enviar el formulario vacío.
2. Confirmar errores junto a nombre, correo, contraseña, confirmación y aceptación.
3. Comprobar que el foco pasa al primer campo inválido según el orden del formulario.

Resultado esperado: no se modifica el correo ni el nombre válidos al corregir otros campos.

### Contraseñas distintas

1. Introducir una contraseña válida y una confirmación distinta.
2. Enviar.
3. Verificar el mensaje junto a la confirmación.

Resultado esperado: las contraseñas permanecen disponibles para corrección cuando el fallo es específico.

### Reintento general

1. Provocar el resultado `unavailable` del puerto de demostración.
2. Verificar el mensaje general y la opción de reintentar.
3. Comprobar que nombre y correo permanecen y que contraseñas se limpian.
4. Reintentar y completar el registro.

Resultado esperado: el reintento puede crear la cuenta sin reinicializar todos los datos personales.

### Navegación y teclado

1. Abrir Registro desde el enlace de Inicio de sesión.
2. Recorrer el formulario usando Tab.
3. Verificar etiquetas, mensajes accesibles y el anillo de foco.
4. Usar el botón de volver sin crear una cuenta.

Resultado esperado: no hay pérdidas de foco ni elementos inaccesibles por teclado.

## Comandos

```bash
npm test
npm run test:coverage
npm run lint
npm run format
npm run typecheck
npm run build
npm run verify
```

La revisión visual de escritorio y móvil debe compararse con el frame «04 · Registro» cuando estén disponibles `get_design_context` y `get_screenshot`.
