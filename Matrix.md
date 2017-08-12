Logger \ Source of events | MSBuild before 15.3 (no /bl) | MSBuild 15.3 or after (with /bl) | .binlog recorded by MSBuild | .binlog recorded by StructuredLogger.dll with MSBuild before 15.3 | .binlog recorded by StructuredLogger.dll with MSBuild 15.3 or newer
--- | --- | --- | --- | --- | ---
BinaryLogger checked into MSBuild 15.3 | N/A | ✅ | `msbuild src.binlog /bl:dst.binlog` | |
BinaryLogger in StructuredLogger.dll | ✅ (minimal evaluation messages, no Preprocess) | ✅ | | |
StructuredLogger | ✅ (minimal evaluation messages, no Preprocess) | | | |
