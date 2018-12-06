This is a very small command-line program for spliting a single huge ULS file for multiple small parts.
[Download](https://github.com/bpostaci/SharePointTools/releases/download/1.0/ULS-Splitter-Release.rar)

![](https://github.com/bpostaci/SharePointTools/blob/master/ULS-Splitter.PNG)


ULS-Spliter 1.0.0.0
Copyright c  2018
ERROR(S):
Required option 'o, open' is missing.
USAGE:
Split an ULS file for 200 MB parts:
ULS-Spliter --open z:\uls\uls.log --size 200

Parameters:
  -o, --open      Required. the path of the uls file for split

  -t, --target    the target path (default: $filepath\Split)

  -s, --size      (Default: 100) the split size in MB

  --help          Display this help screen.

  --version       Display version information.

[Download](https://github.com/bpostaci/SharePointTools/releases/download/1.0/ULS-Splitter-Release.rar)