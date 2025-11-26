
### Small python file to use in locust to test the app
```python
import random
import uuid
from datetime import datetime, timedelta, timezone
from locust import HttpUser, task, between

OFFSET_MINUTES = 50  # +/- offset in minutes


class CreateRecordTask(HttpUser):
    wait_time = between(1, 3)  # adjust as needed

    @task
    def create_record(self):
        record_id = str(uuid.uuid4())

        random_offset = random.randint(-OFFSET_MINUTES, OFFSET_MINUTES)

        now = datetime.now(timezone.utc)
        adjusted_time = now + timedelta(minutes=random_offset)
        time_str = adjusted_time.strftime("%Y-%m-%dT%H:%M:%SZ")

        source_id = f"S{random.randint(100, 999)}"
        destination_id = f"D{random.randint(100, 999)}"

        type_value = "positive" if random.random() < 0.9 else "negative"
        unit = f"U{random.randint(10, 99)}"

        reference = f"REF{random.randint(1000, 9999)}"

        payload = {
            "recordId": record_id,
            "time": time_str,
            "sourceId": source_id,
            "destinationId": destination_id,
            "type": type_value,
            "value": 111,
            "unit": unit,
            "reference": reference,
        }

        self.client.post("/api/v1/record", json=payload)

```