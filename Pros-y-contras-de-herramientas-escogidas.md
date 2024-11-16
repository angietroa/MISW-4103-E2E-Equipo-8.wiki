Las herramientas escogidas para la el _Visual Regression Testing - VRT_ fueron **Resemble JS** y **Pixelmatch**. A continuación, sus pros y contras:


|Aspecto | Resemble Js |Pixelmatch|
|-- | -- | --|
|Funcionalidad principal | - Pro: Ideal para verificar similitudes generales entre imágenes y resaltar áreas de cambio. <br/> - Contra: No es tan precisa en el análisis por cada "pixel". | - Pro: Muy precisa y adecuada para pruebas de regresión visual en interfaces web. <br/> - Contra: No tiene análisis avanzado de percepción visual; depende completamente de diferencias exactas de píxeles. |
|Facilidad de uso | - Pro: Ofrece una API sencilla con funciones predefinidas para cargar imágenes y comparar. <br/> - Contra: No tiene una interfaz visual lista para usar; requiere integración y construcción de reporte | - Contra: No tiene una interfaz visual lista para usar; requiere integración y construcción de reporte. |
|Rendimiento| - Pro: Es buena para casos donde el rendimiento de las pruebas no sea critico. <br /> - Contra: Al hacer pruebas masivas o rápidas no es tan eficiente. | - Pro: Buen rendimiento, incluso con grandes volúmenes de imágenes. <br/>  |
|Caso de uso| - Pro: Ideal para hacer análisis de cambios de cambios visuales y destacados.  | -Pro: Adecuada para proyectos que requieren exactitud en los píxeles y tolerancias ajustadas. |
|Soporte para tolerancia personalizada|- Pro: Permite configurar tolerancias visuales para ignorar cambios menores.	|- Contra: Tolerancias limitadas, enfocadas en diferencias absolutas de píxeles.|
|Flexibilidad|- Pro: Puede adaptarse a diferentes escenarios visuales al ajustar los niveles de sensibilidad.|- Contra: Menos flexible para ignorar cambios menores como bordes suaves o degradados.|
|Integración|- Contra: Requiere configuración adicional para integrarse con sistemas de automatización.|- Pro: Fácil integración con herramientas como Puppeteer y Cypress para pruebas end-to-end.|
|Soporte comunitario	|- Contra: Menor documentación y ejemplos en comparación con otras herramientas.|- Pro: Comunidad activa y ejemplos disponibles en proyectos de código abierto.|


