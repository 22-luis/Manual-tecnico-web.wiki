\*\*

| Sección |  |
| ----- | :---- |
| Nombre del dato | Descripción del dato |

| Auth/User |  |
| ----- | :---- |
| firstName | Nombre del usuario. |
| lastName | Apellido del usuario. |
| email | Correo electrónico del usuario, del dominio “uca.edu.sv”. |
| role | Rol del usuario dentro del sistema. |
| password | Contraseña del usuario. |

| **Curriculum** |  |
| ----- | :---- |
| name | Nombre que se le ha asignado al curriculum. |
| subjects | Listado de materias que están asignadas al curriculum. |

| **Subjects** |  |
| ----- | :---- |
| code | Código único e identificativo de la materia. |
| index | Número correlativo asignado a la materia. |

| **Subject** |  |
| ----- | :---- |
| code | Código único e identificativo de la materia. |
| uv | Número de unidades valorativas asignadas a la materia. |
| name | Nombre que se le ha asignado a la materia. |
| description | Descripción correspondiente a la materia |
| weight | Valor o peso asignado a la materia. |
| prerequisite | Materia que se debió aprobar para poder cursar esta materia. |

| **Academic** |  |
| ----- | :---- |
| career | Carrera perteneciente al usuario |
| progress | Número de materias aprobadas. |
| cum | Coeficiente de Unidades de Mérito actual del usuario. |
| subjects | Listado de materias que ha cursado el usuario. |

| **Career** |  |
| ----- | :---- |
| data | Identificador único de la carrera. |

| **subjects (academic)** |  |
| ----- | :---- |
| data | Identificador único de la materia. |
| average | Promedio obtenido por el usuario en la asignatura. |
| approved | Booleano que indica si la asignatura ha sido aprobada por el usuario. |
| attempt | Número de intentos realizados por el usuario en la asignatura. |
| records | Una lista de registros relacionados con la asignatura. |

| **records** |  |
| ----- | :---- |
| average | Promedio obtenido por el usuario en un intento específico. |
| attempt | Número de intento en el que se obtuvo el promedio. |

| **Evaluation** |  |
| ----- | :---- |
| subject | Identificador único de la materia a la cual está sujeta la evaluación. |
| name | Nombre de la evaluación. |
| grade | Calificación obtenida por el usuario en la evaluación. |
| value | Valor o peso asignado a la evaluación. |