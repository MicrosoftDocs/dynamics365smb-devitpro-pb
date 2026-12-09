## <a name="reportpayload"></a>Report payload

The report payload contains report metadata and attributes that identify the current invocation. The following example illustrates a payload for `OnAfterDocumentPrintReady`. The values of some fields depend on the event that supplies the payload.

```json
{
    "filterviews":
    [
        {"name":"Header","tableid":112,"view":"VERSION(1) SORTING(Field3) WHERE(Field3=1(103027))"},
        {"name":"Line","tableid":113,"view":"VERSION(1) SORTING(Field3,Field4) WHERE(Field4=1(0..10000))"},
        {"name":"ShipmentLine","tableid":7190,"view":"VERSION(1) SORTING(Field1,Field2,Field3) WHERE(Field2=1(10000))"}
    ],
    "version":1,
    "objectname":"Standard Sales - Invoice",
    "objectid":1306,
    "documenttype":"application/pdf",
    "invokedby":"aaaaaaaa-0000-1111-2222-bbbbbbbbbbbb",
    "invokeddatetime":"2020-01-17T15:33:52.48",
    "companyname":"CRONUS International Ltd.",
    "printername":"My Printer",
    "duplex":false,
    "color":false,
    "defaultcopies":1,
    "papertray":
    {
        "papersourcekind":257,
        "paperkind":0,
        "landscape":false,
        "units":0,
        "height":1268,
        "width":929
    },
    "intent":"Print",
    "layoutmodel": "Rdlc",
    "layoutname": "RDLCLayout",
    "layoutmimetype": "",
    "layoutapplicationid": "00000000-0000-0000-0000-000000000000",
    "reportrunid": "bbbbbbbb-1111-2222-3333-cccccccccccc"
}

```

<!--
{
    "filterviews":
    [
        {
            "name":"[DATA_ITEM_NAME]",
            "tableid":"[TABLE_ID]",
            "view":"[FILTER_VIEW]"
        }
    ],
    "version":1,
    "objectname":"[OBJECT_NAME]",
    "objectid":[REPORT_ID],
    "documenttype":"[MIME_TYPE]",
    "invokedby":"[SESSION_USER_ID]",
    "invokeddatetime":"[CLENT_LOCAL_DATETIME]", // for example, "2019-10-22T22:25:54.338+02:00"
    "printername":"[PRINTER_NAME]", 
    "companyname":"[COMPANY_NAME]", 
    "duplex":[default=false], 
    "color":[default=false], 
    "defaultcopies":[default=1], 
    "papertray": 
       { 
            "papersourcekind":"Upper" | 1, 
            "paperkind":"A4" | 9,
            "landscape":[default=false] 
            "units":[default="HI"], 
            "height":[default=0], 
            "width":[default=0]
        },
    "intent":"[REPORTINTENT]", // platform enum type serialized as string 'None|Print|Preview|Save|Schedule|Download|Parameters'
    "layoutmodel": "Rdlc",
    "layoutname": "RDLCLayout",
    "layoutmimetype": "Application/ReportLayout/Rdlc",
    "layoutapplicationid": "00001111-aaaa-2222-bbbb-3333cccc4444",
    "reportrunid": "bbbbbbbb-1111-2222-3333-cccccccccccc"
}

```
-->

### Attributes

#### objectname

Specifies the report caption supplied by the report pipeline.

#### objectid

Specifies the ID of the object.

#### documenttype

Specifies the document's MIME type. Printing supports `application/pdf`. Other intents can use types specific to the layout model and output target.

#### invokedby

Specifies the ID of the user who invoked the print action.

#### invokeddatetime

Specifies when the platform creates the payload, expressed in the client session's local time zone. The platform derives this value from its current time, not the client machine's clock. An example value is `2020-01-17T15:33:52.48`.

#### companyname

Specifies the Business Central company.

#### printername

Specifies the selected printer name, rather than its description. In a print-ready payload, this is the printer targeted by the job. Other report payloads can use an empty string.

#### version

Specifies the version of the report payload. Currently, the only supported version for the payload is `1`.

#### duplex

Specifies whether to use duplex (2-sided) printing. `true` specifies duplex printing; otherwise `false`.

> [!NOTE]
> The platform passes this value to the printer extension. The extension determines how to apply duplex printing; the field doesn't automatically configure the physical printer.

#### color

Specifies whether color printing is set. `true` specifies color printing; otherwise `false`.

> [!NOTE]
> The platform passes this value to the printer extension. The extension determines how to apply color printing.

#### defaultcopies

Specifies the number of copies to print by default. The default is `1`.

> [!NOTE]
> The platform passes the configured value to the printer extension. The extension determines how many copies to print. Valid values in the printer configuration are 1 through 32,767.

#### filterviews

Contains the views for data items with filter expressions. Not every data item must appear.

#### name

Specifies the name of the data item that the filter view applies to.

#### tableid

Specifies the ID of the table for the view.

#### view

Specifies the expression for a data item's table view, including its sorting and filters. The example uses field numbers rather than captions.

#### papertray

Specifies the selected tray after the platform processes the [printer payload](../devenv-onaftersetupprinters-event.md#printpayload). In the print-ready payload, dimensions are normalized to hundredths of an inch and `units` is `0`, even if the printer payload used another unit.

#### papersourcekind

Specifies the selected paper source as a number in the generated report payload. Examples are `7` for `AutomaticFeed` and `257` for `Custom`. Input payloads for printer registration also accept the enum names.

#### paperkind

Specifies the paper kind as a number in the generated report payload. Examples are `9` for `A4` and `0` for `Custom`. Input payloads for printer registration also accept the enum names.

#### landscape

Specifies whether landscape orientation is used. `true` specifies landscape orientation; otherwise `false`.

#### units

Specifies the units for `height` and `width`. The enum for units defines the following values:

- `0` (`HI`) for hundredths of an inch, the default.
- `1` (`TI`) for thousandths of an inch.
- `2` (`IN`) for inches.
- `3` (`CM`) for centimeters.
- `4` (`MM`) for millimeters.
- `5` (`PC`) for picas.
- `6` (`PT`) for points.

The print-ready payload always uses `0` because the platform converts dimensions to hundredths of an inch. Payloads for printer registration can use the labels.

#### height

Specifies the height of the paper. The values include positive integers up to 2,147,483,647.

#### width

Specifies the width of the paper. The values include positive integers up to 2,147,483,647.

#### intent

Specifies the intent of the current report invocation, which can be one of the following values.

- `None`
- `Print`
- `Preview`
- `Save`
- `Schedule`
- `Download`
- `Parameters`

#### layoutmodel

Specifies the layout model selected for the current report invocation, which can be one of the following values.

- `Rdlc`
- `Word`
- `Excel`
- `Custom`

#### layoutname

Specifies the layout name for the currently selected layout.

#### layoutmimetype

Specifies the selected layout's MIME type in payloads that populate this field. The current print-ready payload sets it to an empty string. Other report payloads can contain the following built-in layout MIME types:

- `Application/ReportLayout/Rdlc`
- `Application/ReportLayout/Word`
- `Application/ReportLayout/Excel`

#### layoutapplicationid

In payloads that populate layout ownership, specifies the ID of the application that provides the selected layout. The current print-ready payload leaves this field at the empty GUID, `00000000-0000-0000-0000-000000000000`. This value is a sentinel for an unset field, not a sample application identity.

#### reportrunid

Specifies a unique ID of type `Guid` for the current report invocation. Use it to correlate calls to report events that support JSON payloads.
