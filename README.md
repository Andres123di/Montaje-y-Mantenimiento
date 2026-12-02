# Montaje-y-Mantenimiento

## Cuentas y progreso de Silicon Bench

Abre `silicon_bench_bios_uefi_cpu_master.html` en un navegador y crea una cuenta desde **Crear Cuenta**. Las cuentas, el usuario activo y todo el progreso se guardan automáticamente en el almacenamiento local del navegador (`localStorage`); al iniciar sesión se recuperan el nombre y la partida de esa cuenta. Este almacenamiento funciona sin configurar servicios, pero solo está disponible en el mismo navegador y dispositivo.

Para compartir cuentas y progreso entre dispositivos, configura un proyecto Supabase desde **Conectar Supabase** en la aplicación. La tabla que utiliza debe tener estas columnas:

```sql
create table public.silicon_bench_profiles (
    account_hash text primary key,
    username text not null,
    group_name text not null default '1CFMC',
    avatar text not null default '🧑‍🔧',
    progress_json jsonb not null default '{}'::jsonb,
    xp integer not null default 0,
    high_score integer not null default 0,
    updated_at timestamptz not null default now()
);
```

La integración Supabase usa la clave pública `anon` desde el navegador y un sistema de acceso propio de esta aplicación; no equivale a autenticación segura de producción. Para datos reales o sensibles, conecta un backend con autenticación y permisos por usuario en vez de exponer una tabla escribible al cliente.