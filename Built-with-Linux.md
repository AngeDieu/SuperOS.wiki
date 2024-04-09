## Ubuntu
apt-get install build-essential git imagemagick libx11-dev libxext-dev libfreetype6-dev libpng-dev libjpeg-dev pkg-config gcc-arm-none-eabi binutils-arm-none-eabi
git clone https://github.com/AngeDieu/superOS.git
cd superOS

### simulator
- linux: make PLATFORM=simulator
- windows: sudo apt install mingw-w64 && make PLATFORM=simulator TARGET=windows
- 3ds: setup: wget https://apt.devkitpro.org/install-devkitpro-pacman && chmod +x ./install-devkitpro-pacman && sudo ./install-devkitpro-pacman
dpk-pacman -S 3ds-dev
export DEVKITPRO="/opt/devkitpro" && export DEVKITARM="/opt/devkitpro/devkitARM" && export PATH="$PATH:/opt/devkitpro/tools/bin"
make PLATFORM=simulator TARGET=3ds // epsilon.3dsx or epsilon.cia