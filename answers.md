# API Ethics Assignment

## Task 1 — Classify and Handle PII Fields-

* full_name -> Direct PII -> Drop or Pseudonymize  
  Reason: Directly identifies a person.

* email -> Direct PII ->Drop  
  Reason: Highly sensitive and unique.

* date_of_birth -> Indirect PII -> Mask  
  Reason: Can identify person when combined with other data.

* zip_code -> Indirect PII -> Mask  
  Reason: Exact location reveals identity.

* job_title -> Indirect PII -> Keep or Generalize  
  Reason: Low risk.

* diagnosis_notes -> Sensitive Data -> Pseudonymize  
  Reason: Contains private health information.



## Task 2 — Audit the API Script for Ethical Compliance-

## Violation 1: Hardcoded Exposure of API Key

# Problem:
The API key is exposed directly in the code. This is insecure and may violate API provider policies.

# Fix: Use environment variables instead of hardcoding.

```python 
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")  # Secure way

headers = {"Authorization": f"Bearer {API_KEY}"}

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page}, headers=headers)
    data = response.json()
    records.extend(data["results"])
``` 
## Violation 2: Excessive Data Collection & Permanent Storage

# Problem:
The script pulls 100 pages blindly (may violate rate limits or Terms of Service).
Stores raw sensitive data permanently without anonymization.

# Fix:
Respect API limits (add delay, check pagination rules).
Filter and anonymize data before storage.

``` python
import time

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page}, headers=headers)
    
    if response.status_code != 200:
        break
    
    data = response.json()
    
    # Only keep necessary fields (minimization)
    for record in data["results"]:
        cleaned_record = {
            "age": calculate_age(record["date_of_birth"]),
            "zip_prefix": record["zip_code"][:3],
            "job_title": record["job_title"],
            "diagnosis_notes": anonymize_text(record["diagnosis_notes"])
        }
        records.append(cleaned_record)
    
    time.sleep(1)  # Respect rate limits

save_to_database(records)
``` 

### Summary
* Direct PII should be removed or anonymized.
* Indirect PII should be generalized or masked.
* Sensitive health data must be handled with strict privacy controls.
* API usage must follow security best practices and respect Terms of Service.