## Flujo de trabajo

### Repositorios
---

| Nombre                        | Ubicación (url/directorio)                                                          |Propósito   |
|------------------------------|--------------------------------------------------------------------------------------|------------|
| Central remoto frontend web  | https://github.com/ROCALEDA/rocaleda-fp-web | Repositorio principal Git para clonar y sincronizar desarrollos de los componentes de frontend web             |
| Central remoto app móvil      | https://github.com/ROCALEDA/rocaleda-fp-app | Repositorio principal Git para clonar y sincronizar desarrollos de los componentes de app móvil              |
| Central remoto template microservicio backend       | https://github.com/ROCALEDA/rocaleda-fp-ms-template  | Repositorio principal Git para clonar y y de plantilla para repositorios de microservicios a montar             |
  
### Ramas
---
  
| Nombre rama           |Propósito |
|----------------------|----------|
| main                 | Esta rama contiene el código fuente que se distribuye con despliegue continuo al entorno nube respectivo. |
| develop              | En esta rama se integran los cambios desarrollados en cada feature. |
| feature/<jira_issue>_description | Cada rama feature, contiene la implementación de una funcionalidad o historia de usuario. Se recomienda usar codigo de Jira (ejemplo FPM66) más descripción en lowerCamelCase |

### Flujo
---

![image](https://user-images.githubusercontent.com/98668775/187054311-0fc3c4bd-40d4-494f-891e-e5ede0f0e33b.png)

### Acuerdos

| Acción                    | Quién   | Cuándo                                                         | Dónde     |
|---------------------------|---------|----------------------------------------------------------------|-----------|
| Clonar repos localmente   | Todos   | Al inicio del proyecto                                         | En los directorios de las máquinas locales de cada participante |
| Crear rama develop        | Todos   | Al inicio del proyecto, y cada vez que se genere un nuevo microservicio | Desde rama main |
| Merge a rama main         | Todos   | Al finalizar las funcionalidades de cada Sprint                | Desde rama develop |
| Pull                      | Todos   | Antes y despúes de trabajar en funcionalidades de ABC Jobs     | Rama feature |
| Push                      | Todos   | Al finalizar el trabajo realizado por día/semana               | Rama feature |
| Merge                     | Todos   | Al verificar los test y las pruebas de funcionalidad localmente | Rama develop    |
| Crear rama feature        | Todos   | Al empezar a trabajar en una nueva funcionalidad del proyecto Ej: <<feature/FPM-66_controller>> | Rama develop |   
