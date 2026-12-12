# federation-demo

A small demo from the **Identity in Plain English** video [*Workload vs Workforce Identity Federation*](https://youtu.be/m5T9qkYrOJY).

> **Note:** the Azure side of this demo (the app registration and the resource group) was removed after the video was recorded, so running the workflow here now fails at the sign-in step. The repository stays as a worked example: read the workflow, copy it into your own repository, and point it at your own app registration and federated credential.

A GitHub Actions workflow signs in to Azure with **no stored secret**. GitHub gives the job a short-lived token that says which repository and branch it is. Microsoft Entra ID trusts GitHub's tokens for this repository's `main` branch only (a *federated identity credential* on an app registration), checks the issuer, subject and audience, and swaps the token for a short-lived Azure token.

- `.github/workflows/federation-demo.yml` signs in with `azure/login` and reads one resource group. Run it from `main` and it works; run it from any other branch and Entra refuses it.
- The three IDs it uses (client, tenant and subscription) aren't secrets, but they're stored as GitHub secrets so they're hidden in this public repository's logs.

Microsoft's guide: [Use the Azure Login action with OpenID Connect](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect).
