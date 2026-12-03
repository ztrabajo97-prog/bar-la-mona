# BAR LA MONA

Aplicación web estática para administrar el bar desde computador o celular.

## Funciones
- Inventario: agregar, editar, activar/desactivar productos y actualizar precios.
- Ventas por cuenta con varios productos.
- Compras con actualización de existencias y anulación.
- Registro de gastos.
- Cierres de caja.
- Reporte de utilidad estimada.

## Publicación
Sitio estático. El archivo principal es `index.html`.

## Seguridad
La aplicación usa la clave publishable de Supabase en el navegador. No contiene claves privadas. Mantener RLS habilitado y las políticas de acceso configuradas en Supabase.
