The tool supports full customization of the output format according to a user-provided [Mustache](http://mustache.github.io/) template.

* [Basic Example](#basic-example)
* [Template Input Data Format](#template-input-data-format)
* [Available Mustache Lambdas](#available-mustache-lambdas)

## Basic Example

Generating documentation from

```protobuf
// Person.proto

/// Describes a person.
message Person {
    required string name = 1;  /// Name of person.
    required int32 age = 2;    /// Age of person.
}
```

and

```protobuf
// Pet.proto

import "Person.proto";

/// Describes a pet.
message Pet {
    required string animal = 1; /// Type of animal.
    optional Person owner = 2;  /// Owner of the pet.
}
```

using the custom Mustache template (`example.mustache`)

```mustache
{{#files}}
  File: {{file_name}}
  {{#file_messages}}
    Message: {{message_name}}
    Description: {{message_description}}
    Fields:
    {{#message_fields}}
      {{field_label}} {{field_type}} {{field_name}} {{field_description}}
    {{/message_fields}}
  {{/file_messages}}
{{/files}}
```

by running

```
protoc --doc_out=example.mustache,example.txt:. Person.proto Pet.proto
```

would result in the output

```
  File: Person.proto
    Message: Person
    Description: Describes a person.
    Fields:
      required string name Name of person.
      required int32 age Age of person.
  File: Pet.proto
    Message: Pet
    Description: Describes a pet.
    Fields:
      required string animal Type of animal.
      optional Person owner Owner of the pet.
```

being saved in `example.txt` in the current working directory.

## Template Input Data Format

The custom Mustache template is instantiated with data having the following structure:

* `files`: Array of objects, each with the structure:
  * `file_name`: Name of processed file.
  * `file_package`: Package of processed file, or an empty string.
  * `file_messages`: Array of objects, each with the structure:
    * `message_name`: Name of message.
    * `message_full_name`: Full name of message.
    * `message_long_name`: Long name of message.
    * `message_description`: Description of message.
    * `message_fields`: Array of objects, each with the structure:
      * `field_name`: Name of field.
      * `field_description`: Description of field.
      * `field_label`: Field label ("required", "optional" or "repeated").
      * `field_type`: Name of field type.
      * `field_full_type`: Full name of field type.
      * `field_long_type`: Long name of field type.
    * `message_has_extensions`: `true` if message has any nested extensions.
    * `message_extensions`: Array of objects, each with the structure:
      * `extension_name`: Name of extension.
      * `extension_full_name`: Full name of extension.
      * `extension_long_name`: Long name of extension.
      * `extension_description`: Description of extension.
      * `extension_label`: Extension label ("optional" or "repeated").
      * `extension_type`: Name of extension type.
      * `extension_full_type`: Full name of extension type.
      * `extension_long_type`: Long name of extension type.
      * `extension_number`: Extension number.
      * `extension_containing_type`: Name of extended type.
      * `extension_containing_full_type`: Full name of extended type.
      * `extension_containing_long_type`: Long name of extended type.
      * `extension_scope_type`: Name of type in which extension is defined.
      * `extension_scope_full_type`: Full name of type in which extension is defined.
      * `extension_scope_long_type`: Long name of type in which extension is defined.
  * `file_enums`: Array of objects, each with the structure:
    * `enum_name`: Name of enumeration.
    * `enum_full_name`: Full name of enumeration.
    * `enum_long_name`: Long name of enumeration.
    * `enum_description`: Description of enumeration.
    * `enum_values`: Array of objects, each with the structure:
      * `value_name`: Name of enumeration value.
      * `value_number`: Number of enumeration value.
      * `value_description`: Description of enumeration value.
  * `file_has_extensions`: `true` if any extensions are defined in the scope of this file.
  * `file_extensions`: Array of objects, each with the same structure as those in `message_extensions` but without any `extension_scope_*` fields.
* `scalar_value_types`: Array of objects, each with the structure:
  * `scalar_value_proto_type`: Scalar value Protocol Buffers type name (e.g. "sfixed64").
  * `scalar_value_cpp_type`: Scalar value C++ type name (e.g. "int64").
  * `scalar_value_java_type`: Scalar value Java type name (e.g. "long").
  * `scalar_value_python_type`: Scalar value Python type name (e.g. "int/long").
  * `scalar_value_notes`: Notes about this scalar value type.

**Note 1:** In the above, "full name" refers to the dot separated full name, e.g. "baz.Bar.Foo" if `Foo` is nested in `Bar` in package `baz`, while "long name" is the same as the full name, but with the package part omitted. If a type is scalar, the name, full name and long name are always the same (e.g. `int32`).

**Note 2:** In the above, "Description" refers to the description obtained from the corresponding documentation comment. If the item is undocumented, the description is an empty string.

**Note 3:** The `file_messages`, `file_enums` and `file_extensions` arrays are ordered alphabetically by `message_long_name`, `enum_long_name` and `extension_long_name`, respectively, while `message_fields`, `message_extensions` and `enum_values` are in the same order as in the `.proto` file. No guarantee is given about the order of elements in other arrays.

**Note 4:** The `scalar_value_type` array is always the same and included for the convenience of template authors who may wish to present the scalar value types as part of their documentation. Its content is taken from the table in the Google Protocol Buffers documentation.

## Available Mustache Lambdas

The tool also provides a couple of Mustache lambdas that can be useful if you're generating Markdown, HTML or DocBook:

* `{#nobr}...{/nobr}` strips CR and CRLF sequences.
* `{#p}...{/p}` wraps each blank-line separated paragraph in `<p>...</p>`.
* `{#para}...{/para}` wraps each blank-line separated paragraph in `<para>...</para>`.