# 📊 Análisis Exploratorio de Datos — ConnectaTel

## Objetivo del Proyecto

El objetivo de este proyecto es realizar un análisis exploratorio de datos (EDA) sobre la base de clientes y el uso del servicio de **ConnectaTel**, una empresa de telecomunicaciones. A través de la limpieza, transformación y visualización de datos, se busca identificar patrones de comportamiento, segmentar a los clientes y generar recomendaciones estratégicas para optimizar la oferta de planes.

---

## Datasets Utilizados

| Dataset | Filas | Columnas | Descripción |
|---------|-------|----------|-------------|
| `plans` | 2 | 8 | Información de los planes disponibles (Básico y Premium), incluyendo precios y límites de uso |
| `users` | 4,000 | 8 | Datos demográficos y de contrato de cada usuario |
| `usage` | 40,000 | 6 | Registros individuales de uso (llamadas y mensajes) por usuario |

### Columnas principales

- **plans:** `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute`
- **users:** `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date`
- **usage:** `id`, `user_id`, `type`, `date`, `duration`, `length`

---

## Etapas del Análisis

### 1.  Inspección Inicial
- Revisión de dimensiones, tipos de datos y valores nulos por columna.
- Identificación de patrones de nulos estructurales vs. reales.

### 2.  Limpieza de Datos
- Reemplazo de sentinel value `-999` en `age` por la mediana.
- Reemplazo de sentinel value `"?"` en `city` por `pd.NA`.
- Marcado como nulos de fechas fuera de rango (año 2026) en `reg_date`.
- Validación de nulos estructurales en `duration` y `length` (MNAR por tipo de registro).

### 3.  Transformación
- Estandarización de columnas de fecha con `pd.to_datetime()`.
- Creación de columnas auxiliares: `is_text`, `is_call`, `reg_year`.
- Agregación de `usage` por `user_id`: `cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`.
- Merge de `users` con la tabla agregada para crear `user_profile`.

### 4.  Análisis Descriptivo
- Resumen estadístico de variables numéricas para usuarios registrados en 2024.
- Distribución porcentual del plan contratado.

### 5.  Visualización
- Histogramas por plan para `age`, `cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`.
- Boxplots para detección visual de outliers por variable y plan.
- Countplots para variables categóricas `grupo_uso` y `grupo_edad`.

### 6.  Detección de Outliers
- Cálculo de límites superiores con método IQR (solo lado superior).
- Decisión: outliers mantenidos por representar comportamiento real de power users.

### 7.  Segmentación
- Creación de `grupo_uso`: Bajo uso / Uso medio / Alto uso según llamadas y mensajes.
- Creación de `grupo_edad`: Joven / Adulto / Adulto Mayor según edad.
