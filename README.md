# 🧠 Gujarat DISCOM — AI/ML-Driven Capacity Planning & Theft Detection Platform

A complete end-to-end **ML-powered** capacity planning and energy theft detection solution for power distribution companies (DISCOMs), built on AWS. The platform uses **Amazon Bedrock (Claude Sonnet 4)** for AI-driven demand forecasting, growth projections, AT&C loss analysis, and loss localization across the distribution chain.

**Pipeline: S3 → DynamoDB → Lambda → Bedrock Claude (AI Forecasting + Theft Analysis) → API Gateway → CloudFront**

---

## 🎯 How ML Forecasting Works

Each forecast Lambda follows this flow:

```
1. Query DynamoDB for historical data (2 years, 2-hour intervals)
2. Aggregate into monthly summaries (avg load, peak, sessions, generation)
3. Send aggregated data to Amazon Bedrock Claude Sonnet 4 with domain-specific prompt
4. Claude analyzes trends, seasonal patterns, growth rates, and anomalies
5. Returns structured JSON forecast + natural language AI insights
6. Frontend displays forecast charts + "🤖 AI Forecast Insights" card
```

Claude reasons about the data considering:
- **Seasonal patterns** — Gujarat summer AC load spike (Apr-Jun), monsoon solar dip (Jul-Aug)
- **Growth trajectories** — EV adoption curves, solar installation trends
- **Domain knowledge** — Power factor implications, net metering impact, grid stability
- **Risk assessment** — Overloading risks, infrastructure upgrade recommendations

## 🔍 How Theft Detection Works

Two-level analysis:

**Level 1 — AT&C Loss Detection (Supply vs Billing)**
```
Substation supply input (kWh) - Consumer billed consumption (kWh) = AT&C Loss
```
Bedrock analyzes the loss patterns and provides audit recommendations with revenue recovery estimates.

**Level 2 — Loss Localization (Where exactly is the loss?)**
```
Feeder Input → [HT Loss] → DT Input → [LT Loss] → Consumer Billed
```
Pinpoints losses at each stage of the distribution chain:
- **HT Loss** (Feeder → DT) = Line losses, illegal HT tapping
- **LT Loss** (DT → Consumer) = Meter tampering, illegal hookups, faulty meters, billing fraud

Flags specific transformers with anomaly rates and probable causes for physical audit.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                   Frontend (React + Vite + Leaflet Maps)             │
│  S3 (Private) → CloudFront (OAC) → Dashboard + Maps + AI Chat Bot  │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ API Calls
┌──────────────────────────────▼──────────────────────────────────────┐
│                      Amazon API Gateway (REST)                       │
│  /dt-forecast  /ev-forecast  /solar-forecast  /capacity-plan        │
│  /chat  /theft-detection                                            │
└──────┬────────────┬────────────┬──────────┬──────────┬─────────────┘
       │            │            │          │          │
┌──────▼───┐ ┌──────▼───┐ ┌─────▼──┐ ┌─────▼──┐ ┌────▼────────────┐
│DT Lambda │ │EV Lambda │ │Solar   │ │Capacity│ │Chat Orchestrator│
│+Bedrock  │ │+Bedrock  │ │+Bedrock│ │Planning│ │+Bedrock Tool Use│
└────┬─────┘ └────┬─────┘ └───┬────┘ └───┬────┘ └────┬────────────┘
     │            │           │           │           │
     ▼            ▼           ▼           │     ┌─────▼──────────┐
┌────────────────────────────────┐        │     │ Amazon Bedrock  │
│     Amazon Bedrock             │◄───────┘     │ Claude Sonnet 4 │
│  Claude Sonnet 4 (APAC)       │               │ (Multi-Agent)   │
│  AI Forecasting + Insights    │               └─────────────────┘
└────────────────────────────────┘
     │
┌────▼───────────────────────────────────────────────────────────────┐
│  ┌──────────────────────┐                                          │
│  │ Theft Detection      │  Amazon DynamoDB (6 Tables)              │
│  │ Lambda + Bedrock     │  guj-discom-dt-meter (175K items)        │
│  │ AT&C Loss Analysis   │  guj-discom-ev-charging (17K items)      │
│  │ Loss Localization    │  guj-discom-solar-der (131K items)       │
│  └──────────────────────┘  guj-discom-energy-storage (87K items)   │
│                            guj-discom-supply-input (624 items)     │
│                            guj-discom-consumer-billing (572 items) │
│                            guj-discom-loss-localization (1.3K)     │
└────────────────────────────────────────────────────────────────────┘
       ▲
       │ Batch Load
