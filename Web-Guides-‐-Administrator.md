# Web Overview

The Administrator in Agrinex oversees and coordinates all farm operations through the web platform, including creating and assigning tasks to workers, monitoring plant groups with geofencing, managing users (workers and administrators), configuring plant data such as types, variants, diseases, and clones, and tracking plant growth records to support efficient and data-driven farm management.

---

# Login & Sign Up

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/3c2b6de7-394b-4956-8f39-448d42456c0f" />
</p>

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/d47a901e-1bcf-404b-89e4-022af917d350" />
</p>

**1. Email Entry (New Account)**

If the user does not have an account yet, they can click the “Sign Up Now” button from the login page, user is redirected to the “Get Started” screen.

- Enter a valid email address
- Click the “Continue” button

This step initializes the registration process and triggers OTP verification.

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/87c49d87-979f-4369-8cdc-583b1c29b05b" />
</p>

**2. OTP Verification**

After submitting the email, the user is redirected to the “Verify OTP” screen.

- Enters the 6-digit OTP code sent to their email
- Clicks “Continue” to verify

If the OTP is correct, the system proceeds to the full registration form.

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/fa3e4f73-78e8-41d1-9273-0409795dd9dc" />
</p>

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/3ee30d84-4518-40ce-98f2-2da1e42512cf" />
</p>

**3. Registration Form**

Once verified, the user is redirected to the form screen.

After filling in all required fields and click “Confirm Registration”, the user is completely the sign-up process and will redirected to successful registration page. User may click "Go to Login Now" proceed to the login page and access their account.

---

# Web Dashboard

Agrinex is a smart agriculture management platform designed to streamline farm operations, monitor environmental conditions, and improve productivity through data-driven insights.

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/aff80731-1402-42a6-ade3-d18296067603" />
</p>

**🌡️ Latest Soil Measurement**

A real-time snapshot of soil conditions is displayed at the top, showing a **Temperature** of 29.8°C and a **pH Level** of 3, along with key indicators such as **Moisture (%)**, **EC (µS/cm)**, **Nitrogen (N mg/kg)**, **Phosphorus (P mg/kg)**, **Potassium (K mg/kg)**, and **Fertilizer Index** index.

> These metrics help monitor soil health and optimize crop growth conditions.

**🌱 Soil Activity Tracking**

- Tracks soil measurement activity over the **last 7 days**  
- Displays number of monitored plants  
- Includes a visual progress indicator  

---

# Tasks Management

The Task Management module enables administrators to create and assign tasks across plantation sites efficiently. Each task includes a defined task type (e.g., irrigation), start and end dates, and the assigned site. Tasks can be allocated to specific workers, with supervisors assigned to oversee execution, ensuring clear roles and accountability.

This centralized system improves coordination and ensures timely field operations. It provides administrators with better visibility of ongoing activities, allowing them to monitor progress, optimize resource usage, and ensure all tasks are completed according to schedule and operational requirements.

### List Tasks

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/c7075586-a5ac-4c20-87bf-d84fda69ebe7" />
</p>

### Add Task

