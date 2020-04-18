Esta wiki contiene las instrucciones en español para desarolladores de el proyecto OpenTrace El Salvador.

* Flujo de Desarrollo:
    1. Identifica el Issue en que deseas trabajar
    2. Crea un nuevo branch local a partir de `dev` de la forma `usuario/#issue_descripcion`. P.E.: `mxgxw/0_no_compila`
    3. Una vez termines empuja tu branch al origen y solicita revisión del PR. El PR será aceptado bajo el siguiente criterio.
        * El código compila sin necesidad de intervención manual.
        * El código no rompe funcionalidad existente.
        * El código resuelve correctamente el issue mencionado.
    4. Una vez el PR sea aceptado el mantainer cerrará el issue referenciado.
* Documentación de referencia
    1. [Repositorio Origen](https://github.com/opentrace-community/opentrace-android)
    2. [Repositorio de funciones en la nube](https://github.com/svconectado/opentrace-cloud-functions)
    2. [Paper de funcionamiento del protocolo](https://bluetrace.io/static/bluetrace_whitepaper-938063656596c104632def383eb33b3c.pdf)