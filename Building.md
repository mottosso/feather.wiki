On Ubuntu 14.04

**Requirements**

- Qt 5.5+
 
 ```bash
sudo apt-add-repository ppa:beineri/opt-e.qt55-trusty
sudo apt-get update
sudo apt-get install qt-latest
sudo apt-get install qtcreator-latest  # Optional
```
- CMake 3.2+
  
 ```bash
sudo add-apt-repository ppa:george-edison55/cmake-3.x
sudo apt-get update
sudo apt-get install cmake
```

- Boost 1.52+

  ```bash
sudo apt-get install libboost-all-dev
```

### Building

```bash
git clone https://github.com/feather3d/feather.git
git clone https://github.com/feather3d/feather-plugins.git
git clone https://github.com/feather3d/feather-ui.git
```

At the time of this writing, there are a few things to do before a successful build.

```bash
cd feather
# Append missing directory.
cp -r src/lib/qml/shaders/vert/* src/lib/qml/shaders/geom
# Disable one of the CMakeLists.txt files
nano assets/images/CMakeLists.txt
```

```bash
set(CMAKE_INCLUDE_CURRENT_DIR ON)

# INSTALL

FILE(GLOB IMAGE_FILES "*")

# Comment out this line
INSTALL(FILES ${IMAGE_FILES} DESTINATION /usr/local/feather/ui/images)
# ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Now we can build the core.

```bash
cd build
cmake ..
make
sudo make install
```

And plug-ins.

```bash
cd ../../feather-plugins/build
cmake ..
make
sudo make install
```

**2. Append dynamic libraries to `LD_LIBRARY_PATH`**

```bash
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib64/feather
```

**3. Run**

```bash
$ cd /usr/local/feather/feather
$ ./feather
```