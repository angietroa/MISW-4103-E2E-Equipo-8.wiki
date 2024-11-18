## Funcionalidades:

|Id|Nombre|Descripción|
|---|---|---|
|F001|Crear post|Permite a un usuario autenticado crear nuevas publicaciones en la plataforma. Esta funcionalidad facilita la creación de contenidos que puede ser compartido con otros usuarios|
|F002|Crear página|Permite a un usuario autenticado crear una nueva página en el sistema. El usuario deberá proporcionar datos como el título de la página, el contenido y opcionalmente etiquetas o metadatos. La funcionalidad debe validar que los campos obligatorios estén completos y los datos ingresados sean válidos. Una vez creada, la página debe estar disponible para ser visualizada, editada o eliminada por el usuario.|
|F003|Crear tag|Permitir a un usuario autenticado crear nuevos tags (etiquetas), las cuales pueden asociarse a publicaciones. Esta funcionalidad ayuda a organizar el contenido, facilitando la búsqueda y la navegacion dentro de la plataforma mediante el uso de palabras claves|
|F004|Crear miembro|Permite a un administrador crear un nuevo miembro en el sistema. El administrador debe digitar como mínimo: nombre y correo electrónico. La funcionalidad debe validar que el nombre no sea vacío y el correo electrónico sea válido. Una vez creado, el miembro debe estar visible en la lista de miembros del sistema.|
|F005|Editar página|Permite a un usuario autenticado modificar el contenido de una página previamente creada. El usuario puede cambiar el título, contenido, y otros detalles. La funcionalidad debe asegurar que los datos ingresados sean válidos y que los cambios se guarden correctamente. El sistema debe permitir al usuario ver la página actualizada después de guardar los cambios.|

## Escenarios escogidos para VRT:
|Id Funcionalidad|Id Escenario|Descripción|Implementado Kraken|Implementado Cypress
|---|---|---|---|---|
|F001|	E001	|Crear post con solo textos|Si|Si|
|F001|	E002	|Crear post con solo imágenes|Si|Si|
|F001|	E003	|Crear post con HTML|Si|Si|
|F002|	E007	|Crear página con Markdown|Si|Si|
|F002|	E009	|Crear página adjuntando un archivo|Si|Si|
|F003|	E012	|Crear tag con nombre y demás atributos|Si|Si|
|F003|	E013	|Crear tag con metadata|Si|Si|
|F004|	E016	|Crear miembro con todos sus atributos|Si|Si|
|F005|	E018	|Editar fecha de publicación de página|Si|Si|
|F005|	E020	|Editar URL de la página|Si|Si|