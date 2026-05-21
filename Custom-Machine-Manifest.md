# Custom Machine / Custom Attack Manifest

A **custom machine** or **custom attack** in CRI4.0 is defined by a Docker image and a `manifest.json` file. The manifest declares the image name and the configurable parameters exposed as environment variables at runtime.

The same format applies to both custom machines and custom attacks.

---

## Structure

```json
{
  "image_name": "myimage:tag",
  "fields": { ... },
  "dockerFlags": [ ... ]
}
```

| Key | Type | Required | Description |
|-----|------|----------|-------------|
| `image_name` | `string` | **Yes** | Exact Docker image name and tag (e.g. `"myattack:latest"`). Must match a locally available image. Used directly as `machine[image]=` in `lab.conf`. |
| `fields` | `object` | No | Configurable parameters rendered as UI controls in the topology editor. Each field is injected as an environment variable into the container. Keys are the variable names (`UPPER_SNAKE_CASE`). |
| `dockerFlags` | `DockerFlag[]` | No | Extra flags appended to `docker run` when the container is started. |

`fields` and `dockerFlags` are both optional.

---

## Fields

`fields` is a **JSON object** where each key is the environment variable name and the value is the field definition.

```json
"fields": {
  "MY_VARIABLE": { "type": "...", "value": "..." },
  "ANOTHER_VAR":  { "type": "...", "value": "..." }
}
```

> The key is the variable name directly — there is no separate `key` property inside the field object.

### Common properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `string` | **Yes** | UI control type. One of: `"textbox"`, `"dropdown"`, `"spinbox"`, `"checkbox"`. |
| `value` | `string` | No | Default value shown in the UI when the machine is first placed on the topology. |

---

### `textbox`

A free-form text input.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `"textbox"` | **Yes** | |
| `value` | `string` | No | Default text value. Defaults to `""`. |

**Example:**
```json
"SERVER_HOST": {
  "type": "textbox",
  "value": "localhost"
}
```

---

### `dropdown`

A select input with a fixed set of options.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | `"dropdown"` | **Yes** | |
| `entries` | `string[]` | **Yes** | List of selectable options. |
| `value` | `string` | No | Default selected option. Must match one of the `entries` values. |

**Example:**
```json
"LOG_LEVEL": {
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
| `type` | `"spinbox"` | **Yes** | |
| `numericKind` | `"integer"` \| `"float"` | No | Number type. Defaults to `"integer"`. |
| `precision` | `1` – `6` | No | Decimal digits shown. Only used when `numericKind` is `"float"`. Defaults to `2`. |
| `value` | `string` | No | Default value as string (e.g. `"42"` or `"3.14"`). Defaults to `"0"`. |

**Integer example:**
```json
"WORKER_COUNT": {
  "type": "spinbox",
  "numericKind": "integer",
  "value": "4"
}
```

**Float example:**
```json
"THRESHOLD": {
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
| `type` | `"checkbox"` | **Yes** | |
| `value` | `"true"` \| `"false"` | No | Default state. Defaults to `"false"`. |

**Example:**
```json
"ENABLE_DEBUG": {
  "type": "checkbox",
  "value": "false"
}
```

---

## Docker Flags

Each object in the `dockerFlags` array appends one flag to `docker run`.

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `flag` | `string` | **Yes** | Flag name including leading dashes (e.g. `"--device"`). |
| `value` | `string` | No | Flag value. If non-empty, rendered as `flag=value`. If empty, only the flag name is appended. |

**Examples:**

```json
{ "flag": "--privileged", "value": "" }
```
→ `--privileged`

```json
{ "flag": "--device", "value": "/dev/kvm" }
```
→ `--device=/dev/kvm`

> **Note:** Kathara 3.8 does not support `docker_options` in `lab.conf`. Docker flags defined here are written to `lab.conf` but currently have no effect at runtime.

---

## Complete example

```json
{
  "image_name": "myserver:latest",
  "fields": {
    "SERVER_HOST": {
      "type": "textbox",
      "value": "0.0.0.0"
    },
    "SERVER_PORT": {
      "type": "spinbox",
      "numericKind": "integer",
      "value": "8080"
    },
    "SAMPLE_RATE": {
      "type": "spinbox",
      "numericKind": "float",
      "precision": 2,
      "value": "0.10"
    },
    "LOG_LEVEL": {
      "type": "dropdown",
      "entries": ["debug", "info", "warning", "error"],
      "value": "info"
    },
    "ENABLE_TLS": {
      "type": "checkbox",
      "value": "false"
    }
  },
  "dockerFlags": [
    { "flag": "--privileged", "value": "" },
    { "flag": "--device", "value": "/dev/net/tun" }
  ]
}
```

---

## Runtime behaviour

When a custom machine or attack is started, CRI4.0 translates the manifest into Kathara `lab.conf`:

- **Image** is set via `[image]`:
  ```
  myMachine[image]="myserver:latest"
  ```

- **Fields** with a non-empty value become `[env]` entries (fields with empty value are skipped):
  ```
  myMachine[env]="SERVER_PORT=8080"
  myMachine[env]="LOG_LEVEL=info"
  ```

- **Variables** added at runtime in the topology editor also become `[env]` entries.

- **Volumes** added at runtime in the topology editor become `[volume]` entries (source must be a directory; only one volume per machine is supported by Kathara 3.8):
  ```
  myMachine[volume]="/host/dir|/container/dir"
  myMachine[volume]="/host/dir|/container/dir|ro"
  ```

- **Environment variables** available inside the container at startup:
  - `CRI_INTERFACES` — JSON array of `{name, address}` for all network interfaces.
  - `CRI_TARGETS` — JSON array of `{name, address}` for selected target machines (attacks only).