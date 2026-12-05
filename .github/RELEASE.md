# Release signing

Release signing is paused. Version tags currently publish the unsigned EXE after both Windows builds and tests pass. Use the steps below when re-enabling signing.

1. Create an Azure Artifact Signing account, validate your publisher identity, and create a **Public Trust** certificate profile. [Microsoft setup guide](https://learn.microsoft.com/azure/artifact-signing/quickstart)
2. Create the GitHub Actions environment `release-signing` and allow deployment from release tags matching `v*`. In Microsoft Entra, federate the signing application with issuer `https://token.actions.githubusercontent.com`, audience `api://AzureADTokenExchange`, and subject `repo:cossoledad/JumpingClock:environment:release-signing`. Assign the application's service principal the **Artifact Signing Certificate Profile Signer** role on the signing account. [Microsoft OIDC guide](https://github.com/Azure/artifact-signing-action/blob/main/docs/OIDC.md)
3. Add these variables to the `release-signing` environment.

| Variable | Value |
| --- | --- |
| `AZURE_CLIENT_ID` | Entra application client ID |
| `AZURE_TENANT_ID` | Entra directory tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `ARTIFACT_SIGNING_ENDPOINT` | Signing account's regional endpoint |
| `ARTIFACT_SIGNING_ACCOUNT` | Signing account name |
| `ARTIFACT_SIGNING_PROFILE` | Public Trust certificate profile name |

Restore the signing job and make the release job depend on it before pushing a signed release tag.
