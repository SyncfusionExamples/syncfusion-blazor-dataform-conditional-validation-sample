# syncfusion-blazor-dataform-conditional-validation-sample

A **Blazor Web App** that shows how to validate conditional fields in the **Syncfusion Blazor DataForm**. The sample uses a custom `RequiredIf` validation attribute. It also shows how to display the validation message for a field that uses a `FormItem` template. Built with .NET 10 and Interactive Server rendering.

## Introduction

The DataForm can render each field with a custom `<Template>`. A template is useful when a field must appear only under a condition, such as when a value in the model matches a set value. The validation runs on the model, so the form detects an empty required field even when the template hides that field.

A custom template replaces the default field rendering. The DataForm does not add the error message to a templated field on its own. The template must render a `ValidationMessage` for the field. Without it, the validation fires, the form blocks the submit, and the user sees no error text.

This sample shows the full pattern. It uses a `RequiredIf` attribute, a conditional template, and a `ValidationMessage` inside the template.

## Project Features

- **Conditional Required Field** — The **Other Cost Elements** field appears only when Contract Type is `OTHER`. It is required in that case.
- **Conditional Required Field Based on a Checkbox** — The **Existing Contract Id** field appears only when **Existing Contract** is selected. It is required in that case.
- **Custom RequiredIf Attribute** — `RequiredIfAttribute` checks another property and reports the error for the current field.
- **Templated Field Validation Messages** — Each conditional template renders a `ValidationMessage` so the error appears under the field.
- **Interactive Server Rendering** — The page runs on the server circuit, so validation and conditional rendering run without a page reload.

## How to Run the Sample

This sample is a single Blazor Web App project. No separate backend or client configuration is required.

### 1. Prerequisites

