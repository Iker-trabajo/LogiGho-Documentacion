# Glosario es / pt-BR / en-US

Aplicado en la migración de textos (2026-12-01/02). Fuente: `docs/architecture/dominios/frontend-idioma-glosario.md`.

!!! warning "Traducciones propuestas por IA"
    Los términos **inciertos** y **propuestos** esperan revisión de un hablante nativo. No son definitivos.

Estados:

- **incierto**: la IA dudó; requiere revisión nativa.
- **propuesto**: sin conflicto conocido, sin revisión nativa.
- **regla**: aplicada por el script `test:i18n`.

## Términos del negocio

| es | pt-BR | en-US | Contexto | Estado |
|---|---|---|---|---|
| guía | guia | waybill | Documento de envío de la transportadora | incierto |
| despacho / despachar | expedição / expedir | dispatch | Salida de pedidos de bodega | incierto |
| cobro | cobrança | charge | Cobro de servicios | incierto |
| recaudo | arrecadação | collection | Dinero cobrado contra entrega | incierto |
| novedad (de envío) | ocorrência | delivery exception | Incidencia en la entrega | incierto |
| guía de pago | guia de pagamento | payment slip | Comprobante de pago | incierto |
| planilla | manifesto | manifest | Relación de guías de la transportadora | incierto |
| pauta | mídia paga / anúncios | ad spend / advertising | Inversión publicitaria | incierto |
| contraentrega | pagamento na entrega | cash on delivery (COD) | Modalidad de pago | propuesto |
| pedido | pedido | order | | propuesto |
| tienda | loja | store | | propuesto |
| transportadora | transportadora | carrier | | propuesto |
| bodega | armazém | warehouse | | propuesto |
| cotizador / cotizar | cotação / cotar | quote | | propuesto |
| flete | frete | shipping cost | | propuesto |
| devolución | devolução | return | | propuesto |
| recogida | coleta | pickup | | propuesto |
| saldo / billetera | saldo / carteira | balance / wallet | | propuesto |

## Interfaz común

| es | pt-BR | en-US |
|---|---|---|
| Guardar | Salvar | Save |
| Cancelar | Cancelar | Cancel |
| Aceptar | OK | OK |
| Cerrar sesión | Sair | Log out |

## Reglas de ortografía (bloqueadas por `glosario-prohibido.json`)

| Idioma | Usar | Prohibido |
|---|---|---|
| pt-BR | tela, usuário, celular, cadastro, arquivo | ecrã, utilizador(es), telemóvel, registo, ficheiro(s), autocarro, facto |
| en-US | canceled, color, organization, favorite, center | cancelled, colour, organisation, favourite, centre, licence, catalogue |

El español no tiene lista prohibida: debe quedar idéntico al texto anterior.

Registro: pt usa "você". en usa inglés de EE. UU.

## Cómo cambiar un término

1. Cambia el valor en `pt.json` y `en.json` de todos los scopes donde aparezca.
2. Si es una forma que debe vetarse, súmala a `src/i18n/glosario-prohibido.json`.
3. Corre `npm run test:i18n`.
4. Actualiza esta tabla.
