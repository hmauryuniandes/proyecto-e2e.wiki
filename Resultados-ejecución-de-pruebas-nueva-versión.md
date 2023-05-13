# Ghost 3.41.1 vs Ghost 4.44.0

|Escenario| Herramienta de Pruebas | Resultado | Observación |
|:----|:----|:----|:----|
|ES001| Kraken | Paso |  |
|ES002| Kraken | Falló | En el paso para abrir el profile se encontró un elemento diferente. La prueba fue ajustada para generar el reporte |
|ES003| Kraken | Falló | Después de guardar el post el botón para ir atrás tiene un selector diferente. La prueba fue ajustada para generar el reporte.|
|ES004| Kraken | Falló | Después de guardar el post el botón para ir atrás tiene un selector diferente. La prueba fue ajustada para generar el reporte. |
|ES005| Kraken | Falló | Después de guardar el post el botón para ir atrás tiene un selector diferente. La prueba fue ajustada para generar el reporte.|
|ES006| Kraken | Falló  | En el paso I write a title. Se cambio el page object para que ubicara el titulo de la pagina |
|ES007| Kraken | Falló  | En el paso I click on first page. Se cambio la etiqueta que identificaba las paginas en el page object |
|ES008| Kraken | Falló  | En el paso I click on first page. Se cambio la etiqueta que identificaba las paginas en el page object  |
|ES009| Kraken | Falló | En el paso I click sign out para hacer el logout.|
|ES010| Kraken | Falló | En el paso I click sign out para hacer el logout. |
|ES011| Kraken | Falló | En el paso I click sign out para hacer el logout. |
|ES012| Kraken | Falló | En el paso I enter name post "<POST1> textarea[placeholder="Post Title"]" para ingresar el título del post. |
|ES013| Kraken | Falló | En el paso I enter name page "<PAGE1>" "textarea[placeholder="Page Title"]" para ingresar el título de la página.|
|ES014| Kraken | Falló | En el paso I click general no encuentra el elemento ("section.gh-nav-body").$('a[href="#/settings/general/"]')|
|ES015| Kraken | Falló | En el paso I click general no encuentra el elemento ("section.gh-nav-body").$('a[href="#/settings/general/"]') |
|ES016| Kraken | Falló | En el paso I click general no encuentra el elemento ("section.gh-nav-body").$('a[href="#/settings/general/"]') |
|ES017| Kraken | Falló | En el paso I navigate to code injection no encuentra el elemento ("section.gh-nav-body").$('a[href="#/settings/code-injection/"]') |
|ES018| Kraken | Falló | En el paso I expand profile options no encuentra el elemento ('.gh-nav-bottom > div.pointer')|
|ES019| Kraken | Falló  | En el paso I navigate to config. Se cambiaron las rutas para acceder al menu de configuracion y diseño |
|ES020| Kraken | Falló  | En el paso I navigate to config. Se cambiaron las rutas para acceder al menu de configuracion y diseño |
|ES001| Cypress | Paso |  |
|ES002| Cypress | Falló | En el paso para abrir el profile se encontró un elemento diferente. La prueba fue ajustada para generar el reporte |
|ES003| Cypress | Falló | Después de guardar el post el botón para ir atrás tiene un selector diferente. La prueba fue ajustada para generar el reporte.|
|ES004| Cypress | Falló | Después de guardar el post el botón para ir atrás tiene un selector diferente. La prueba fue ajustada para generar el reporte.|
|ES005| Cypress | Falló | Después de guardar el post el botón para ir atrás tiene un selector diferente. La prueba fue ajustada para generar el reporte.|
|ES006| Cypress | Falló  | Cuando intenta escribir el titulo. El placeholder cambió |
|ES007| Cypress | Falló  | Cuando intenta acceder a la primera pagina. La etiqueta que identifica cada pagina cambió |
|ES008| Cypress | Falló  | Cuando intenta acceder a la primera pagina. La etiqueta que identifica cada pagina cambió |
|ES009| Cypress | Falló | En el paso when_user_click_on_new_tag para el botón de creación de un nuevo tag. La prueba fue ajustada para generar el reporte. |
|ES010| Cypress | Falló | En el paso when_user_click_on_new_tag para el botón de creación de un nuevo tag. |
|ES011| Cypress | Falló | En el paso when_user_click_on_new_tag para el botón de creación de un nuevo tag. |
|ES012| Cypress | Falló | En el paso when_user_click_on_new_tag para el botón de creación de un nuevo tag. La prueba fue ajustada para generar el reporte. |
|ES013| Cypress | Falló | En el paso when_user_click_on_new_tag para el botón de creación de un nuevo tag. |
|ES014| Cypress | Falló | En el paso when_user_click_on_expand_title_and_descriptionno encontró el selector|
|ES015| Cypress | Falló | En el paso when_user_navigate_to_general encontró el selector |
|ES016| Cypress | Falló | En el paso when_user_navigate_to_general encontró el selector |
|ES017| Cypress | Falló | En el paso when_user_navigate_to_code_injection encontró el selector |
|ES018| Cypress | Falló | En el paso when_user_expand_profile encontró el selector |
|ES019| Cypress | Falló  | Cuando intenta navegar al menu de configuracion. La ruta cambió |
|ES020| Cypress | Falló  | Cuando intenta navegar al menu de configuracion. La ruta cambió |
