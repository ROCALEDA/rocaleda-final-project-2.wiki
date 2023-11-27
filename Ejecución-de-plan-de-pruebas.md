## Ejecución de plan de pruebas

Ejecución de pruebas: Se realizan primero pruebas unitarias del código generado, tanto para componentes de Backend como FrontEnd. Se validan mediante el proceso de CI ya descrito. Después de integrar los componentes se realizan pruebas manuales y se realiza comunicación por Slack para reportar cualquier error 
 
En esta semana, se hizo foco en la cobertura de pruebas unitarias en los componentes de backend, esto debido a que las tareas planeadas son de cierta forma bloqueantes para la integración con el frontend. Estos avances pueden verse en los componentes de Candidates, Customers y Users (recordar que según nuestra estrategia de pruebas, estas no se aplicarán al componente de API Gateway). 
 
Adicionalmente, para poder validar el cumplimiento de los criterios de aceptación se han realizado pruebas manuales sobre los flujos funcionales correspondientes a esta iteración, ya sean de backend o de frontend. 
 
De ser necesario, por favor revisar la estrategia de pruebas en el siguiente enlace: [Estrategia de pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/c_toros_uniandes_edu_co/EZ1aS8BsL5FAvfsX1fFxAa8BAXpNgLZ9-HpfNHxDGGhk0A?e=8dcCJv)

## Ejemplos de ejecución

A continuación, se muestran ejemplos de ejecución del pipeline de integración continua sobre una de las pull requests creadas

![image](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/17169037/f3829091-61e0-4e22-81ea-c044ef2adf48)

Por otro lado, tenemos también ejecuciones del pipeline de despliegue continuo en el servicio Google Cloud Build

![image](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/17169037/caa172fa-13dc-4d6a-b8b5-e461b6819d9f)

El cual crea una nueva versión del servicio correspondiente en App Engine (en la última columna se muestra que el despliegue fue ejecutado por Cloud Build)

![image](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/17169037/919a9bd1-715c-44d9-b87e-f00d813196da)

También, a pesar de que aún no se ha hecho foco sobre las pruebas unitarias en frontend debido a la cadencia de desarrollo, se puede ver en este ejemplo del proyecto web que ya se encuentra configurado el pipeline de integración y despliegue continuo

![image](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/17169037/9c51c930-6c59-4208-811b-29dabf7a0588)

## Pruebas de accesibilidad Web

Usando la extensión de Axe DevTools para Chrome, versión Free Trial (Enlace: [axe Chrome Browser Extension for Accessibility Testing](https://www.deque.com/axe/devtools/chrome-browser-extension/)). Se procede a obtener un cálculo de issues de accesibilidad. Mediante el mismo se verifica la aplicación correcta de tags de accesibilidad, como aria-label o aria-required, usos de colores con buen contraste, etc. Luego de corregir los defectos de este tipo, se relanza la herramienta y se general el siguiente reporte, por cada pantalla generada para la aplicación web. Enlace: [PDF](https://uniandes-my.sharepoint.com/:b:/g/personal/c_toros_uniandes_edu_co/EfYZYdeSGOtIpQmVNyEt330BI5JFTzFyv2a8S_BiFtSNew?e=xP6hmR)

![Ejemplo de imagen del reporte - Antes](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/98668775/1fcc608d-423a-4306-88db-cc0dee5d2996)

![Ejemplo de imagen del reporte - Después](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/98668775/e62c6232-efbb-473b-a53f-cf87cf47f499)


## Pruebas de Extremo a Extremo Web

Se decide usar como herramienta para pruebas automatizadas de Extremo a Extremo a Cypress (v13.5.0 a la fecha de edición de esta página Wiki). Se arman scripts para cubrir flujos por cada historia de usuario para la aplicación móvil, y se genera un documento de reporte que reune las evidencias de ejecución exitosa de las mismas.

![Ejemplo de imágenes de reporte e2e](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/98668775/60314e00-e813-40ce-9320-fd19aa3dbd7e)


Enlace al documento: [PDF](https://uniandes-my.sharepoint.com/:b:/g/personal/c_toros_uniandes_edu_co/Ear0SSzI1UxEhxTy503m3BwBRT1Ixe5pWoKebPcLjTvxEw?e=BQBHF7)

Enlace a ubicación con proyecto Cypress: [GitHub](https://github.com/ROCALEDA/rocaleda-fp-web/tree/main/cypress)

Recuerde que puede usar o `npm run e2e` o `npx cypress open` desde la raíz de la aplicación web para correr las pruebas en modo interactivo.

Las historias/funcionalidades cubiertas son las siguientes:

* [FPM-65](https://rocaleda.atlassian.net/browse/FPM-65) Crear formulario de registro de usuario candidato
* [FPM-69](https://rocaleda.atlassian.net/browse/FPM-69) Crear formulario de registro de cliente
* [FPM-90](https://rocaleda.atlassian.net/browse/FPM-90) Crear formulario de login
* [FPM-71](https://rocaleda.atlassian.net/browse/FPM-71) Crear formulario de creación de proyecto
* [FPM-79](https://rocaleda.atlassian.net/browse/FPM-79) Crear vista de listado de candidatos con filtros
* [FPM-94](https://rocaleda.atlassian.net/browse/FPM-94) Crear vista de listado de proyectos dado un cliente
* [FPM-85](https://rocaleda.atlassian.net/browse/FPM-85) Crear vista web para selección de candidato a asignar a un equipo
* [FPM-74](https://rocaleda.atlassian.net/browse/FPM-74) Crear formulario de evaluación de desempeño de candidato
* [FPM-76](https://rocaleda.atlassian.net/browse/FPM-76) Crear vista de listado de entrevistas agendadas
* [FPM-88](https://rocaleda.atlassian.net/browse/FPM-88) Crear página de lista de entrevistas y sus resultados
* [FPM-81](https://rocaleda.atlassian.net/browse/FPM-81) Crear formulario de registro de resultado de prueba técnica

Hay que resaltar que a veces por cambios repentinos en Cypress, las pruebas pueden a comenzar a presentar problemas inesperados. Y en casos extremos, Cypress puede moverse más rápido de lo que se persiste la data en base de datos en pasos de fixtures (con hooks como `before`), por lo que puede requerir de volver a disparar una prueba. Es decir, hay brittleness en pruebas que cambian estado del sistema. Para evitar sorpresas mayores, procure ejecutar las pruebas con la versión indicada de Cypress previamente.