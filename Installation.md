Before you start working with Nomic application, you have to get the distribution package (depends on you and your environment) and install it.

## Standalone installation.

The standalone distribution is available as TAR and ZIP archives that can be downloaded from [Bintray](https://bintray.com/sn3d/nomic-repo/nomic-app). All you need to do is just unzip/untar the archive 

    mkdir /where/to/install
    tar -xzf ./nomic-dist/build/distributions/nomic-*.tar -C /where/to/install

The application is installed into destination folder you choose. After that you can run the `nomic` application and 
you should see some output without error

    cd /where/to/install/nomic-{version}
    ./bin/nomic

## Linux installation from RPM

The Nomic application is also available as RPM you can easily download from [here](https://bintray.com/sn3d/nomic-rhel/nomic) or install on any Linux distribution with YUM. 

1 First, add the YUM repository:

    wget https://bintray.com/sn3d/nomic-rhel/rpm -O bintray-sn3d-nomic-rhel.repo
    sudo mv bintray-sn3d-nomic-rhel.repo /etc/yum.repos.d/

2 Then you can install/ugrade nomic application via YUM

    yum install nomic    
    
Now you can type `nomic` in shell. You should see the nomic's output. The configuration is placed in `/etc/nomic`. 
The main application is placed in `/usr/share/nomic` folder.        

