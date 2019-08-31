### (Optional) Create a VirtualBox Ubuntu 16.04 env
If you don't have 64-bit environment: [solution](http://www.fixedbyvonnie.com/2014/11/virtualbox-showing-32-bit-guest-versions-64-bit-host-os/#.W0XZnNIzaUl)

### Install Bazel
Use Bazel custom APT repository [download link](https://docs.bazel.build/versions/master/install-ubuntu.html)

### Clone Deepmind/lab
`$ git clone https://github.com/deepmind/lab.git`

### Install other required packages
`$ sudo apt-get install libffi-dev gettext freeglut3-dev libsdl2-dev zip libosmesa6-dev python3-dev python3-numpy python-pil`

### Python 3
#### In python3 virtual environment using pip
Execute the scripts below:
```bash
        $ sudo apt-get install python3-dev #This will download python3.5 dev which includes python.h
        $ bazel build -c opt python/pip_package:build_pip_package
        $ ./bazel-bin/python/pip_package/build_pip_package /tmp/dmlab_pkg
        $ pip install /tmp/dmlab_pkg/DeepMind_Lab-1.0-py3-none-any.whl --force-reinstall
```
Your python 3 env must have numpy installed.

If you want to undo `bazel build` part, just type the following command
``` bash
# clean cache
bazel clean --expunge # clean bazel
```

#### Bazel script 
`bazel run :game -- -l seekavoid_arena_01 -s logToStdErr=true`