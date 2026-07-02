# LipaHub Python SDK

The official Python library for LipaHub. Easily accept payments via M-Pesa, Tigo Pesa, Airtel Money, and Halotel.

## Installation

Install the library directly from GitHub:

```bash
git clone https://github.com/BONIFACE6325/python-library-MNO-Pay-intergration.git
cd python-library-MNO-Pay-intergration
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the root of your project:

```env
# LipaHub Configuration
LIPAHUB_ENV=production
LIPAHUB_API_KEY=your_live_api_key_here
LIPAHUB_API_SECRET=your_live_api_secret_here
```

Ensure your `.env` file is excluded in your `.gitignore`.

## Usage

### 1. Initialization

Make sure to install `python-dotenv` if you want to load variables from a `.env` file easily.

```python
import os
from dotenv import load_dotenv
from lipahub import TzPay

# Load environment variables from .env file
load_dotenv()

# Initialize SDK in Production mode
tzpay = TzPay(
    environment=os.getenv('LIPAHUB_ENV', 'sandbox'),
    api_key=os.getenv('LIPAHUB_API_KEY'),
    api_secret=os.getenv('LIPAHUB_API_SECRET')
)
```

### 2. Make a Payment Request (USSD Push)

```python
# Initiate USSD Push to the customer's phone
try:
    response = tzpay.request_payment(
        phone='255714542241', # Customer phone number
        amount=1000,          # Amount in TZS
        reference='ORDER-12345' # Your unique reference ID
    )
    print("Success! Transaction ID:", response['transactionId'])
except Exception as e:
    print("Payment failed:", str(e))
```

### 3. Check Payment Status

```python
# Returns status dictionary (e.g. {'status': 'SUCCESS'})
status = tzpay.query_status('ORDER-12345')
print("Current Status:", status['status'])
```
