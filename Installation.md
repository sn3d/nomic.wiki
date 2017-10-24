## How to build

You can easily build distribution of nomic from source code by executing command project root:

    ./gradlew assembly
    
After command is succesfully executed, you can find ZIP, TAR and also RPM distribution in `nomic-dist/build/distributions` 
folder. Now you can continue with installation depends on distribution you pick.

## Standalone installation.

The standalone distribution is available as TAR and ZIP archives. All you need to do is just unzip/untar the archive 

    mkdir /where/to/install
    tar -xzf ./nomic-dist/build/distributions/nomic-*.tar -C /where/to/install

The application is installed into destination folder you choose. After that you can run the `nomic` application and 
you should see some output without error

    cd /where/to/install/nomic-{version}
    ./bin/nomic

## Linux installation from RPM

The Nomic application is also available as RPM you can easily install or deploy RedHat satellites. All you need is executing:

    rpm -Uvh ./nomic-dist/build/distributions/wd-nomic-*.noarch.rpm
    
Now you can type `nomic` in shell. You should see the nomic's output. The configuration is placed in `/etc/nomic`. 
The main application is placed in `/usr/share/nomic` folder.        

