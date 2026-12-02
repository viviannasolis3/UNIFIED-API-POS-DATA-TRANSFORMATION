# Unified API POS Data Transformation

Module 6. Source API reproduced from the course handout; SKU types remain unchanged. The unified model and both normalization functions implement SPTBG- identifiers. Database load errors are re-raised to avoid false success. The original scheduler registration is retained; it does not execute automatically without a scheduler loop. Manual triggering is used for this assignment.

## Run on Windows (PowerShell)
From the repository root:
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
cd trillionaire-pos-api
..\.venv\Scripts\python.exe main.py
```
In a second terminal from the repository root:
```powershell
cd trillionaire-pos-etl-pipeline
..\.venv\Scripts\python.exe app.py
```
In a third terminal:
```powershell
curl.exe http://127.0.0.1:5000/items
curl.exe http://127.0.0.1:5000/orders
curl.exe -X POST http://localhost:8080/api/unified/trigger-etl
curl.exe "http://localhost:8080/api/unified/records?source_type=items"
curl.exe "http://localhost:8080/api/unified/records?source_type=orders"
```
Stop the ETL server and delete or rename its staging database before switching from the old schema. Run the trigger once for a clean test. Complete the reflection with actual results before submitting. Do not commit virtual environments or generated databases.
