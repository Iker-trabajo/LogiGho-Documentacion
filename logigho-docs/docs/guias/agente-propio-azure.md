# Desplegar con el agente propio de Azure

Azure Pipelines regala 1.800 minutos al mes, compartidos por todos los proyectos de la organización. Cuando se acaban, ninguna corrida con agentes de Microsoft arranca hasta el día 1 del mes siguiente y aparece este error:

```text
Your organization has no free minutes remaining
```

El agente propio es un equipo nuestro que ejecuta los mismos pipelines sin gastar esos minutos.

## Qué pipelines lo permiten

| Pipeline | Agente propio |
|---|---|
| `Frontend-CD-PreProd` | Sí |
| `Frontend-CD-Prod` | Sí |
| `Frontend-CI` | No: ejecutaría código de un PR sin revisar |
| Lambdas y API pública | Todavía no |

## Cómo desplegar

1. Pide a quien administra el agente que lo encienda.
2. En Azure DevOps abre el pipeline y elige **Run pipeline**.
3. Selecciona la rama: `preprod` para PreProd, `main` para producción.
4. En **¿Dónde corre?** elige `pc-iker` y lanza la corrida.
5. La primera vez, Azure pide permiso para usar el pool `PC-Iker`. Un administrador lo aprueba con **Permit**.

La opción por defecto es `microsoft`. Los despliegues automáticos al completar un PR siguen usando los agentes de Microsoft.

## Seguridad

- El agente se conecta a Azure; nadie se conecta al equipo.
- Corre en un Linux aislado, sin acceso a los archivos del equipo y con un usuario sin privilegios.
- El pool exige permiso por pipeline. No lo abras para todos.
- Se enciende solo para desplegar.
