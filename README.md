# b2bGo

Web de compraventa entre empresas de maquinaria usada de envasado y alimentación, con revisión técnica presencial.

- `index.html`: la web entera (HTML, CSS y JavaScript en un solo archivo).
- Datos: Supabase, proyecto "Oficio en Orden", tablas `b2b_solicitudes` (formularios) y `b2b_maquinas` (catálogo).

## Ver solicitudes
Supabase → Table Editor → `b2b_solicitudes`. Cambia la columna `estado` según avances: nueva, contactada, visita, encargo, publicada, vendida, descartada.

## Publicar una máquina
Supabase → Table Editor → `b2b_maquinas` → Insert row. Rellena título, categoría (igual que en la web: "Etiquetado", "Envasado y encajado"…), precio o "precio_a_consultar", resumen de inspección y marca `publicada` = true. Aparece en la web al recargar.

## Despliegue
Vercel, importando este repositorio. Cada cambio en `main` se publica solo.

## Panel privado
`/admin.html` (no aparece en Google). Entra con tu email y contraseña de Supabase. Solo los emails de la tabla `b2b_admins` pueden ver y editar datos. Desde ahí cambias el estado de cada solicitud, apuntas notas y das de alta, publicas, ocultas o marcas como vendidas las máquinas.
