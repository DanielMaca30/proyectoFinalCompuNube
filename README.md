# Computación en la Nube — Proyecto Final
**Visualización, Alertas y ML con Elastic Stack (Elasticsearch + Kibana + Logstash)**  
Dataset: Tesla deliveries & production (2015–2025)

---

## 🎯 Objetivo
Levantar un stack local con Docker, ingestar un dataset de Tesla, construir dashboards y demostrar:
1) **Alertas por umbral** (backlog alto)  
2) **Detección de anomalías (Machine Learning)** en Kibana

---

## 📁 Estructura del repo
.
├─ docker-compose.yml
├─ README.md
├─ .gitignore
├─ data/
│ └─ tesla_deliveries_dataset_2015_2025.csv
├─ kibana/
│ └─ config/kibana.yml
├─ logstash/
│ ├─ pipelines.yml
│ └─ pipelines/01-tesla-etl.conf
└─ devtools/
├─ 01_index_template.json
├─ 02_transform.json
└─ 03_verify.http

yaml
Copiar código

> **Nota:** Los comandos de Dev Tools también están aquí abajo para copiarlos directo en Kibana.

---

## 🧰 Requisitos
- **Docker Desktop** + Docker Compose
- **Git**
- (Opcional) Git LFS si el CSV > 100 MB

---

## 🚀 Puesta en marcha (5–8 min)

1) **Clonar y levantar**
```bash
git clone https://github.com/<tu-usuario>/tesla-elk-pack.git
cd tesla-elk-pack
docker compose up -d
Elasticsearch: http://localhost:9200

Kibana: http://localhost:5601

Crear el Data View en Kibana
Kibana → Analytics → Discover → Create data view → tesla-deliveries (time field: @timestamp).

Cargar Template de índice (tipos correctos)
Kibana → Dev Tools:

http
Copiar código
PUT _index_template/tesla_template
{
  "index_patterns": ["tesla-deliveries*"],
  "template": {
    "mappings": {
      "properties": {
        "@timestamp":           { "type": "date"    },
        "Year":                 { "type": "integer" },
        "Month":                { "type": "integer" },
        "year_month":           { "type": "keyword" },
        "Region":               { "type": "keyword" },
        "Region_raw":           { "type": "keyword" },
        "Model":                { "type": "keyword" },
        "Model_raw":            { "type": "keyword" },
        "Source_Type":          { "type": "keyword" },
        "Source_Type_raw":      { "type": "keyword" },
        "Estimated_Deliveries": { "type": "integer" },
        "Production_Units":     { "type": "integer" },
        "Avg_Price_USD":        { "type": "double"  },
        "Battery_Capacity_kWh": { "type": "integer" },
        "Range_km":             { "type": "integer" },
        "CO2_Saved_tons":       { "type": "double"  },
        "Charging_Stations":    { "type": "integer" },
        "revenue_usd":          { "type": "double"  },
        "backlog_units":        { "type": "integer" },
        "delivery_rate":        { "type": "double"  }
      }
    }
  }
}
Ingesta (Logstash)

El pipeline lee data/tesla_deliveries_dataset_2015_2025.csv y calcula:

@timestamp (primer día de cada mes)

revenue_usd = Estimated_Deliveries * Avg_Price_USD

backlog_units = Production_Units - Estimated_Deliveries

delivery_rate = Estimated_Deliveries / Production_Units

Si Logstash ya estaba corriendo, reinícialo:

bash
Copiar código
docker restart ls01
Verificar

http
Copiar código
GET _cat/indices/tesla-*?v
GET tesla-deliveries/_search?size=1&sort=@timestamp:desc
Transform mensual (Region + Model)

http
Copiar código
PUT _transform/tesla_monthly_region_model
{
  "source": { "index": ["tesla-deliveries"] },
  "dest":   { "index": "tesla-monthly-region-model" },
  "pivot": {
    "group_by": {
      "month":  { "date_histogram": { "field": "@timestamp", "calendar_interval": "1M" } },
      "Region": { "terms": { "field": "Region" } },
      "Model":  { "terms": { "field": "Model" } }
    },
    "aggregations": {
      "sum_deliveries":   { "sum": { "field": "Estimated_Deliveries" } },
      "sum_production":   { "sum": { "field": "Production_Units" } },
      "avg_price":        { "avg": { "field": "Avg_Price_USD" } },
      "sum_revenue":      { "sum": { "field": "revenue_usd" } },
      "avg_delivery_rate":{ "avg": { "field": "delivery_rate" } },
      "avg_battery_kwh":  { "avg": { "field": "Battery_Capacity_kWh" } }
    }
  },
  "sync": { "time": { "field": "@timestamp", "delay": "10s" } }
}
POST _transform/tesla_monthly_region_model/_start
📊 Dashboard (rápido)
Analytics → Discover: valida los campos.

Crea visualizaciones Lens (sumas, promedios, series por Region/Model).

Agrega el panel de ML: Dashboard → Add panel → Machine Learning → Anomaly swim lane → elige tu job.

🚨 Alerta de “Backlog alto (90 días)”
Create rule → Index threshold

Index: tesla-deliveries

When sum of: backlog_units

Over: all documents

Is above: 1000

For the last: 90 days
Actions

For each alert → On status changes

Run when = Threshold met → Email (SMTP)

Run when = Recovered → Email (opcional)

(Opcional) Throttle: 1 h

En kibana/config/kibana.yml ya están las 3 encryption keys y xpack.actions.allowedHosts: ["smtp.gmail.com"].

🤖 Detección de anomalías (ML)
Analytics → Machine Learning → Anomaly detection → Create job

Wizard: Multi-metric

Metric: Sum(backlog_units)

Bucket span: 30d

Influencers: Region

Start datafeed

Anomaly Explorer

Usa el slider de Severity; abre una celda para ver Actual vs Typical.

(Opcional) Regla por ML
Create rule → Machine Learning → Anomaly detection

Job: el creado arriba

Result type: record

Severity: ≥ 60 (ajusta según tus resultados)

On status changes + Run when Anomaly detected / Recovered.

🧹 Limpieza / Reset
Parar contenedores: docker compose down

Borrar datos (índices y volumen): docker compose down -v (¡borra todo!)

🐞 Problemas comunes
No veo Region en “split field” (ML): ya lo manejamos como keyword, pero si creaste el índice antes del template, reindexa o borra índices y re-ingesta.

No llegan correos: revisa On status changes, el conector SMTP y el rango de la regla.

CSV no carga: valida ruta data/tesla_deliveries_dataset_2015_2025.csv y reinicia Logstash (docker restart ls01).