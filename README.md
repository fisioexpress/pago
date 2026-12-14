# Fisio Express · Página de pago de la reserva

Página estática (GitHub Pages) a la que llega el paciente desde el botón «Pagar la reserva» de WhatsApp.
No guarda nada ni tiene datos de pacientes: pide a la función `pago` de Supabase los parámetros firmados
y envía al paciente al TPV virtual de BBVA (Redsys) por POST. La confirmación del pago la recibe la función
`pago` directamente de Redsys (notificación firmada), nunca esta página.

- `?p=<id>`: id del pago (uuid). `&r=ok` / `&r=ko`: vuelta desde el TPV.
- `WHATSAPP`: número del bot para «Volver a WhatsApp» (cambiar al 34662104875 con la migración al número real).
- `BIZUM`: muestra el botón «Pagar con Bizum» (necesita Bizum activado en el terminal).
