The qemu guest exposes a protocol that is used internally as an interface to execute code within the vm.

## POST /execute

Compiles and runs code in the vm. The request blocks until the run completes.

### JSON Request Fields

Name      | Type   | Description
--------- | ------ | -------------------------------------------------
`backend` | string | The backend to execute this with.
`options` | hash   | Backend-specific options.
`files`   | hash   | Input files are created in a temporary location.
`compile` | hash   | Settings for the compilation stage.
`run`     | hash   | Settings for the execution stage.

#### files

Name         |         | Type   | Description
------------ | ------- | ------ | ---------------------------------------------------------
`<filename>` |         | string | Filename (including directories) this is referring to.
             | `data`  | string | Contents in plaintext.

#### compile

Name   | Type  | Description
------ | ----- | ---------------------------------------------------------
`env`  | hash  | Environment variables to set.
`argv` | array | Command and arguments.

#### run

Name   | Type  | Description
------ | ----- | ---------------------------------------------------------
`env`  | hash  | Environment variables to set.
`argv` | array | Command and arguments.

### Example Request

```
{
  "backend": "gcc",
  "options": {},
  "files": {
    "main.c": {
      "data": "#include<stdio.h>\nint main() {\n  printf("test\\n");\n  return 0;\n}\n"
    }
  },
  "compile": {
    "argv": ["gcc", "-O3", "main.c"]
  },
  "run": {
    "argv": ["./a.out"]
  }
}
```