# LifeOS v1.0.1 — prototipo local-first

## Qué incluye
- Objetivos históricos 2024–2027 importados desde las listas compartidas.
- Edición de estados y alta de objetivos.
- Daily Reflection con las tres preguntas y calendario navegable.
- Habit Builder mensual.
- Historial anual y objetivos recurrentes (vista inicial).
- Bóveda local cifrada con AES-256-GCM y PBKDF2.
- Exportación e importación de backup cifrado.
- PWA básica y caché offline.

## Cómo abrir
La forma recomendada es servir esta carpeta desde `localhost` o HTTPS. Por ejemplo, con Python instalado:
`python -m http.server 8000`
Después abre `http://localhost:8000` en el navegador.

Para instalar en móvil como PWA, publica la carpeta en un hosting HTTPS estático gratuito (por ejemplo GitHub Pages) y abre la URL en el móvil. Los datos permanecen en el navegador/dispositivo, no en el hosting.

## Seguridad: leer antes de usar
- La primera vez crea una contraseña larga y única (mínimo 10 caracteres).
- La contraseña no se guarda. Si la pierdes, los datos no se pueden descifrar.
- Exporta backups cifrados con regularidad y guárdalos en un lugar seguro.
- Esta es una primera versión/prototipo. No ha pasado una auditoría de seguridad.
- El cifrado protege el contenido almacenado, pero un dispositivo comprometido, un navegador malicioso o una sesión desbloqueada pueden exponer datos.
- No hay sincronización entre dispositivos en esta versión.
- Las notificaciones push programadas con la app cerrada no están implementadas; el permiso de notificaciones es solo una comprobación inicial.

## Notas de datos
Los estados históricos se han importado según los símbolos ✓ y ◦ de las listas compartidas. Algunos objetivos generales y sus subobjetivos pueden duplicarse intencionadamente para conservar la estructura original. El objetivo “1 P per week” se conserva literalmente como “One P per week — on progress” hasta que se aclare su significado.


v1.0.2: importación de backups ahora solicita la contraseña del backup y deriva la clave usando la sal incluida en el archivo, permitiendo restaurar en otro navegador.
