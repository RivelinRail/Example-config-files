# Configuration files

## Intro

The behavior of the PRT300 during a test is controlled by a configuration file.  
These files use JavaScript object notation and have the `.json` extension.  
The configuration files expose many options for operation of the device.

The file is structured as shown below; there are three top‑level objects: `meta`, `after`, and `runs`:

```json
{ "meta": { ... }, "after": { ... }, "runs": [ ... ] }
```

## Meta

The `meta` object contains metadata about the test.  
The valid keys, what they control, and their expected value types are listed below:

| Key         | Function                                           | Type                      | Example                                        |
| ----------- | -------------------------------------------------- | ------------------------- | ---------------------------------------------- |
| `tag_name`  | The display name of the tags on the results screen | String                    | `"Rail position"`                              |
| `tags`      | The available tags on the results screen           | Array of strings          | `["inner_1", "inner_2", "outer_1", "outer_2"]` |
| `data_rate` | The data rate in Hz                                | Integer (100 max/default) | `100`                                          |
| `repeats`   | Number of times the entire test is repeated        | Integer (default 1)       | `2`                                            |

### Example section

```json
"meta": {
    "tag_name": "Rail position",
    "tags": ["inner_1", "inner_2", "outer_1", "outer_2"],
    "data_rate": 100,
    "repeats": 2
}
```

## After

The `after` section controls what happens after the runs.  
If this object contains `"reference"`, a reference measurement is calculated.  
If it contains `"show"` or is missing, the data are shown on the results screen.

### After: Show (default)

| Key         | Function                                              | Type                | Example |
| ----------- | ----------------------------------------------------- | ------------------- | ------- |
| `mean_type` | Controls the type of mean shown on the results screen | Integer (default 0) | `0`     |

Valid `mean_type` values:

1.  Show result for each run (`N × M`) — default
2.  Average over repeats (`N`)
3.  Average over all runs (`1`)

#### Example section

```json
"after": {
    "show": {
        "mean_type": 1
    }
}
```

## After: Reference

| Key                   | Function                                                               | Type             | Example                                        |
| --------------------- | ---------------------------------------------------------------------- | ---------------- | ---------------------------------------------- |
| `normal_std`          | Maximum normal force standard deviation                                | Float (required) | `2.0`                                          |
| `tf_offset_intercept` | Maximum absolute tangential force offset between opposite directions   | Float (required) | `1.0`                                          |
| `tf_offset_slope`     | Maximum fractional tangential force offset between opposite directions | Float (required) | `0.02`                                         |
| `coefficients`        | Coefficients for expected friction calculation                         | Array of objects | `[{"c":0.05,"err":0.02}, {"c":0.5,"err":0.1}]` |

The maximum offset (difference in runs completed in different directions) is calculated as:

$Offset_{max}= Offset_{intercept}+F_{t mean}* Offset_{slope}$

Where $F_{t mean}$  Is the average tangential force for that run tag.

Coefficient object fields:

| Key    | Function               | Type             | Example |
| ------ | ---------------------- | ---------------- | ------- |
| `err`  | Max absolute deviation | Float (required) | `0.02`  |
| `c`    | Constant term          | Float (required) | `0.05`  |
| `h`    | Humidity term          | Float            |         |
| `tr`   | Rail temperature term  | Float            |         |
| `htr` | Mixed term             | Float            |         |

Expected friction coefficient:

$\mu_{expected} = c + h·H + tr·T + htr·H·T$

In which $H$ is the humidity at the end of the test and $T$ is the rail temperature at the end of the test, all other values are the coefficient values from the table above.

Reference coefficients correspond to runs having the same `internal_tag` index.  
Maximum 6 sets allowed, 2 are displayed in full after a reference measurement.

#### Example section

```json
"after": {
    "reference": {
        "normal_std": 2.0,
        "tf_offset_slope": 0.02,
        "tf_offset_intercept": 1.0,
        "coefficients": [
            {
                "c": 0.05,
                "err": 0.02
            },
            {
                "c": 0.5,
                "err": 0.1
            }
        ]
    }
}
```

