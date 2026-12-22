# Transformations

A mapping without a transformation writes each source's value to the target with the same ID. When a value needs to change on the way, such as a unit, an average of several sources or a status text from a code, the mapping gets a transformation.

You build a transformation in BaSyx Studio with blocks. Studio turns the blocks into Lua and stores the Lua in the AIMC. DataLink runs that Lua. You write Lua yourself only for what the blocks do not cover.

## Build a Transformation with Blocks

Open the mapping in the *Mappings* view of the asset interfaces app. There are two ways to add a block:

* *Add block* above the graph adds a block that you then wire.
* A right click on the wire between a source and a target, then *Insert block*, puts the block on that wire. Studio keeps the wiring.

```{figure} images/studio-block-picker.png
:alt: The Add block menu of BaSyx Studio's mapping graph with the families Values and Math, listing blocks such as Fixed value, Map values, Combine, Scale, Calculate, Convert unit and Round

The blocks Studio offers, grouped by family.
```

Select a block to open its settings on the right. The settings show which source or block feeds each input, and the values of the block itself, such as a factor and an offset:

```{figure} images/studio-block-scale.png
:alt: A Scale block between the PM-200 source Active power and its target, with the settings panel showing the input power_total, the factor 0.001 and the offset 0

A Scale block that turns the active power from W into kW.
```

The blocks come in these families:

| Family | Blocks |
|---|---|
| Values | fixed value, map values, change type |
| Math | combine (sum, average, minimum, maximum, largest deviation from the average, all, any, count of true inputs), scale, calculate, convert unit, round, limit, absolute value |
| Logic | compare, invert, if then else, fallback |
| Text | template, part of text, split, trim, upper or lower case, contains, starts or ends with, replace, length |
| JSON | read JSON, get a value by its path, build an object, write JSON |
| Registers and bytes | Modbus registers as int16, uint16, int32, uint32 or float32, a bit of an integer, hex text as a number |
| Code | Lua function: your own Lua for one step |

The Lua function block holds the body of a function. Its inputs are `in1`, `in2` and so on, and what it returns is the block's value, such as `return math.max(in1, in2) - in3`. The rest of the mapping stays in blocks.

A block computes only while its inputs have values. So a target whose blocks need a source without a value is not written, and the other targets still are.

