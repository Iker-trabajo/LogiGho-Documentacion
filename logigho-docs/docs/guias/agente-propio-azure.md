# Desplegar con el agente propio de Azure

Azure Pipelines regala 1.800 minutos al mes, compartidos por todos los proyectos de la organización. Cuando se acaban, ninguna corrida con máquinas de Microsoft arranca hasta el día 1 del mes siguiente y aparece este error:

```text
Your organization has no free minutes remaining
```

El agente propio es un equipo nuestro que ejecuta los mismos pipelines sin gastar esos minutos.

## El interruptor

Todos los pipelines leen dónde correr de una sola variable: `POOL`, en **Pipelines > Library > `donde-corre`**.

| Valor de `POOL` | Dónde corren los pipelines |
|---|---|
| `Azure Pipelines` | Máquinas de Microsoft (gasta minutos) |
| `PC-Iker` | Agente propio (tiene que estar encendido) |

El cambio afecta a todos los pipelines a la vez y aplica desde la siguiente corrida.

## Cómo desplegar con el agente propio

1. Comprueba que `POOL` valga `PC-Iker`.
2. Revisa la pestaña **Jobs** del pool: lo que esté en la fila arranca en cuanto se encienda el agente.
3. Pide a quien administra el agente que lo encienda.
4. Lanza el pipeline como siempre: **Run pipeline**, rama `preprod`, `release/*` o `main`.
5. Al terminar, pide que lo apaguen.

## Permisos

El pool `PC-Iker` y el grupo `donde-corre` están abiertos a todos los pipelines del proyecto (**Open access**): uno nuevo no necesita permiso. Si alguien los cierra, la corrida termina con:

```text
Pipeline does not have permissions to use the referenced pool(s) PC-Iker
```

Azure no pide ese permiso en pantalla. Se da en **Project settings > Agent pools > `PC-Iker` > Security**.

## Qué debe llevar un pipeline nuevo

```yaml
variables:
  - group: donde-corre

pool:
  name: $(POOL)
  vmImage: ubuntu-24.04 # solo la usan las máquinas de Microsoft
```

## Límites

- El agente propio atiende un trabajo a la vez; los demás esperan en la fila.
- Todavía no tiene Docker. No corren en él: core, core-exportacion-s3, el proceso de Envía ni los CI de procesos-automaticos, novedades y core-logi-asistente.

## Seguridad

- El agente se conecta a Azure; nadie se conecta al equipo.
- Corre en un Linux aislado, sin acceso a los archivos del equipo y con un usuario sin privilegios.
- Vacía la carpeta de trabajo entre un trabajo y el siguiente.
- Cualquier pipeline del proyecto puede correr en él, también el CI de un PR sin revisar. Por eso se enciende solo para desplegar y se apaga al terminar.
