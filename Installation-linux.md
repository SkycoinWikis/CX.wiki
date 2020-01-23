![CX](../../Images/blob/master/headers/cx.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**CX**](./) » **GETTING STARTED** » **INSTALLATION LINUX**

# CX Installation on Linux
You have got two options to install CX on Linux.
1. [Binary Releases](#binary-releases) - Fast and safe Installation
2. [Compiling from Source](#compiling-from-source) - better to customize your cx-options

## Binary Releases

1. Download the latest version of cx from https://github.com/SkycoinProject/cx/releases

2. Unzip into the destination folder you want to have your CX-files.

3. Setup the Environmental Variable $PATH so it knows your destination folder.

## Compiling from Source

1. Make sure you have got **go1.10+** installed. If not follow [these installation instructions](./Installation-go).

2. Download CX's respository with:

```bash
go get github.com/SkycoinProject/cx/cx/...
```

3. Navigate to CX's repository and run:

```bash
make install
```

4. Test your installation by running:

```bash
make test
```

If you intend to develop games with CX test by running:

```bash
make test-full
```

5. To update your CX-Installation just run `make install` again.

## Hello, World!

> TODO

## Next Step

The next step should be to search for a tool/development environment that fits you to code as easy as possible. Have a look into [Programming Tools](./#programming-tools) to find and setup your favorite Code Editor.