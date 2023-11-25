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

## Pruebas de accesibilidad


## Pruebas de Extremo a Extremo