## Flujo de trabajo

### Repositorios
---

| Nombre                        | Ubicación (url/directorio)                                                          |Propósito   |
|------------------------------|--------------------------------------------------------------------------------------|------------|
| Central remoto frontend web  | https://github.com/ROCALEDA/rocaleda-fp-web | Repositorio principal Git para clonar y sincronizar desarrollos de los componentes de frontend web             |
| Central remoto app móvil      | https://github.com/ROCALEDA/rocaleda-fp-app | Repositorio principal Git para clonar y sincronizar desarrollos de los componentes de app móvil              |
| Central remoto template microservicio backend       | https://github.com/ROCALEDA/rocaleda-fp-ms-template  | Repositorio principal Git para clonar y y de plantilla para repositorios de microservicios a montar             |

#### Repositorios microservicios

| Nombre microservicio | Ubicación (url)                                           |
|----------------------|-----------------------------------------------------------|
| API Gateway          | https://github.com/ROCALEDA/rocaleda-fp-api-gateway       |
| Authentication       | https://github.com/ROCALEDA/rocaleda-fp-authentication-ms |
| Candidates           | https://github.com/ROCALEDA/rocaleda-fp-candidates-ms     |
| Customers            | https://github.com/ROCALEDA/rocaleda-fp-customers-ms      |
| Orchestrator         | https://github.com/ROCALEDA/rocaleda-fp-orchestrator-ms   |
| Users                | https://github.com/ROCALEDA/rocaleda-fp-users-ms          |
  
### Ramas
---
  
| Nombre rama          |Propósito |
|----------------------|----------|
| main                 | Esta rama contiene el código fuente que se distribuye con despliegue continuo al entorno nube respectivo. |
| develop              | En esta rama se integran los cambios desarrollados en cada feature. |
| feature/<jira_issue>_description | Cada rama feature, contiene la implementación de una funcionalidad o historia de usuario. Se recomienda nombrar usando codigo de Jira (ejemplo FPM66) más descripción en lowerCamelCase. Ejemplo, `feature/FPM-333_testcreation` |
| <fix/hotfix>/description | Se generan branches adicionales para reparar defectos que pueden o no estar asociados a una historia de usuario. Se pone el número de historia de usuario más una descripcion breve del defecto a arreglar, ejemplo `hotfix/FPM-222_missingid` . O se pone simplemente el defecto detectado, ejemplo, `fix/dbconnection` |

### Flujo
---

![Workflow ROCALEDA](https://github.com/ROCALEDA/rocaleda-final-project-2/assets/98668775/42bc21f4-44de-4cea-b9d6-b3f37273dbdf)

Se usa una variante de Gitflow donde no se arman branches release, y en cambio cada vez que hay merge exitoso a develop, se realiza un merge a main desde develop para disparar el proceso de Despliegue Continuo ya definido.

Por temas de tiempo y costos no se manejan branches tipo QA, UAT, etc.

### Acuerdos

| Acción                    | Quién   | Cuándo                                                         | Dónde     |
|---------------------------|---------|----------------------------------------------------------------|-----------|
| Clonar repos localmente   | Todos   | Al inicio del proyecto, y cada vez que nazca un repo, como en el caso de microservicios | En los directorios de las máquinas locales de cada participante |
| Crear rama develop        | Todos   | Cada vez que se genere un nuevo repo                           | Desde rama main |
| Crear rama feature        | Todos   | Al empezar a trabajar en una nueva funcionalidad del proyecto. Ej: <<feature/FPM-66_controller>> | Rama develop |   
| Merge a rama develop      | Todos   | Al finalizar el ciclo de desarrollo local de una historia, y habiendo verificado pruebas unitarias de feature exitosas      | Desde rama feature |
| Merge a rama main         | Todos   | Después de merge exitoso a rama develop                        | Desde rama develop |
| Pull                      | Todos   | Antes y despúes de trabajar en funcionalidades de ABC Jobs     | Rama feature |
| Push a rama feature       | Todos   | Al finalizar el trabajo realizado por día/semana. No importa resultado de pruebas | Rama feature |
