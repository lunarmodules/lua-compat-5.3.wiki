### `lua_dump`

Lua 5.3 adds an extra parameter to `lua_dump` to request stripping of
debug information in the bytecode. The compatiblity implementation
also accepts that extra arguments, but the bytecode is never stripped.
