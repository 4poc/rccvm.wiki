## POST /execute

Compiles and runs code in the vm.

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
