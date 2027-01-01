# proyecto-programacion-3 · Gestor de Biblioteca

Trabajo práctico final de Programación 3: gestor de libros, autores, géneros y anotaciones hecho
con HTML, CSS, JavaScript y [Axios](https://axios-http.com/).

## Estado de cada sección

| Sección | Qué funciona |
| --- | --- |
| Usuarios | Crear cuenta e iniciar sesión |
| Libros | Listar, agregar, editar y eliminar |
| Géneros | Listar, agregar, editar y eliminar |
| Autores | Solo agregar (también desde el alta de un libro) |
| Anotaciones | No funciona en esta versión: la pantalla no abre el formulario ni lista las notas |

## Cómo correrlo

La app usa una API REST en `http://localhost:3000` con un archivo `db.json`, que no se versiona.
Necesitás Node.js.

1. Copiá los datos de ejemplo:

   ```bash
   cp db.example.json db.json
   ```

2. Levantá la API con json-server 0.17 (usa ids numéricos, que es lo que espera el código):

   ```bash
   npx json-server@0.17 --watch db.json --port 3000
   ```

3. En otra terminal, serví la carpeta (los scripts son módulos y no cargan abriendo el archivo
   directo):

   ```bash
   npx http-server -p 5500
   ```

4. Abrí `http://localhost:5500` e ingresá con `demo` / `demo1234`.

## Integrantes

Según el historial de commits:

- Agustin Rodriguez
- Agustin Maidana Diaz
- Axel Molina
- Lara Serrano ([Laraain](https://github.com/Laraain))
- Giacomo Marangon ([Giacomo3945](https://github.com/Giacomo3945))
- Esteban Najera ([najeraesteban](https://github.com/najeraesteban))

## Limitaciones

Es un trabajo académico y no es apto para producción: el login descarga la lista de usuarios y
compara la contraseña en el navegador, y las contraseñas se guardan en texto plano.
