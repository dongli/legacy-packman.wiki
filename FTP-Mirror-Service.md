# Philosophy
Most big computational servers are isolated from internet for the security consideration, but this puts users, who need some packages to be installed, into an awkward situation for the following reasons:

* The packages can not be downloaded from internet directly;
* The packages may have complicated dependency relationship;
* The admin may not be willing to install the packages.

So `packman` is equipped a `FTP mirror service`, which will eliminate all the above difficulties. A computer, which can access internet and be also accessible by other big servers, can be used as a local `packman` FTP mirror. It plays a replay station role so that other servers can download packages from it.

# Usage
Currently there are three steps for controlling the FTP mirror. First we need to setup the mirror by downloading all the packages defined in `packman` and installing a FTP server package (`proftpd`). The command line is as below (a `<config file>` is also needed to provide `package_root`)

```
$ packman mirror -init <config file>
```

![](https://gist.githubusercontent.com/dongli/9634592/raw/82775a857146609911e9ee29732f60074f66b346/mirror_init.png)

The second step is to start FTP server. In this step you need **root** privilege! Sorry about that, but this is necessary. Run the following command line:

```
$ packman mirror -start <config file>
```

This step may last for some moment, so be patient. The following snapshot shows how to check the status of the FTP mirror service and start the service.

![](https://gist.githubusercontent.com/dongli/9634592/raw/be36cc86ad9788f577cc71aeee2f77557cb71078/mirror_start_and_status.png)