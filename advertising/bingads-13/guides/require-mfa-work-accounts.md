---
title: Require MFA for Work or School Accounts
ms.service: bing-ads
ms.subservice: guides-api
ms.topic: how-to
author: jonmeyers
ms.author: jonmeyers
ms.date: 12/03/2026
description: Require multifactor authentication for Microsoft Advertising work accounts. Configure Microsoft Entra ID, verify sign-ins, and reconnect API integrations.
---
# Require multifactor authentication for Microsoft Advertising work accounts

Multifactor authentication (MFA) requires users to verify their identity in a second way when they sign in, for example, with the Microsoft Authenticator app. A stolen password alone isn't enough to access the account.

Enable MFA in Microsoft Entra ID, the service that manages your organization's work or school accounts. This article helps administrators enable and verify MFA, and helps users and API integration owners continue working afterward.

> [!IMPORTANT]
> MFA settings in Microsoft Entra ID apply to your entire organization, not just Microsoft Advertising. Plan the change with your IT team.

| If you're | Go to |
|---|---|
| An administrator | [Confirm before you start](#confirm-before-you-start) |
| A Microsoft Advertising user | [Set up MFA and sign in](#set-up-mfa-and-sign-in) |
| An API integration or third-party tool owner | [Reconnect API integrations and tools](#reconnect-api-integrations-and-tools) |

## Confirm before you start

- Confirm that users sign in to Microsoft Advertising with a work or school account.
- Confirm that you have the appropriate administrator role. An Authentication Policy Administrator can enable authentication methods. A Conditional Access Administrator can enable Conditional Access policies or security defaults. A Global Administrator can do both.
- Prepare two cloud-only emergency access accounts to help prevent administrator lockout. For Conditional Access, exclude these accounts from your MFA policy. Security defaults don't support custom exclusions. For more information, see [Manage emergency access accounts](/entra/identity/role-based-access-control/security-emergency-access).
- Tell users, including Microsoft Advertising Editor users and owners of API integrations, scheduled jobs, service accounts, and third-party tools, when MFA enforcement starts.

## Step 1: Choose your option

Your Microsoft Entra ID license determines which option to use. To check your license, go to the [Microsoft 365 admin center](https://admin.microsoft.com), and select **Billing** > **Your products**. For more information, see [Microsoft Entra licensing](/entra/fundamentals/licensing).

| License | Option |
|---|---|
| Microsoft Entra ID P1 or P2, or Microsoft 365 Business Premium | [Option 1: Conditional Access](#step-3-option-1-require-mfa-with-conditional-access) (recommended) |
| Microsoft Entra ID Free | [Option 2: Security defaults](#step-3-option-2-enable-security-defaults) |

Use only one option. Conditional Access policies and security defaults can't be enabled at the same time. Don't also enable per-user MFA.

## Step 2: Enable authentication methods

Complete these steps before you enable either option.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an Authentication Policy Administrator.
1. Go to **Entra ID** > **Authentication methods** > **Policies**.
1. Enable at least one method, such as Microsoft Authenticator or passkeys. For security defaults, Microsoft Authenticator must be enabled.

## Step 3, option 1: Require MFA with Conditional Access

Microsoft recommends a policy that requires MFA for all users and all resources. This policy automatically covers Microsoft Advertising.

> [!TIP]
> If your tenant already has the **Microsoft-managed: Multifactor authentication for all users** policy, you can enable it instead of creating your own.

### Create the policy in report-only mode

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a Conditional Access Administrator.
1. Go to **Entra ID** > **Conditional Access** > **Policies**, and select **New policy**.
1. Name the policy, for example, *Require MFA for all users*.
1. Under **Users or workload identities**, include **All users**. Exclude your emergency access accounts. If you synchronize accounts from an on-premises environment, also exclude the **Directory Synchronization Accounts** role.
1. Under **Target resources**, include **All resources**.
1. Under **Grant**, select **Grant access** > **Require authentication strength**, and select the built-in **Multifactor authentication** strength. If you use an external authentication method, select **Require multifactor authentication** instead.
1. Set **Enable policy** to **Report-only**, and select **Create**.

Report-only mode shows the policy's impact without prompting users for MFA.

### Enable the policy

1. Check the report-only results. Go to **Entra ID** > **Monitoring & health** > **Sign-in logs**. Open recent sign-ins to Microsoft Advertising, Microsoft Advertising Editor, and your API integrations, and check the **Report-only** tab. **Report-only: Failure** means the sign-in would be blocked.
1. Enable the policy only when all of the following conditions are met:
   - No sign-in shows **Report-only: Failure**.
   - Your emergency access accounts show **Report-only: Not applied**.
   - Microsoft Advertising users appear as **MFA capable** under **Authentication methods** > **Activity** > **Registration**.

   **Report-only: User action required** is expected and means the user will be prompted for MFA.

1. If security defaults are enabled, disable them. Go to **Entra ID** > **Overview** > **Properties** > **Manage security defaults**, set the setting to **Disabled**, and select **Save**.
1. Immediately open your Conditional Access policy, set **Enable policy** to **On**, and select **Save**.

For more information, see [Require MFA for all users with Conditional Access](/entra/identity/conditional-access/policy-all-users-mfa-strength).

## Step 3, option 2: Enable security defaults

Security defaults are free, preconfigured protections for your entire organization. You can't customize them.

> [!WARNING]
> Users must register for MFA when prompted, without the former 14-day registration grace period. Security defaults also block legacy authentication and device code flow. Tell your users before you enable security defaults.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a Conditional Access Administrator.
1. Go to **Entra ID** > **Overview** > **Properties** > **Manage security defaults**.
1. Set **Security defaults** to **Enabled**, and select **Save**.

To prompt users to register sooner, revoke their active sessions. For more information, see [Security defaults in Microsoft Entra ID](/entra/fundamentals/security-defaults).

## Step 4: Verify that MFA works

In the [Microsoft Entra admin center](https://entra.microsoft.com), complete the following checks. The Conditional Access policy and **What If** checks apply only if you chose Conditional Access.

| Check | Where | Expected result |
|---|---|---|
| Policy is enabled | **Conditional Access** > **Policies**; for security defaults, **Entra ID** > **Overview** > **Properties** > **Manage security defaults** | Your policy is **On** for all users and all resources, with the planned exclusions. For security defaults, the setting is **Enabled**. |
| Policy applies | **Conditional Access** > **Policies** > **What If** | Your MFA policy applies to a Microsoft Advertising user. |
| Sign-ins use MFA | **Monitoring & health** > **Sign-in logs** | A Microsoft Advertising sign-in shows **Success** for your Conditional Access policy and an MFA method in **Authentication Details**. For security defaults, check **Authentication Details** for MFA. |
| Users are ready | **Authentication methods** > **Activity** > **Registration** | Microsoft Advertising users appear as **MFA capable**. |

Then ask a test user to sign out of Microsoft Advertising, sign in again, and complete MFA.

> [!NOTE]
> Users still appear as **Disabled** on the per-user MFA page. This status is expected with Conditional Access and security defaults. Don't use that page to verify MFA.

## Set up MFA and sign in

This section is for Microsoft Advertising users.

### Set up your work account MFA method

You're prompted to set up MFA at your next sign-in. To set it up in advance, go to [My Account](https://myprofile.microsoft.com), and select **Security info**.

1. When **Let's keep your account secure** appears, select **Next**.
1. Follow the on-screen instructions. For Microsoft Authenticator, scan the QR code and approve the test request.
1. Select **Done**.

Use a method that your organization allows. If you can't finish setup, contact your IT help desk.

### Sign in to Microsoft Advertising

Go to [Microsoft Advertising](https://ads.microsoft.com), sign in, and complete MFA. If you're already signed in, your session might continue until you sign out.

### Sign in to Microsoft Advertising Editor

1. In Microsoft Advertising Editor, sign out, then sign in again and complete MFA.
1. Select **Get changes**, and confirm that your account synchronizes.

If you don't have Editor, [download Microsoft Advertising Editor](https://about.ads.microsoft.com/en/tools/productivity/microsoft-advertising-editor#editor-for-windows).

## Reconnect API integrations and tools

This section is for owners of API integrations, scheduled jobs, and third-party tools. After MFA is enabled, a previously issued refresh token can fail with `invalid_grant`. Existing access tokens continue to work until they expire.

### Before MFA is enabled

- Request the `https://ads.microsoft.com/msads.manage` scope. Tokens from older scopes are rejected when MFA is enforced. For more information, see [Multifactor authentication requirement](authentication-oauth-mfa.md).
- Make sure your app supports interactive OAuth sign-in and can store a new refresh token.

### Replace a refresh token

1. Confirm the error. An `invalid_grant` error with `AADSTS50076` or `AADSTS50079` means the user must sign in again with MFA. Don't continue retrying the old token.
1. Run your app's OAuth authorization code flow, and request the `https://ads.microsoft.com/msads.manage` and `offline_access` scopes.
1. Sign in, complete MFA, and exchange the authorization code for new tokens.
1. Securely replace the stored refresh token, and confirm that an API call succeeds.

For more information, see [Request user consent](authentication-oauth-consent.md). For third-party tools, follow the vendor's instructions to reconnect.

> [!CAUTION]
> Never share tokens, authorization codes, client secrets, or QR codes in logs or support requests.

## Troubleshoot

| Issue | What to do |
|---|---|
| MFA isn't required | Check that the Conditional Access policy is **On**, not **Report-only**, and that the user isn't excluded. |
| No MFA prompt appears | A recent MFA verification might still satisfy the requirement. Check the sign-in log before treating the missing prompt as a failure. |
| The per-user MFA page shows **Disabled** | This status is expected with Conditional Access or security defaults. Use the checks in [Step 4: Verify that MFA works](#step-4-verify-that-mfa-works) instead. |
| The API returns `invalid_grant` | See [Replace a refresh token](#replace-a-refresh-token). |
| An administrator is locked out | Sign in with an emergency access account and review the policy. |

If you still need help, contact [Microsoft Advertising Support](https://about.ads.microsoft.com/en-us/microsoft-advertising-support).

## Related content

- [What is Conditional Access?](/entra/identity/conditional-access/overview)
- [Require MFA for all users with Conditional Access](/entra/identity/conditional-access/policy-all-users-mfa-strength)
- [Report-only mode](/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Security defaults in Microsoft Entra ID](/entra/fundamentals/security-defaults)
- [Microsoft Advertising API: Multifactor authentication requirement](authentication-oauth-mfa.md)
