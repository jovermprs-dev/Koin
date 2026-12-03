# Koin — guía operativa

App de finanzas personales: transacciones, presupuestos por categoría y estadísticas. React Native + Expo (SDK 54, Expo Router 6, nueva arquitectura) en TypeScript. Funciona offline-first con SQLite local (`expo-sqlite`) y se sincroniza con Supabase (auth + Postgres) cuando hay conexión. Se publica también como web estática (Expo web export servido por nginx tras Traefik, en `koin.sergiojover.dev`).

## Comandos

```bash
npm install
npx expo start            # dev: Expo Go / simulador (i, a) o web (w)
npm run web               # solo web
npx tsc --noEmit          # comprobación de tipos (no hay tests todavía)
npx expo export --platform web   # build web en dist/ (lo usa el Dockerfile)
docker compose up -d --build     # build + nginx; necesita EXPO_PUBLIC_SUPABASE_URL y EXPO_PUBLIC_SUPABASE_ANON_KEY
```

Variables en `.env.local` (no se commitea): `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`.

## Estructura

- `app/`: rutas de Expo Router. `(tabs)/`: `index` (resumen del mes), `transacciones`, `agregar`, `presupuestos`. `(auth)/login`, `estadisticas`, `modal`.
- `db/database.ts`: esquema SQLite, migraciones (`migrarDB`) y todas las consultas. `database.web.ts` es la variante web; mantén las dos con la misma API.
- `lib/sync.ts` (+ `sync.web.ts`): push de lo local no sincronizado y pull de lo remoto. Cada fila local lleva `remote_id` y una marca de sincronizada.
- `lib/supabase.ts`: cliente; la sesión se guarda en `expo-secure-store` en móvil y en `localStorage` en web. `lib/format.ts`: formato de importes y fechas.
- `lib/filtroTransacciones.ts`, `lib/edicionPendiente.ts`: traspasos en memoria entre pantallas, a propósito en vez de query params (ver comentarios: evitan que la barra de pestañas web reabra estados viejos).
- `types/models.ts`: tipos de dominio. `constants/Categorias.ts`, `constants/Colors.ts`, `hooks/useAppColors.ts`: categorías y tema claro/oscuro.

## Convenciones

- Código y nombres de dominio en español (`guardarTransaccion`, `presupuestos`, `gasto`/`ingreso`); comentarios técnicos en inglés como el resto del repo.
- La fuente de verdad en el dispositivo es SQLite. La UI lee siempre de `db/`, nunca directamente de Supabase. Supabase solo se toca desde `lib/sync*` y la autenticación.
- Cualquier cambio de esquema: añade la migración en `migrarDB()` (nunca rompas datos ya guardados en móviles) y actualiza `database.web.ts`, `sync.ts`, `sync.web.ts` y las tablas de Supabase a la vez.
- Lo que se escribe localmente queda "no sincronizado" hasta que el push lo confirma. No marques nada como sincronizado si Supabase devuelve error.
- Importes como número y fechas como texto ISO (`YYYY-MM-DD`). Formatea solo en la UI, con `lib/format.ts`.
- Colores con `useAppColors()`: respeta el modo oscuro y no metas colores fijos en pantallas.
- Archivos `.web.ts` para diferencias de plataforma, en vez de `Platform.OS` repartido por el código.

## Verificación antes de dar algo por hecho

`npx tsc --noEmit` sin errores. Para cambios de UI, arrancar con `npx expo start` y probar en web y en móvil (o simulador), en claro y oscuro. Para cambios de datos o sync, probar sin conexión, volver a conectar y comprobar que no se duplica nada en Supabase.

No commitear `.env.local` ni claves. No publicar builds ni desplegar sin que Sergio lo pida.
