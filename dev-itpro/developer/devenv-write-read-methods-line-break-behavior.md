---
title: "Write, WriteText, Read, and ReadText Method Behavior"
description: "Understand how AL stream methods handle line endings and null terminators. Compare Write, WriteText, Read, and ReadText in a complete BLOB example."
author: SusanneWindfeldPedersen
ms.date: 12/10/2026
ms.topic: reference
ms.author: solsen
ms.reviewer: solsen
ai-usage: ai-assisted
---

# Write, WriteText, Read, and ReadText method behavior for line endings and zero terminators

When you write and read text in an AL stream, the method you choose determines how it handles line endings and null terminators. The following rules apply to `Text` values, not the binary representation of other data types:

- `Write` appends a null terminator after each text value. The terminator is one zero byte for MS-DOS, Windows, and UTF-8 encoding, or two zero bytes for UTF-16 encoding.
- `WriteText(Text)` writes text without adding a null terminator or a line ending. Calling `WriteText` without a text argument writes a carriage return followed by a line feed, or CRLF.
- When reading into a `Text` variable, `Read` stops at a null terminator, the length limit, or the end of the stream. It doesn't stop at a line feed, so line endings remain in the returned text.
- `ReadText` stops at a null terminator, a line feed, the length limit, or the end of the stream. It ignores carriage returns. A carriage return without a line feed doesn't end a line.

## Length limits and stream position

For both read methods, `Length` is optional. If you omit it, the maximum length of the destination `Text` variable is the limit. Specifying a larger value doesn't increase the variable's capacity.

For MS-DOS and Windows stream encodings, the length limit counts bytes. For UTF-8 and UTF-16 stream encodings, it counts decoded characters instead. A character can occupy more than one byte.

When `ReadText` encounters a line feed or a null terminator, it consumes that terminator but doesn't include it in the returned text. The next read continues after it. If the read reaches its length limit before a following delimiter, that delimiter remains for the next read.

## Compare the methods with a BLOB

The following example defines `MyBlobTable` with a BLOB field and a codeunit that writes to and reads from that field. Add the objects to a test extension, publish and install it, and run codeunit `50111` in a test session. The code uses the BLOB in the record buffer without inserting a database record.

The example demonstrates three distinct cases:

1. `WriteText` writes `A`, `B`, and `C` with CRLF between them.
2. `Write` writes `A` + CRLF + `B`, then `C`, with a null terminator after each text value.
3. `WriteText` writes `A` + CRLF + `B`, then `C`, without adding a separator between `B` and `C`.

Each new input stream starts reading at the beginning of the BLOB. The example uses only ASCII text, so the byte-versus-character length distinction doesn't change the results. In the comments, `CRLF` means the actual carriage return and line feed characters, not a literal backslash.

```al
table 50100 MyBlobTable
{
    DataClassification = ToBeClassified;

    fields
    {
        field(1; MyField; Integer)
        {
            DataClassification = ToBeClassified;
        }
        field(2; MyBlobField; Blob)
        {
            DataClassification = ToBeClassified;
        }
    }

    keys
    {
        key(PK; MyField)
        {
            Clustered = true;
        }
    }
}

codeunit 50111 MyCodeunit
{
    trigger OnRun()
    var
        MyRecord: Record MyBlobTable;
        MyOutStream: OutStream;
        MyInStream: InStream;
        Result: Text;
        CRLF: Text[2];
    begin
        MyRecord.MyBlobField.CreateOutStream(MyOutStream);
        MyOutStream.WriteText('A');
        MyOutStream.WriteText();
        MyOutStream.WriteText('B');
        MyOutStream.WriteText();
        MyOutStream.WriteText('C');

        MyRecord.MyBlobField.CreateInStream(MyInStream);
        MyInStream.ReadText(Result); // Reads A
        Message(Result);
        MyInStream.ReadText(Result); // Reads B
        Message(Result);
        MyInStream.ReadText(Result); // Reads C
        Message(Result);

        MyRecord.MyBlobField.CreateInStream(MyInStream);
        MyInStream.Read(Result); // Reads A + CRLF + B + CRLF + C
        Message(Result);

        CRLF[1] := 13;
        CRLF[2] := 10;
        MyRecord.MyBlobField.CreateOutStream(MyOutStream);
        MyOutStream.Write('A' + CRLF + 'B');
        MyOutStream.Write('C');

        MyRecord.MyBlobField.CreateInStream(MyInStream);
        MyInStream.ReadText(Result); // Reads A
        Message(Result);

        MyInStream.ReadText(Result); // Reads B
        Message(Result);
        MyInStream.ReadText(Result); // Reads C
        Message(Result);

        MyRecord.MyBlobField.CreateInStream(MyInStream);
        MyInStream.Read(Result); // Reads A + CRLF + B
        Message(Result);
        MyInStream.Read(Result); // Reads C
        Message(Result);

        Clear(MyRecord.MyBlobField);
        MyRecord.MyBlobField.CreateOutStream(MyOutStream);
        MyOutStream.WriteText('A' + CRLF + 'B');
        MyOutStream.WriteText('C');

        MyRecord.MyBlobField.CreateInStream(MyInStream);
        MyInStream.Read(Result); // Reads A + CRLF + BC
        Message(Result);

        MyRecord.MyBlobField.CreateInStream(MyInStream);
        MyInStream.ReadText(Result); // Reads A
        Message(Result);
        MyInStream.ReadText(Result); // Reads BC
        Message(Result);
    end;
}
```

## Related information

[Write and WriteText methods](methods-auto/outstream/outstream-data-type.md)  
[Read and ReadText methods](methods-auto/instream/instream-data-type.md)  
[AL development environment](devenv-reference-overview.md)  
