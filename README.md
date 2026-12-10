# 🏥 Hospital Bed Management System

A simple and user-friendly **Hospital Bed Management System** built using **React (Vite)** and **Supabase PostgreSQL**. This application helps hospitals manage bed availability, patient allocation, reservations, and bed status in real time.

## 📌 Project Overview

The Hospital Bed Management System is designed to simplify hospital bed management by providing real-time information about available, occupied, and reserved beds.

It allows hospital staff to add beds, allocate beds to patients, reserve beds, release beds, and monitor bed availability through an interactive dashboard.

## ✨ Features

### 1. Dashboard Statistics
- Displays the total number of beds.
- Shows available beds.
- Shows occupied beds.
- Shows reserved beds.
- Calculates the overall bed occupancy percentage.
- Updates statistics based on the latest database records.

### 2. Bed Management Table
- Displays all hospital beds in a structured table.
- Shows bed number, ward, patient name, and status.
- Uses color-coded status badges:
  - 🟢 Available
  - 🔴 Occupied
  - 🔵 Reserved

### 3. Search and Filters
- Search beds by bed number.
- Search by patient name.
- Filter beds by ward.
- Filter beds by status.
- Easily find specific bed information.

### 4. Bed Operations

**Add Bed**
- Add new beds to the hospital.
- Supports the following wards:
  - General Ward
  - ICU
  - Emergency
  - Pediatrics
- Prevents duplicate bed numbers.

**Allocate Bed**
- Assign a patient to an available bed.
- Update the bed status to `occupied`.
- Store the patient's name.

**Reserve Bed**
- Reserve an available bed.
- Optionally enter a patient name.
- Update the bed status to `reserved`.

**Release Bed**
- Release an occupied or reserved bed.
- Clear the patient name.
- Change the bed status to `available`.

**Delete Bed**
- Delete beds that are not occupied.
- Prevent deletion of occupied beds.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development server and build tool |
| Supabase | Backend and database services |
| PostgreSQL | Database management |
| JavaScript | Application functionality |
| CSS3 | Styling and responsive design |
| HTML5 | Web page structure |

## 📂 Project Structure

```text
Hospital-Bed-Management-System/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Sidebar.jsx
│   │   ├── StatCard.jsx
│   │   ├── BedTable.jsx
│   │   └── BedModal.jsx
│   │
│   ├── lib/
│   │   └── supabase.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── supabase.sql
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Hospital-Bed-Management-System
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Set Up Supabase Database

1. Visit [Supabase](https://supabase.com/).
2. Create a new Supabase project.
3. Open the SQL Editor in your Supabase dashboard.
4. Execute the following SQL query to create the beds table.

```sql
CREATE TABLE beds (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bed_number VARCHAR(20) UNIQUE NOT NULL,
    ward VARCHAR(50) NOT NULL,
    status VARCHAR(20) DEFAULT 'available',
    patient_name VARCHAR(100),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

5. Insert sample bed records if required.

**Note:** For this MVP, configure Row Level Security (RLS) with appropriate policies to allow the required frontend operations. Do not expose unrestricted database access in a production application.

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory.

Add your Supabase project credentials:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co

VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

You can find these values in:

**Supabase Dashboard → Project Settings → API**

⚠️ **Security Note:** Never expose your Supabase `service_role` key in frontend code. Use the anon/publishable key with appropriate database security policies.

### Step 5: Run the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## 🗄️ Database Schema

The project uses a PostgreSQL table named `beds`.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Unique bed identifier |
| bed_number | VARCHAR(20) | Unique bed number |
| ward | VARCHAR(50) | Hospital ward name |
| status | VARCHAR(20) | Current bed status |
| patient_name | VARCHAR(100) | Assigned patient name |
| updated_at | TIMESTAMPTZ | Last updated timestamp |

### Bed Status

| Status | Description |
|---|---|
| available | Bed is free for allocation |
| occupied | Bed is assigned to a patient |
| reserved | Bed is reserved for a patient |

## 🎯 Project Objectives

- Simplify hospital bed management.
- Provide real-time bed availability information.
- Reduce manual record-keeping.
- Improve patient bed allocation.
- Make bed tracking easier for hospital staff.
- Maintain organized hospital bed records.

## 🚀 Future Enhancements

- User authentication for hospital staff and administrators.
- Role-based access control.
- Patient registration and management.
- Advanced analytics and reports.
- Department-wise bed availability.
- Bed allocation history.
- Real-time notifications.
- Improved security and data validation.

## 🔐 Security Considerations

- Use environment variables for Supabase credentials.
- Never expose the service role key.
- Enable appropriate Row Level Security policies.
- Restrict database operations based on authenticated user roles.
- Validate patient and bed information before database updates.

## 👨‍💻 Author

**Chandrashekhar Pawar**

- GitHub: [@pawarchandru-18](https://github.com/pawarchandru-18)

## 📄 License

This project is developed for educational and academic purposes.

---

⭐ **If you find this project useful, consider giving it a star on GitHub!**

**Hospital Bed Management System – Making Hospital Bed Management Simpler and Smarter.**