┌──────┴─────────────────────────────────────────────────────────────┐
│                    Amazon S3 (Data Lake) — 338 MB                   │
└─────────────────────────────────────────────────────────────────────┘
```

### AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon Bedrock** | Claude Sonnet 4 (APAC inference profile) — AI forecasting + theft analysis + multi-agent chat |
| **Amazon S3** | Raw data lake + frontend static hosting (private bucket with OAC) |
| **Amazon DynamoDB** | 7 tables, 413K+ items, PAY_PER_REQUEST |
| **AWS Lambda** | 6 Python 3.12 functions |
| **Amazon API Gateway** | REST API with CORS — 6 endpoints |
| **Amazon CloudFront** | CDN with Origin Access Control |
| **AWS CloudFormation** | Infrastructure as Code |

---

## ✨ Features

### Dashboard
- KPI cards across all 4 growth vectors (DT, EV, Solar, BESS)
- 6 interactive charts (Line, Bar, Doughnut, Radar)
- Fast loading via statistical fallback (no Bedrock call)

### ML-Powered Forecasting
- **DT Load Forecast** — Bedrock analyzes load trends → 6-month AI projection
- **EV Demand Growth** — Bedrock analyzes adoption curves → projected sessions/energy
- **Solar/DER Forecast** — Bedrock analyzes generation → projected output with monsoon impact
- Each page shows **"🤖 AI Forecast Insights"** card + **"Bedrock Claude"** badge

### Interactive Maps (Leaflet + OpenStreetMap)
- City maps on DT, EV, Solar, and Theft Detection pages
- Fly-to animation on city selection
- Color-coded markers (red/yellow/green by risk or data values)

### Energy Theft Detection
- **AT&C Loss Analysis** — Supply vs billing comparison per feeder/city
- **Theft Heatmap** — Map with risk-colored markers per city
- **AI Audit Recommendations** — Bedrock identifies causes and priority audit targets
- **Revenue Recovery Estimate** — AI-calculated potential recovery in ₹ Crores

### Loss Localization (Drill-Down)
- **HT vs LT loss breakdown** per feeder — stacked bar chart
- **DT-level analysis** — every transformer ranked by loss %
- **Anomaly flagging** — specific DTs flagged with probable causes:
  - Meter tampering, illegal hookups, meter bypass, billing irregularity, employee-assisted adjustment
- **Physical audit targets** — exact DT IDs to inspect

### AI Chat Assistant
- Natural language queries via Bedrock Claude tool-use
- Multi-agent orchestration across all specialist Lambdas

### Capacity Planning
- Combined assessment with scenario analysis
- Adjustable growth parameters (EV/solar/load %)

---

## 📊 Data Sources

| Dataset | Table | Items | Description |
|---------|-------|-------|-------------|
| DT Meter | guj-discom-dt-meter | 175,200 | 200 transformers, 2hr intervals, 2 years |
| EV Charging | guj-discom-ev-charging | 17,647 | 100 chargers, OCPP sessions |
| Solar/DER | guj-discom-solar-der | 131,400 | 150 meters, generation + net metering |
| Energy Storage | guj-discom-energy-storage | 87,600 | 50 BESS units, LFP/NMC/LTO |
| Supply Input | guj-discom-supply-input | 624 | Substation feeder-level supply (monthly) |
| Consumer Billing | guj-discom-consumer-billing | 572 | Aggregated billed consumption per feeder |
| Loss Localization | guj-discom-loss-localization | 1,368 | Chain: Feeder→DT→Consumer with loss at each stage |

### Cities: Ahmedabad, Surat, Vadodara, Rajkot, Gandhinagar, Bhavnagar, Jamnagar, Junagadh, Anand, Mehsana, Bharuch

---

## 📁 Project Structure

```
├── README.md
├── data/
│   ├── generate_data_large.py             # Large-scale synthetic data (DT, EV, Solar, BESS)
│   ├── generate_data.py                   # Small-scale data generator
│   ├── generate_theft_data.py             # Supply input + consumer billing data
│   ├── generate_loss_localization.py      # Distribution chain loss data
│   ├── load_to_dynamodb.py                # DynamoDB loader (main 4 tables)
│   ├── load_theft_data.py                 # DynamoDB loader (theft tables)
│   └── load_loss_localization.py          # DynamoDB loader (localization table)
├── backend/
│   ├── template.yaml                      # SAM template
│   ├── deploy/
│   │   ├── cfn-template.yaml              # CloudFormation template
│   │   └── create_cf_oac.py               # CloudFront OAC setup
│   └── lambda/
│       ├── dt_forecast/handler.py         # DT forecasting + Bedrock AI
│       ├── ev_forecast/handler.py         # EV demand growth + Bedrock AI
│       ├── solar_forecast/handler.py      # Solar forecasting + Bedrock AI
│       ├── capacity_planning/handler.py   # Combined capacity planning
│       ├── theft_detection/handler.py     # AT&C loss + loss localization + Bedrock AI
│       └── chat_orchestrator/handler.py   # Bedrock multi-agent chat (tool-use)
└── frontend/
    ├── package.json
    └── src/
        ├── App.jsx
        ├── config.js                      # API base URL
        ├── components/
        │   ├── Sidebar.jsx
        │   ├── ChatBot.jsx
        │   └── CityMap.jsx                # Leaflet map (reusable)
        └── pages/
            ├── Dashboard.jsx              # Main dashboard (statistical mode)
            ├── DtForecast.jsx             # DT forecast + map + AI insights
            ├── EvForecast.jsx             # EV forecast + map + AI insights
            ├── SolarForecast.jsx          # Solar forecast + map + AI insights
            ├── TheftDetection.jsx         # Theft detection + localization + map
            └── CapacityPlan.jsx           # Capacity planning + scenarios
