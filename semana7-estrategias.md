# Estrategias usadas para la generación de datos
La herramienta elegida para realizar las pruebas e2e con generación de datos es **Cypress**.

## Pool de datos a priori
Se decidió hacer la creación de esquemas en la herramienta _Mockaroo_ y una vez definidos se descargaron en formato `JSON`, se guardaron dentro del proyecto en la carpeta `data-generation/cypress/data-a-priori` y se usaron en los respectivos escenarios llamando el archivo que correspondiera.

## Pool de datos pseudo-aleatorio
Para esta estrategia, se crearon APIs expuestas por _Mockaroo_ que responden datos aleatorios con base en los esquemas anteriormente definidos en la estrategia de "pool de datos a priori"; en medio de la ejecución del escenario se usaba la función `cy.request` solicitando el esquema.

## Escenario aleatorio
En esta estrategia se uso la libreria `faker` para la generación de datos aleatorios según el escenario.