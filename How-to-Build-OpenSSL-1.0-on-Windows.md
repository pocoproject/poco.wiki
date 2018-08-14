In order to build OpenSSL on Windows for use with POCO using Visual Studio 2015, follow these steps:

Note: this covers OpenSSL 1.0. For OpenSSL 1.1, see here (coming soon).

# Set Up Prerequisites

Download and install the following software packages:

* [7-Zip](http://www.7-zip.org/) to unpack the OpenSSL source code archive (.tar.gz)
* Perl ([ActiveState](https://www.activestate.com/activeperl/downloads)) in order to build OpenSSL

# Get OpenSSL Sources

* Get the OpenSSL sources from the [OpenSSL Downloads Page](https://www.openssl.org/source/).
* Unpack the source code package (openssl-1.0.2o.tar.gz) using 7-zip. This is a two-step process. First,
  expand the GZip-compressed _.tar.gz_, then unpack the _openssl-1.0.2o.tar_ file, resulting in a directory named
  _openssl-1.0.2o_.

# Build OpenSSL Libraries (32 bit)

Launch a _VS2015 x86 Native Tools Command Prompt_ and _cd_ into the _openssl-1.0.2o_ directory. Then run the following commands below.

Note: each configuration (static, DLL, 32-bit, 64-bit) must be built in a **fresh** directory.

## Configure OpenSSL

Configure OpenSSL to be installed into _C:\OpenSSL-Win32_. You can of course also specify a different directory.
 
```
> perl Configure VC-WIN32 no-asm --prefix=C:\OpenSSL-Win32
> ms\do_ms
```

## Build OpenSSL Libraries (static)

```
> nmake -f ms\nt.mak 
```

## Install OpenSSL Libraries (static)

This will install the libraries, executables and header files into the directory specified in the Configure step.

```
> nmake -f ms\nt.mak install
```

## Build OpenSSL Libraries (DLL)

```
> nmake -f ms\ntdll.mak 
```

## Install OpenSSL Libraries (DLL)

This will install the libraries, executables and header files into the directory specified in the Configure step.

```
> nmake -f ms\ntdll.mak install
```

Congratulations, you have successfully built OpenSSL.

# Build OpenSSL Static Libraries (64 bit)

Launch a _VS2015 x64 Native Tools Command Prompt_ and _cd_ into a **freshly extracted** the _openssl-1.0.2o_ directory. Then run the commands below.

## Configure OpenSSL

Configure OpenSSL to be installed into _C:\OpenSSL-Win64_. You can of course also specify a different directory.
 
```
> perl Configure VC-WIN64A no-asm --prefix=C:\OpenSSL-Win64
> ms\do_win64a
```

## Build OpenSSL Libraries (static)

```
> nmake -f ms\nt.mak 
```

## Install OpenSSL Libraries (static)

This will install the libraries, executables and header files into the directory specified in the Configure step.

```
> nmake -f ms\nt.mak install
```

## Build OpenSSL Libraries (DLL)

```
> nmake -f ms\ntdll.mak 
```

## Install OpenSSL Libraries (DLL)

This will install the libraries, executables and header files into the directory specified in the Configure step.

```
> nmake -f ms\ntdll.mak install
```