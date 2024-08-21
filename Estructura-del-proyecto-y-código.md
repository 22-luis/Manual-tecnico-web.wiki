# Estructura del proyecto

```
└── 📁pensum-front
    └── 📁.git/
    └── 📁.github/
    └── 📁.husky/
    └── 📁.vscode/
    └── 📁public/
    └── 📁src
        └── 📁assets
            └── 📁img/
        └── 📁common
            └── 📁constants/
            └── 📁enums/
            └── 📁helpers/
            └── 📁interfaces
                └── PensumResponse.interface.ts
                └── Subject.interface.ts
                └── SubjectStore.interface.ts
            └── 📁types/
        └── 📁components
            └── 📁cards/
            └── 📁header/
            └── 📁inputs
                └── PasswordInput.tsx
                └── PictureUpload.tsx
                └── SearchSubject.tsx
            └── 📁loaders
                └── PageLoader.tsx
                └── UserSkelleton.tsx
            └── 📁modals
                └── ConfirmationModal.tsx
                └── EditModal.tsx
            └── 📁notifications/
            └── 📁pensum
                └── PensumSubject.tsx
                └── PensumSubjectInfo.tsx
                └── PensumSubjectModal.tsx
                └── SubjectItem.tsx
            └── 📁sidebar
                └── SideBar.tsx
                └── SideBarDivider.tsx
                └── SideBarInfoExit.tsx
                └── SideBarSection.tsx
            └── 📁table
                └── PaginatedTable.tsx
                └── PreviewFormTable.tsx
                └── TableHeader.tsx
                └── utils.ts
        └── 📁context
            └── AuthContext.tsx
            └── SearchContext.tsx
        └── 📁hooks
            └── UseAuth.tsx
            └── UseSearch.tsx
        └── 📁layouts
            └── AuthLayout.tsx
            └── DashboardLayout.tsx
            └── SettingsLayout.tsx
        └── 📁models
            └── ChangePassword.dto.ts
            └── CreateCurriculum.dto.ts
            └── CreateCurriculumSubject.dto.ts
            └── CreateLogin.dto.ts
            └── CreateSubject.dto.ts
            └── CreateUser.dto.ts
            └── RequestResetPassword.dto.ts
            └── ResetPassword.dto.ts
            └── VerifyResetToken.dto.ts
        └── 📁pages
            └── 📁Curriculum
                └── 📁[id]/
                └── 📁new/
                └── page.tsx
            └── 📁Dashboard
                └── page.tsx
            └── 📁Faculty
                └── 📁[id]/
                └── 📁new/
                └── page.tsx
            └── 📁ForgotPassword
                └── 📁ResetPassword/
                └── 📁VerifyToken/
                └── page.tsx
            └── 📁Login
                └── page.tsx
            └── 📁NotFound
                └── page.tsx
            └── 📁Pensum
                └── 📁containers
                    └── 📁ModalContainer/
                    └── 📁SubjectContainer/
                └── 📁stores
                    └── Subjects.store.ts
                └── page.tsx
            └── 📁Redirect
                └── page.tsx
            └── 📁Settings
                └── 📁account
                    └── page.tsx
                └── 📁security
                    └── page.tsx
            └── 📁Subject
                └── 📁[id]/
                └── 📁new/
                └── page.tsx
            └── 📁User
                └── 📁[id]/
                └── 📁new/
                └── page.tsx
        └── 📁schemas
            └── ChangePassword.schema.ts
            └── Curriculum.schema.ts
            └── Faculty.schema.ts
            └── ForgotPassword.schema.ts
            └── Login.schema.ts
            └── ResetPassword.schema.ts
            └── Subject.schema.ts
            └── User.schema.ts
            └── VerifyToken.schema.ts
        └── 📁services
            └── Auth.service.ts
            └── Curriculum.service.ts
            └── Faculty.service.ts
            └── Subject.service.ts
            └── User.service.ts
        └── 📁utils
            └── MatchRoles.util.ts
            └── PrivateRoute.tsx
        └── 📁validations
            └── Password.validation.ts
            └── ValidateEmail.validation.ts
            └── ValidateIdentifier.validation.ts
            └── ValidateUsername.ts
        └── App.tsx
        └── index.css
        └── main.tsx
        └── vite-env.d.ts
    └── .dockerignore
    └── .env.example
    └── .eslintignore
    └── .eslintrc.cjs
    └── .gitignore
    └── .npmrc
    └── .prettierignore
    └── .prettierrc
    └── commitlint.config.ts
    └── docker-compose.yml
    └── Dockerfile
    └── index.html
    └── nginx.conf
    └── package-lock.json
    └── package.json
    └── pnpm-lock.yaml
    └── postcss.config.js
    └── README.md
    └── tailwind.config.js
    └── tsconfig.json
    └── tsconfig.node.json
    └── vite.config.ts
```

## Descripción de carpetas y archivos en pensum-front 

