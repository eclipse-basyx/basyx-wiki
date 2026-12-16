# Lua Transformations

A mapping without a transformation writes each source's value to the sink with the same ID. The `SourceId` and `SinkId` values must then pair one to one.

A mapping with a transformation has a `Transformation` Blob with the content type `text/plain`, which holds Lua. DataLink calls the function `aimc_main` with a table keyed by `SourceId` and expects a table keyed by `SinkId`:

```lua
function aimc_main(sources)
  local l1, l2, l3 = sources.voltageL1, sources.voltageL2, sources.voltageL3
  if l1 == nil or l2 == nil or l3 == nil then
    return {}
  end
  return { averageVoltage = (l1 + l2 + l3) / 3 }
end
```

The block editor of BaSyx Studio generates such code.

## Evaluation

DataLink runs a mapping whenever one of its sources delivers a value, with the latest value of every source. A source without a value yet, or a failing one, is `nil`. A sink whose key is missing from the result is not written in this evaluation.

If a transformation raises an error while a source is `nil`, DataLink reports no error and writes nothing until every source has a value. Every other error marks the mapping as failing, such as:

* the time limit,
* a key that is not a `SinkId`,
* a result that is not a table, or a table as a value,
* NaN or an infinite number,
* a value that does not fit its sink. Then no sink of this evaluation is written.

Evaluations of one mapping never overlap. Values that arrive during an evaluation are folded into the next one.

## Lua Version and Sandbox

DataLink runs Lua 5.1 with [gopher-lua](https://github.com/yuin/gopher-lua). Code that uses features of Lua 5.3 or later fails to compile, and the mapping is invalid. Studio warns about such code when you write Lua yourself.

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

gopher-lua can not limit the memory of tables and strings that a script allocates. Only those who may write AIMC submodels, or call the admin API with the `datalink-device` role, can supply Lua.

## Sinks

A sink must be a `Property`. Other kinds, such as `Range` or `MultiLanguageProperty`, make the mapping invalid. The value is converted to the sink's `valueType`. An `xs:double` sink takes any number. An `xs:int` sink takes only a whole number in its range.

`tostring` and the string functions write numbers with 14 significant digits, as Lua 5.1 does, so `tostring(0.1 + 0.2)` gives `0.3`.

## Trying a Mapping

`POST /dry-run` of the admin API takes a mapping in the AAS JSON format, reads each source once, runs the transformation and returns what each sink would get. Nothing is written. BaSyx Studio uses it before you save a mapping. See [Admin API and Observability](./observability.md).

## Next

If a transformation fails, see [Troubleshooting](./troubleshooting.md#an-evaluation-or-a-write-fails).
