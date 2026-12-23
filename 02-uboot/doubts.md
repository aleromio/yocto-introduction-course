
Task 1.1: Is suggested to use stable version v2024.10. 

- *Doubt:* Why not to use the last stable release v2026.10 ? 

Task 1.3: In gcc.rst it say: 

Depending on the build targets further packages maybe needed

.. code-block:: bash

    sudo apt-get install bc bison build-essential coccinelle \
      device-tree-compiler dfu-util efitools flex gdisk graphviz imagemagick \
      liblz4-tool libgnutls28-dev libguestfs-tools libncurses-dev \
      libpython3-dev libsdl2-dev libssl-dev lz4 lzma lzma-alone openssl \
      pkg-config python3 python3-asteval python3-coverage python3-filelock \
      python3-pkg-resources python3-pycryptodome python3-pyelftools \
      python3-pytest python3-pytest-xdist python3-sphinxcontrib.apidoc \
      python3-sphinx-rtd-theme python3-subunit python3-testtools \
      python3-virtualenv swig uuid-dev

- *Doubt:* Is there some documentation in raspberry pi or u-boot on what exact dependencies are required for our board? I just installed all together just to not loose time in try, erro and install missing dependency loop.


Task 2.6:  

- *doubt:* Why I see Bus usb@7e980000: USB DWC2 in my output and is not in the output from task.md even if we used same defconfigs and files?


