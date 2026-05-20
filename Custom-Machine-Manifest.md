# Custom Machine Manifest

A **custom machine** in CRI4.0 is defined by two things: a Docker image and a `manifest.json` file. The manifest describes the machine's configurable parameters (exposed as environment variables at runtime) and any extra Docker flags to pass when the container is started.

---

## Structure

```json
{
  "name": "My Machine",
  "fields": [ ... ],
  "dockerFlags": [ ... ]
}
```

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `name` | `string` | **Yes** | Display name of the machine as it appears inside the platform (template list, topology editor). |
| `fields` | `Field[]` | No | Ordered list of configurable parameters rendered as UI controls in the topology editor. Each field is injected as an environment variable into the container. |
| `dockerFlags` | `DockerFlag[]` | No | Extra flags appended to `docker run` when the container is started. |

`fields` and `dockerFlags` are both optional — a manifest with only `dockerFlags` and no `fields` is valid, and vice versa.

---

## Fields

Each object in the `fields` array defines one configurable parameter.

### Common properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `key` | `string` | **Yes** | Environment variable name injected into the container (e.g. `"MY_PARAM"`). Should be `UPPER_SNAKE_CASE`. |
| `type` | `string` | **Yes** | UI control type. One of: `"textbox"`, `"dropdown"`, `"spinbox"`, `"checkbox"`. |
| `value` | `string` | No | Default value shown in the UI when the machine is first placed on the topology. |

---

### `textbox`

A free-form text input.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `key` | `string` | **Yes** | Environment variable name. |
| `type` | `"textbox"` | **Yes** | |
| `value` | `string` | No | Default text value. Defaults to `""`. |

**Example:**
```json
{
  "key": "SERVER_HOST",
  "type": "textbox",
  "value": "localhost"
}
```

---

### `dropdown`

A select input with a fixed set of options.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `key` | `string` | **Yes** | Environment variable name. |
| `type` | `"dropdown"` | **Yes** | |
| `entries` | `string[]` | **Yes** | List of selectable options. Must contain at least one entry. |
| `value` | `string` | No | Default selected option. Must match one of the `entries` values. Defaults to `""` (no selection). |

**Example:**
```json
{
  "key": "LOG_LEVEL",
  "type": "dropdown",
  "entries": ["debug", "info", "warning", "error"],
  "value": "info"
}
```

---

### `spinbox`

A numeric input. Supports integer and floating-point modes.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `key` | `string` | **Yes** | Environment variable name. |
| `type` | `"spinbox"` | **Yes** | |
| `numericKind` | `"integer"` \| `"float"` | No | Number type. Defaults to `"integer"`. Integer mode enforces step = 1. |
| `precision` | `1` – `6` | No | Number of decimal digits shown. Only used when `numericKind` is `"float"`. Defaults to `2`. |
| `value` | `string` | No | Default numeric value as a string (e.g. `"42"` or `"3.14"`). Defaults to `"0"`. |

**Integer example:**
```json
{
  "key": "WORKER_COUNT",
  "type": "spinbox",
  "numericKind": "integer",
  "value": "4"
}
```

**Float example:**
```json
{
  "key": "THRESHOLD",
  "type": "spinbox",
  "numericKind": "float",
  "precision": 3,
  "value": "0.750"
}
```

---

### `checkbox`

A boolean toggle rendered as a switch. The environment variable receives the string `"true"` or `"false"`.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `key` | `string` | **Yes** | Environment variable name. |
| `type` | `"checkbox"` | **Yes** | |
| `value` | `"true"` \| `"false"` | No | Default state. Defaults to `"false"`. |

**Example:**
```json
{
  "key": "ENABLE_DEBUG",
  "type": "checkbox",
  "value": "false"
}
```

---

## Docker Flags

Each object in the `dockerFlags` array appends one flag to `docker run`.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `flag` | `string` | **Yes** | The flag name, including leading dashes (e.g. `"--device"`, `"--privileged"`). |
| `value` | `string` | No | The flag value. If non-empty, the flag is rendered as `flag=value`. If empty or omitted, only the flag name is appended. |

**Examples:**

```json
{ "flag": "--privileged", "value": "" }
```
→ appended as `--privileged`

```json
{ "flag": "--device", "value": "/dev/kvm" }
```
→ appended as `--device=/dev/kvm`

---

## Complete example

```json
{
  "name": "My Custom Server",
  "fields": [
    {
      "key": "SERVER_HOST",
      "type": "textbox",
      "value": "0.0.0.0"
    },
    {
      "key": "SERVER_PORT",
      "type": "spinbox",
      "numericKind": "integer",
      "value": "8080"
    },
    {
      "key": "SAMPLE_RATE",
      "type": "spinbox",
      "numericKind": "float",
      "precision": 2,
      "value": "0.10"
    },
    {
      "key": "LOG_LEVEL",
      "type": "dropdown",
      "entries": ["debug", "info", "warning", "error"],
      "value": "info"
    },
    {
      "key": "ENABLE_TLS",
      "type": "checkbox",
      "value": "false"
    }
  ],
  "dockerFlags": [
    { "flag": "--privileged", "value": "" },
    { "flag": "--device", "value": "/dev/net/tun" }
  ]
}
```

---

## Runtime behaviour

When a custom machine is started, CRI4.0 translates the manifest into Kathara lab configuration:

- Each field with a non-empty value becomes an `[env]` entry in `lab.conf`:
  ```
  myMachine[env]="SERVER_PORT=8080"
  myMachine[env]="LOG_LEVEL=info"
  ```
  Fields whose value is empty are skipped.

- Docker flags are joined and written as `[docker_options]`:
  ```
  myMachine[docker_options]="--privileged --device=/dev/net/tun"
  ```

- The machine's Docker image is set via `[image]`:
  ```
  myMachine[image]="my-custom-image:latest"
  ```