# Cómo sumar el Status Diario a otro seller

El Status Diario es un solo `index.html` que lee una vista de Supabase. Para un seller nuevo se crea su vista, se copia el archivo cambiando tres datos y se publica en Vercel. Lleva unos 20 minutos.

## Qué tiene que tener el seller

En Supabase (proyecto `krab-e-datawarehouse`), estas cuatro tablas con su prefijo:

| Tabla | Para qué |
| --- | --- |
| `<prefijo>_tiendanube_orders` | Facturación y órdenes (solo órdenes pagas) |
| `<prefijo>_meta_ads` | Meta Ads |
| `<prefijo>_google_ads` | Google Ads |
| `<prefijo>_ga4_sessions` | Sesiones y conversiones de Google por GA4 |

Opcionales:

- `<prefijo>_tiendanube_productos_vendidos`: sin esta tabla, "Productos por orden" queda vacío.
- `<prefijo>_objetivos_diarios`: sin ella, el objetivo de facturación y de órdenes es el mensual de la tabla `objetivos` repartido en partes iguales entre los días. Ver el paso opcional al final.

Al 27-11-2026 cumplen los cuatro requisitos: andus, arteba, cabrales, colombraro, electroworld, famusic, garcon_garcia, havanna, legion, lucky_brand, maitess, mipanal, mto, napoli, overtech, oxford, piramidehome, queen_juana, regina, rey_ferretero, riera, theannwagners y wanamakids. Burgués y Uma no tienen Tiendanube.

Algunos sellers no tienen todas las columnas. La vista las deja vacías y el tablero muestra "—" en esa fila:

- Sin conversiones de Google Ads: arteba, garcon_garcia, lucky_brand, maitess, mipanal, oxford, regina, rey_ferretero. No afecta: el tablero usa GA4 para Google.
- Sin clics de Meta (CTR vacío): cabrales, garcon_garcia, regina, wanamakids.
- Sin transacciones en GA4 (Google sin transacciones ni costo por transacción): andus.

## Paso 1. Crear la vista

En el SQL Editor de Supabase:

```sql
select crear_status_diario('regina');
```

Crea `regina_status_diario`, una fila por día. La función solo la puede correr el rol `postgres`; desde la clave pública no se puede. Si falta una tabla obligatoria, avisa cuál.

Para revisar que las cuatro tablas dejan leer a la clave pública (si no, el tablero queda vacío):

```sql
select tablename, policyname from pg_policies
where tablename in ('regina_tiendanube_orders','regina_meta_ads','regina_google_ads','regina_ga4_sessions')
  and cmd = 'SELECT';
```

Tiene que aparecer una política de lectura (`anon_read`) por tabla.

## Paso 2. Copiar el tablero y cambiar la configuración

Copiá `index.html` a un repo nuevo (por ejemplo `kbseba/regina-status-diario`) y cambiá solo el bloque del principio del script:

```js
const CONFIG={
  prefijo:'regina',               // prefijo de sus tablas
  nombre:'Regina Cosmetics',      // título del tablero
  clienteObjetivos:'regina'       // valor de la columna cliente en la tabla objetivos
};
```

`clienteObjetivos` tiene que coincidir con lo que está cargado en `objetivos` (sin importar mayúsculas). Para ver cómo figura:

```sql
select distinct cliente from objetivos where fecha = to_char(current_date, 'MM-YYYY') order by 1;
```

Nada más del archivo cambia. El título, la vista y las consultas salen de `CONFIG`.

## Paso 3. Publicar en Vercel

1. Subí el repo a GitHub.
2. En Vercel, equipo **Krab-e**: Add New → Project → importá el repo. Sin framework, sin comando de build.
3. Dominio: en el proyecto, Settings → Domains → `status.<cliente>.krab-e.space`.

Cada push a `main` se publica solo.

Ojo: las URLs `*.vercel.app` piden login de Vercel, pero el dominio propio queda público. Cualquiera con el link ve la facturación del seller.

## Paso 4. Permitir el login con Google

Cargar objetivos manuales pide entrar con una cuenta @krab-e.com. En Supabase → Authentication → URL Configuration → Redirect URLs, agregá la dirección del tablero **sin barra final**:

```
https://status.regina.krab-e.space
```

Si no está, Google devuelve al sitio por defecto (el L10) en lugar del tablero.

## Paso 5. Verificar

1. Abrí el tablero y compará la facturación del mes contra Supabase:

```sql
select round(sum(order_total_paid)) facturacion, count(*) ordenes
from regina_tiendanube_orders
where order_payment_status = 'paid'
  and date between date_trunc('month', current_date) and current_date;
```

Tiene que dar lo mismo que "Facturación del mes" y "Órdenes".

2. Si arriba aparece un aviso de días faltantes de Tiendanube o Meta, la carga de ese seller tiene huecos. No es un error del tablero.
3. Entrá a "Objetivos del mes", cargá uno y guardá. La columna "Obj. diario" tiene que mostrarlo.

## Paso 6. Actualizar el mapa

En `Obsidian/Krab-e/`: sumá el tablero a la nota del cliente y a [[Status Diario]], con la URL y el repo.

## Opcional: objetivos diarios desde una planilla

Solo si el seller tiene una planilla con objetivo por día (como Legión). Si no, se usa el mensual repartido.

1. Crear la tabla, igual a la de Legión:

```sql
create table public.regina_objetivos_diarios (
  id bigint generated always as identity primary key,
  fecha date not null unique,
  obj_facturacion numeric check (obj_facturacion is null or obj_facturacion >= 0),
  obj_ordenes integer check (obj_ordenes is null or obj_ordenes >= 0),
  loaded_at timestamptz not null default now()
);
alter table public.regina_objetivos_diarios enable row level security;
create policy anon_read on public.regina_objetivos_diarios for select using (true);
create trigger upsert_por_clave before insert on public.regina_objetivos_diarios
  for each row execute function tg_upsert_por_clave('fecha');
```

2. En n8n, duplicar el workflow **Legion Extranjera Objetivos Diarios -> Supabase** (`9LSvUcBL7s3T7BaV`). Cambiar el ID de la planilla, la hoja y la tabla de destino. Si la planilla tiene datos viejos que no son objetivos, ajustar la fecha `DESDE` del nodo "Normalizar objetivos".
3. Volver a correr `select crear_status_diario('regina');` para que la vista tome la tabla nueva.

## Cuando cambia la plantilla

El archivo base es el `index.html` de `kbseba/legion-status-diario`. Para llevar una mejora a otro seller, copiá el `index.html` nuevo a su repo y volvé a poner su bloque `CONFIG`. Si cambia la vista, corré `crear_status_diario()` para cada prefijo.

## Qué es común a todos

- `status_diario_objetivos`: los objetivos manuales de todos los sellers, separados por la columna `cliente` (= `CONFIG.prefijo`).
- `objetivos`: objetivo mensual de facturación, órdenes y ACOS límite. Se carga como siempre.
- `crear_status_diario()`: arma la vista de cualquier prefijo.
