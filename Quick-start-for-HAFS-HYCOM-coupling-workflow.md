Support Hera for now

***

1. Obtain HAFS-HYCOM coupling workflow

    $ git clone --branch feature/hafs_hycom_workflow https://github.com/hafs-community/HAFS.git

    $ cd HAFS

    $ git submodule update --init --recursive

***

2. Compile:

    $ cd HAFS/sorc

    $ ./build_all.sh

    $ ./install_all.sh

    $ ./link_fix.sh

***

3. Modify parm:

    $ cd HAFS/parm

    $ cp system.conf.hera system.conf

    Now modify "CDSAVE" in system.conf to the parent directory of HAFS

    Edit "disk_project" and "cpu_account" in system.conf to match user's account

    Please note COMgfs and COMrtofs in system.conf contain GFS and RTOFS input respectively

*** 

4. Run workflow

     $ cd HAFS/rocoto

     edit "ROCOTOhafs" to the current directory in cronjob_hafa_hycom_test.sh

***