```

---

## ✅ Prerequisites

- AWS account with `ap-south-1` (Mumbai) access
- Amazon Bedrock model access for **Claude Sonnet 4** enabled
- Python 3.9+ with `boto3`
- Node.js 18+ and npm
- AWS CLI v2 configured

---

## 🚀 Deployment Guide

### Step 1: Generate All Data
```bash
cd data
python3 generate_data_large.py          # DT, EV, Solar, BESS data
python3 generate_theft_data.py          # Supply + billing data
python3 generate_loss_localization.py   # Distribution chain loss data
```

### Step 2: Create S3 Data Lake
```bash
aws s3api create-bucket --bucket guj-discom-poc-datalake --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

aws s3 cp dt_meter_data_large.csv s3://guj-discom-poc-datalake/raw/dt-meter/ --region ap-south-1
aws s3 cp ev_charging_data_large.csv s3://guj-discom-poc-datalake/raw/ev-charging/ --region ap-south-1
aws s3 cp solar_der_data_large.csv s3://guj-discom-poc-datalake/raw/solar-der/ --region ap-south-1
aws s3 cp energy_storage_data_large.csv s3://guj-discom-poc-datalake/raw/energy-storage/ --region ap-south-1
```

### Step 3: Create DynamoDB Tables (7 tables)
```bash
# Main 4 tables
aws dynamodb create-table --table-name guj-discom-dt-meter \
  --attribute-definitions AttributeName=dt_id,AttributeType=S AttributeName=timestamp,AttributeType=S \
  --key-schema AttributeName=dt_id,KeyType=HASH AttributeName=timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1

aws dynamodb create-table --table-name guj-discom-ev-charging \
  --attribute-definitions AttributeName=session_id,AttributeType=S AttributeName=start_time,AttributeType=S \
  --key-schema AttributeName=session_id,KeyType=HASH AttributeName=start_time,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1

aws dynamodb create-table --table-name guj-discom-solar-der \
  --attribute-definitions AttributeName=meter_id,AttributeType=S AttributeName=timestamp,AttributeType=S \
  --key-schema AttributeName=meter_id,KeyType=HASH AttributeName=timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1

aws dynamodb create-table --table-name guj-discom-energy-storage \
  --attribute-definitions AttributeName=unit_id,AttributeType=S AttributeName=timestamp,AttributeType=S \
  --key-schema AttributeName=unit_id,KeyType=HASH AttributeName=timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1

# Theft detection tables
aws dynamodb create-table --table-name guj-discom-supply-input \
  --attribute-definitions AttributeName=feeder_id,AttributeType=S AttributeName=month,AttributeType=S \
  --key-schema AttributeName=feeder_id,KeyType=HASH AttributeName=month,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1

