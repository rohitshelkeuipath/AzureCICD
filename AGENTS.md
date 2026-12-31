<!-- PROJECT-CONTEXT:START -->
<!-- discovery-metadata: cs=0 xaml=4 deps=5 -->
# TestAutomationProject_OracleDemo — Project Context

> Auto-generated project context from a read-only discovery pass.

## Overview

| Property | Value |
|---|---|
| **Name** | `TestAutomationProject_OracleDemo` |
| **Type** | Tests (`designOptions.outputType`) |
| **Description** | Test Automation Project |
| **Target framework** | Windows |
| **Expression language** | VisualBasic |
| **Schema version** | 4.0 |
| **Project ID** | `6f0c3ec1-4f61-4e59-8f5d-1e89501ca09d` |

## Dependencies

| Package | Version | Category |
|---|---:|---|
| `UiPath.DataService.Activities` | 26.10.1 | Data Service |
| `UiPath.Excel.Activities` | 3.6.0-preview | Excel |
| `UiPath.System.Activities` | 26.2.4 | Core |
| `UiPath.Testing.Activities` | 25.10.1 | Testing |
| `UiPath.UIAutomation.Activities` | 26.10.2 | UI Automation |

## Project Structure

```text
TestAutomationProject_OracleDemo/
├── .codedworkflows/                 # ConnectionsFactory.cs, ConnectionsManager.cs
├── .local/                           # package docs, build/compiler state, generated files
├── .objects/                         # local Object Repository
├── .project/                         # project metadata
├── .screenshots/                     # captured UI screenshots
├── .settings/                        # Studio settings
├── .storage/                         # local runtime storage
├── .tmh/                             # Test Manager configuration
├── Oracle_Cloud_Loginto_Oracle_Cloud.xaml
├── TC01_Create_Purchase_Requisition.xaml
├── TC02_E2E_ZCC_Order_Creation_Till_RFP_Trigger.xaml
├── TestCase.xaml
├── project.json
└── project.uiproj
```

| File type | Count / notes |
|---|---|
| RPA workflows (`.xaml`) | 4 |
| Authored C# workflows/source files outside `.codedworkflows/` and `.local/` | 0 |
| `.codedworkflows/` support files | 2 (`ConnectionsFactory.cs`, `ConnectionsManager.cs`) |
| Registered test cases | 3 |

`project.json` has `main: Main.xaml`, but no `Main.xaml` was found in the project root; this is a Tests project and its test cases are listed under `designOptions.fileInfoCollection`, not `entryPoints`.

## Test Cases and Workflows

| File | Registration / purpose observed |
|---|---|
| `TestCase.xaml` | Registered as `InProgress`; blank test scaffold containing a comment. |
| `TC01_Create_Purchase_Requisition.xaml` | Registered as `Publishable`; Oracle Fusion procurement/requisition flow. It includes browser UIA activity sequences and verification activities. A separate SAP card contains empty sequences named for VA01, VKM4, and VA02. |
| `TC02_E2E_ZCC_Order_Creation_Till_RFP_Trigger.xaml` | Registered as `InProgress`; SAP ZCC order/RFP test with Given/When/Then structure, input arguments for ZAV/reference/date/CPQ/flow data, and UIA activities marked `TODO Indicate` where targets remain unconfigured. |
| `Oracle_Cloud_Loginto_Oracle_Cloud.xaml` | Helper workflow, not registered as a test case; declares `Username` and `Password` string arguments and contains browser UIA login actions plus a welcome-text verification. The password-entry activity appears to use a hard-coded value rather than the declared argument; the value is not reproduced here. |

There are no `.cs` entry points, and `project.json` has no `entryPoints` collection.

## Conventions and Activity Patterns

- XAML uses Visual Basic expressions, commonly bracketed (for example, `[PRStatus]`).
- Test sequences use descriptive `DisplayName` values; observed patterns include system/action labels such as `Oracle Cloud | Login to Oracle Cloud` and `Cart Items | Add Item to the cart`.
- UI flows use `uix:NApplicationCard` with a body `Sequence` named `Do`; UI actions use `NTypeInto`, `NClick`, `NGetText`, and `NCheckState`/`NCheck` where appropriate.
- UIA `N*` activities in existing authored workflows carry `Version` attributes.
- Assertions use `uta:VerifyExpression` and `uta:VerifyControlAttribute`; `ui:LogMessage` is also present.
- Activities use `sap2010:WorkflowViewState.IdRef` values.
- Test metadata is registered through `project.json` → `designOptions.fileInfoCollection`, with `editingStatus` values observed as `InProgress` and `Publishable`.
- No project-specific C# workflow namespace or custom base class was found. The two `.codedworkflows` files are connection support scaffolding.

## Object Repository

The local `.objects/` repository contains **2 applications, 4 screens, and 35 elements**. Each application has version `1.0.0`.

| Application | Screen | Elements observed |
|---|---|---:|
| `Chrome: Oracle Fusion Cloud Applications_App` | `Chrome Oracle Fusion Cloud Applications` | 16 |
| `Chrome: Oracle Fusion Cloud Applications_App` | `Chrome: Oracle Fusion Cloud Applications` | 9 |
| `SAP - Automate SAP with Agentic AI` | `Create Standard Order: Initial Screen` | 4 |
| `SAP - Automate SAP with Agentic AI` | `Create Standard Order: Overview` | 6 |

SAP initial-screen elements are Sales Organization, Order Type, Distribution Channel, and Division. SAP overview elements are Customer Reference, Customer Ref Date, Sold-To Party, Ship-to party, Material, and Order Quantity. Oracle element names are stored in the repository metadata and include controls for sign-in, procurement search/cart, requisition editing, and submission/status display.

## Architecture

- **Pattern**: Tests project with XAML test cases and a reusable Oracle login workflow.
- **UI systems**: Oracle Fusion Cloud Applications through Chrome and SAP through SAP GUI.
- **Data Service**: `TC01_Create_Purchase_Requisition.xaml` contains a `QueryEntityRecords` activity in a sequence named for obtaining login credentials.
- **Test case orchestration**: UI actions are grouped in application-card scopes; assertions appear with their related UI flow.

## Representative XAML Skeleton

Observed UI test pattern (selector values intentionally omitted):

```xml
<Sequence DisplayName="Test case">
  <uix:NApplicationCard DisplayName="Application | Action" Version="V2">
    <uix:NApplicationCard.Body>
      <ActivityAction x:TypeArguments="x:Object">
        <Sequence DisplayName="Do">
          <Sequence DisplayName="Screen | Action">
            <uix:NTypeInto DisplayName="Type Into 'Field'" Version="V5" />
            <uix:NClick DisplayName="Click 'Button'" Version="V5" />
            <uta:VerifyExpression DisplayName="Verify Expression" />
          </Sequence>
        </Sequence>
      </ActivityAction>
    </uix:NApplicationCard.Body>
  </uix:NApplicationCard>
</Sequence>
```

## Quick Reference

- **Project definition**: `project.json`
- **Project UI repository**: `.objects/`
- **Primary authored test case example**: `TC01_Create_Purchase_Requisition.xaml`
- **SAP ZCC/RFP case**: `TC02_E2E_ZCC_Order_Creation_Till_RFP_Trigger.xaml`
- **Run/validate**: use `uip rpa run` / `uip rpa validate` with the project directory and a project-relative `.xaml` path.
<!-- PROJECT-CONTEXT:END -->