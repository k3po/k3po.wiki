Before reading this you may want to become familiar with the [generic K3PO scripting language](Scripting% Language)

File transport provides a way to read and write file contents by memory-mapping the file.

## Connects

To script in file simply change the scheme on the `connect`
```
connect file:src/test/foo.dat
connected
```

or

```
connect file:///tmp/foo.dat
connected
```

The file uri can be relative or absolute. If the file uri is relative, it is resolved against the current directory and then the resolved uri is used to open the file. If the file uri is absolute, it is used to open the file.

## Sample script

The following script verifies the contents of an existing file.

```
connect file:src/file/read.from.existing.file.dat
        option mode r
connected

read "Hello World"
read "Hello World1"
```

## Reference

### Connect Options

There are two connect options that can be specified to process the file. They are mode and size options.

The mode option specifies the access mode in which a file is to be opened. This corresponds to passing mode parameter to Java's RandomAccessFile API. If the option is not specified, the "rw" mode is the default value.
* "r"  - Open for reading only. Invoking any of the write operations in the script would fail.
* "rw" - Open for reading and writing. If the file does not already exist then an attempt will be made to create it.

For e.g.: Opens an existing file
```
connect file:src/file/read.from.existing.file.dat
        option mode r
connected
```

The size option specifies the size of the region to be mapped directly into memory. If the option is not specified, the entire file is mapped into memory.

For e.g.: The first 256 bytes of the file are mapped
```
connect file:target/k3po/echo.back.to.sender.dat
        option size 256
        option mode rw
connected
```

### Read/Write Options

The offset option can be used with read and write operations and it specifies file-pointer offset. The read and write offset are independent file-pointer offsets.

For e.g., to read from offset 128 :
```
read option offset "128"
read "Hello, world"
```

For e.g., to write in the file at offset 64 :
```
write option offset "64"
write "Hello, world"
```
