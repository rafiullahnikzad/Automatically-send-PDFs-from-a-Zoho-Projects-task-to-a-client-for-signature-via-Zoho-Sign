# 🚀 Zoho Projects → Zoho Sign: Auto Document Sender

**Automatically send PDF attachments from a Zoho Projects task to a client for signature via Zoho Sign.**

Built with **Zoho Deluge** | By [Rafiullah Nikzad](https://rafiullahnikzad.netlify.app)

---

## 📋 What This Script Does

This workflow automation script connects **Zoho Projects** and **Zoho Sign** to streamline your document signing process. Here's the end-to-end flow:

```
Zoho Projects Task
       │
       ├─► Read client name & email from custom fields
       ├─► Find all PDF attachments on the task
       ├─► Download each PDF from WorkDrive
       ├─► Upload all PDFs to Zoho Sign as one request
       ├─► Add a signature field to the last page of each document
       └─► Send the signing request to the client 📧
```

---

## ✅ Prerequisites

Before using this script, make sure you have the following set up:

| Requirement | Details |
|---|---|
| **Zoho Projects Connection** | OAuth connection named `projects_conn` |
| **Zoho WorkDrive Connection** | OAuth connection named `workdriveconn` |
| **Zoho Sign Connection** | OAuth connection named `zohosign` |
| **Custom Fields on Task** | `UDF_CHAR18` = Client Email, `UDF_CHAR2` = Client Name |
| **PDF Attachments** | Task must have at least one PDF attached via WorkDrive |

---

## ⚙️ Setup & Configuration

### 1. Set Your Portal ID

Find your Zoho Projects portal ID in the URL when you're logged into Projects:
`https://projects.zoho.eu/portal/YOUR_PORTAL_ID/`

```deluge
portalId = "your_portal_id_here";
```

### 2. Pass the Project ID as a Parameter

The `projectId` variable should be passed as a **function parameter** when calling this script. Example:

```deluge
// Called as a Zoho CRM/Projects function with parameter:
projectId = input.projectId;  // passed from workflow trigger
```

### 3. Verify Your Custom Field Column Names

Go to your Zoho Projects task and check the API column names for your custom fields:
- **Client Email** → default mapped to `UDF_CHAR18`
- **Client Name** → default mapped to `UDF_CHAR2`

Update these values in the script if your fields differ.

---

## 🔌 Connections Required

Create these connections under **Zoho Developer Console → Connections**:

### `projects_conn` — Zoho Projects
- **Service:** Zoho Projects
- **Scopes:** `ZohoProjects.portals.READ`, `ZohoProjects.tasks.READ`, `ZohoProjects.tasks.attachments.READ`

### `workdriveconn` — Zoho WorkDrive
- **Service:** Zoho WorkDrive
- **Scopes:** `WorkDrive.files.READ`

### `zohosign` — Zoho Sign
- **Service:** Zoho Sign
- **Scopes:** `ZohoSign.documents.ALL`

---

## 📂 Script File

| File | Description |
|---|---|
| `projects_to_sign_workflow.dg` | Main Deluge script with full comments |

---

## 🧩 Script Breakdown

| Step | Action |
|---|---|
| **Step 1** | Fetch all tasks from the given project |
| **Step 2** | Extract `clientEmail` and `clientName` from the first task's custom fields |
| **Step 3** | Fetch all attachments on that task using the V3 API |
| **Step 4** | Filter and download only PDF files from WorkDrive |
| **Step 5** | Upload all PDFs to Zoho Sign as a single document request |
| **Step 6** | Retrieve the Zoho Sign "Signature" field type ID |
| **Step 7** | Add a signature field on the last page of each uploaded document |
| **Step 8** | Submit the signing request to the client's email |

---

## 📌 Important Notes

- The script processes the **first task** found in the project. Modify the index if you need a different task.
- Signature fields are placed at **coordinates (70, 480)** on the last page. Adjust `x_coord` / `y_coord` as needed.
- This script uses **Zoho EU data centers** (`projectsapi.zoho.eu`, `workdrive.zoho.eu`, `sign.zoho.eu`). Change to `.com` if you're on the US data center.
- Zoho Deluge does **not** support `while` loops — only `for each` loops are available.

---

## 🔧 Customization

**Change signature position:**
```deluge
fieldObj.put("x_coord", 70);    // horizontal position (pixels from left)
fieldObj.put("y_coord", 480);   // vertical position (pixels from top)
fieldObj.put("abs_width", 200); // signature box width
fieldObj.put("abs_height", 50); // signature box height
```

**Process all tasks instead of just the first one:**
Replace `tasksList.get(0)` with a `for each` loop over `tasksList`.

**Add multiple signers:**
Add more `actionObj` maps to the `actionList` before submitting.

---

## 🧪 Testing

1. Create a Zoho Projects task with:
   - Custom fields filled: client name + email
   - At least one PDF attached from WorkDrive
2. Run the script manually from the Deluge editor with your `projectId`
3. Check the `info` logs in the editor console for each step
4. Verify the signing request arrives in the client's inbox

---

## 👤 Author

**Rafiullah Nikzad** — Senior Zoho Developer at CloudZ Technologies

- 🌐 Portfolio: [rafiullahnikzad.netlify.app](https://rafiullahnikzad.netlify.app)
- 💼 LinkedIn Community: [Zoho Afghanistan](https://www.linkedin.com/groups/)
- 📧 Available for Zoho consulting & custom development

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.