aws dynamodb create-table --table-name guj-discom-consumer-billing \
  --attribute-definitions AttributeName=feeder_id,AttributeType=S AttributeName=month,AttributeType=S \
  --key-schema AttributeName=feeder_id,KeyType=HASH AttributeName=month,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1

aws dynamodb create-table --table-name guj-discom-loss-localization \
  --attribute-definitions AttributeName=record_id,AttributeType=S AttributeName=month,AttributeType=S \
  --key-schema AttributeName=record_id,KeyType=HASH AttributeName=month,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --region ap-south-1
```

### Step 4: Load Data
```bash
pip3 install boto3
python3 load_to_dynamodb.py             # ~10-15 min for 411K items
python3 load_theft_data.py              # ~1 min
python3 load_loss_localization.py       # ~1 min
```

### Step 5: Deploy Backend
```bash
cd ../backend
for fn in dt_forecast ev_forecast solar_forecast capacity_planning chat_orchestrator theft_detection; do
  zip -j deploy/lambdas/${fn}.zip lambda/${fn}/handler.py
done
aws s3 sync deploy/lambdas/ s3://guj-discom-poc-datalake/deploy/lambdas/ --region ap-south-1
aws cloudformation create-stack --stack-name guj-discom-poc \
  --template-body file://deploy/cfn-template.yaml \
  --capabilities CAPABILITY_NAMED_IAM --region ap-south-1
```

### Step 6: Configure Bedrock Inference Profile
```bash
aws bedrock list-inference-profiles --region ap-south-1 \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'claude-sonnet-4')].inferenceProfileId" --output text
# Use: apac.anthropic.claude-sonnet-4-20250514-v1:0
```

### Step 7: Deploy Frontend
```bash
cd ../frontend
npm install
npm run build
aws s3 sync dist/ s3://guj-discom-poc-frontend/ --region ap-south-1
```

### Step 8: CloudFront
```bash
python3 ../backend/deploy/create_cf_oac.py
```

---

## 📡 API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/dt-forecast` | POST | DT load forecasting (Bedrock AI) |
| `/ev-forecast` | POST | EV demand growth (Bedrock AI) |
| `/solar-forecast` | POST | Solar generation forecast (Bedrock AI) |
| `/capacity-plan` | POST | Combined capacity planning + scenarios |
| `/theft-detection` | POST | AT&C loss analysis + loss localization |
| `/chat` | POST | AI chat assistant (multi-agent) |

All forecast endpoints support `"skip_ai": true` for fast statistical-only mode.
Theft detection supports `"action": "localize"` for distribution chain drill-down.

---

## 💰 Cost Estimation (Monthly, ap-south-1)

| Service | Estimated Cost |
|---------|---------------|
| DynamoDB (7 tables, PAY_PER_REQUEST) | ~$14 |
| Lambda (6 functions) | ~$1 |
| Bedrock Claude Sonnet 4 | ~$15-30 |
| API Gateway + S3 + CloudFront | ~$2 |
| **Total** | **~$32-47/month** |

---

## 🧹 Cleanup

```bash
aws s3 rm s3://guj-discom-poc-frontend --recursive --region ap-south-1
aws s3api delete-bucket --bucket guj-discom-poc-frontend --region ap-south-1
aws cloudformation delete-stack --stack-name guj-discom-poc --region ap-south-1
for t in guj-discom-dt-meter guj-discom-ev-charging guj-discom-solar-der \
  guj-discom-energy-storage guj-discom-supply-input guj-discom-consumer-billing \
  guj-discom-loss-localization; do
  aws dynamodb delete-table --table-name $t --region ap-south-1
done
aws s3 rm s3://guj-discom-poc-datalake --recursive --region ap-south-1
aws s3api delete-bucket --bucket guj-discom-poc-datalake --region ap-south-1
```

---

## 📈 Scaling to Production

| Layer | POC | Production |
|-------|-----|------------|
| Data ingestion | Batch CSV | IoT Core + Kinesis streaming |
| Forecasting | Bedrock on-demand | Pre-computed + cached in DynamoDB |
| Theft detection | Batch analysis | Real-time anomaly detection with Kinesis |
| DynamoDB | Full scans | GSIs + DAX caching |
| Lambda | Default concurrency | Reserved + provisioned (10K+) |
| Auth | None | Amazon Cognito |

---

## 🤝 Contributing

1. Fork → 2. Branch → 3. Commit → 4. PR
