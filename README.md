# Lab: Securing Azure Resources with Custom Policies and Initiatives

## Objective

This lab demonstrates how to secure Azure environments by implementing custom policies, assigning initiatives, and testing policy enforcement using Azure Policy.

## 📽️ Video Demo

YouTube link: [Watch the Demo](https://youtu.be/VKrGUXf44-0)

* Overview of scenario
* Policy creation walkthrough
* Initiative assignment
* Test case demonstration
* Lessons learned and conclusion

## Lab Environment

* **Subscription**: Azure for Students
* **Resource Group**: `functiontripevent`
* **Region**: Canada Central

## Steps Performed

### 1. Create a Custom Policy: Restrict Resource Locations to Canada Only

* Defined a custom policy that denies resources created outside of the allowed locations.
* Parameters used: `allowedLocations: ["canadacentral"]`
* Effect: `deny`

### 2. Create a Custom Policy: Require `ProjectName` Tag

* Created a policy that denies the creation of resources that do not include the `ProjectName` tag.
* JSON logic used:

```json
{
  "mode": "All",
  "policyRule": {
    "if": {
      "field": "[concat('tags', 'ProjectName')]",
      "exists": "false"
    },
    "then": {
      "effect": "deny"
    }
  },
  "parameters": {}
}
```

### 3. Create a Custom Policy: Deny Public IP Address Creation

* Created a policy that blocks users from creating any Public IP Address resources.
* Effect: `deny`

### 4. Create an Initiative: MapleTech Secure Foundation

* Added the 3 custom policies created above to a single initiative definition.
* Initiative display name: `MapleTech Secure Foundation`
* Assigned to the resource group `functiontripevent`

### 5. Assign Initiative to Scope

* Assigned the `MapleTech Secure Foundation` initiative to the `functiontripevent` resource group.
* Verified assignment and policy enforcement.

### 6. Test Policy Compliance

* Attempted to create a Public IP Address using Azure Portal and CLI.
* Attempt failed due to policy restriction, confirming `Deny-Public-IP` policy is active.
* Verified that resources created without `ProjectName` tag were blocked.

## Errors Encountered

* **Initiative Assignment Failed**: Error indicated `Require-ProjectName-Tag` blocked creation.

  * **Fix**: Ensured all resources created in testing included required tags.

## Screenshots

Include the following in your submission:

* Screenshot of each custom policy definition
* Screenshot of initiative definition showing all 3 policies
* Screenshot of failed deployment (e.g., Public IP address creation failure)
* Screenshot of Compliance view showing non-compliant resources

## Optional Enhancements

* Configure policy effects to `AuditIfNotExists` for more flexible testing.
* Create alert rules based on policy non-compliance for real-time monitoring.


---

**End of Lab**

Submitted by: Ololade Akinrinsola

