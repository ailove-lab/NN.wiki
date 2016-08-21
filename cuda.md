CUDA
====

Установка
---------

https://developer.nvidia.com/cuda-downloads


.bashrc / etc/profile
-------
```
export CUDA_TOOLKIT_ROOT_DIR=/opt/cuda
export PATH=$CUDA_TOOLKIT_ROOT_DIR/bin:$PATH
export DYLD_LIBRARY_PATH=$CUDA_TOOLKIT_ROOT_DIR/lib:$DYLD_LIBRARY_PATH
```

Список устройств
----------------

`nvidia-smi`


