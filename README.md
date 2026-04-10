# 🤖 Robot 4 — Scanned Receipts OCR

![UiPath](https://img.shields.io/badge/UiPath-Studio-orange?logo=uipath&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?logo=windows)
![Framework](https://img.shields.io/badge/Framework-.NET%20Windows-purple)
![Version](https://img.shields.io/badge/Version-1.0.2-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> An **Unattended UiPath RPA Bot** that automatically downloads scanned petrol station receipts from **Google Drive**, extracts structured data from PDF files using **OCR technology**, and generates a consolidated report — all without any UI interaction.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Workflow Diagram](#-workflow-diagram)
- [Extracted Data Fields](#-extracted-data-fields)
- [Output Format](#-output-format)
- [Variables](#-variables)
- [Dependencies & Packages](#-dependencies--packages)
- [Prerequisites](#-prerequisites)
- [Setup & Configuration](#-setup--configuration)
- [Running the Bot](#-running-the-bot)
- [Sample Output](#-sample-output)
- [Author](#-author)

---

## 🔍 Overview

This robot demonstrates how to automate the extraction of data from **scanned image-based PDF files** — files that contain **no selectable UI elements or text layers**.

In this project, the robot processes **scanned petrol/gas station receipts** by:

1. 📥 **Downloading** PDF receipts from a connected **Google Drive** folder
2. 🔁 **Iterating** through each PDF file locally
3. 🧠 **Running OCR** (Optical Character Recognition) using **UiPath Document OCR** to convert scanned images to text
4. 🔎 **Extracting** key data fields using **Regex patterns** and **text extraction**
5. 📝 **Writing** a structured report line per receipt to an output `.txt` file
6. 📦 **Moving** processed receipts to an `Output/` archive folder

---

## ⚙️ How It Works

### Stage 1 — Download from Google Drive *(Commented Out by Default)*
The robot connects to a **Google Drive** folder named `ScannedReceipts` and downloads all PDF files to the local `ScrapedReciept/` folder.

> ℹ️ This stage is wrapped in a **Comment Out** activity. Remove the comment to enable live Google Drive downloading.

### Stage 2 — OCR Text Extraction
The robot loops through every `*.pdf` file in the `ScrapedReciept/` folder and uses **UiPath Document OCR** (cloud-based) to extract all text from the scanned image.

### Stage 3 — Data Parsing via Regex
From the raw OCR text, the following fields are extracted using **Regex** and **string operations**:

| Field | Extraction Method | Pattern |
|---|---|---|
| Receipt ID | Regex Match | `(\d{8})` |
| Quantity (Litres) | Extract Text Between Strings | Between `"Quantity"` → `"Ltr"` |
| Sale Amount ($) | Regex Match | `(\d+)\.(\d{2})` |
| Receipt Date | Regex Match | `(\d{2})/(\d{2})/(\d{4})` |

### Stage 4 — Report Generation
Each receipt record is **appended** as a formatted line to a timestamped `.txt` output file. After processing, the PDF is moved to the `Output/` folder.

---

## 📁 Project Structure

```
Robot 4 Scanned Receipts OCR/
│
├── 📄 Main.xaml                          # Main workflow (entry point)
├── 📄 project.json                       # UiPath project configuration
├── 📄 project.uiproj                     # Studio project file
├── 📄 entry-points.json                  # Workflow entry point definitions
│
├── 📁 ScrapedReciept/                    # 📥 Downloaded PDFs from Google Drive
│   └── receipt-petrol-XXXXXXXXXX.pdf
│
├── 📁 Output/                            # 📦 Processed / archived PDF receipts
│   ├── receipt-petrol-1654778561.pdf
│   ├── receipt-petrol-1654778702.pdf
│   └── ... (30 receipts)
│
├── 📁 MyOutput/                          # Additional output directory
│
└── 📄 ScannedReceipts-DD-MM-YYYY.txt     # 📊 Generated report file
```

---

## 🔄 Workflow Diagram

```
┌─────────────────────────────────────────────────────────┐
│                     Main.xaml                           │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  [DISABLED]             │
│  Loop Google Drive      │  ◄── Commented Out
│  Download PDF Receipts  │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Generate Output        │
│  File Name (timestamped)│
└─────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│  For Each PDF File in ScrapedReciept/ Folder        │
│                                                     │
│   ┌─────────────────────────────────────────────┐  │
│   │  1. Log: Current File Being Processed        │  │
│   │  2. Extract Text via UiPath Document OCR     │  │
│   │  3. Match Receipt ID      (\d{8})            │  │
│   │  4. Extract Quantity Litres (Quantity→Ltr)   │  │
│   │  5. Match Sale Amount     (\d+\.\d{2})       │  │
│   │  6. Accumulate Total Sales                   │  │
│   │  7. Match Receipt Date    (\d{2}/\d{2}/\d{4})│  │
│   │  8. Format Date           (dd MMMM yyyy)     │  │
│   │  9. Append Record to Output .txt File        │  │
│   │  10. Move PDF → Output/ Folder               │  │
│   │  11. Increment Counter                       │  │
│   └─────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## 📊 Extracted Data Fields

| # | Field | Variable | Type | Description |
|---|---|---|---|---|
| 1 | Receipt ID | `RecieptID` | `String` | Unique 8-digit receipt identifier |
| 2 | Quantity (Litres) | `QuantityLiters` | `String` | Fuel quantity dispensed in litres |
| 3 | Sale Amount | `SaleAmount` | `String` | Amount charged for this transaction |
| 4 | Total Sales | `TotalSaleAmt` | `Decimal` | Running cumulative total across all receipts |
| 5 | Receipt Date | `FormatedDate` | `DateTime` | Transaction date formatted as `dd MMMM yyyy` |

---

## 📄 Output Format

Each processed receipt generates one line in the output `.txt` report file:

```
# 1 | Receipt ID : 16547785 | Date : 09 June 2022 | Quantity Ltr : 42.50 | Sales Amount : $68.40 | Total Sales : 68.40
# 2 | Receipt ID : 16547787 | Date : 09 June 2022 | Quantity Ltr : 35.10 | Sales Amount : $56.25 | Total Sales : 124.65
# 3 | Receipt ID : 16547788 | Date : 09 June 2022 | Quantity Ltr : 50.00 | Sales Amount : $80.00 | Total Sales : 204.65
...
```

**Output file name format:** `ScannedReceipts-DD-MM-YYYY HHMMSS.txt`

**Example:** `ScannedReceipts-04-09-2026 185145.txt`

---

## 🧮 Variables

| Variable Name | Type | Description |
|---|---|---|
| `ExtractedReceiptText` | `String` | Full raw text extracted by OCR from the PDF |
| `RecieptID` | `String` | Extracted 8-digit receipt ID |
| `QuantityLtr` | `String` | Raw quantity string extracted between "Quantity" and "Ltr" |
| `QuantityLiters` | `String` | Cleaned quantity value in litres |
| `QuantityMatches` | `IEnumerable` | Regex match collection for quantity/amount values |
| `SaleAmount` | `String` | Extracted sale amount as string |
| `DecimalSaleAmt` | `Decimal` | Sale amount parsed as decimal |
| `TotalSaleAmt` | `Decimal` | Running total of all sale amounts |
| `ExtractedDate` | `String` | Raw date string extracted from OCR text |
| `FormatedDate` | `DateTime` | Parsed and formatted transaction date |
| `FileName` | `String` | Timestamped output report file name |
| `Counter` | `Int32` | Receipt record counter (increments per file) |
| `CurrentIndex` | `Int32` | Current loop index |

---

## 📦 Dependencies & Packages

| Package | Version | Purpose |
|---|---|---|
| `UiPath.System.Activities` | `26.2.4` | Core activities (Assign, Write Line, For Each, etc.) |
| `UiPath.UIAutomation.Activities` | `25.10.27` | UI automation support |
| `UiPath.PDF.Activities` | `3.25.0` | PDF reading and OCR integration |
| `UiPath.DocumentUnderstanding.Activities` | `2.17.0` | Document understanding & OCR engine |
| `UiPath.DocumentUnderstanding.OCR.LocalServer` | `1.5.1` | Local OCR server support |
| `UiPath.GSuite.Activities` | `3.5.10` | Google Drive integration (download files, iterate folders) |
| `UiPath.Excel.Activities` | `3.2.1` | Excel support (available for future use) |

---

## ✅ Prerequisites

Before running this robot, ensure you have the following:

- ✅ **UiPath Studio** `26.x` or higher (Windows target framework)
- ✅ **UiPath Robot** / **UiPath Assistant** installed
- ✅ A valid **UiPath Automation Cloud** account (for UiPath Document OCR API key)
- ✅ A **Google Drive connection** configured in UiPath Integration Service
  - Connection ID: `5a39ee20-b83e-4921-b612-7a5bdb891743`
  - Google Drive folder: `My Drive/ScannedReceipts`
- ✅ All NuGet packages installed (see [Dependencies](#-dependencies--packages))
- ✅ The local folders exist:
  - `E:\UiPath\Robot 4 Scanned Receipts OCR\ScrapedReciept\`
  - `E:\UiPath\Robot 4 Scanned Receipts OCR\Output\`

---

## 🛠️ Setup & Configuration

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/Robot-4-Scanned-Receipts-OCR.git
cd Robot-4-Scanned-Receipts-OCR
```

### 2. Open in UiPath Studio
- Open **UiPath Studio**
- Click **Open** → select the cloned project folder
- Studio will automatically restore all NuGet packages

### 3. Configure Google Drive Connection *(Optional)*
To enable live downloading from Google Drive:
1. Go to **UiPath Integration Service** → **Connections**
2. Create or reuse a **Google Drive** connection
3. Update the `ConnectionId` in the `ForEachFileFolderConnections` activity in `Main.xaml`
4. Remove the **Comment Out** wrapper around the Google Drive loop

### 4. Configure the OCR API Key
The robot uses **UiPath Document OCR** (cloud). To use your own API key:
1. Open `Main.xaml`
2. Find the `UiPath Document OCR` activity inside `Read PDF With OCR`
3. Update the `ApiKey` property with your key from [UiPath Automation Cloud](https://cloud.uipath.com)

### 5. Update Local Paths *(if needed)*
If your project is not at `E:\UiPath\`, update these paths in `Main.xaml`:
- `ScrapedReciept` folder path (in `For Each File in Folder`)
- `Output` folder path (in `Move File`)
- `DestinationPath` (in `Download File` activity)
- `FileName` base path (in `Append Line`)

---

## ▶️ Running the Bot

### From UiPath Studio
1. Open the project in **UiPath Studio**
2. Place your PDF receipt files inside:
   ```
   E:\UiPath\Robot 4 Scanned Receipts OCR\ScrapedReciept\
   ```
3. Press **F5** or click **Run** ▶️
4. Check the output report in the project root folder:
   ```
   ScannedReceipts-DD-MM-YYYY HHMMSS.txt
   ```

### From UiPath Assistant / Orchestrator
1. Publish the process to **UiPath Orchestrator**
2. Trigger the job from the **UiPath Assistant** or schedule via **Orchestrator**

---

## 📋 Sample Output

```
# 1 | Receipt ID : 16547785 | Date : 09 June 2022 | Quantity Ltr  : 42.50 | Sales Amount : $68.40  | Total Sales :68.40
# 2 | Receipt ID : 16547787 | Date : 09 June 2022 | Quantity Ltr  : 35.20 | Sales Amount : $56.32  | Total Sales :124.72
# 3 | Receipt ID : 16547788 | Date : 09 June 2022 | Quantity Ltr  : 50.00 | Sales Amount : $80.00  | Total Sales :204.72
...
```

---

## 🧑‍💻 Author

**Rambharat Patel**
📧 [patelrambharat@gmail.com](mailto:patelrambharat@gmail.com)

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

---

## 🙏 Acknowledgements

- [UiPath Documentation](https://docs.uipath.com) — Activities, OCR, and PDF processing guides
- [UiPath Document Understanding](https://docs.uipath.com/document-understanding) — OCR engine
- [UiPath Integration Service](https://docs.uipath.com/integration-service) — Google Drive connector

---

> 💡 *This project is part of a UiPath RPA learning series focused on non-UI data extraction techniques using OCR and regular expressions.*
