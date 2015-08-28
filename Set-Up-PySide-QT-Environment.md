# Windows

## Python

For now the project supports **Python2**. Check [Python](https://www.python.org/downloads/) download page to get latest intallation file.

After install, add your Python path (python) and Python scripts path (pip, easy_install) to %PATH%, so that you could run python anywhere.

## PySide

    pip install pyside

## PySerial

    pip install pyserial

## Change pip source

For those whose `pip` is slow, try to find a good mirror, and replace the new mirror with command below:

    pip install --trusted-host $HOST_NAME -i $MIRRO_URL pyside
    pip install --trusted-host pypi.douban.com -i http://pypi.douban.com/simple pyside
    // speed of douban mirror is tested good at Shenzhen 

## QT Designer

### Check QT veriosn of PySide
    >>> import PySide.QtCore
    >>> print(PySide.QtCore.qVersion())
    4.8.5

### Download

Download matched version from [QT.io](http://www.qt.io/download-open-source/) and install.

# Ubuntu

TODO

# Test

    python --verison
    git clone https://github.com/xiongyihui/pqcom.git
    cd pqcom
    python pqcom/pqcom.py

![preview](https://github.com/xiongyihui/pqcom/blob/master/preview/pqcom.png)