* .dockerignore : Lista de archivos y directorios que Docker debe ignorar.   
* .env.example : Archivo de ejemplo de variables de entorno para configuración local.   
* .eslintrc.cjs : Configuración de ESLint para el análisis estático del código.  
* 📁.github/📁workflows/docker-image.yml : Define el flujo de trabajo para construir, probar y publicar una imagen Docker automáticamente.  
* .gitignore : Lista de archivos y directorios que Git debe ignorar.   
* docker-compose.yml : Definición de servicios, redes y volúmenes para Docker Compose.   
* Dockerfile : Instrucciones para construir la imagen Docker de la aplicación.   
* index.html : Archivo HTML principal que carga la aplicación web.  
* nginx.conf : Configuración de Nginx para servir la aplicación.   
* package-lock.json : Archivo de bloqueo de versiones de dependencias para NPM.   
* package.json : Información del proyecto y listado de dependencias para NPM.   
* pnpm-lock.yaml : Archivo de bloqueo de versiones de dependencias para PNPM.  
*  postcss.config.js : Configuración de PostCSS para procesar CSS.  
* public/ : Archivos estáticos públicos, como imágenes y fuentes.  
* manifest.json : Define metadatos para aplicaciones web progresivas (PWA) o extensiones de navegador, incluyendo información como nombre, íconos y configuración de inicio.  
* src: Código fuente de la aplicación.  
* tailwind.config.js : Configuración de Tailwind CSS.   
* tsconfig.json : Configuración del compilador TypeScript.   
* tsconfig.node.json : Configuración adicional de TypeScript específica para Node.js.   
* vite.config.ts : Configuración de Vite para el bundling y desarrollo del proyecto.

## Descripción de carpetas y archivos en src: 

* App.tsx : Componente principal de la aplicación que define la estructura general y el enrutamiento.  
* 📁assets : Contiene recursos estáticos como imágenes y otros archivos multimedia.   
* 📁img/ : Directorio para almacenar imágenes utilizadas en la aplicación.   
* 📁common : Contiene elementos y utilidades comunes que son reutilizables en toda la aplicación.  
* 📁components : Contiene componentes reutilizables en la aplicación.   
* 📁hooks/ : Contiene hooks personalizados de React para encapsular lógica reutilizable.   
* index.css : Archivo de estilos CSS globales para la aplicación.   
* 📁layouts/ : Contiene componentes de diseño que estructuran la disposición de las páginas.   
* main.tsx : Archivo principal de entrada de la aplicación que inicializa la aplicación React.   
* 📁models/ : Define modelos de datos utilizados en la aplicación.   
* 📁pages : Contiene las páginas de la aplicación, cada una representando una vista o ruta.  
* 📁services/ : Contiene servicios para la comunicación con APIs o manejo de lógica de negocio.   
* 📁utils/ : Contiene utilidades y funciones auxiliares utilizadas en la aplicación.   
* vite-env.d.ts : Define tipos de entorno para Vite, el bundler de la aplicación.

## Descripción de carpetas y archivos en src/common 

* 📁constants : Contiene archivos con constantes utilizadas en toda la aplicación.  
  * colors.ts : Define los colores utilizados en la aplicación.  
  * romanNumbers.ts : Contiene constantes para números romanos.  
* 📁enums : Define enumeraciones utilizadas en la aplicación.  
  * role.enum.ts : Define los roles y permisos disponibles en la aplicación.  
* 📁helpers : Contiene funciones auxiliares y utilitarias.  
  * capitalize-first-char.helper.ts : Función para capitalizar el primer carácter de una cadena.  
  * verify-domain.helper.ts : Función para verificar dominios en la aplicación.  
* 📁interfaces : Define interfaces TypeScript para el tipado estático en la aplicación.  
  * IPensumResponse.interface.ts : Define la estructura de la respuesta para el pensum.  
  * ISubject.interface.ts : Define la estructura de un sujeto.  
  * ISubjectStore.interface.ts : Define la estructura para el almacenamiento de sujetos.  
* 📁types : Contiene tipos personalizados para usar en la aplicación.  
  * ApiResponse.type.ts : Define el tipo para las respuestas de la API.

## Descripción de carpetas y archivos en src/components 

* 📁common : Contiene componentes comunes reutilizables en la aplicación.  
  *  Card.tsx : Componente para mostrar una tarjeta de información.  
  * ConfirmationModal.tsx : Componente para mostrar un modal de confirmación.  
  * PasswordInput.tsx : Componente para campos de entrada de contraseña con funcionalidades adicionales.  
  * PictureUpload.tsx : Componente para la carga de imágenes de perfil o similares.  
  * UserSkelleton.tsx : Componente para mostrar un esqueleto de usuario mientras se carga la información.  
* 📁header : Contiene componentes relacionados con la cabecera de la aplicación.  
  * TopBar.tsx : Componente para la barra superior de la aplicación.  
* 📁loader : Contiene componentes para mostrar indicadores de carga.  
  * PageLoader.tsx : Componente para mostrar un indicador de carga a nivel de página.  
* 📁notifications : Contiene componentes para mostrar notificaciones.  
  * CustomToast.tsx : Componente para mostrar mensajes de notificación tipo "toast".  