## Runs

The `runs` section defines what runs are carried out during the test.  
It is a list of run objects:

| Key            | Function                                            | Type                       | Example  |
| -------------- | --------------------------------------------------- | -------------------------- | -------- |
| `internal_tag` | Internal tag for reference measurements (not saved) | Integer (default −1)       | `0`      |
| `run_type`     | Behavior type of the run                            | Integer (default 0)        | `1`      |
| `save_data`    | Suppress data saving                                | Boolean (default true)     | `false`  |
| `log_summary`  | Suppress summary logging                            | Boolean (default true)     | `false`  |

### Run types

*   **RUN** – normal run (apply force, move, collect data)
*   **WAIT** – wait for a time
*   **HOME\_ALL** – home all axes
*   **HOME\_NORMAL** – home the normal axis
*   **HOME\_TANGENTIAL** – home the tangential axis
*   **MOVE\_TANGENTIAL** – move tangential axis
*   **REPEAT\_BLOCK** – repeat a set of runs a certain number of times

### RUN

| Key            | Function                    | Type                       | Example  |
| -------------- | --------------------------- | -------------------------- | -------- |
| `normal_force` | Set normal force            | Array of floats (required) | `[100]`  |
| `angle`        | Set angle                   | Array of floats (required) | `[1,30]` |
| `speed`        | Set speed                   | Array of floats (required) | `[200]`  |
| `interpolate`  | Interpolate values over run | Boolean (default false)    | `true`   |
| `direction`    | Direction indicator         | Integer (default −1)       | `-1`     |
| `distance`     | Distance in mm              | Float                      | `100`    |
| `reverse`      | Add reverse run             | Boolean (default false)    | `true`   |

Directions:

*   `-1` = the opposite of the direction of the last run, starting away from the screen side limit switch
*   `0` = toward screen‑side limit switch
*   `1` = away from screen‑side limit switch

### WAIT

| Key       | Function          | Type               | Example |
| --------- | ----------------- | ------------------ | ------- |
| `time_ms` | Time to wait (ms) | Integer (required) | `5000`  |

### MOVE\_TANGENTIAL

| Key        | Function                               | Type             | Example |
| ---------- | -------------------------------------- | ---------------- | ------- |
| `position` | Distance from screen‑side limit switch | Float (required) | `150.0` |

### REPEAT\_BLOCK

| Key     | Function          | Type                 | Example   |
| ------- | ----------------- | -------------------- | --------- |
| `count` | Number of repeats | Integer (required)   | `5`       |
| `runs`  | Runs to repeat    | Array of run objects | (various) |

## Example sections

### Example 1
A simple test which runs at `100N` of normal force, `30mrad` of angle (equivalent to `3%` slip) and `200mm/s`. This could be repeated using the repeats key in the meta section.

```json
"runs":[
    {
        "normal_force": [100],
        "angle": [30],
        "speed": [200]
    }
]
```

### Example 2

A naive run to generate creep curve type data, note that this run will confound set angle and location on the rail.

```json
"runs":[
    {
        "normal_force": [100],
        "angle": [5, 30],
        "interpolate": true,
        "speed": [200]
    }
]
```

### Example 3
A reference measurement run list taking a single measurement in each direction for a split bar reference sample (this is the minimum acceptable run list for a reference measurement):

```json
"runs":[
    {
        "normal_force": [100],
        "angle": [30],
        "speed": [100],
        "distance": 130.0,
        "direction": 1,
        "internal_tag": 0,
        "reverse": true
    },
    { "run_type": 3 },
    {
        "run_type": 5,
        "position": 160.0,
        "save_data": false,
        "log_summary": false
    },
    {
        "normal_force": [100],
        "angle": [30],
        "speed": [100],
        "distance": 130.0,
        "direction": 1,
        "internal_tag": 1,
        "reverse": true
    },
    { "run_type": 3 }
]
```