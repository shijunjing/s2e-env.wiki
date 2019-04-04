S2E install on ubuntu 18.04:

      git clone https://github.com/s2e/s2e-env.git
      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ lsb_release -a
      No LSB modules are available.
      Distributor ID: Ubuntu
      Description:    Ubuntu 18.04.2 LTS
      Release:        18.04
      Codename:       bionic

      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ set http_proxy=http://******@child-prc.intel.com:***
      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ set https_proxy=http://******@child-prc.intel.com:***
      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ python -m pip --version
      pip 19.0.3 from /home/jshi19/.local/lib/python2.7/site-packages/pip (python 2.7)

      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ pip install . --process-dependency-links
      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ python setup.py test
      running test
      running egg_info
      creating s2e_env.egg-info
      writing requirements to s2e_env.egg-info/requires.txt
      ... ...
      ----------------------------------------------------------------------
      Ran 17 tests in 0.618s
      OK

      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env$ s2e init edk2_env
      ... ...
      SUCCESS: [s2e_env.utils.repos] Fetched testsuite
      SUCCESS: [init] Environment created in /home/jshi19/wksp_efi/s2e-env/edk2_env. You may wish to modify your environment's s2e.yaml config file. Source ``/home/jshi19/wksp_efi/s2e-env/edk2_env/s2e_activate`` to activate your environment. Then run ``s2e build`` to build S2E
      
      jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env/edk2_env$ source s2e_activate
      [S2E:edk2_env] jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env/edk2_env$

s2e build need build old qemu, and the "capstone" submoudle in the old version qemu still use the old repository url: git://qemu.org/capstone.git, which has been deprecated and changed to url: https://github.com/qemu/capstone.git. So Need configure git to use https://github.com/qemu/ instead of git://git.qemu.org/

      [S2E:edk2_env] jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env/edk2_env$ git config --global url.https://github.com/qemu/.insteadOf git://git.qemu.org/
      [S2E:edk2_env] jshi19@ub2-uefi-b01:~/wksp_efi/s2e-env/edk2_env$ s2e build
      ... ... (build need more than 1 hour, LLVM/Clang, Qemu, Z3, S2E, etc.)
      Install the project...
      -- Install configuration: ""
      -- Up-to-date: /home/jshi19/wksp_efi/s2e-env/edk2_env/install/bin/guest-tools64/include/s2e/s2e.h
      -- Up-to-date: /home/jshi19/wksp_efi/s2e-env/edk2_env/install/bin/guest-tools64/include/s2e/opcodes.h
      -- Installing: /home/jshi19/wksp_efi/s2e-env/edk2_env/install/bin/guest-tools64/./s2ecmd.exe
      -- Installing: /home/jshi19/wksp_efi/s2e-env/edk2_env/install/bin/guest-tools64/./s2eget.exe
      -- Installing: /home/jshi19/wksp_efi/s2e-env/edk2_env/install/bin/guest-tools64/./s2eput.exe
      make[1]: Leaving directory '/home/jshi19/wksp_efi/s2e-env/edk2_env/build/s2e/guest-tools64-win'
      cp /home/jshi19/wksp_efi/s2e-env/edk2_env/build/s2e/llvm-release/lib/LLVMgold.so /home/jshi19/wksp_efi/s2e-env/edk2_env/install/lib
      make: Leaving directory '/home/jshi19/wksp_efi/s2e-env/edk2_env/build/s2e'
      SUCCESS: [build] S2E built
