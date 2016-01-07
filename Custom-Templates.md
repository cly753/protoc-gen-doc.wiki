You can use a custom [Mustache](http://mustache.github.io/) template to control the output from the tool. When generating documentation, the custom template is fed data from the parsed `.proto` files.

## Template Input Data

Since an example says more than a thousand words, let's say we generate documentation from the following two `.proto` files:

```protobuf
// Person.proto

/// Describes a person.
message Person {
    /// Describes a person's gender.
    enum Gender {
        MAN = 0;     /// The person is a man.
        WOMAN = 1;   /// The person is a woman.
        UNKNOWN = 2; /// The person has unknown gender.
    }

    required int32 id = 1;       /// Numeric ID.
    required string name = 2;    /// Name of the person.
    optional Gender gender = 3;  /// Gender of the person.
    optional string details = 4; /// Optional details.

    extensions 100 to max;
}
```

```protobuf
// Teacher.proto

import "Person.proto";

/// The various departments at the school.
enum Department {
    MATHS = 1;    /// The maths department.
    PHYSICS = 2;  /// The physics department.
}

/// Describes a teacher at the school.
message Teacher {
    required Department department = 1; /// Teacher's department.
    optional string room_number = 2;    /// Room number or name.

    extend Person {
        /// Salary extension for the Person message.
        optional int32 salary = 100;
    }
}
```

The custom Mustache template will then be rendered with data corresponding to the following JSON document:

```json
{
    "files": [
        {
            "file_name": "Person.proto",
            "file_package": "",
            "file_messages": [
                {
                    "message_name": "Person",
                    "message_full_name": "Person",
                    "message_long_name": "Person",
                    "message_description": "Describes a person.",
                    "message_has_extensions": false,
                    "message_extensions": [
                    ],
                    "message_fields": [
                        {
                            "field_description": "Numeric ID.",
                            "field_full_type": "int32",
                            "field_label": "required",
                            "field_long_type": "int32",
                            "field_name": "id",
                            "field_type": "int32"
                        },
                        {
                            "field_description": "Name of the person.",
                            "field_full_type": "string",
                            "field_label": "required",
                            "field_long_type": "string",
                            "field_name": "name",
                            "field_type": "string"
                        },
                        {
                            "field_description": "Gender of the person.",
                            "field_full_type": "Person.Gender",
                            "field_label": "optional",
                            "field_long_type": "Person.Gender",
                            "field_name": "gender",
                            "field_type": "Gender"
                        },
                        {
                            "field_description": "Optional details.",
                            "field_full_type": "string",
                            "field_label": "optional",
                            "field_long_type": "string",
                            "field_name": "details",
                            "field_type": "string"
                        }
                    ]
                }
            ],
            "file_enums": [
                {
                    "enum_description": "Describes a person's gender.",
                    "enum_full_name": "Person.Gender",
                    "enum_long_name": "Person.Gender",
                    "enum_name": "Gender",
                    "enum_values": [
                        {
                            "value_description": "The person is a man.",
                            "value_name": "MAN",
                            "value_number": 0
                        },
                        {
                            "value_description": "The person is a woman.",
                            "value_name": "WOMAN",
                            "value_number": 1
                        },
                        {
                            "value_description": "The person has unknown gender.",
                            "value_name": "UNKNOWN",
                            "value_number": 2
                        }
                    ]
                }
            ],
            "file_has_extensions": false,
            "file_extensions": [
            ]
        },
        {
            "file_name": "Teacher.proto",
            "file_package": "",
            "file_messages": [
                {
                    "message_full_name": "Teacher",
                    "message_long_name": "Teacher",
                    "message_name": "Teacher",
                    "message_description": "Describes a teacher at the school.",
                    "message_has_extensions": true,
                    "message_extensions": [
                        {
                            "extension_containing_full_type": "Person",
                            "extension_containing_long_type": "Person",
                            "extension_containing_type": "Person",
                            "extension_description": "Salary extension for the Person message.",
                            "extension_full_name": "Teacher.salary",
                            "extension_full_type": "int32",
                            "extension_label": "optional",
                            "extension_long_name": "Person.salary",
                            "extension_long_type": "int32",
                            "extension_name": "salary",
                            "extension_number": "100",
                            "extension_scope_full_type": "Teacher",
                            "extension_scope_long_type": "Teacher",
                            "extension_scope_type": "Teacher",
                            "extension_type": "int32"
                        }
                    ],
                    "message_fields": [
                        {
                            "field_description": "Teacher's department.",
                            "field_full_type": "Department",
                            "field_label": "required",
                            "field_long_type": "Department",
                            "field_name": "department",
                            "field_type": "Department"
                        },
                        {
                            "field_description": "Room number or name.",
                            "field_full_type": "string",
                            "field_label": "optional",
                            "field_long_type": "string",
                            "field_name": "room_number",
                            "field_type": "string"
                        }
                    ]
                }
            ],
            "file_enums": [
                {
                    "enum_description": "The various departments at the school.",
                    "enum_full_name": "Department",
                    "enum_long_name": "Department",
                    "enum_name": "Department",
                    "enum_values": [
                        {
                            "value_description": "The maths department.",
                            "value_name": "MATHS",
                            "value_number": 1
                        },
                        {
                            "value_description": "The physics department.",
                            "value_name": "PHYSICS",
                            "value_number": 2
                        }
                    ]
                }
            ],
            "file_has_extensions": false,
            "file_extensions": [
            ]
        }
    ]
}
```

Under the top-level key "files" is a list of each processed `.proto` file. Each file object has lists of the messages, enums and extensions defined in the file, under the keys "file_messages", "file_enums" and "file_extensions", respectively. The formats of the objects held in these lists should be fairly evident from the above.

## Scalar Value Types

In case you want to present the scalar value types that Google Protocol Buffers offers as part of your documentation output, a list describing these types (taken from Google Protocol Buffers documentation) is included under the key "scalar_value_types" in the top-level object. The list has the following format:

```json
    "scalar_value_types": [
        {
            "scalar_value_cpp_type": "int64",
            "scalar_value_java_type": "long",
            "scalar_value_notes": "Always eight bytes.",
            "scalar_value_proto_type": "sfixed64",
            "scalar_value_python_type": "int/long"
        },
        {
            "scalar_value_cpp_type": "bool",
            "scalar_value_java_type": "boolean",
            "scalar_value_notes": "",
            "scalar_value_proto_type": "bool",
            "scalar_value_python_type": "boolean"
        }
    ]
```

There's one entry for each scalar value type, but the list above has been shortened for brevity.

## Available Mustache Lambdas

The tool also provides a couple of Mustache lambdas that can be useful if you're generating Markdown, HTML or DocBook:

* `{#nobr}...{/nobr}` strips CR and CRLF sequences.
* `{#p}...{/p}` wraps each blank-line separated paragraph in `<p>...</p>`.
* `{#para}...{/para}` wraps each blank-line separated paragraph in `<para>...</para>`.