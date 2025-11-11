🌾 PL/SQL Project: Pesticide Application Test Using Collections, Records, and Conditional Logic
🧭 Problem Definition

In modern agriculture, monitoring crop health is essential for maximizing yield and minimizing pesticide misuse. Farmers must ensure that crops are mature enough and free from severe diseases before applying pesticides.

This PL/SQL project simulates an agriculture management system where farmers' data—including farm name, crop health, and recorded crop diseases—are stored and analyzed.
A stored procedure, pesticide_application_test, is used to determine whether a farmer’s crops are eligible for pesticide application based on:

Crop age (days since planting)

Current crop health status

Presence of any crop diseases

This helps demonstrate decision-making logic and data organization using PL/SQL Collections and Records.

📘 Overview

The project demonstrates the use of Collections (Nested Tables), Records, and Conditional Logic in PL/SQL.
It models an agricultural system that analyzes the health of farmers' crops and outputs recommendations regarding pesticide application.

🎯 Objectives

To demonstrate PL/SQL Collections (Nested Table) for storing multiple disease names.

To use Records (%ROWTYPE) for handling data fetched from a table.

To apply Conditional Statements (IF, RETURN) and Loops for data analysis.

To show meaningful output using DBMS_OUTPUT.PUT_LINE.

To simulate real-world agricultural decision-making in PL/SQL.

🧩 Key Features

User-Defined Collection Type:

crop_diseases type created to store multiple disease names per farmer.

Nested Table in Database:

farmers table includes a nested collection column (diseases).

Realistic Sample Data:

Farmers with various health conditions and diseases.

Decision Procedure:

pesticide_application_test checks crop age, health, and diseases.

Error Handling:

Handles missing farmers and unexpected runtime errors gracefully.

🏗️ Database Objects Created
1️⃣ Create Collection Type
SET SERVEROUTPUT ON;

CREATE OR REPLACE TYPE crop_diseases AS TABLE OF VARCHAR2(40);
/

2️⃣ Create Table
CREATE TABLE farmers (
    farmer_id NUMBER PRIMARY KEY,
    farm_name VARCHAR2(50),
    crop_health VARCHAR2(20),
    diseases crop_diseases
) NESTED TABLE diseases STORE AS farm_diseases;
/
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b7f9fb66-bb43-4d13-805a-a53f09969e0e" />

3️⃣ Insert Data
INSERT INTO farmers VALUES (1, 'Green Valley Farm', 'good', crop_diseases());
INSERT INTO farmers VALUES (2, 'Sunrise Agriculture', 'bad', crop_diseases('blight', 'rust', 'wilt'));
INSERT INTO farmers VALUES (3, 'Organic Harvest', 'good', crop_diseases());
INSERT INTO farmers VALUES (4, 'Riverbend Crops', 'bad', crop_diseases('mildew', 'root_rot'));
INSERT INTO farmers VALUES (5, 'Mountain View Farms', 'bad', crop_diseases('blight'));
/
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e46812fe-6020-4b0e-8245-b41f48b47934" />


⚙️ Stored Procedure
CREATE OR REPLACE PROCEDURE pesticide_application_test(
    p_farmer_id IN farmers.farmer_id%TYPE,
    p_crop_age IN NUMBER
) IS
    each_farmer farmers%ROWTYPE;
BEGIN
    -- Fetch farmer details
    SELECT * INTO each_farmer
    FROM farmers
    WHERE farmer_id = p_farmer_id;

    -- Check crop age condition
    IF p_crop_age < 30 THEN
        DBMS_OUTPUT.PUT_LINE(each_farmer.farm_name || ' - crops are too young for pesticide application');
        RETURN;
    END IF;

    -- Check crop health
    IF each_farmer.crop_health = 'bad' THEN
        DBMS_OUTPUT.PUT_LINE(each_farmer.farm_name || ' - crops have diseases, health is poor');
        -- List diseases
        IF each_farmer.diseases IS NOT NULL AND each_farmer.diseases.COUNT > 0 THEN
            DBMS_OUTPUT.PUT_LINE('Crop Diseases:');
            FOR i IN 1..each_farmer.diseases.COUNT LOOP
                DBMS_OUTPUT.PUT_LINE(' - ' || each_farmer.diseases(i));
            END LOOP;
        ELSE
            DBMS_OUTPUT.PUT_LINE('No specific diseases recorded.');
        END IF;
        RETURN;
    ELSE
        DBMS_OUTPUT.PUT_LINE(each_farmer.farm_name || ' - approved for pesticide application');
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: Farmer with ID ' || p_farmer_id || ' not found.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END pesticide_application_test;
/

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/def87165-ebd0-4314-bbe9-c578fa465013" />


▶️ How to Run the Project
Step 1: Enable Output Display
SET SERVEROUTPUT ON;

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a764efd9-4c36-4d59-ae2c-ed691d7000f2" />


Step 2: Execute the Scripts Sequentially

Create the collection type.

Create the farmers table.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f990bc23-b678-402f-9413-cc0a644b6bfb" />


Insert the sample data.
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/47f87199-5f21-4b2a-8404-7e9eb17affcf" />


Create the stored procedure.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/71dc4a0e-32a8-4cce-8c9c-0e0c3b47eb21" />


Step 3: Run the Procedure Example
BEGIN
    pesticide_application_test(4, 25);
END;
/

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/db1a7b48-a02f-4a96-9bd1-cf33743e3ef2" />

BEGIN
    pesticide_application_test(4, 25);
END;
/

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fc791f2a-9aab-480b-835c-b52f89981d1f" />


Case 2 – Crop Old Enough but Health is Poor

Input:

BEGIN
    pesticide_application_test(4, 40);
END;
/


Output:

Riverbend Crops - crops have diseases, health is poor
Crop Diseases:
 - mildew
 - root_rot

Case 3 – Crop Healthy and Mature

Input:

BEGIN
    pesticide_application_test(1, 45);
END;
/


Output:

Green Valley Farm - approved for pesticide application

🧠 Concepts Demonstrated
PL/SQL Concept	Example in Code
Nested Table Collection	crop_diseases type used in farmers table
Record Type	each_farmer declared as farmers%ROWTYPE
Conditional Statements	Crop age and health checks with IF...THEN
Looping Structure	FOR loop to list diseases
Exception Handling	NO_DATA_FOUND and OTHERS
Output Display	DBMS_OUTPUT.PUT_LINE statements
Return Control Flow	Early exit using RETURN
🧑‍💻 Author & Tools

Author: Akimana Janviere
Language: Oracle PL/SQL
Database: Oracle Database 19c / 21c
Tools Used: Oracle SQL Developer / SQL*Plus

💡 Future Enhancements

Add GOTO statements to jump to specific code sections for advanced control flow.

Integrate a trigger to automatically log pesticide approval decisions.

Use cursors to evaluate all farmers in bulk.

Extend system with a disease severity table for deeper decision-making.