*Test* runs the transformation in your browser with values you type in. *Run with live data* asks DataLink to read the sources once and shows what each target would get, without writing. [Connect Your First Asset](./first_asset.md#6-compute-a-value) shows both.

## The Lua Behind the Blocks

The view *Transformation (Lua)* shows the code that Studio generated. The first lines hold the blocks themselves, so Studio can show them again when you open the mapping:

```{figure} images/studio-block-lua.png
:alt: The Transformation (Lua) view of a mapping, marked Written by blocks, with the generated Lua code starting with a comment that holds the blocks as JSON

The Lua that Studio generates from the Scale block.
```

You can change the code there. Then the blocks no longer match it: *Back to blocks* drops your change, or you keep the Lua, which the graph shows as one node from then on.

Lua you write yourself defines the function `aimc_main`. DataLink calls it with a table keyed by `SourceId` and expects a table keyed by `SinkId`:

```lua
function aimc_main(sources)
  local l1, l2, l3 = sources.voltage_l1, sources.voltage_l2, sources.voltage_l3
  if l1 == nil or l2 == nil or l3 == nil then
    return {}
  end
  return { voltage_average = (l1 + l2 + l3) / 3 }
end
```

In the AIMC, the transformation is the Blob `Transformation` with the content type `text/plain`.

## Evaluation

DataLink runs a mapping whenever one of its sources delivers a value, with the latest value of every source. A mapping that writes to devices runs only when a source value changed, and sends nothing for the first values after a start (see [writing to assets](./writing.md#what-datalink-writes)). A source without a value yet, or a failing one, is `nil`. A sink whose key is missing from the result is not written in this evaluation.

If a transformation raises an error while a source is `nil`, DataLink reports no error and writes nothing until every source has a value. Every other error marks the mapping as failing, such as:

* the time limit,
* a key that is not a `SinkId`,
* a result that is not a table, or a table as a value,
* NaN or an infinite number,
* a value that does not fit its AAS sink. Then no sink of this evaluation is written.

Evaluations of one mapping never overlap. Values that arrive during an evaluation are folded into the next one.

## Lua Version and Sandbox

DataLink runs Lua 5.1 with [gopher-lua](https://github.com/yuin/gopher-lua). The Lua that blocks generate runs on 5.1. Code you write yourself with features of Lua 5.3 or later fails to compile, and the mapping is invalid. Studio warns about such code. Its *Test* runs Lua 5.4 in the browser, so a test can pass for code that DataLink refuses.

Each evaluation runs in a new Lua state, so no global variable carries state from one evaluation to the next. Transformations are stateless, as AIMC requires.

Only the libraries `base`, `string`, `table` and `math` are available. `dofile`, `loadfile`, `load`, `loadstring`, `require`, `module`, `collectgarbage` and `print` are removed. `io`, `os`, `package`, `debug` and `coroutine` are not available.

| Limit | Value |
|---|---|
| Time per evaluation | `lua.timeout`, 100 ms by default |
| Call depth | `lua.callStackSize`, 256 by default |
| Value stack | `lua.registryMaxSize`, 65536 by default |
| Size of a transformation | 64 KiB |
| Output of `string.rep`, `string.gsub`, `string.format`, `table.concat` | 1 MiB per call |
| Pattern length | 4 KiB, at most 32 captures |

### Memory

DataLink up to 0.3.0 does not limit the memory of a transformation. A script that makes a string or a table longer without end can stop DataLink, and all mappings with it.

Later versions run transformations in up to `lua.workers` processes of their own, which they start when needed. On Linux, and so in the container image, each can take `lua.memoryLimitMiB` more than an idle one, 128 MiB by default. A transformation that needs more fails with an error that names the limit. Only its mapping is `failing`, and the others go on. The same limit applies to dry runs.

If you limit the memory of the container, leave room for DataLink itself and for the workers. Each worker can take `lua.memoryLimitMiB` and about 30 MiB. With the defaults and 4 CPUs, that is up to about 630 MiB. With less, the kernel can end a worker before it reaches its limit, and Kubernetes then usually restarts the whole container. An idle worker takes about 10 to 30 MiB after small transformations, and keeps more after one that needed more. For a small container, set a lower limit and fewer workers:

```yaml
lua:
  workers: 2
  memoryLimitMiB: 32
```

A transformation waits while all workers are busy. The wait does not count towards `lua.timeout`.

Only those who may write AIMC submodels, or call the admin API with the `datalink-device` role, can supply Lua. Give these rights only to people you trust with it.

## Sinks

A sink must be a `Property` or a device property (see [writing to assets](./writing.md)). Other kinds, such as `Range` or `MultiLanguageProperty`, make the mapping invalid. The value is converted to the sink's `valueType`. An `xs:double` sink takes any number. An `xs:int` sink takes only a whole number in its range. With a transformation, a value that does not fit an AAS sink fails the whole evaluation; without one, each pair is written on its own.

For a device sink, the value is converted to the AID property's `type` and checked against its `min_max` and `enum`. A value that does not fit is refused for that sink alone. In a mapping that writes in order, the refusal also ends the sequence.

`tostring` and the string functions write numbers with 14 significant digits, as Lua 5.1 does, so `tostring(0.1 + 0.2)` gives `0.3`.

## Trying a Mapping

*Run with live data* in Studio calls `POST /dry-run` of the admin API. It takes a mapping in the AAS JSON format, reads each source once, runs the transformation in DataLink and returns what each sink would get. Nothing is written. Unlike *Test*, it runs the same Lua 5.1 as the stored mapping. See [Admin API and Observability](./observability.md).

## Next

If a transformation fails, see [Troubleshooting](./troubleshooting.md#an-evaluation-or-a-write-fails).
