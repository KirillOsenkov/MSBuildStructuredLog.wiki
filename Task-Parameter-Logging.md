A good example is the Hash task that only takes the ItemSpec into account, so it makes sense to not log item metadata, it's just noise, slows our builds down and inflates log sizes.

### Hash
 * **ItemsToHash** LogItemMetadata=false

### WriteLinesToFile
 * **Lines** LogItemMetadata=false

### FindUnderPath
 * **Files** LogItemMetadata=false
 * **InPath** LogItemMetadata=false
 * **OutOfPath** Log=false

### RemoveDuplicates
 * **Inputs** Log=false
 * **Filtered** LogItemMetadata=false

### ConvertToAbsolutePath
 * **Path** Log=false
 * **AbsolutePaths** LogItemMetadata=false

### Copy
 * **SourceFiles** LogItemMetadata=false
 * **DestinationFiles** LogItemMetadata=false
 * **CopiedFiles** LogItemMetadata=false

### GenerateResource
 * **FilesWritten** LogItemMetadata=false