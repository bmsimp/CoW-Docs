---
description: The Autotask permissions the COW integration needs, and why.
---

# Autotask Permissions

COW signs in to Autotask as an API user. Give that user its own security level, with no permission on anything except the items below.

| Area                                       | Permission         | Why                                                                                                                          |
| ------------------------------------------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| CRM > Customer & Cancelation               | All                | To read your active companies, list them on the **Sync Options** tab, and match each configuration item to its company.      |
| CRM > Configuration Items & Subscriptions  | View All           | To read your active configuration items during **Test**, **Test Report**, and every sync.                                    |
| CRM > Configuration Items & Subscriptions  | Edit All           | To write the warranty expiration date back when **Enable write back to PSA** is on. Not needed without write-back.           |
| Inventory > Products                       | View All           | Part of the required setup. Grant it as shown.                                                                               |
| Admin > Configuration Items                | Selected           | To list your configuration item categories on the **Sync Options** tab, and to sync only the categories you choose.          |

## Create the security level

{% stepper %}
{% step %}
### Copy the API user level

In Autotask, go to **Admin** > **Account Settings & Users** > **Security Levels**, and make a copy of **API User (system) (API-only)**.
{% endstep %}

{% step %}
### Clear every permission

Click **No Permission** for all items, so nothing is granted by mistake.
{% endstep %}

{% step %}
### Grant the permissions

Grant the permissions in the table above: under the **CRM** header, **Customer & Cancelation** and **Configuration Items & Subscriptions**, under the **Inventory** header, **Products**, then under the **Admin** header, tick **Configuration Items**.
{% endstep %}

{% step %}
### Save the level

Save the security level with a name you will recognise, for example `COW Warranty Permissions`.
{% endstep %}
{% endstepper %}

## Create the API user

{% stepper %}
{% step %}
### Create the user

Go to **Admin** > **Resources/Users** > **API Members**, create a new API user, and select the security level you created above.
{% endstep %}

{% step %}
### Fill in the account

Set up the account according to your own procedures, giving it an email address and internal location, and generate its credentials.
{% endstep %}

{% step %}
### Select the integration vendor

Under API tracking, select the **CyberDrain B.V.** integration vendor.
{% endstep %}

{% step %}
### Enter the details in COW

Save the account, then enter its username and password on the [README.md](README.md "mention") integration's **Credentials** tab.
{% endstep %}
{% endstepper %}
