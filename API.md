# VINCE-NT provides a REST API.

API keys can be generated and managed at two distinct levels depending on your access requirements:

1. Individual User Level: Ideal for personal automation, scripts, and localized 
2. Group Level: Ideal for shared team workflows, centralized administration, and organizational integration. Visit [Suppliers](https://github.com/tharros-defense/vincent-docs/wiki/Suppliers) for group level API documentation.

To obtain an API key, see All Users: [Generate an API Key](All-Users#102-generate-an-api-key).

[API documentation](https://vulnerabilities.cisa.gov/swagger/) is available to authenticated users. Visit [VINCE-NT](https://vulnerabilities.cisa.gov/) to create a VINCE-NT account and view API documentation.

# API Authentication & Vulnerability Reporting

To interact with the platform programmatically—specifically for reporting new vulnerabilities via the API—standard user permissions are insufficient. Submitting vulnerability reports requires a specialized, non-default role and an active API key.

## 1. Role Requirements & Request Process

Standard accounts cannot submit vulnerability reports through the API by default. You must be assigned an explicit reporting role.
Required Role

1. Role Name: Vulnerability Reporter (or the organization's equivalent elevated submission role).

2. Scope: Can be provisioned for individual user accounts or managed centrally at the Group level for automated pipelines and team tooling.

### How to Request the Role

1. Log into your account on the platform.

2. Navigate to your Account Settings or Group Administration panel.

3. Select Access Requests or Role Management.

4. Submit a role elevation request specifying API Vulnerability Submission access. Provide a brief justification outlining your automation or integration use case.

*Once an administrator approves the request, the updated permissions will bind to your user profile or group token scope*

## 2. Generating an API Key

Once your account or group has been granted the required non-default role:

1. Navigate to [Profile] -> Select [MFA/API] tab

2. Select [Generate API Key].

3. Provide a descriptive label (e.g., ci-cd-vulnerability-reporter) to track usage.

4. (Optional) Copy and securely store your API key. Note: For security reasons, the secret will only be displayed once.

## 3. API Call: Reporting a New Vulnerability

With your generated API key and elevated role, you can authenticate requests to submit vulnerability reports programmatically.