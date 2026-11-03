VINCE-NT provides a REST API.

API keys can be generated and managed at two distinct levels depending on your access requirements:

* Individual User Level: Ideal for personal automation, scripts, and localized 
* Group Level: Ideal for shared team workflows, centralized administration, and organizational integration. Visit [Suppliers](https://github.com/tharros-defense/vincent-docs/wiki/Suppliers) for group level API documentation.

To obtain an API key, see All Users: [Generate an API Key](All-Users#102-generate-an-api-key).

[API documentation](https://vulnerabilities.cisa.gov/swagger/) is available to authenticated users. Visit [VINCE-NT](https://vulnerabilities.cisa.gov/) to create a VINCE-NT account and view API documentation.

# API Authentication & Vulnerability Reporting

To interact with the platform programmatically—specifically for reporting new vulnerabilities via the API—standard user permissions are insufficient. Submitting vulnerability reports requires a specialized, non-default role and an active API key.

## 1. Role Requirements & Request Process

Standard accounts cannot submit vulnerability reports through the API by default. You must be assigned an explicit reporting role.
Required Role

- Role Name: Vulnerability Reporter (or the organization's equivalent elevated submission role).

- Scope: Can be provisioned for individual user accounts or managed centrally at the Group level for automated pipelines and team tooling.

### How to Request the Role

- Log into your account on the platform.

- Navigate to your Account Settings or Group Administration panel.

- Select Access Requests or Role Management.

- Submit a role elevation request specifying API Vulnerability Submission access. Provide a brief justification outlining your automation or integration use case.

*Once an administrator approves the request, the updated permissions will bind to your user profile or group token scope*

## 2. Generating an API Key

Once your account or group has been granted the required non-default role:

- Navigate to Profile Settings -> API Keys (or your Group Settings -> API Management tab if managing keys at the group level).

- Click Generate New API Key.

- Provide a descriptive label (e.g., ci-cd-vulnerability-reporter) to track usage.

- Copy and securely store your API key. Note: For security reasons, the secret will only be displayed once.

## 3. API Call: Reporting a New Vulnerability

With your generated API key and elevated role, you can authenticate requests to submit vulnerability reports programmatically.