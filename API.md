# VINCE-NT provides a REST API.

API keys can be generated and managed at two distinct levels depending on your access requirements:

1. Individual User Level: Ideal for personal automation, scripts, and localized 
2. Group Level: Ideal for shared team workflows, centralized administration, and organizational integration. Visit [Suppliers](https://github.com/tharros-defense/vincent-docs/wiki/Suppliers) for group level API documentation.

To obtain an API key, see All Users: [Generate an API Key](All-Users#102-generate-an-api-key).

[API documentation](https://vulnerabilities.cisa.gov/swagger/) is available to authenticated users. Visit [VINCE-NT](https://vulnerabilities.cisa.gov/) to create a VINCE-NT account and view API documentation.

## API Submission Permissions

1. **Default users cannot submit reports via the API.**
   - A regular/default user (reporter) can submit reports through the standard interface but **cannot submit CSAF reports via the API by default**.

2. **The `api_reporter` role is required for API submissions.**
   - Users must be assigned the **`api_reporter`** role to submit CSAF reports via the API.

3. **The `api_reporter` role can be assigned to API keys.**
   - The **`api_reporter`** role may be granted to:
     - User API keys
     - Group API keys

4. **Administrative privileges are required to grant API submission permissions.**
   - Only users with the **`user_admin`** role or **superuser** privileges can assign the **`api_reporter`** role.
   - To request a new role, please see [How to Request a new Role](https://github.com/tharros-defense/vincent-docs/wiki/API/_edit#how-to-request-the-role)

5. **The `api_reporter` role authorizes API-based vulnerability submissions.**
   - Once assigned, the user or API key is authorized to submit vulnerabilities and CSAF reports through the API.


## How to Request a Role

1. Once logged in, select [Inbox].

2. Select [Send a Message].

3. Send a message to the coordination team requesting a new role. Please provide a justification and use case for the new role.

*Once an administrator approves the request, the updated permissions will bind to your user profile or group token scope*

## 2. Generating an API Key

For suppliers, please view section 5.5 located in [Suppliers](https://github.com/tharros-defense/vincent-docs/wiki/Suppliers#55-api) for instructions.

For all other users, please view section 10.2 located in [All Users](https://github.com/tharros-defense/vincent-docs/wiki/All-Users#102-generate-an-api-key) for instructions.


## 3. API Call: Reporting a New Vulnerability

With your generated API key and elevated role, you can authenticate requests to submit vulnerability reports programmatically.