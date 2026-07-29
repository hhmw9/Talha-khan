# Talha-khan
Best doctor 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gul Medical Center Classic - OPD Registration</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f4f4;
        }
        .container {
            width: 450px;
            margin: 40px auto;
            background: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px #ccc;
        }
        h2 {
            text-align: center;
            color: #0066cc;
        }
        label {
            font-weight: bold;
            display: block;
            margin-top: 10px;
        }
        input, select {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
        }
        button {
            width: 100%;
            padding: 10px;
            margin-top: 20px;
            background: #0066cc;
            color: white;
            border: none;
            cursor: pointer;
            font-size: 16px;
        }
        button:hover {
            background: #004d99;
        }
        .receipt {
            margin-top: 20px;
            padding: 10px;
            border: 1px solid #ccc;
            display: none;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>GUL MEDICAL CENTER CLASSIC</h2>
    <h3 style="text-align:center;">OPD Registration</h3>

    <label>Registration No.</label>
    <input type="text" id="regNo" value="GMC-OPD-0001">

    <label>Patient Name</label>
    <input type="text" id="patientName">

    <label>Consultant Name</label>
    <input type="text" id="consultantName">

    <label>Consultation Fee (Rs.)</label>
    <input type="number" id="fee">

    <button onclick="registerPatient()">Register</button>

    <div class="receipt" id="receipt">
        <h3>Registration Successful</h3>
        <p><b>Registration No:</b> <span id="rReg"></span></p>
        <p><b>Patient Name:</b> <span id="rPatient"></span></p>
        <p><b>Consultant:</b> <span id="rConsultant"></span></p>
        <p><b>Fee:</b> Rs. <span id="rFee"></span></p>
    </div>
</div>

<script>
function registerPatient() {
    document.getElementById("rReg").innerText =
        document.getElementById("regNo").value;
    document.getElementById("rPatient").innerText =
        document.getElementById("patientName").value;
    document.getElementById("rConsultant").innerText =
        document.getElementById("consultantName").value;
    document.getElementById("rFee").innerText =
        document.getElementById("fee").value;

    document.getElementById("receipt").style.display = "block";
}
</script>

</body>
</html> 
import sqlite3
from datetime import datetime

# 1. Database connect aur table banana
conn = sqlite3.connect('monthly_data.db') # ye 1 file ban jayegi
cursor = conn.cursor()

cursor.execute('''
CREATE TABLE IF NOT EXISTS sales (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    item_name TEXT NOT NULL,
    amount REAL NOT NULL,
    sale_date TEXT NOT NULL -- isme date save hogi: 2026-07-29
)
''')
conn.commit()

# 2. Naya data add karne ka function
def add_data(item, amount):
    today = datetime.now().strftime('%Y-%m-%d') # aaj ki date auto le lega
    cursor.execute("INSERT INTO sales (item_name, amount, sale_date) VALUES (?,?,?)",
                   (item, amount, today))
    conn.commit()
    print(f"{item} - {amount}Rs save ho gaya {today} ko")

# 3. Kisi bhi month ka data nikalne ka function
def get_monthly_data(year, month):
    # month 1 se 12 tak hona chahiye. jese July = 7
    month_str = f"{year}-{month:02d}" # 2026-07 ban jayega

    cursor.execute("SELECT * FROM sales WHERE sale_date LIKE?", (month_str + '%',))
    rows = cursor.fetchall()

    print(f"\n--- {month_str} ka Data ---")
    total = 0
    for row in rows:
        print(f"ID: {row[0]} | Item: {row[1]} | Amount: {row[2]} | Date: {row[3]}")
        total += row[2]
    print(f"Total: {total} Rs")
    return rows

# --- Ye test karne ke liye hai ---
add_data("Laptop", 120000)
add_data("Mouse", 2500)

# Ab July 2026 ka data nikalte hain
get_monthly_data(2026, 7)

conn.close()
