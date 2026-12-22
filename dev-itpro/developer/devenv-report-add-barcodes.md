---
title: "Adding Barcodes to Business Central Reports"
description: "Add Code39 and QR barcodes to Business Central report datasets, apply fonts in Word and RDLC layouts, and prepare online or on-premises environments."
author: jswymer
ms.date: 12/10/2026
ms.topic: how-to
ms.author: jswymer
ms.reviewer: jswymer
ai-usage: ai-assisted
---

# Adding barcodes to reports

[!INCLUDE[2021_releasewave1](../includes/2021_releasewave1.md)]

Two-dimensional barcode fonts and encoders require Business Central version 19.1 or later.

This article explains how to add barcodes to reports using the barcode functionality in [!INCLUDE[prod_short](includes/prod_short.md)].

## How barcode encoding and fonts work

The barcode functionality converts an alphanumeric value in a report dataset into a barcode on a generated report. The `Barcode` module of the System Application provides the objects and tools for this task. Learn more about the module in the [BCApps repository](https://github.com/microsoft/BCApps/tree/main/src/System%20Application/App/Barcode).

### Barcode providers and encoders API

Two key components are involved in barcodes: the barcode provider and the barcode encoder. A *barcode provider* supports a set of symbologies and selects the encoder for the requested symbology. A *barcode encoder* converts the source text into an encoded string. The report layout must display that string with the matching barcode font.

The `Barcode` module provides an API that you can use to create custom barcode providers and encoders for one-dimensional and two-dimensional fonts. The API consists of several public objects, including:

- Interfaces for the barcode providers and encoders
- Enums for the barcode symbologies
- A temporary `Barcode Encode Settings` table for 1D font options. For example, you can enable an extended character set or checksums in Code39, or change the code set used in Code128.

### Built-in providers and font support

The `Barcode` module also includes the following predefined providers and encoders that implement the interfaces. These providers support several fonts from [IDAutomation](https://www.idautomation.com).

- Codeunit `9215`, `IDAutomation 1D Provider`, is the barcode provider for IDAutomation one-dimensional fonts.
- Codeunit `9221`, `IDAutomation 2D Provider`, is the barcode provider for IDAutomation two-dimensional fonts.

<!-- codeunit 9223 **Dynamics 2D Provider** is the  barcode provider for IDAutomation single dimension fonts-->

With Business Central online, the IDAutomation fonts are automatically available as part of the service for Word and RDLC report layouts. Learn more about the available fonts in [Barcode fonts with Business Central online](devenv-report-barcode-fonts.md).

For Business Central on-premises, purchase and install the barcode fonts. If you choose the IDAutomation fonts, you can use the same built-in providers and encoders as Business Central online. Or, purchase fonts from other providers and use the API to create custom barcode providers and encoders. Confirm with the font supplier that your license covers server use and embedding in generated documents, including PDF output.

## Prepare the development environment

Use an AL project with application symbols that match your target Business Central version. The examples require the Base Application for `Item` and the System Application for the barcode APIs. Configure the application dependency in `app.json` and download symbols. Learn more about dependencies in [JSON files](devenv-json-files.md).

The code examples use namespace declarations and imports for version 23 and later. When targeting earlier versions with non-namespaced application symbols, omit the `namespace` and `using` declarations. The 2D example still requires version 19.1 or later.

## Add a barcode to a report

The tasks involved in creating a report that displays a barcode are as follows:

1. Optionally, install the fonts on your development computer or virtual machine.

    You can edit a layout and enter the font name without installing the font locally. To see the barcode in a local preview or a document rendered locally, the rendering computer must have the matching font available. Test the generated report in Business Central, where the service must have the font installed.

2. If you don't want to use the built-in IDAutomation providers and encoders, create your own provider and encoders using the API.

   When creating your own, follow the interface in the `Barcode` module. Use the built-in providers and encoders as a starting point. Consider contributing to the open-source project if you do.

3. In AL code, add the barcode to a report or report extension object.

    1. Determine the source of the data string that you want to display as a barcode in the report, for example, like a field in the underlying table.
    2. Add a column to the report dataset to hold the encoded string for the barcode.
    3. Encode the data string as the barcode.

       To represent a string as a barcode in a report, you encode it according to the symbology you want. For this step, you add code to:
       - Declare the provider by using the barcode provider interface
       - Declare the barcode font by using the barcode symbology enum
       - Call the font encoder on the data string

      Learn more about encoding in [Adding the barcode to the report dataset in AL](#reportobj).

4. In the report layout, add the barcode field and apply the barcode font to the field.

    Learn more about font formatting in [Adding the barcode to the report layout](#reportlayout).

## <a name="reportobj"></a>Adding the barcode to the report dataset in AL

Choose one of the following examples to display the `No.` field of the `Item` table as a barcode. Each example defines both a Word layout and an RDL layout, with Word as the default. The examples use the same layout filenames, so use one example at a time or choose distinct filenames if you include both reports in an extension.

The first example uses the Code39 one-dimensional font from the built-in IDAutomation provider. The source value must be valid for the selected symbology. For example, default Code39 settings don't accept lowercase letters. The second example uses a QR-Code two-dimensional barcode.

### One-dimensional barcode example

```al
namespace Samples;

using Microsoft.Inventory.Item;
using System.Text;

report 50100 ItemBarcodeReport1D
{
    UsageCategory = Administration;
    ApplicationArea = All;
    DefaultLayout = Word;
    Caption = 'Item Barcodes';
    WordLayout = 'ItemBarcodes.docx';
    RDLCLayout = 'ItemBarcodes.rdl';

    dataset
    {
        dataitem(Items; Item)
        {
            DataItemTableView = SORTING("No.");
            RequestFilterFields = "No.";
            RequestFilterHeading = 'Items';

            // Column that provides the data string for the barcode
            column(No_; "No.")
            {
            }

            column(Description; Description)
            {
            }

            column(Unit_Price; "Unit Price")
            {
            }

            // Column that stores the barcode encoded string
            column(Barcode; EncodedText)
            {
            }

            trigger OnAfterGetRecord()
            var
                BarcodeString: Text;
                BarcodeSymbology: Enum "Barcode Symbology";
                BarcodeFontProvider: Interface "Barcode Font Provider";

            begin
                // Declare the barcode provider using the barcode provider interface and enum
                BarcodeFontProvider := Enum::"Barcode Font Provider"::IDAutomation1D;

                // Declare the font using the barcode symbology enum
                BarcodeSymbology := Enum::"Barcode Symbology"::"Code39";

                // Set data string source
                BarcodeString := "No.";

                // Validate the input. This method is not available for 2D provider
                BarcodeFontProvider.ValidateInput(BarcodeString, BarcodeSymbology);

                // Encode the data string to the barcode font
                EncodedText := BarcodeFontProvider.EncodeFont(BarcodeString, BarcodeSymbology);
            end;
        }
    }

    var
        // Variable for the barcode encoded string
        EncodedText: Text;
}
```

### Two-dimensional barcode example

```al
namespace Samples;

using Microsoft.Inventory.Item;
using System.Text;

report 50101 ItemBarcodeReport2D
{
    UsageCategory = Administration;
    ApplicationArea = All;
    DefaultLayout = Word;
    Caption = 'Item Barcodes';
    WordLayout = 'ItemBarcodes.docx';
    RDLCLayout = 'ItemBarcodes.rdl';

    dataset
    {
        dataitem(Items; Item)
        {
            DataItemTableView = SORTING("No.");
            RequestFilterFields = "No.";
            RequestFilterHeading = 'Items';

            // Column that provides the data string for the barcode
            column(No_; "No.")
            {
            }

            column(Description; Description)
            {
            }

            column(Unit_Price; "Unit Price")
            {
            }

            // Column that stores the barcode encoded string
            column(Barcode; EncodedText)
            {
            }

            trigger OnAfterGetRecord()
            var
                BarcodeString: Text;
                BarcodeSymbology: Enum "Barcode Symbology 2D";
                BarcodeFontProvider: Interface "Barcode Font Provider 2D";

            begin
                // Declare the barcode provider using the barcode provider interface and enum
                BarcodeFontProvider := Enum::"Barcode Font Provider 2D"::IDAutomation2D;

                // Declare the font using the barcode symbology enum
                BarcodeSymbology := Enum::"Barcode Symbology 2D"::"QR-Code";

                // Set data string source
                BarcodeString := "No.";

                // Encode the data string to the barcode font
                EncodedText := BarcodeFontProvider.EncodeFont(BarcodeString, BarcodeSymbology);
            end;
        }
    }

    var
        // Variable for the barcode encoded string
        EncodedText: Text;
}
```

### Adapt the encoding to an existing report

For an existing report, use a report extension to add a column for the encoded text to the relevant data item. Run the encoding in that data item's `OnAfterAfterGetRecord` trigger under `modify`, rather than the `OnAfterGetRecord` trigger used by the standalone reports above. Declare `EncodedText` at report extension object scope so both the dataset column and trigger can use it. Provide layouts that contain the added column and apply its barcode font. Adding a dataset column doesn't add it to the base report's layouts.

Learn more about extending datasets and layouts in [Report extension example](devenv-report-ext-example.md).

## <a name="reportlayout"></a>Adding the barcode to the report layout

After you modify the report or report extension, build the project to create the layout documents. Then design the layouts. Learn more in [Creating a Word layout report](devenv-howto-report-layout.md) and [Creating an RDL layout report](devenv-howto-rdl-report-layout.md).

To display the barcode in the layout:

1. Add the barcode encoded string column from the dataset to the layout.

   Referring to the example above, you'd add the `Barcode` column.

2. Apply the barcode font to the barcode column by using the text features of Word or Report Builder.

   - For Word layouts:

     In Word, select the barcode column control, press <kbd>Ctrl</kbd>+<kbd>D</kbd>, and then enter or select the barcode font name.

     :::image type="content" source="media/report-layout-barcode-word-clip.png" alt-text="Word Font dialog with IDAutomationHC39M selected for the barcode content control in a report layout." lightbox="media/report-layout-barcode-word-clip.png":::

   - For RDLC layouts:

     You can use Microsoft Report Builder or modify the XML of the `.rdl` file in Visual Studio Code. In Microsoft Report Builder, open the barcode control's shortcut menu and select **Text Box Properties** > **Font**.

     :::image type="content" source="media/report-layout-barcode-rdl-clip.png" alt-text="Report Builder Text Box Properties dialog with IDAutomationHC39M selected for the Barcode text box." lightbox="media/report-layout-barcode-rdl-clip.png":::

     The following XML fragment illustrates the font setting in a `.rdl` file. It's a fragment of a layout, not a complete report definition:

     ```xml
        <TablixCell>
            <CellContents>
                <Textbox Name="Barcode">
                    <Paragraphs>
                        <Paragraph>
                            <TextRuns>
                                <TextRun>
                                    <Value>=Fields!Barcode.Value</Value>
                                    <Style>
                                        <FontFamily>IDAutomationHC39M</FontFamily>
                                    </Style>
                                </TextRun>
                            </TextRuns>
                        </Paragraph>
                    </Paragraphs>
                </Textbox>
            </CellContents>
        </TablixCell>
     ```

   When using IDAutomation fonts, specifying the font is different for one-dimensional and two-dimensional fonts:

   - One-dimensional barcode fonts can have several versions, where each version has a different name. For example, Code 39 includes **IDAutomationHC39S**, **IDAutomationHC39M**, and many more. In this case, set the font to match the specific font version you want.
   - Two-dimensional barcodes, other than Maxicode, use the same font name. To specify a two-dimensional font, use **IDAutomation2D**.
   - For a MaxiCode two-dimensional barcode, use **IDAutomation Maxicode**.

   The font dialog can look different depending on your editor version.

   > [!IMPORTANT]
   > The font you specify must be available to the service that renders the report. For Business Central online, use the production font name installed in the service, such as **IDAutomationHC39M**, not an evaluation font name such as **IDAutomationSHC39M Demo**. You don't need to install these included fonts in the online service. Learn more about font names in [Font versions and names](devenv-report-barcode-fonts.md#font).

## Set up Business Central on-premises

With [!INCLUDE[prod_short](includes/prod_short.md)] on-premises, install the barcode fonts on the computer that runs the [!INCLUDE[server](includes/server.md)]. Ensure the fonts are available to the account that renders reports. Install the fonts for all users so you don't limit them to your interactive user account.

Follow the font supplier's installation instructions. Learn more about installing fonts in [Add a font](https://support.microsoft.com/en-us/office/add-a-font-b7c5f17c-4426-4b53-967f-455339c564c1). If the font isn't available after installation, follow the supplier's troubleshooting guidance, which might require restarting the computer.

## Related information

[Request pages](devenv-request-pages.md)  
[Creating an RDL layout report](devenv-howto-rdl-report-layout.md)  
[Creating a Word layout report](devenv-howto-report-layout.md)  
[Developing extensions](devenv-dev-overview.md)  
[AL development environment](devenv-reference-overview.md)  
