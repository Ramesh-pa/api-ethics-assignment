import requests
import time

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "secure_key_here"

records = []

for page in range(1, 21):  # Limit pages (data minimization)
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break

    data = response.json()
    
    # Collect only necessary fields
    for record in data["results"]:
        cleaned_record = {
            "zip_code": record.get("zip_code"),
            "job_title": record.get("job_title"),
            "diagnosis_notes": record.get("diagnosis_notes")
        }
        records.append(cleaned_record)
    
    time.sleep(1)  # Respect rate limits

# Save only cleaned data
save_to_database(records)
