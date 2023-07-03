Tout d'abord, téléchargez MSYS2 depuis [msys2.org](https://www.msys2.org/) et installez-le.

Puis, ouvrez un terminal (par exemple UCRT64) et installez les différentes dépendance:

```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-freetype mingw-w64-x86_64-pkg-config mingw-w64-x86_64-libusb git make python mingw-w64-x86_64-arm-none-eabi-toolchain
echo "export PATH=/mingw64/bin:$PATH" >> .bashrc
```

This is enouth to compile Upsilon for the device and windows and linux simulator.

To compile Epsilon you need to install more packages:
```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-freetype mingw-w64-x86_64-pkg-config mingw-w64-x86_64-libusb make mingw-w64-x86_64-python3 mingw-w64-x86_64-libjpeg-turbo mingw-w64-x86_64-libpng mingw-w64-x86_64-imagemagick mingw-w64-x86_64-librsvg mingw-w64-x86_64-inkscape mingw-w64-x86_64-python3-pip mingw-w64-x86_64-python-lz4
pip install pypng stringcase
```


For the web simulator, you need to setup emsdk environment:
```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install 1.40.1
./emsdk activate 1.40.1
source emsdk_env.sh
```