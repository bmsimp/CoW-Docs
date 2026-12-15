---
description: The ConnectWise Manage permissions the COW integration needs, and why.
---

# ConnectWise Permissions

COW signs in to ConnectWise Manage as an API member. Give that member its own security role, leave every other permission set to `None`, and grant only the permissions below.

| Area                                 | Permission    | Why                                                                                                                       |
| ------------------------------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Companies > Company Maintenance      | Inquire: All  | To read your companies, so COW can sync only those of the types and statuses you choose and match each device to its company. |
| Companies > Configurations           | Inquire: All  | To read your configurations during **Test**, **Test Report**, and every sync.                                             |
| Companies > Configurations           | Edit: All     | To write the warranty expiration and purchase dates back when **Enable write back to PSA** is on. Not needed without write-back. |
| System > Table Setup                 | Inquire: All  | To list company types, company statuses, and configuration types on the **Sync Options** tab. Limit it to the tables below. |

Under **Table Setup**, click the customisation link next to the function and add these tables to **Allow Access to these**:

* Company / Company Status
* Company / Company Type
* Company / Configuration
* Company / Configuration Status

## Create the security role

{% stepper %}
{% step %}
### Open the security roles

In ConnectWise Manage, go to **System** > **Security Roles**.
{% endstep %}

{% step %}
### Create a role

Create a new role for COW alone, so its access stays limited to what COW needs. Give it a name you will recognise, for example `CyberDrain Only Warranties`.
{% endstep %}

{% step %}
### Set the permissions

Set the permissions in the table above, and leave every other setting as `None`.
{% endstep %}
{% endstepper %}

## Create the API member

{% stepper %}
{% step %}
### Open the API members

Go to **System** > **Members** > **API Members**.
{% endstep %}

{% step %}
### Create the member

Create a new API member and assign it the role you created above.
{% endstep %}

{% step %}
### Generate the keys

Under **API Keys**, generate a public and private key pair.
{% endstep %}

{% step %}
### Enter the details in COW

Enter your site address, company ID, and both keys on the [README.md](README.md "mention") integration's **Credentials** tab.
{% endstep %}
{% endstepper %}
