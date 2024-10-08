## Requirements

* A QNX toolchain 
* A QNX target machine

### Build the reproducer

Clone this project:

```
git clone https://github.com/vcomito-apexai/cyclonedds.git
```

Export the environment variables pointing at your QNX 7.1 toolchain (assumption: Q:

```
export QNX_host="/qnx_sdp/installation/dir/qos22_2/host/linux/x86_64/"
export QNX_TARGET="/qnx_sdp/installation/dir/target/qnx7/"
```

Build the project:

```
cd cyclonedds
wget https://gist.githubusercontent.com/vcomito-apexai/ccd28c7ffbcf2fd4f8ebc5f51a6281f3/raw/a08b3b65f2bd2a0a050843ed292dec684bad885d/build_reproducer_cmake.bash -o build_reproducer_cmake.bash
bash ./build_reproducer_cmake.bash
```

As a result, `build_and_install_qnx.tar.gz` will be created. Copy this archive to the target

### Execute on the target

Copy and extract `build_and_install_qnx.tar.gz` on the target:

```
tar -xf  build_and_install_qnx.tar.gz
```

Execute the example in a loop and wait until it freezes the network (usually around 60 executions)

```
#!/bin/sh

export LD_LIBRARY_PATH=install/lib/:$LD_LIBRARY_PATH

i=0
while true; do
    # Run the executable in the background
    build/bin/HelloworldPublisher &
    pid=$!
    echo "\n\nRunning attempt $i with PID: $pid\n\n"
    i=$(( $i + 1 ))

    # # Wait for 2 seconds
    sleep 2

    # # Send SIGINT signal to the process
    kill -INT $pid

    # Wait for the process to exit
    wait $pid
done
```