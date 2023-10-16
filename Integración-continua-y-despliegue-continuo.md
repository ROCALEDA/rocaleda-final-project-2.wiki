## Integración continua y despliegue continuo

Se usa Github Actions sobre cada repositorio definido para el proyecto para la ejecución de pruebas automáticas (principalmente Unitarias) y build de componentes para las aplicaciones de frontend. En Cloud Build se generan las imágenes de contenedor de aplicación web, y se despliegan en Cloud Run, y separadamente se hace el montaje del código de microservicios en App Engine. 
 
Por otra parte, en todos los microservicios (exceptuando el componente API Gateway) se están ejecutando pipelines de CI y de CD. La integración continua se está ejecutando con cualquier Pull Request creada en los repositorios respectivos, la cual verifica la correctitud de todos los tests existentes en el proyecto y adicionalmente verifica la cobertura de coverage a un 70%, de lo contrario el pipeline falla y notifica por medio de actions. 
 
Por último, haciendo uso del servicio de Cloud Build, se realiza la ejecución del despliegue de forma automática en cualquier push en la rama main. Este despliegue se realiza en la plataforma como servicio Google App Engine, haciendo uso del ambiente de despliegue de Python ya provisto por el servicio.  

## Ejemplos de ejecución de pipelines de CI/CD

A continuación se muestra uno de los ejemplos de ejecución de pruebas unitarias integradas en un pipeline de CI de uno de los componentes de backend:

![image](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/17169037/1ee3a616-4eca-4eec-8aa3-4ea70b2266a6)

Como se puede ver, en cada uno de los pipelines se reporta el coverage y se falla si no se cumple con el 70% de cobertura (alineandonos con nuestra estrategia de pruebas)

![image](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/17169037/b0eaf811-b559-4ddd-85b8-a0ddb85860ba)




 