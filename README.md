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
