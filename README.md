# Smart Fleet Monitoring & Analysis - Hackathon Submission

## 👥 Team

**Team Name:** DAI 2

**Team Members:**
- **Rinno Julio Bagus**
- **Andang Chrisnandi** 
- **Fauzan Al Agung** 

## 1. Project Overview
**Smart Fleet Monitoring & Analysis** adalah solusi end-to-end untuk manajemen armada rental mobil berbasis **Snowflake Intelligence (Agent)** dan **custom tools**, yang memungkinkan:

- **Predictive Maintenance**: Memprediksi kapan kendaraan perlu perawatan.  
- **Customer & Rental Insight**: Analisis perilaku pelanggan dan tren penyewaan.  
- **Fleet Optimization**: Mengoptimalkan utilisasi armada berdasarkan telemetri.  
- **Interaktif AI Agent**: Snowflake Intelligence Agent menjawab pertanyaan natural language dari pengguna.

**Database**: `HACKATHON_SNOWFLAKE`  
**Schema**: `TRANSPORTATION`  
**Stage**: `TRANSPORTATION_INT_STAGE` (internal stage untuk CSV sumber)

---

## 2. Tables & Views
### Tables
- `CARS`  
- `CUSTOMERS`  
- `MAINTENANCES`  
- `MAINTENANCES_INFO` (hasil join `MAINTENANCES` + `CARS`)  
- `RENTALS`  
- `VEHICLE_TELEMETRY`

### Semantic Views (Cortex GUI)
- `CUSTOMER_FLEET_ANALYTICS`  

---

## 3. Custom Tools
### Functions
- `Analyze_fleet_Utilization`: Menganalisis utilisasi armada  
- `Predictive_maintenance_alerts`: Menghasilkan alert predictive maintenance  

### Procedures
- `Send_Email`: Mengirim notifikasi via email  
- `Send_telegram_message`: Mengirim notifikasi via Telegram  

---

## 4. Data Integration / Ingestion Procedures
- `SP_CARS`  
- `SP_CUSTOMERS`  
- `SP_MAINTENANCES`  
- `SP_MAINTENANCES_INFO`  
- `SP_RENTALS`  
- `SP_VEHICLE_TELEMETRY`  

> Semua prosedur ini mengambil data dari **stage internal** `Transportation_INT_stage` dan mengisi tabel target di schema `Transportation`.

---

## 5. Cortex Intelligence Integration = Smart Fleet Monitoring & Analysis Agent
### Agent Configuration
- **Semantic Views**: `CUSTOMER_FLEET_ANALYTICS`
- **Cortex Search Services**: `MAINTENANCE_SERVICE`  
- **Custom Tools**: procedure yang tersedia untuk interaksi AI  

### Contoh Pertanyaan Snowflake Intelligence Agent 5W1H :
1. *“Kapan mobil Toyota Avanza perlu servis berikutnya?”*  
2. *“Siapa pelanggan dengan total sewa tertinggi bulan ini?”*  
3. *“Unit mana yang idle lebih dari 5 hari?”*  

> Semua Pertanyaan di-resolve menggunakan **Snowflake Intelligence Agent**, mengakses semantic views, search services, dan custom tools.

---

## 6. How to Run / Development Notes
1. **Clone repository**
```bash
git clone <repo_url>
cd snowflake_partner_hackathon_2025

