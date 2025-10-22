1. Resumen del proyecto - Tecnica

Es una aplicacion Web con el objetivo de hacer un CRUD de Usuarios, pero con cierta configuracion que se utilizara a partir de la base de datos, dependiente de sus permisos que se le asignen.

Logica.
En la base de datos se crearn tablas donde indica que el tipo de usuario, el usuario que permisos contara, cuales seran sus roles, y que roles tendra disponibles.

2. Tecnologías utilizadas

- Lenguaje: C#
- Frameworks: ASP.NET Framework (From Vacio)
- Diseño web: Creacion de las vista y diseño se realizo desde 0 y se creo una Site.Master o pagina maestra que contenga el formato de igual forma le agregamos un tema predeterminado de css/bulma.
- Base de datos: SQL Server 

3. Arquitectura del proyecto

La estructura abarca implicitamente en la creacion del site Master y otras 3 paginas .aspx que tendran la funcion de ser los formularios de Index, login y Registrarse, estas paginas tienen consido internamente una clase que es donde se programara las funciones y la redireccion hacia los otros formularios