- **.NET 10 SDK** ([download](https://dotnet.microsoft.com/en-us/download/dotnet/10.0))
- A code editor (Visual Studio 2022, VS Code with C# extension, or JetBrains Rider)

### 2. Start the Application

Open `CustomValidationSample.slnx` and run the following commands from the solution folder:

```bash
# Restore NuGet packages
dotnet restore CustomValidationSample.slnx

# Build the solution
dotnet build CustomValidationSample.slnx

# Run the application
dotnet run --project CustomValidationSample/CustomValidationSample.csproj
```

### 3. Open in Browser

Navigate to the URL shown in the console output. The Home page loads with the DataForm.

## Using the Sample

### Conditional Other Cost Elements

1. Open the Home page (`/`).
2. Leave **Contract Type** empty or select **New**. The **Other Cost Elements** field is hidden, and the form does not require it.
3. Select **Other**. The **Other Cost Elements** field appears.
4. Click **Submit** with the field empty. The field shows the message "Other Cost Elements are required when Contract Type is OTHER."

### Conditional Existing Contract Id

1. Select the **Existing Contract** checkbox. The **Existing Contract Id** field appears.
2. Click **Submit** with the field empty. The field shows the message "Existing Contract Id is required when Existing Contract is selected."
3. Clear the checkbox. The field is hidden, and the form does not require it.

## Folder Structure

```
CustomValidationSample/
├── CustomValidationSample/                    # Blazor Web App project
│   ├── Components/
│   │   ├── App.razor                          # Root app component; Syncfusion theme & script setup
│   │   ├── Routes.razor                       # Routing configuration
│   │   ├── _Imports.razor                     # Shared using directives
│   │   ├── Layout/
│   │   │   ├── MainLayout.razor               # Application layout
│   │   │   ├── NavMenu.razor                  # Navigation menu
│   │   │   └── ReconnectModal.razor           # Reconnect dialog for Interactive Server
│   │   └── Pages/
│   │       ├── Home.razor                     # DataForm with conditional validation
│   │       ├── Counter.razor                  # Template sample page
│   │       ├── Weather.razor                  # Template sample page
│   │       ├── Error.razor                    # Global error handler
│   │       └── NotFound.razor                 # 404 page
│   ├── Properties/
│   │   └── launchSettings.json                # Launch profiles
│   ├── Program.cs                             # Application startup & DI configuration
│   ├── CustomValidationSample.csproj          # Project file with NuGet package references
│   └── appsettings.json                       # Application settings
└── CustomValidationSample.slnx                # Solution file
```

## Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| **.NET SDK** | 10.0 | Runtime & tooling |
| **Blazor Web App** | (integrated in .NET 10) | Web framework |
| **Syncfusion.Blazor.DataForm** | 36.1.28 | SfDataForm, FormItem, and templated fields |
| **Syncfusion.Blazor.Inputs** | 36.1.28 | SfTextArea and SfTextBox editors |
| **Syncfusion.Blazor.DropDowns** | 36.1.28 | SfAutoComplete for Contract Type |
| **Syncfusion.Blazor.Buttons** | 36.1.28 | SfButton for form submit |
| **Syncfusion.Blazor.Themes** | 36.1.28 | Bootstrap 5 theme CSS |

## Rendering Modes & Pages

| Page | Route | Render Mode | Purpose |
|---|---|---|---|
| Home | `/` | Interactive Server | Hosts the DataForm with conditional validation |
| Counter | `/counter` | Interactive Server | Template sample page |
| Weather | `/weather` | Interactive Server | Template sample page |
| Error | `/Error` | Interactive Server | Global error handler |
| Not Found | `/not-found` | Interactive Server | 404 page |

`Components/App.razor` applies `@rendermode="InteractiveServer"` to `Routes`, so every page runs interactively.

## APIs & Components Used

### Syncfusion Components

| Component | Namespace | Used In | Purpose |
|---|---|---|---|
| `SfDataForm` | `Syncfusion.Blazor.DataForm` | Home.razor | Renders the form and runs the validator |
| `FormItem` | `Syncfusion.Blazor.DataForm` | Home.razor | Binds a model field to the form. A `Template` replaces the default editor. |
| `DataAnnotationsValidator` | `Microsoft.AspNetCore.Components.DataAnnotations` | Home.razor | Runs the data annotation attributes on the model |
| `SfAutoComplete` | `Syncfusion.Blazor.DropDowns` | Home.razor | Selects the Contract Type |
| `SfTextArea` | `Syncfusion.Blazor.Inputs` | Home.razor | Edits Other Cost Elements |
| `SfTextBox` | `Syncfusion.Blazor.Inputs` | Home.razor | Edits Existing Contract Id |
| `ValidationMessage<T>` | `Microsoft.AspNetCore.Components.Forms` | Home.razor | Shows the validation error for a templated field |

## Key Architecture Patterns

### 1. Custom RequiredIf Attribute

```csharp
[Display(Name = "Other Cost Elements")]
[RequiredIf(nameof(ContractTypeCode), "OTHER",
    ErrorMessage = "Other Cost Elements are required when Contract Type is OTHER.")]
public string OtherCostElements { get; set; } = string.Empty;
```

`RequiredIfAttribute` reads the other property from the model. When the other property matches the set value and the current field is empty, the attribute returns an error. It names the current field in the result, so the form knows which field the error belongs to.

### 2. Conditional Template

```razor
<FormItem Field="@nameof(IntakeModel.OtherCostElements)" ColumnSpan="3">
    <Template>
        @if (ShowOtherCostElements)
        {
            <SfTextArea @bind-Value="IntakeItem.OtherCostElements"
                        Placeholder="Other Cost Elements"
                        RowCount="1"
                        MaxLength="500"
                        FloatLabelType="FloatLabelType.Auto" />

            <ValidationMessage For="@(() => IntakeItem.OtherCostElements)" />
        }
    </Template>
</FormItem>
```

The `@if` block hides the editor when the condition is false. The `ValidationMessage` sits inside the same block, so it appears under the editor when the field is visible and invalid.

### 3. Why the Message Must Be in the Template

The DataForm does not render a message for a templated field. The validation still runs and the form stays invalid. The `ValidationMessage` component reads the field's validation state and displays the text. Add one `ValidationMessage` for each templated field that has a validation rule.

## Configuration

### Syncfusion Theme and Script

The Bootstrap 5 theme and the Syncfusion script are added in `Components/App.razor`:

```html
<link href="_content/Syncfusion.Blazor.Themes/bootstrap5.css" rel="stylesheet" />
<script src="_content/Syncfusion.Blazor.Core/scripts/syncfusion-blazor.min.js"></script>
```

To use a different theme, replace `bootstrap5.css` with the theme file you want.

### Service Registration

Syncfusion services are registered in `Program.cs`:

```csharp
builder.Services.AddSyncfusionBlazor();
```

### Logging

Logging configuration is in `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

## Resources

- **Product Page**: [Syncfusion Blazor Components](https://blazor.syncfusion.com/demos/)
- **Documentation**: [Syncfusion Blazor Documentation](https://blazor.syncfusion.com/documentation/introduction)
- **DataForm Validation**: [Validation in Blazor Data Form](https://blazor.syncfusion.com/documentation/data-form/validation)

## Support and feedback

For any other queries, reach our [Syncfusion support team](https://support.syncfusion.com/?utm_source=github&utm_medium=listing&utm_campaign=github-github-documenteditor-examples) or post the queries through the [community forums](https://www.syncfusion.com/forums?utm_source=github&utm_medium=listing&utm_campaign=github-github-documenteditor-examples).

Request new feature through [Syncfusion feedback portal](https://www.syncfusion.com/feedback?utm_source=github&utm_medium=listing&utm_campaign=github-github-documenteditor-examples).

## License

This is a commercial product and requires a paid license for possession or use. Syncfusion's licensed software, including this component, is subject to the terms and conditions of [Syncfusion's EULA](https://www.syncfusion.com/license/studio/35.1.37/syncfusion_essential_studio_eula.pdf?utm_source=github&utm_medium=listing&utm_campaign=github-github-documenteditor-examples). You can purchase a license [here](https://www.syncfusion.com/sales/products?utm_source=github&utm_medium=listing&utm_campaign=github-github-documenteditor-examples) or start a free 30-day trial [here](https://www.syncfusion.com/account/manage-trials/start-trials?utm_source=github&utm_medium=listing&utm_campaign=github-github-documenteditor-examples).
