(planning document)

The dispatcher runs as a HTTP service within the qemu vm, its a generic backend to run programs and receiving their responses through a REST interface. The dispatcher in general is blocking requests until the response is available so make sure to setup timeouts carefully.

## `POST /execute`

Will execute commands and return their response.

* creates a temporary directory
* write files specified in the request
* execute commands
    * as a different non-privileged user
    * with the working directory changed to temp
    * with the specified environment variables merged
* respond with the collected stderr/stdout and return code

If the client or something else terminates the HTTP connection spawned commands will be forcibly stopped.

### Request

Property | Type | Default | Description
---- | ---- | ---- | ----
`command` | mixed | | Specify a `string` that is executed as a shell command or a `array` of such shell commands that are executed in order.
`environ` | object | | Environment variables to execute with.
`output.join` | boolean | true | Joins the output (stdout/stderr/retcode) of all executed commands together, any return code unlike 0 will take precedence.
`output.type` | string | "plaintext" | Specify encoding used in the OutputObjects.
`files` | object | | Object of filename, input object pairs that are written before execution. Filenames are relative to the temporary directory.

## `GET /session`
## `GET /session/{sessionId}`
## `POST /session/{sessionId}`
## `DELETE /session/{sessionId}`

## InputObject

You may provide input data for STDIN or files in UTF-8 encoded plaintext or Base64 binary.

Property | Type | Default | Description
---- | ---- | ---- | ----
`type` | string | `"plaintext"` | Input encoding `plaintext` or `base64`.
`data` | string | | Input content in the encoding specified.

### Examples

```
{
    "type": "plaintext",
    "data": "print('Hello World')"
}
```

The default value of type is `plaintext` so you may omit it:

```
{
    "data": "print('Hello World')"
}
```

```
{
    "type": "base64",
    "data": "sOmEBaSe64=="
}
```

## OutputObject

You may request a specific output encoding in your request.

Property | Type | Default | Description
---- | ---- | ---- | ----
`type` | string | `"plaintext"` | Output encoding `plaintext` or `base64`.
`data` | string | | Output content in the encoding specified.

### Examples

```
{
    "type": "plaintext",
    "data": "Hello World\n"
}
```

```
{
    "type": "base64",
    "data": "sOmEBaSe64=="
}
```