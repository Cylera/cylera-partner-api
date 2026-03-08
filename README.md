# Cylera Partner API

The Cylera Partner API is designed to facilitate integration between Cylera and third-party products, platforms, and applications.

## API Specifications

The full specifications of the Partner API can be found by visiting the API Specifications Page:

| Environment | Link to API Specifications Page |
|-------------|----------------------------|
| [Demo](https://app.demo.cylera.com) | [https://partner.demo.cylera.com/apidocs](https://partner.demo.cylera.com/apidocs/)  |
| [US](https://app.us1.cylera.com)   | [https://partner.us1.cylera.com/apidocs/](https://partner.us1.cylera.com/apidocs/) |
| [UK](https://app.uk1.cylera.com)   | [https://partner.uk1.cylera.com/apidocs/](https://partner.uk1.cylera.com/apidocs/) |

## Trying it out

The API Specifications Pages are interactive enabling you to try out the Cylera Partner API without having to write any code.

### Prerequisites

1. Obtain an account in the Demo environment by reaching out to your Cylera contact
2. Use the same credentials you use to access the Cylera Portal

### Authentication

Authentication is the most common friction point when getting started, so these steps are spelled out in detail.

1. Open the [Demo API Specifications Page](https://partner.demo.cylera.com/apidocs/)
2. Scroll to the **auth** section and expand it
3. Click on **POST /auth/login_user** to expand it

   ![Login form](assets/login_form.png)

4. Click **Try it out**
5. Fill in your `email` and `password` in the request body
6. Click **Execute**
7. In the response below, if authentication succeeded you will see a `200` status code and a JSON body containing a `token` field — a long string of seemingly random characters:

   ![Server response](assets/server_response.png)

8. Copy the token value — **the string only, without the surrounding quotes**
9. Scroll back to the top of the page and click the **Authorize** button (padlock icon)
10. In the Authorize dialog, paste the token into the **Value** field, prefixed with `Token ` (note the space):

    ![Authorize popup](assets/authorize_popup.png)

11. Click **Authorize**, then **Close**

You are now authenticated and can explore any of the API endpoints using **Try it out** throughout the page.

## Next Steps

Once you're familiar with the API through the interactive specs, the following tools make it easy to go further.

### Using the API directly

The Cylera Partner API is a standard REST API that returns JSON. Any language or environment with an HTTP client can integrate with it — the Python client and CLI described below are conveniences, not requirements.

Below is an example script using [cURL](https://curl.se) to obtain an authorization token.

```bash
#!/usr/bin/env bash

EMAIL="${CYLERA_USERNAME:-your@email.com}"
PASSWORD="${CYLERA_PASSWORD:-yourpassword}"

curl -s -X POST "https://partner.demo.cylera.com/auth/login_user" \
  -H "Content-Type: application/json" \
  -d "{\"email\": \"$EMAIL\", \"password\": \"$PASSWORD\"}"
```

Once you have a token, include it in the `Authorization` header of every subsequent request:

```bash
#!/usr/bin/env bash

TOKEN="eyJ0eXA...ldkjflsfd"
curl -X 'GET' \
  'https://partner.demo.cylera.com/organization/' \
  -H 'accept: application/json' \
  -H "Authorization: Token $TOKEN"
```

The API Specifications Pages expose a machine-readable schema. There are tools available that can be used to generate client code for your choice of programming language. 

### Cylera Client

[cylera-client](https://github.com/Cylera/cylera-client) is a Python library that wraps the Partner API. It handles authentication, token caching, and refresh automatically, so you can focus on working with the data.

**Install:**
```bash
pip install cylera-client
# or
uv add cylera-client
```

**Example:**
```python
from cylera_client import CyleraClient, Inventory

client = CyleraClient(
    username="user@example.com",
    password="password",
    base_url="https://partner.demo.cylera.com/"
)

inventory = Inventory(client)
device = inventory.get_device("7f:14:22:72:00:e5")
```

The client covers the full API surface: device inventory and attributes, utilization and procedure history, subnet and network data, vulnerabilities, threats, and risk mitigations.

### Cylera CLI

[cylera-cli](https://github.com/Cylera/cylera-cli) is a command-line tool built on top of the client. It's useful for ad-hoc queries, scripting, and exploring the API without writing any code. As a CLI, it can be integrated with coding agents such as [Claude Code](https://code.claude.com).

**Install:**
```bash
uv tool install cylera-cli
```

Or run without installing:
```bash
uvx cylera --help
```

**Configure:**
```bash
cylera init
```

Or via environment variables:
```bash
export CYLERA_BASE_URL="https://partner.demo.cylera.com/"
export CYLERA_USERNAME="your-email@example.com"
export CYLERA_PASSWORD="your-password"
```

**Example commands:**
```bash
# Device inventory
cylera devices --page-size 10
cylera device 7f:14:22:72:00:e5
cylera deviceattributes 7f:14:22:72:00:e5

# Risk data
cylera vulnerabilities --severity CRITICAL
cylera threats --severity HIGH
cylera riskmitigations "Ripple20 (ICSA-20-168-01)"

# Network and utilization
cylera subnets --vlan 477
cylera procedures --completed-after 2025/01/01
```

All commands return JSON, making them easy to pipe into [jq](https://jqlang.org) or other tools.