![agrinex-task-add](https://github.com/user-attachments/assets/397d852f-5779-43a4-9532-6a10757522cc)

### Update Task

![agrinex-task-update](https://github.com/user-attachments/assets/65ba685b-8c98-49b7-9660-8b4b99433395)

### Task Progression Update

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/395e3c30-4c9d-4cee-b598-134bedf0fe3f" />

This platform also designed to bridge the communication gap between administrators and field workers. The system centers on a task-driven workflow, allowing admins to assign specific jobs—such as harvesting or irrigation—linked to particular locations like a Durian Farm.

The interface features a real-time reporting thread where workers provide progress updates using multimedia evidence, including text, photos, videos and voice notes. This approach ensures accountability and quality control through timestamped logs. By centralizing task tracking and field data, the system transforms physical farm labor into organized, verifiable digital insights for better operational oversight.

---

# Plantation

The interface is designed to manage plantation data efficiently which provides a centralized plantation management dashboard that allows users to:

- Filter and organize plantation structures
- View and search plant records
- Access detailed plant data and health status
- Perform quick actions like edit, update diseases, or delete

### List Plants

![agrinex-plant-filter-list](https://github.com/user-attachments/assets/40494145-3c3b-48c4-a17e-a26899fb1bf7)

### Add Plant

<img width="1000" height="550" alt="plantation-add" src="https://github.com/user-attachments/assets/cb6e33e4-6f0f-4c8a-8a7c-88e494220f88" />

### Update Plant

<img width="1000" height="550" alt="plantation-update" src="https://github.com/user-attachments/assets/a798fa90-c23f-4bb1-bbc8-6294ba406720" />

### Upload Plant Image

![agrinex-upload-photo](https://github.com/user-attachments/assets/232286f1-7170-4669-bded-a22a86b9a726)

### Manage Plant Disease

![agrinex-disease-management](https://github.com/user-attachments/assets/f73694c4-a7d5-4383-9deb-384427d2a34b)

# Monitoring Plant Group

The Monitoring section provides an interactive map-based interface for overseeing plantation activities across different sites. Users can select specific locations to display their corresponding plantation areas, which are clearly outlined using geofencing boundaries for better visualization and control. Within each geofenced area, plant positions are marked, allowing administrators to easily identify and track them.

![agrinex-monitoring](https://github.com/user-attachments/assets/85b68e0d-5a52-4d6d-b9c5-6960021b3ec7)

By clicking on a plant location, users can view detailed daily soil condition data, including key metrics such as temperature, moisture, pH, EC, and nutrient levels. This enables more informed decision-making, helping ensure optimal plant health, efficient resource management, and improved overall farm productivity.

---

# Setting

## User Roles

The User Roles module enables administrators to create and manage user accounts for both admins and workers. Each user is assigned a specific role that defines their access and responsibilities within the system. This ensures proper control, security, and clear task separation across all operations.

### Administrator

Admin account manages key system modules including Task Management (create and assign tasks), Plantation (manage plant details), Monitoring (track plant groups using geofencing), and Settings. To oversee overall operations and ensure smooth system management.

#### List Administrators

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/f075b59f-61dd-4be6-9ebd-f318d66e9ae5" />
</p>

#### Add Administrator

<img width="1000" height="550" alt="admin-add" src="https://github.com/user-attachments/assets/ef0475a2-3b29-4f70-8fb0-78029de73aa2" />

#### Update Administrator

<img width="1000" height="550" alt="admin-update" src="https://github.com/user-attachments/assets/87b0f6c8-442d-4ea0-8e96-96f9d64c40b7" />

---

### Workers

The Worker account accesses the mobile app to view and perform assigned tasks from the Admin,  executing field activities and updating task progress in the system.

#### List Workers

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/e491d070-149c-4b66-b589-0eb32289b474" />
</p>

#### Add Worker

<img width="1000" height="550" alt="worker-add" src="https://github.com/user-attachments/assets/e60a9a09-e4ad-4b6a-a301-381342f135d8" />

#### Update Worker

<img width="1000" height="550" alt="worker-update" src="https://github.com/user-attachments/assets/03d3cf97-2ece-4d2a-a661-18583ad7e7b8" />

---

## Location & Divisions

The **Location Management System** is designed to accurately track and organize the physical placement of plants within a plantation. This system enables users to create and manage hierarchical location structures, starting with the addition of primary locations, followed by subdivisions such as divisions and blocks.

By structuring locations in this way, the system provides a detailed and systematic approach to plant allocation, allowing each plant to be precisely identified within a specific area. This enhances visibility, improves operational efficiency, and supports better monitoring, maintenance, and resource planning across the plantation.

### Locations

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/01e05aaa-25fd-4e62-b960-1f4f5f1b18a3" />
</p>

#### Add Location

<img width="1000" height="550" alt="location-add" src="https://github.com/user-attachments/assets/671aa5be-d0ee-48c3-ba4d-0e0272884eaf" />

#### Set Location Map Boundaries

**1. Create Location first**

![alt](https://private-user-images.githubusercontent.com/149250817/595134795-ed3c1723-41d2-4dc3-9550-419f0e9b791a.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzkyNzI3MTksIm5iZiI6MTc3OTI3MjQxOSwicGF0aCI6Ii8xNDkyNTA4MTcvNTk1MTM0Nzk1LWVkM2MxNzIzLTQxZDItNGRjMy05NTUwLTQxOWYwZTliNzkxYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNTIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDUyMFQxMDIwMTlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kNWY5ODYwYTk1NzdhYzM4MzMyZGFmYjk1NjA0ZmQ2Y2FkMTlkNTAzOWJlODZlZjNhODk0NDExZTNjMjllY2Y2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.fbhxdoSvGhbC5Oy-8MEBf2GN-PRQYRgd1C-IRRUpuLY)

**2. Select target location to Edit**

![alt](https://private-user-images.githubusercontent.com/149250817/595135109-eee94d84-e817-40dc-8f8b-0cb1d7ca7c9c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzkyNzMzNzAsIm5iZiI6MTc3OTI3MzA3MCwicGF0aCI6Ii8xNDkyNTA4MTcvNTk1MTM1MTA5LWVlZTk0ZDg0LWU4MTctNDBkYy04ZjhiLTBjYjFkN2NhN2M5Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNTIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDUyMFQxMDMxMTBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jZGNjNDgyOWRjOTE4ZGRmMGM1M2I4M2FjNDFiOTcyMGE1ODU1YjIzNWE5MDlkYWMxYjY3MzllZjcwN2FmZDU1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.z1DPyab-kxxZEWQpUHReklYrPrDO_S3-DvVz1lRyEik)

**3. Edit Bouderies and Save**

![alt](https://private-user-images.githubusercontent.com/149250817/595135736-b958bece-96b8-42ed-aca8-0ac97733d8fc.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzkyNzMzNzAsIm5iZiI6MTc3OTI3MzA3MCwicGF0aCI6Ii8xNDkyNTA4MTcvNTk1MTM1NzM2LWI5NThiZWNlLTk2YjgtNDJlZC1hY2E4LTBhYzk3NzMzZDhmYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNTIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDUyMFQxMDMxMTBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0yNGY0ODkxZjhkMmJlNGIyZWMyNjYxZTFjMTBiZTgzNDlhMjcyYzQ0NzcxZWE5NTE0NGNlNDdiZGExMDliZGFjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.1Knystc5irDbvpWHpXbtUD3Joqr88WKrw6skZt4TY-I)

#### Add Divisions & Blocks

<img width="1000" height="550" alt="location-division" src="https://github.com/user-attachments/assets/ba3f7708-1bb8-4da1-9ab0-85ed32b015d1" />

---

## Variant Types

The Variant Types Module serves as a centralized configuration hub for defining and managing all essential plant-related classifications and operational data. It enables administrators to standardize plantation data, ensuring consistency across the system while supporting efficient farm management workflows.

The Variant Types Module ensures that all plantation-related data—ranging from plant definitions to operational tasks and growth tracking—is:

- Standardized
- Structured
- Easily manageable

This module plays a critical role in maintaining data consistency, improving traceability, and enabling efficient plantation operations.

### Plant Types

This section manages the types of plants that can be cultivated within the system.

- Defines new plant categories (e.g., Durian, Mango, Oil Palm)
- Acts as the base reference for all plantation records
- Ensures uniform classification when creating new plant entries

#### List Plant Types

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/9e1858f0-7f1c-4f3c-a37c-2b1aec776e28" />
</p>

#### Add Plant Type

![agrinex-plant-type-add](https://github.com/user-attachments/assets/3ae2346f-df39-49c1-b52b-8c52f8a92f11)

#### Update Plant Type

![agrinex_plant-type-update](https://github.com/user-attachments/assets/fc548ce0-3749-49ad-b611-516a958c0721)

### Variants

This section handles the different variants or cultivars of each plant type.

- Links directly to plant types
- Examples: Musang King (Durian), Harumanis (Mango)
- Allows more precise identification and tracking of plant characteristics

#### List Variants

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/a6045827-0a5d-4970-afe1-f4d993e4e765" />
</p>

#### Add Variant

![agrinex-variant-add](https://github.com/user-attachments/assets/f9f05da5-2f5e-49ab-b705-07c78efe5278)

#### Update Variant

![agrinex-variant-update](https://github.com/user-attachments/assets/a9e0700e-cd1e-4091-90eb-598e45edd475)

### Diseases

This section maintains a comprehensive list of plant diseases.

- Used to tag and monitor plant health issues
- Examples: Root Rot, Leaf Spot
- Supports disease tracking, reporting, and management across plantations

#### List Diseases

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/dc46afd4-7f1c-48d9-8a57-476f6ef88216" />
</p>

#### Add Disease

![agrinex-disease-add](https://github.com/user-attachments/assets/a7ca1ca6-5520-4128-ab12-807a188f3d35)

#### Update Disease

![agrinex-disease-update](https://github.com/user-attachments/assets/0745aadc-6254-4135-8fad-51ef11493493)

### Clones

#### List Clones

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/9f501bd8-0f06-44de-add9-0f072ed90270" />
</p>

#### Add Clone

![agrinex-clone-add](https://github.com/user-attachments/assets/ba9442e9-3f6a-4649-bdb6-4b71e738176f)

#### Update Clone

![agrinex-clone-update](https://github.com/user-attachments/assets/c2b46402-b872-41d3-a051-8d6241f778dc)

### Growth

This section records the growth stages of plants throughout their lifecycle.

- Defines stages such as Seedling, Vegetative, Flowering, Fruiting
- Enables monitoring of plant development over time
- Supports analytics and better decision-making for plantation management

#### List Growths

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/f1d7d424-8b2f-4b41-8e08-f935495c64c8" />
</p>

#### Add Growth

![agrinex-growth-add](https://github.com/user-attachments/assets/f7e3420f-1ee8-425c-b8bf-d8a5b68af3a6)

#### Update Growth

![agrinex-growth-update](https://github.com/user-attachments/assets/4cb4f968-a333-48f7-9868-8bc1d599a28c)

### Task

This section defines task types created by administrators.

- Tasks represent activities such as watering, fertilizing, inspection, or treatment
- These tasks can later be assigned to workers for execution
- Helps standardize operational workflows and improve task tracking

#### List Tasks

<p align="center">
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/2d6cf1f7-a543-4de7-beec-019155480c8d" />
</p>

#### Add Task

![agrinex-task-add](https://github.com/user-attachments/assets/abad3b35-e57a-4013-87e3-dbaae44e623f)

#### Update Task

![agrinex-task-update](https://github.com/user-attachments/assets/94c18b38-14c2-4022-b9c7-112ba9558615)

