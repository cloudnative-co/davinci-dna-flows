# PingID Device Trust Flow

Since PingID Device Trust currently supports only Windows or macOS, smartphones (iOS and Android) are excluded from the scope of evaluation.

In addition, for this flow, the MDMs supported at this time are Jamf Pro for macOS and Microsoft Intune for Windows.

## Configuration

### Create Risk Policy for PingID Device Trust

Create a Risk Policy that includes only PingID Device Trust Predictor.

### DaVinci Variable

Update your **`gv-VariableObject`** Company Variable in DaVinci to represent the values from your environment.

#### Variable Reference

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `PingOneProtect` | Configuration for PingOne Protect | `"PingOneProtect": {}` |
| &nbsp;&nbsp;`ProtectPolicyIds` | PingOne Protect Policy IDs | `"ProtectPolicyIds": {}` |
| &nbsp;&nbsp;&nbsp;&nbsp;`deviceTrustPolicy` | Risk Policy ID for PingID Device Trust | `"deviceTrustPolicy": "043f9381-50b5-454b-b03a-666597562ba4"` |
| &nbsp;&nbsp;`JamfPro` | Configuration for Jamf Pro | `"jamf": {}` |
| &nbsp;&nbsp;&nbsp;&nbsp;`jamfFqdn` | Jamf tenant FQDN | `"jamfFqdn": "yourdomain.jamfcloud.com"` |
| &nbsp;&nbsp;&nbsp;&nbsp;`authToken` | Basic Authencication Token | `"authToken": "Basic ...."` |

Bellow is an example of an **`gv-PIDDeviceTrustObject`** Value

```json
{
    // ... snip ...
    "PingOneProtect": {
        "ProtectPolicyIds": {
            "authPolicy": "62bc6adb-2dac-4131-8dc5-5bac9e11ce0d",
            "ssprPolicy": "947ab882-bfd5-0f51-3a32-bafa2365c7d1"
            "deviceTrustPolicy": "043f9381-50b5-454b-b03a-666597562ba4"
        },
        "JamfPro": {
            "jamfFqdn": "cloudnativesandbox.jamfcloud.com",
            "authToken": "Basic cGluZ29uZS1kZXZpY2UtdHJ1c3QtdGVzdDpBWSVVOCNOUw=="
        }
    },
    // ... snip ...
}
```

### Microsoft Intune Connector

Enter the settings in the Microsoft Intune connector.

Please refer to [the documentation](https://pingone-davinci.github.io/documentation/microsoft-intune/) for the configuration steps to use the Microsoft Intune connector.

| Parameter | Description | Example Value |
|----------|-------------|---------------|
| `Tenant` | Your Intune (Azure) Tenant ID | `03c9bcba-cbd0-4526-9103-c7cc5829283b` |
| `Client ID` | Entra ID Application Client ID | `e4171f97-55ef-498b-b4a6-4a8aa72df499` |
| `Client Secret` | Entra ID Application Client Secret | `lg_8Q~-wM...` |
| `Grant Type` | OAuth Grant Type | `client_credentials` |
| `Scope` | OAuth Scope | `https://graph.microsoft.com/.default` |

