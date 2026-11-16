Coordinator: A coordinator serves as a relay and information broker between stakeholders throughout the vulnerability management and disclosure process.

Coordinators are CISA staff and partners who triage, analyze, and manage vulnerability reports and cases. Coordinators draft and publish advisories (such as [ICSAs](https://www.cisa.gov/news-events/ics-advisories)) and operate a [CSAF trusted provider](https://github.com/cisagov/CSAF). Coordinators also operate multiple [CVE CNAs](https://www.cve.org/programorganization/cnas) to assign CVE IDs and publish CVE Records.

## 1. Register a new account 

See All Users: [Register a new account](All-Users#3-register-a-new-account).

## 2. Create a Coordinator Group 

If your organization does not already have a Supplier Group in VINCE-NT:

   1. Navigate to [Inbox].

   2. [Send a message to the Coordination Team](Case-Management#32-send-a-non-case-message-to-the-coordination-team) and request the creation of a Supplier Group.

   3. The Coordination Team will create a Supplier Group and designate the first Group Administrator. Typically the first verified User to join a Supplier Group becomes a Group Administrator.

## 3. Join a Coordinator Group

If your organization already has a Supplier Group in VINCE-NT:

   1. Ask an existing Supplier Group Administrator to [add your email address to the Supplier Group](#41-my-contacts). This can happen before or after registering a new account.

   2. If your email address has already been added to a Supplier Group, you will be added to that Supplier Group as soon as you register your account and log in.

When you first log in, [Dashboard] is selected. You may see Groups you can [Request to join], likely including your organization's Supplier Group. If you do not see such a Group, contact the [Coordination Team](Case-Management#32-send-a-non-case-message-to-the-coordination-team).

After an existing user is added to a Supplier Group, the User will be able to see Group information under [My Group] in the left sidebar. 

## 4. Become a Coordinator Group Administrator 

By default, the first User associated with a new Supplier Group is given administrative privileges for the Group.

To become a Group Administrator, contact a current Group Administrator or the [Coordination Team](Case-Management#32-send-a-non-case-message-to-the-coordination-team).

## 5. Manage Coordinator Group 

Supplier Group Administrators can manage Group membership and Group settings. 

### 5.1 My Contacts

1. Select [My Group] in the left sidebar. 

2. If you are a member of multiple groups, select the group to manage from the [CHOOSE YOUR GROUP] drop-down. The [My Contacts] tab is shown by default. 

3. Optionally, sort Users by clicking on column headers. 

4. To grant administrative permissions, select the crown icon in the [PERMS] column. 

5. To revoke administrative permissions, select the crown icon in the [ADMIN] column. 

6. To add, edit, or remove Group members select [Manage] in the upper right corner. 

   1. [Add Contact]

      1. Select [Manage], [Add Contact].

      2. Enter an email address and optionally a Name and Phone Number. 

      3. Select [Submit]. 

      4. An invitation message will be sent to the specified email address. 

   2. [Edit Contact] 

      1. Select a Contact. 

      2. Select [Manage], [Edit Contact]. 

      3. Make changes. 

      4. Select [Submit].

   3. [Remove Contact]

      1. Select a contact. 

      2. Select [Manage], [Remove Contact]. 

      3. To confirm removal select [Delete] in the confirmation dialog. 

### 5.2 Contact Information 

1. Select the [Contact Information] tab. 

2. Modify [Organization Contact Information]. 

3. Note that [SUPPORT EMAIL ADDRESS] entries are used for Group notifications and cannot be used for user accounts. 

### 5.3 Permissions 

1. Select the [Permissions] tab. 

2. By default [Group Case Permissions] are set to [All verified users have read/write access to all cases].  

3. To manage permissions on a per-case basis, select [Select individual access permissions per user]. 

   1. Supplier Group Administrators have full permissions to all Cases. 

   2. Select [View Cases] for a User. 

   3. For each Case, select [READ], [READ/WRITE], or [NO ACCESS]. 

### 5.4 Unverified Users 

1. Select the [Unverified Users] tab. 

2. [Verify] or [Remove] users that are requesting access to your Group. 

### 5.5 API 

1. Select the [API] tab. 

2. Select [Add API Key] to add Group API Keys. 

   1. Copy the API key. You can select the API key to copy it. 

   2. You will not be able to access the API key after generating it. Save the key somewhere safe. 

3. In the [ACTION] column select the appropriate icons to [Remove API Key] or [Refresh API Key]. 

### 5.6 Be notified of new Cases 

An email message will be sent to the address associated with your account. You will also be notified via the bell icon in the top right corner of most screens. 

## 6. Navigate to a Case 

See Case Management: [Navigate to a Case](Case-Management#1-navigate-to-a-case). 

Suppliers can also navigate to a Case from [Components]. 

1. Select [Components] in left sidebar. 

2. Select a Component. 

3. On the Component Detail screen, select the [Cases] tab.

## 7. Access case attachments

Case attachments are in the [Case Artifacts] section of a case, on the right side of a case screen. 

## 8. Add (upload) file attachment to Case 

See Case Management: [Add (upload) file attachment to Case](Case-Management#4-add-upload-file-attachment-to-case).

## 9. Remove file attachment from Case

See Case Management: [Remove file attachment from Case](Case-Management#5-remove-file-attachment-from-case).

## 10. Communicate in a Case

See Case Management: [Communicate in a Case](Case-Management#2-communicate-in-a-case).

## 11. Communicate outside of a Case 

See Case Management: [Communicate outside of a Case](Case-Management#3-communicate-outside-of-a-case).

## 12. Manage Components 

Components are arbitrary units of software such as products, projects, packages, operating systems, libraries, repositories, commits, dates, and probably more. A Supplier Group Administrator you can manage Components. Components are used to specify the status of software versions and ranges. A Component is called a Product in CSAF and CVE terms.

### 12.1 Manage Components 

1. Navigate to [Components] the left side bar. 

2. On the [Components List] screen, select [Manage Components].

### 11.2 Add Component 

1. Select [Add Component]. 

2. In the [Add Component Status] popup, enter component information.

3. Click the blue [Submit] button on the bottom right of the window to save the new Component and its Status.

### 11.3 Remove Component  

1. On the [Components List] screen, select a component check box you would like to remove. 

2. In the [Manage Components] drop down, select [Remove Component]. 

3. A [Confirm this action] pop-up will appear, asking if you are sure you would like to remove the following components. 

4. Select [Delete] once you confirm the proposed deletion. 

### 11.4 Upload SBOM (SPDX)  

1. In the [Manage Components] drop down, select [Upload SBOM (SPDX)]. 

2. A [Upload SBOM file (SPDX format) to load components] pop-up will appear, allowing you to browse and select a SBOM file. 

3. Click [Submit], and the SBOM components will be imported.

## 12. Become aware of a draft Advisory 

You can access a draft Advisory after a Coordinator has shared it. 

Option 1: 

1. Select [Dashboard] in the left sidebar. 

2. Review [Recent Activity] in the upper right. 

Option 2: 

1. Navigate to a Case. 

2. In [Case Details], [ADVISORY], select [DRAFT] or the download icon. 

### 12.1 Review advisory (CSAF) content 

1. Navigate to a Case.

2. In [Case Details], [ADVISORY], select [DRAFT] or the download icon. 

3. To ask questions or provide feedback, [Communicate in a Case Thread](Case-Management#2-communicate-in-a-case). 

### 12.2 Review CVE Record content 

You can access draft CVE Record content after a Coordinator has shared it. 

1. Navigate to a Case.

2. Select the [Vulnerabilities] tab.

3. Select a Vulnerability and twist open the content.

## 13. Provide Status information 

Note that a Coordinator must approve new or changed Status information before it will appear in an Advisory (including CVE Records and CSAF). 

### 13.1 Add Status

NOTE: At least one vulnerability must exist in order to add status to a Case.

NOTE: All supplier-provided status information must be approved by a Coordinator. Once a status update is approved, you will see a green message stating that [Status has been approved by a coordinator].

1. Navigate to the Case.

2. Select the [Status Required] tab.

3. Select [Add Status].

4. Enter a Component name; be precise.

5. Check the box next to one or more vulnerabilities in the case. All selected vulnerabilities will have the following status information associated with them.

   1. If a status already exists for the selected vulnerability, you will be alerted and prompted to Overwrite the existing status or Cancel your input. To update a status, select [Overwrite].

6. Select a Default Status.

7. Select a Status type; either 'Not Affected,' 'Affected,' 'Fixed,' 'Under Investigation,' or 'Unknown.'

8. Enter a Version or Version Range.

   1. Version Range should begin with the earliest known affected version of the Component.

   2. Select [<] or [<=].

   3. End Version Range should either be the last known affected version or the first known fixed version of the Component. If the End Version Range is NOT affected, use the exclusive [<]. If the End Version Range IS affected, use the inclusive [<=].

9. Select the [Remediation Category] drop-down. Select a Remediation Category.

10. Enter a relevant URL (release notes, security advisory, commit containing fix, etc.) with remediation details.

11. Enter some information in the [Remediation Details] field. Usually "Fixed in version X" is acceptable.

12. Enter a [Date of Remediation].

13. Enter an [Optional Statement/Comment] if desired.

14. Select [Share] or [Don't Share].

15. Select [Submit].

### 13.2 Edit existing Status 

1. Navigate to the Case.

2. Select [Status] tab.

3. Twist open existing status row you wish to edit.

   1. Select the [Edit Status] pencil icon.

4. Make desired changes to the Status information.

5. Select [Submit].

### 13.3 Provide a Vendor Statement 

In SEI VINCE, Suppliers (Vendors) can provide a Vendor Statement. In VINCE-NT, Suppliers can manage their Components and provide Status information, including Remediation Category, URL, and Remediation Details.