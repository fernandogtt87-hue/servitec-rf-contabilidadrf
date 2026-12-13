# Contabilidad ServiTéc RF
Aplicación contable web sincronizada con Firebase Authentication y Cloud Firestore.

## Sincronización
- Ambos teléfonos deben iniciar sesión con una cuenta habilitada en Firebase Authentication.
- Los movimientos y la configuración se guardan en Firestore en `contabilidad/principal`.
- La primera sesión crea el documento con los datos iniciales si Firestore todavía está vacío.
- Los cambios posteriores se reciben mediante el listener en tiempo real.

## Publicación
El repositorio está preparado para GitHub Pages desde `main` y `/(root)`.
