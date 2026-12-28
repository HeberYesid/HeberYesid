[← Perfil](../README.md) · [Caso de cotizaciones](cotizaciones.md)

# Aula al Día · Una clase vista desde tres roles

**React, Vite y Django REST Framework** · [Interfaz pública](https://github.com/HeberYesid/AulaAlDia-frontend) · [Abrir aplicación](https://aula-al-dia-frontend.vercel.app/)

Un docente necesita registrar asistencia desde su horario. Una familia quiere consultar el seguimiento de un estudiante. Administración mantiene los cursos y sus responsables. El reto es que cada persona encuentre la información que le corresponde sin tener que recorrer los paneles de los demás.

## Recorrido con datos ficticios

| Rol | Tarea en el ejemplo | Decisión de diseño |
| --- | --- | --- |
| Administración | Crear el curso A y asignar un docente | Centralizar la configuración académica |
| Docente | Abrir la clase y registrar una ausencia | Vincular el registro al contexto de la clase |
| Estudiante o tutor | Consultar el seguimiento individual | Separar la consulta personal de la edición del grupo |

## De la pantalla al servidor

```mermaid
flowchart TD
  A[Panel docente] --> D[API Django REST]
  B[Vista familiar] --> D
  C[Administración] --> D
  D --> E[Permisos y alcance del curso]
  E --> F[Horarios]
  E --> G[Asistencia]
  E --> H[Boletines]
```

La interfaz organiza las tareas por rol. En el servidor, los permisos y las reglas académicas se gestionan por separado. Para evaluar una nueva función revisaría dos recorridos, el de quien debe poder usarla y el de quien no debe acceder a ese curso.

**Prueba propuesta.** Con dos cursos ficticios, registrar una ausencia en A, consultar el historial correspondiente y comprobar que ese cambio no altera B. Repetir con una cuenta que solo tenga acceso a B. Medir el tiempo para completar el registro y contar las correcciones posteriores.

[Explorar las rutas en React](https://github.com/HeberYesid/AulaAlDia-frontend/blob/main/src/App.jsx) · [Consultar sobre un proyecto educativo](https://www.linkedin.com/in/heberyesid/)
