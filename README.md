# LipaHub Python SDK

The official Python library for LipaHub. Easily accept payments via M-Pesa, Tigo Pesa, Airtel Money, and Halotel.

## Installation

Install the library directly from GitHub:

```bash
git clone https://github.com/BONIFACE6325/python-library-MNO-Pay-intergration.git
cd python-library-MNO-Pay-intergration
pip install -r requirements.txt
```

## Usage

### 1. Initialization

You can start testing immediately without credentials by using the `sandbox` environment.

```python
from lipahub import TzPay

# Initialize SDK (Sandbox testing mode)
tzpay = TzPay(environment='sandbox')
```

### 2. Make a Payment Request (USSD Push)

```python
# Initiate USSD Push
try:
    response = tzpay.request_payment(
        phone='255714542241',
        amount=1000,
        reference='ORDER-12345'
    )
    print("Success! Transaction ID:", response['transactionId'])
except Exception as e:
    print("Payment failed:", str(e))
```

### 3. Check Payment Status

```python
status = tzpay.query_status('ORDER-12345')
print("Current Status:", status['status'])
```

## Production Configuration

When you are ready to go live, provide your production gateway credentials:

```python
tzpay = TzPay(
    environment='production',
    gateway={
        'clickpesa': {
            'api_key': 'YOUR_API_KEY',
            'api_secret': 'YOUR_API_SECRET'
        }
    }
)
```
