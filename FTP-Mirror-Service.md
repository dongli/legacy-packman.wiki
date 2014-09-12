# Philosophy
Most big computational servers are isolated from internet for the security consideration, but this puts users, who need some packages to be installed, into an awkward situation for the following reasons:

* The packages can not be downloaded from internet directly;
* The packages may have complicated dependency relationship;
* The admin may not be willing to install the packages;
* The URLs of some packages are not accessible due to network problems.

So `packman` is equipped a `FTP mirror service`, which will eliminate all the above difficulties. A computer, which can access internet and be also accessible by other big servers, can be used as a local `packman` FTP mirror. It plays a replay station role so that other servers can download packages from it. Another advantage of this service is the increasing of downloading speed in local network.

The following diagram shows the whole picture about FTP mirroring:

<img src="https://gist.githubusercontent.com/dongli/9634592/raw/ce3e3e4d31e5d9e039bf867ac5d80ff9c0710978/packman_ftp_mirror_diagram.png" width="80%" align="center">

# Usage
Currently there are three steps for controlling the FTP mirror. First we need to setup the mirror by downloading all the packages defined in `packman` and installing a FTP server package (`proftpd`). The command line is as below:

```
$ packman mirror -init <config file>
```
**Note: `<config file>` is mandatory to provide `package_root` and `install_root` information.**

![](https://gist.githubusercontent.com/dongli/9634592/raw/82775a857146609911e9ee29732f60074f66b346/mirror_init.png)

The second step is to start FTP server. In this step you need **root** privilege! Sorry about that, but this is necessary. Run the following command line:

```
$ packman mirror -start <config file>
```

This step may last for some moment, so be patient.

![](https://gist.githubusercontent.com/dongli/9634592/raw/be36cc86ad9788f577cc71aeee2f77557cb71078/mirror_start_and_status.png)

At this point, the `proftpd` FTP server is up and ready to serve the package retrieving service. In other local big servers, you can edit the `<config file>` there by adding one line:

```
use_ftp_mirror = "ftp://<FTP mirror server address>"
```

**You need to replace `<FTP mirror server address>` with the real one.** Then all other operations are the same as before.

The third step is to stop the FTP server when it is needed. You also just need to type one command line:

```
$ packman mirror -stop <config file>
```