## Update

> If you don't want to use git, you can also download the software as a ZIP file to your system! Please note, that you may need to reconfigure the Python virtualenv.

```shell
# change into cloned root directory
$ cd MicroPython-Firmware-Studio/

# pull latest changes
$ git pull
```

## Run

```shell
# change into cloned root directory
$ cd MicroPython-Firmware-Studio/

# activate Python virtualenv (macOS & Linux)
$ source venv/bin/activate

# activate Python virtualenv (Windows)
$ .\.venv\Scripts\activate

# run application
(.venv) $ python3 main.py
```

After MicroPython firmware flashing was successful you can use `rshell` to connect.

```shell
# connect to device
(.venv) $ rshell -p <PORT>
```

## Preview

> Preview: macOS
>
> ![Screenshot macOS](https://github.com/Lupin3000/MicroPython-Firmware-Studio/blob/main/img/screenshot_macos.jpg)

> Preview: Linux
> 
> ![Screenshot Linux](https://github.com/Lupin3000/MicroPython-Firmware-Studio/blob/main/img/screeshot_linux.jpg)

> Preview: Windows
> 
> ![Screenshot Windows](https://github.com/Lupin3000/MicroPython-Firmware-Studio/blob/main/img/screenshot_windows.jpg)

