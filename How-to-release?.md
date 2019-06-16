- `mkdir build-release && cd build-release`
- `cmake .. -DCMAKE_BUILD_TYPE=Release -DDEBUGNET=OFF`
- `make -j3`
- `make release`

The release is in the folder `release`.