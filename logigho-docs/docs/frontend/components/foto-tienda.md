---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-22  
Estado: desarrollo  
Tipo: componente

# Componente: Foto de la tienda

**Selector:** `app-foto-tienda`  
**Ubicación:** `src/app/shared/components/foto-tienda/`  
**Servicio:** `src/app/shared/services/foto-tienda.service.ts` (`FotoTiendaService`)  
**Dónde se usa:** [Mi perfil](../views/tienda/perfil/perfil.md), [Accesos en LOGI](accesos-logi.md) y Administración → [Tiendas](../views/administracion/ventanas-tiendas-roles-usuarios/ventanas-tiendas-roles-usuarios.md)

---

## ¿Qué hace?

Permite ponerle una foto a una tienda. **Siempre es opcional.** Los vendedores la ven en [Proveedores](../views/dropshipping/proveedores/proveedores.md); la tienda que no tiene foto muestra su dibujo.

Funciona de dos formas:

- **Al crear una tienda:** solo se elige la foto. La sube la pantalla que crea la tienda, cuando ya tiene el `Id`.
- **En una tienda que ya existe** (`[tienda]`): tiene sus propios botones **Guardar foto** y **Quitar foto**.

---

## Decoradores

| Nombre | Tipo | Descripción |
| --- | --- | --- |
| `[(archivo)]` | `File \| null` | Foto elegida |
| `[tienda]` | `TiendaConFoto \| null` | Tienda que ya existe, con su `id`, `mongoId` y `fotoUrl` |
| `[(guardando)]` | `boolean` | Mientras guarda |
| `(guardada)` | `string` | Enlace de la foto que quedó; vacío si se quitó |

---

## Reglas

| Regla | Detalle |
| --- | --- |
| Formato | JPG o PNG, revisado por el contenido real del archivo |
| Peso | Máximo 5 MB |
| Tamaño guardado | Se reduce en el navegador a 600 px en su lado más largo y se guarda en JPG (`reducirImagen`). Un PNG con transparencia queda sobre blanco |
| Sin `Id` | No se puede guardar: dos tiendas podrían pisarse la foto |
| Si falla al crear | La tienda **se crea igual**, sin foto, y sale un aviso para agregarla después desde Mi perfil |
| Sin bucket en el entorno | La opción no se muestra (`FotoTiendaService.activo`) |

---

## Dónde se guarda

El archivo va a S3 y el enlace, a la colección `Tienda`.

| Campo de `Tienda` | Qué es |
| --- | --- |
| `FotoUrl` | Enlace público de la foto. Vacío si se quitó |
| `FechaFoto` | Fecha y hora del último cambio, en ISO 8601 UTC |

Los dos campos son opcionales: una tienda creada sin foto **no los lleva**.

**Bucket:** `archivos-tiendas` en producción y `archivos-tiendas-prepro` en PreProd. Es el bucket de los archivos **públicos** de las tiendas, con una carpeta por tipo:

```
archivos-tiendas/
  fotos/{Id de la tienda}/{fecha en milisegundos}.jpg
```

- Cada foto lleva un nombre nuevo, así el navegador no muestra la anterior.
- El enlace se arma con el dominio de CloudFront del entorno más la ruta; no se usa la dirección que devuelve `putObject`.
- Un tipo de archivo nuevo (por ejemplo, íconos) lleva su propia carpeta.
- **No guardar aquí documentos privados.** Los de la tienda van a su propio bucket (ver [Mi perfil](../views/tienda/perfil/perfil.md#observaciones)).

Las variables están en [Variables de entorno](../../guias/variables-entorno.md#frontend-angular).

---

## Servicios y endpoints

| Servicio | Método | Cuándo |
| --- | --- | --- |
| `FotoTiendaService` | `subirDeTiendaNueva(id, archivo)` | Al crear: sube y devuelve los campos para el registro. Nunca lanza error; avisa con `fallo` |
| `FotoTiendaService` | `guardar(mongoId, id, archivo)` | En una tienda que ya existe: sube y hace `actualizarGenerico` en `metodoGenerico?coleccion=Tienda` solo con `FotoUrl` y `FechaFoto`. Con `null` quita la foto |
| `PutObjectService` | `cargarInformacion(base64, bucket, ruta, true)` | Subida a S3 |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-22 | Yadilton Torres | Creación: foto opcional al crear una tienda y desde su tarjeta en Mi perfil; bucket `archivos-tiendas` |

---

## Observaciones

- Quitar o cambiar la foto actualiza el enlace; el archivo anterior no se borra del bucket.
- La subida está probada en PreProd. En producción falta confirmar que `putObject` tenga permiso para escribir en `archivos-tiendas`.
- El componente no tiene pruebas unitarias todavía.
