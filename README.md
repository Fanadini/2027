# 2027

Planificador personal (Cumbre 2027): año completo, vista mensual, mandalart y panel de la meta.

- `index.html`: toda la app. `supabase.js`: supabase-js 2.119.2.
- Supabase (proyecto `cumbre`): usuarios, tabla `items` con RLS (cada usuario lee y edita solo lo suyo) y la función `registro`, que crea las cuentas.
- La clave de `index.html` es la pública (publishable). Nunca subir la clave secreta.
