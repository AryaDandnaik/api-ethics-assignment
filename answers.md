# api-ethics-assignment
# API Ethics Assignment

## Task 1 — Classify and Handle PII Fields

### Field Classification and Handling

| Field               | Type                    | Action                      | Justification                                                                                                            |
| ------------------- | ----------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **full_name**       | Direct PII              | Drop or Pseudonymize        | Directly identifies an individual. It is safest to remove it entirely or replace it with a random unique ID.             |
| **email**           | Direct PII              | Drop or Mask                | Highly sensitive and unique identifier. Not required for research purposes, so it should be removed or partially masked. |
| **date_of_birth**   | Indirect PII            | Mask                        | Can be used to identify individuals when combined with other data. Convert to age or age range (e.g., 30–35).            |
| **zip_code**        | Indirect PII            | Mask                        | Can enable re-identification. Reduce precision (e.g., keep only first 3 digits).                                         |
| **job_title**       | Indirect PII            | Keep (Generalize if needed) | Generally safe, but rare job titles may identify individuals. Can be generalized (e.g., “Engineer”).                     |
| **diagnosis_notes** | Sensitive Personal Data | Pseudonymize / Clean        | May contain personal identifiers in free text. Requires sanitization to remove names and sensitive details.              |

### Summary

* Direct PII should be removed or replaced.
* Indirect PII should be generalized or masked.
* Free-text fields must be carefully sanitized to prevent accidental disclosure.

---

## Task 2 — Audit the API Script for Ethical Compliance

### Original Issues Identified

#### 1. Hardcoded API Key

**Problem:**
The API key is directly written in the script. This is a security risk and violates best practices, especially if the repository is public.

**Solution:**
Use environment variables to store sensitive credentials.

```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
```

---

#### 2. Excessive Data Collection and Permanent Storage

**Problem:**

* Fetching 100 pages without checking limits may violate API rate limits or Terms of Service.
* Storing raw personal data permanently violates data minimization and privacy principles.

---

### Corrected Approach

#### a) Respect API Rate Limits

```python
import time

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    time.sleep(1)
```

---

#### b) Store Only Cleaned and Necessary Data

```python
def calculate_age(dob):
    # Example placeholder function
    return 2026 - int(dob[:4])

def sanitize_text(text):
    # Example placeholder function
    return text.replace("Name:", "").strip()

def clean_record(record):
    return {
        "age": calculate_age(record["date_of_birth"]),
        "zip_code": record["zip_code"][:3],
        "job_title": record["job_title"],
        "diagnosis_notes": sanitize_text(record["diagnosis_notes"])
    }

cleaned_records = [clean_record(r) for r in records]

save_to_database(cleaned_records)
```

---

## Ethical Principles Applied

* **Data Minimization**: Only necessary data is retained.
* **Security Best Practices**: Sensitive information like API keys is protected.
* **Privacy by Design**: Data is cleaned before storage.
* **Compliance**: API usage respects rate limits and expected usage policies.

---
