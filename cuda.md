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

nvcc
----

Тип архитектуры http://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#virtual-architecture-feature-list

* **compute_20** Basic features + Fermi support
* **compute_30** and **compute_32** + Kepler support + Unified memory programming
* **compute_35** + Dynamic parallelism support
* **compute_50**, **compute_52**, and **compute_53** + Maxwell support


Read more at: http://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#ixzz4HxqJg8QW 
Follow us: @GPUComputing on Twitter | NVIDIA on Facebook
