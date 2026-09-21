> # 🗄️ ARCHIVED GUIDE (integration 1.1.8)
>
> This guide targets the **1.1.8** architecture (Home Assistant 2025.12 era). The
> contract it describes is still broadly valid, but the current line adds `wertetyp`,
> the `name` override, the error taxonomy and a stricter session model.
>
> 👉 **Current guide: [Adding a New Provider](Adding-a-New-Provider)**
>
> Back to the [Documentation home](Home) · [Archived design documentation](Archive-1.1.8-Design-Documentation).

---

## 1. The Architecture of an Extension

To add a provider, you need to create a Python class that inherits from the abstract base class `SmartmeterClient`. Your job is essentially **Translation**:

* **Input:** Credentials (User/Pass).
* **Process:** Authenticate against the provider's API.
* **Output:** Return Python Dictionaries that strictly follow the integration's internal data structure.

### The Files you need to touch

1. `custom_components/asm/const.py` (Register the name)
2. `custom_components/asm/api/client_YOURPROVIDER.py` (The logic)
3. `custom_components/asm/api/client.py` (The factory/registration)

---

## 2. Step-by-Step Implementation

### Step 1: Register the Provider ID

Open `custom_components/asm/const.py` and add a constant for your new provider. This key is used in the UI dropdown.

```python
# custom_components/asm/const.py

PROVIDER_WIENER_NETZE = "wiener_netze"
PROVIDER_NETZ_NOE = "netz_noe"
PROVIDER_NEW_EXAMPLE = "new_example_provider"  # <--- Add this

PROVIDERS = {
    PROVIDER_WIENER_NETZE: "Wiener Netze",
    PROVIDER_NETZ_NOE: "Netz Niederösterreich (EVN)",
    PROVIDER_NEW_EXAMPLE: "New Example Provider", # <--- Add Label
}

```

### Step 2: Create the Client Class

Create a new file `custom_components/asm/api/client_new_example.py`.
It **must** inherit from `SmartmeterClient` and implement all abstract methods.

#### Basic Skeleton

```python
from .base import SmartmeterClient
from typing import List, Dict, Any

class NewExampleClient(SmartmeterClient):
    """Client for New Example Provider."""

    def __init__(self, username, password):
        super().__init__(username, password)
        self.token = None

    def login(self):
        # TODO: Implement API login logic
        pass

    def is_logged_in(self) -> bool:
        return self.token is not None

    def is_login_expired(self) -> bool:
        # Check token expiration
        return False 
        
    def zaehlpunkte(self) -> List[Dict[str, Any]]:
        # TODO: Return list of meters
        return []

    def historical_data(self, zaehlpunktnummer, date_from=None, date_until=None):
        # TODO: Return OBIS readings
        return []

    def consumptions(self):
        # TODO: Return daily stats
        return []

```

### Step 3: Implement Authentication (`login`)

Most providers use OAuth2 or simple Cookie-based auth.

* Use `requests.Session()` to persist cookies.
* Store the `access_token` in `self.token`.
* Raise `SmartmeterLoginError` if auth fails.

### Step 4: Implement Data Normalization (Crucial!)

The most important part is mapping the provider's API response to the format the **Coordinator** expects. If you don't match this structure, the sensors will not appear.

#### A. Method `zaehlpunkte()`

Must return a **List of Contracts**. Each Contract must contain a `zaehlpunkte` list.

**Expected Output Structure:**

```python
[
  {
    "geschaeftspartner": "123456",  # Customer ID
    "zaehlpunkte": [
      {
        "zaehlpunktnummer": "AT00100...",     # REQUIRED: Unique ID
        "zaehlpunktName": "My Apartment",     # Used for Sensor Naming
        "zaehlpunktAnlagentyp": "Consumption",# Used for Diag
        "geraetNumber": "12345",              # Serial Number
        "isSmartMeterMarketReady": True,      # Boolean
        "isActive": True,                     # Boolean
        "verbrauchsstelle": {                 # Address Dict
            "strasse": "Main St",
            "hausnummer": "1",
            "plz": "1010",
            "ort": "Vienna"
        }
      }
    ]
  }
]

```

#### B. Method `historical_data()`

Must return a **List of OBIS Objects**.

**Expected Output Structure:**

```python
[
  {
    "obisCode": "1-1:1.8.0",   # REQUIRED: The OBIS Code
    "einheit": "Wh",           # Unit (Wh or kWh)
    "messwerte": [             # Time Series
      {
        "messwert": 123456,            # The Value
        "zeitpunkt": "2023-01-01T..."  # ISO Timestamp
      }
    ]
  },
  {
    "obisCode": "1-1:2.8.0",   # Feed-In
    # ...
  }
]

```

*Note: The Coordinator supports various timestamp keys (`zeitpunkt`, `readAt`, `date`) and value keys (`messwert`, `value`, `amount`) for flexibility.*

#### C. Method `consumptions()`

Must return a **List** (or Dict) of Daily Statistics.

**Expected Output Structure:**

```python
[
  {
    "zaehlpunktnummer": "AT001...",
    "consumptionYesterday": {
        "value": 1500,     # in Wh
        "date": "2023-10-10"
    },
    "consumptionDayBeforeYesterday": {
        "value": 1400,
        "date": "2023-10-09"
    }
  }
]

```

### Step 5: Register in Factory

Finally, verify your new client is accessible. Open `custom_components/asm/api/client.py`.

1. Import your new class:
```python
from .client_new_example import NewExampleClient

```


2. Update the `get_client` function:
```python
def get_client(provider, username, password):
    if provider == const.PROVIDER_WIENER_NETZE:
        return WienerNetzeClient(username, password)
    elif provider == const.PROVIDER_NETZ_NOE:
        return NetzNoeClient(username, password)
    elif provider == const.PROVIDER_NEW_EXAMPLE:  # <--- Add this
        return NewExampleClient(username, password)

    raise ValueError(f"Unknown provider: {provider}")

```



---

## 3. Testing Your Extension

1. **Restart Home Assistant** to reload the code.
2. Go to **Devices & Services** > **Add Integration**.
3. Select **Austria Smartmeter**.
4. Your new provider should appear in the dropdown.
5. **Debug Logs:** If it fails, enable debug logging in `configuration.yaml` to see raw API responses vs. your parsed output.

```yaml
logger:
  default: info
  logs:
    custom_components.asm: debug

```

## 4. Common Pitfalls

* **Date Formats:** APIs return dates in various formats. Ensure you parse them or pass them as valid ISO strings.
* **Units:** If the API returns kWh, ensure you either convert to Wh or pass "kWh" in the `einheit` field so the sensor logic handles it correctly.
* **Session Timeout:** Ensure `is_login_expired()` is implemented correctly. If the token expires, the Coordinator calls `login()` again. If you don't detect expiration, the API calls will fail 6 hours later.