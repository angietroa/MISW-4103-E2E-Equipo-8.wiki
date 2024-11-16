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
|Soporte para pruebas visuales complejas	|- Contra: Menos eficiente en escenarios con múltiples capas o elementos dinámicos.	|- Pro: Maneja bien cambios en interfaces con detalles finos y diseños complejos.|
|Compatibilidad con diferentes formatos de imagen	|- Pro: Soporta varios formatos como PNG y JPG, con buen manejo de compresión y calidad.	|- Contra: Limitado principalmente a imágenes en formato PNG.|
|Detección de cambios dinámicos	|- Contra: Menos adecuada para detectar cambios sutiles en áreas con animaciones o sombras complejas.	|- Pro: Preciso en detectar incluso los cambios más mínimos en áreas específicas.|
|Escalabilidad en proyectos grandes	|- Contra: Puede volverse lento o complejo en proyectos con cientos de imágenes.	|- Pro: Mejor rendimiento y capacidad de escalabilidad en grandes repositorios de imágenes.|
|Métricas y análisis	|- Pro: Ofrece métricas como porcentaje de diferencia y mapas de calor visualmente intuitivos.	|- Contra: Solo ofrece métricas básicas de comparación y requiere herramientas externas para análisis avanzado.|
|Configuración inicial	|- Pro: Requiere poca configuración para comenzar con comparaciones simples.	|- Contra: Configuración inicial más técnica, especialmente al integrarse con otras herramientas.|