* 📁pensum : Contiene componentes específicos para la funcionalidad de pensum.  
       * PensumSubject.tsx : Componente para mostrar la información de un sujeto del pensum.  
       * PensumSubjectInfo.tsx : Componente para mostrar detalles adicionales de un sujeto del pensum.  
       * PensumSubjectModal.tsx : Componente para mostrar un modal con información de un sujeto del pensum.  
       * SearchSubject.tsx : Componente para buscar sujetos en el pensum.  
       * SubjectItem.tsx : Componente para mostrar un ítem de sujeto en una lista.  
* 📁sidebar : Contiene componentes relacionados con la barra lateral.  
       * SideBar.tsx : Componente para la barra lateral principal de navegación.  
       * SideBar\_Divider.tsx : Componente para dividir secciones en la barra lateral.  
       * SideBar\_InfoExit.tsx : Componente para mostrar información y opciones de salida en la barra lateral.  
       * SideBar\_Section.tsx : Componente para agrupar elementos en secciones dentro de la barra lateral.  
* 📁table : Contiene componentes para mostrar tablas de datos.  
       * PaginatedTable.tsx : Componente para mostrar una tabla con paginación.  
       * PreviewFormTable.tsx : Componente para mostrar una tabla con vista previa de formularios.  
       * TableHeader.tsx : Componente para la cabecera de una tabla.  
       * utils.ts : Contiene utilidades y funciones auxiliares para el manejo de tablas.  
    

## Descripción de carpetas y archivos en src/pages

* 📁Curriculum : Páginas relacionadas con el currículo.  
  *  📁new : Página para crear un nuevo currículo.  
    * page.tsx : Página para la creación de un nuevo currículo.  
  * page.tsx : Página principal del currículo.  
  * 📁\[id\] : Página para mostrar el currículo específico por ID.  
    *  page.tsx : Página para el detalle del currículo basado en el ID.

* 📁Dashboard : Página principal del panel de control.  
  * page.tsx : Página para el panel de control del usuario.  
* 📁Faculty : Páginas relacionadas con el personal.  
  * 📁new : Página para agregar un nuevo miembro del personal.  
    * page.tsx : Página para la creación de un nuevo miembro del personal.  
  * page.tsx : Página principal del personal.  
  * 📁\[id\] : Página para mostrar los detalles del personal específico por ID.  
    * page.tsx : Página para el detalle del personal basado en el ID.

* 📁ForgotPassword : Páginas relacionadas con la recuperación de contraseña.  
  * page.tsx : Página principal para el proceso de recuperación de contraseña.  
  * 📁ResetPassword : Página para restablecer la contraseña.  
    * page.tsx : Página para restablecer la contraseña.  
  * 📁VerifyToken : Página para verificar el token de restablecimiento de contraseña.  
    * page.tsx : Página para la verificación del token.  
* 📁Login : Página de inicio de sesión.  
  * page.tsx : Página de inicio de sesión de usuarios.


* 📁NotFound : Página de error 404 para rutas no encontradas.  
  * page.tsx : Página que se muestra cuando una ruta no existe.  
* 📁Pensum : Páginas relacionadas con el pensum.  
  * 📁containers : Contiene contenedores específicos para el pensum.  
    * 📁ModalContainer : Contenedor para los modales del pensum.  
      * ModalContainer.tsx : Componente para la visualización de modales del pensum.  
  * 📁SubjectContainer : Contenedor para los temas del pensum.  
    * SubjectContainer.tsx : Componente para la visualización de los temas del pensum.  
  * page.tsx : Página principal del pensum.  
  * 📁stores : Contiene tiendas de estado para el pensum.  
    * Subjects.store.ts : Archivo para la gestión del estado de los temas del pensum.  
* 📁Redirect : Página de redirección.  
  * page.tsx : Página para redirigir a los usuarios a otras rutas.  
* 📁Settings : Páginas relacionadas con la configuración del usuario.  
  * 📁account : Configuración de la cuenta del usuario.  
    * page.tsx : Página para gestionar la configuración de la cuenta.  
  * 📁security : Configuración de seguridad del usuario.  
    * page.tsx : Página para gestionar la configuración de seguridad.  
* 📁Subject : Páginas relacionadas con los temas.  
  * 📁new : Página para crear un nuevo tema.  
    * page.tsx : Página para la creación de un nuevo tema.  
  * page.tsx : Página principal de los temas.  
  * 📁\[id\] : Página para mostrar los detalles del tema específico por ID.  
    * page.tsx : Página para el detalle del tema basado en el ID.  
* 📁User : Páginas relacionadas con los usuarios.  
  * 📁new : Página para crear un nuevo usuario.  
    * page.tsx : Página para la creación de un nuevo usuario.  
  * page.tsx : Página principal de usuarios.  
  * 📁\[id\] : Página para mostrar los detalles del usuario específico por ID.  
    * page.tsx : Página para el detalle del usuario basado en el ID.

# Estructura del código

![image](https://github.com/user-attachments/assets/e1d43be3-4cd7-47e9-8fd4-be998cdf555d)
