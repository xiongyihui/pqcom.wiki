To package pqcom (a python program) into a stand-alone executable, [PyInstaller](http://www.pyinstaller.org/) is used here.

## Requirements
+ [pywin32](http://sourceforge.net/projects/pywin32/files/pywin32/)

  Download pywin32's executable installer and install it

+ pyinstaller

  `pip install pyinstaller`

+ [ Microsoft Visual C++ 2008 Redistributable Package](http://www.microsoft.com/en-hk/download/details.aspx?id=29)

## Package
```
cd /path/to/pqcom
pyinstaller pqcom.spec
```

## Troubleshooting
+ if pqcom.exe exits with error `x86_Microsoft.VC90.CRT_* not found`, it's [Microsoft Visual C++ 2008 Redistributable Package](http://www.microsoft.com/en-hk/download/details.aspx?id=29) doesn't install
