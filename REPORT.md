 # Motor Repair Shop Management App - Full Report (Hinglish)
 
 ## 1) Purpose / Overview
 Ye app ek electricals/motor-repair shop ke liye hai jahan motors repair ke liye aati hain. System me:
 - Admin users create/manage karega.
 - Users (technicians/operators) login karke motor intake, fault notes, winding data, aur estimate bill banayenge.
 - Admin backend se pricing (wire rate, labour, GST, etc.) set karega.
 - Management ko detailed reports milenge.
 
 ---
 
 ## 2) Roles & Permissions
 
 **Admin**
 - User create/update/disable
 - Pricing settings (wire rate, labour, service charges, GST)
 - Master data (wire gauge list, phase types, coil types, connection types)
 - Reports access (all data)
 
 **User / Technician**
 - Motor intake entry
 - Fault/wiring notes
 - Winding data entry
 - Estimate generation
 - Job status updates (received -> repairing -> ready -> delivered)
 
 **Optional: Manager/Viewer**
 - Read-only reports
 
 ---
 
 ## 3) Core Workflows
 
 ### 3.1 Motor Intake
 - Customer details capture:
   - Owner name
   - Contact number
   - Address
   - Date
   - Arrival mode (bus se bheji / customer khud)
 - Motor details:
   - Motor type (pump, compressor, fan, etc.)
   - Phase (1-phase / 3-phase)
   - HP/kW rating (optional)
   - Serial/Tag number (optional)
 - Fault details:
   - "Motor jali huyi" checkbox
   - Notes: wiring fault, insulation damage, burnt smell, etc.
 - Job status auto set: **Received**
 
 ### 3.2 Winding Data Entry
 - Wire gauge/number used
 - Total wire length (optional)
 - Phase count
 - Coil type:
   - 3-3 circuit / 4-4 circuit
 - Connection type:
   - Star / Delta
 - Slot/turns info (optional)
 - Technician remarks
 
 ### 3.3 Estimate Generation
 - Admin configured rates:
   - Wire rate per meter/kg
   - Labour charges (by motor type/HP/phase)
   - Extra service charges (pickup, rush, testing)
   - GST/tax (optional)
 - System calculates estimate:
   - Wire cost + Labour + Extras + Tax
 - Estimate PDF/print shareable to customer
 
 ### 3.4 Delivery & Billing
 - Final bill (same as estimate or adjusted)
 - Payment status: Paid / Partial / Pending
 - Delivery date and receiver name
 - Job status: **Delivered**
 
 ---
 
 ## 4) Data Model (Suggested)
 
 **Users**
 - id, name, phone, role, status, created_at
 
 **Customers**
 - id, name, phone, address
 
 **Motors**
 - id, customer_id, motor_type, phase, rating, serial_no
 
 **Jobs (Repair Orders)**
 - id, motor_id, received_date, arrival_mode, status
 - fault_burnt (boolean), fault_notes
 - technician_id
 
 **WindingDetails**
 - id, job_id, wire_gauge, wire_length
 - phase_count, coil_type, connection_type
 - remarks
 
 **PricingSettings**
 - wire_rate, labour_rate_map, extra_charges, gst_percent
 
 **Estimates/Bills**
 - id, job_id, wire_cost, labour_cost, extras, tax, total
 - is_final (boolean), payment_status
 
 ---
 
 ## 5) Screens / Modules
 
 1. **Login**
 2. **User Management (Admin)**
 3. **Customer + Motor Intake Form**
 4. **Fault/Wiring Notes**
 5. **Winding Data Entry**
 6. **Estimate Generator**
 7. **Job Tracking Board**
 8. **Billing & Delivery**
 9. **Reports Dashboard**
 10. **Settings (Pricing + Master Data)**
 
 ---
 
 ## 6) Reports (Full List)
 
 ### 6.1 Daily/Weekly Intake Report
 - Date range filter
 - Total motors received
 - Motors by arrival mode (bus vs self)
 - Motors by phase (1/3 phase)
 
 ### 6.2 Job Status Report
 - Pending / In-Progress / Ready / Delivered
 - Average repair time
 
 ### 6.3 Fault Analysis Report
 - Burnt motors count
 - Top fault notes (wiring fault, coil short, etc.)
 - Fault trends by motor type
 
 ### 6.4 Winding Usage Report
 - Wire gauge wise usage
 - Coil type distribution (3-3 vs 4-4)
 - Star vs Delta usage
 
 ### 6.5 Revenue Report
 - Estimate total vs Final bill total
 - Paid vs Pending
 - Labour vs Material split
 
 ### 6.6 Customer History Report
 - Customer wise jobs
 - Repeat customer count
 - Outstanding payments
 
 ### 6.7 Technician Performance Report
 - Jobs handled per technician
 - Average completion time
 - Rework count (if tracked)
 
 **Export Options:** PDF, Excel
 
 ---
 
 ## 7) Validations & Business Rules
 - Contact number must be 10 digits
 - Mandatory fields: owner name, contact, date, arrival mode
 - If "burnt" selected, fault notes required
 - Estimate cannot be generated without winding details
 - Admin-only access for pricing settings
 
 ---
 
 ## 8) Non-Functional Requirements
 - Secure login (hashed passwords)
 - Audit log for edits (optional)
 - Data backup (daily)
 - Role-based access
 - Fast search for customer/motor history
 
 ---
 
 ## 9) Future Enhancements
 - SMS/WhatsApp estimate notifications
 - Inventory tracking (wire stock)
 - Barcode job cards
 - Multi-branch support
 
 ---
 
 ## 10) Sample Report Layout (Example)
 
 **Daily Intake Report**
 - Date: 22-01-2026
 - Total Received: 18
 - Arrival Mode: Bus 6 / Self 12
 - Burnt Motors: 5
 - 1-Phase: 10 / 3-Phase: 8
 
