Install binaryen.js for source
```shell
git clone https://github.com/AssemblyScript/binaryen.js.git
cd binaryen.js
git submodule update --init --recursive --progress
npm install
source $EMSDK_PATH/emsdk_env.sh
mkdir ./binaryen/build
(cd binaryen/build && emcmake cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXE_LINKER_FLAGS="-sSTACK_SIZE=5242880" -DCMAKE_C_COMPILER=emcc -DCMAKE_CXX_COMPILER=em++  && emmake make -j12 binaryen_wasm) && npm run bundle
```