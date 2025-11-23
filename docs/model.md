# **LOCMOBILE – Complete Data Model (List Format)**

### **1. User**

* id (int, PK)
* avatar (string)
* name (string)
* email (string, unique)
* password (string)
* roles (string[]) e.g., ["admin"], ["owner"], ["tenant"]
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-1 → Client (if tenant)
* 1-to-1 → BuildingClient (if owner)

---

### **2. Client (Tenant)**

* id (int, PK)
* first_name (string)
* last_name (string)
* gender (string)
* phone (string)
* user_id (int, FK → User.id)
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-many → Contract
* 1-to-many → Payment (through contracts)

---

### **3. BuildingClient (Owner)**

* id (int, PK)
* first_name (string)
* last_name (string)
* gender (string)
* description (text, optional)
* user_id (int, FK → User.id)
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-many → Building

---

### **4. Building (Edifice)**

* id (int, PK)
* type (string, e.g., "apartment", "house")
* address (string)
* city (string)
* capacity (int)
* owner_id (int, FK → BuildingClient.id)
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-many → BuildingHouse

---

### **5. BuildingHouse (Unit)**

* id (int, PK)
* building_id (int, FK → Building.id)
* number_of_rooms (int)
* number_of_bathrooms (int)
* size_m2 (float, optional)
* floor (int, optional)
* status (string, e.g., "available", "occupied")
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-1 → Contract

---

### **6. Contract**

* id (int, PK)
* start_date (date)
* end_date (date)
* amount (float)
* client_id (int, FK → Client.id)
* building_house_id (int, FK → BuildingHouse.id)
* status (string, e.g., "active", "pending", "expired")
* type (string, e.g., "monthly", "yearly")
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-many → Payment
* 1-to-many → Invoice

---

### **7. Payment**

* id (int, PK)
* contract_id (int, FK → Contract.id)
* payment_method_id (int, FK → PaymentMethod.id)
* amount (float)
* date (datetime)
* status (string, e.g., "paid", "pending", "failed")
* transaction_id (string, optional) → reference from provider
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* Many-to-1 → PaymentMethod
* Many-to-1 → Contract

---

### **8. PaymentMethod**

* id (int, PK)
* type (string, e.g., "MobileMoney", "Stripe", "Paypal", "Visa")
* provider_name (string, optional)
* details (JSON, optional) → for storing last 4 digits, mobile number, etc.
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* 1-to-many → Payment

---

### **9. Invoice**

* id (int, PK)
* contract_id (int, FK → Contract.id)
* invoice_number (string, unique)
* amount (float)
* due_date (date)
* status (string, e.g., "unpaid", "paid", "overdue")
* created_at (datetime)
* updated_at (datetime)

**Relations:**

* Many-to-1 → Contract

---

### **10. Notification** (Optional but useful)

* id (int, PK)
* user_id (int, FK → User.id)
* type (string, e.g., "payment_due", "contract_expiry")
* message (string)
* read (boolean, default: false)
* created_at (datetime)
* updated_at (datetime)

---

### **11. History / Audit Log** (Optional)

* id (int, PK)
* user_id (int, FK → User.id)
* action (string, e.g., "payment_created", "contract_signed")
* entity_type (string, e.g., "Payment", "Contract")
* entity_id (int)
* description (text, optional)
* created_at (datetime)

---

### **Relations Summary**

1. **User ↔ Client** → One-to-One
2. **User ↔ BuildingClient (Owner)** → One-to-One
3. **BuildingClient → Building** → One-to-Many
4. **Building → BuildingHouse** → One-to-Many
5. **Client → Contract** → One-to-Many
6. **BuildingHouse → Contract** → One-to-One
7. **Contract → Payment** → One-to-Many
8. **Contract → Invoice** → One-to-Many
9. **Payment → PaymentMethod** → Many-to-One
10. **User → Notification** → One-to-Many
11. **User → History** → One-to-Many
