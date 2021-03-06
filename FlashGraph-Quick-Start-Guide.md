Welcome to the FlashGraph wiki!

FlashGraph需要以下库：libpthread, libaio, libnuma, librt, boost, libhwloc, BLAS, zlib。用户需要在编译FlashX代码之前安装这些库。在Ubuntu中，我们按如下所示安装了用于编译FlashGraph的所有工具和库：

```bash
sudo apt-get install -y git cmake g++
sudo apt-get install -y libboost-dev libboost-system-dev libboost-filesystem-dev libnuma-dev libaio-dev libhwloc-dev libatlas-base-dev zlib1g-dev
```

在FlashGraph的顶级目录中，运行`mkdir build; cd build; cmake ../; make`以创建一个新目录，输入新目录并编译FlashX的所有代码。如果您有多个处理核心，则可能更希望运行`make -j #procs`