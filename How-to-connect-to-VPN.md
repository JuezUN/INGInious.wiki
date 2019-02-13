# How to connect to VPN
This will show How-to connect to a **Cisco VPN** with **vpnc**. This tutorial works for Ubuntu.

### 1. Install required packages

There is only one package to install in order to connect to **VPN** and it is **vpnc**. 

```bash
sudo apt-get install vpnc
```

This will take care of installing every dependencies.

### 2. Configuration and connection

**VPNC** will look for the files */etc/vpnc.conf* or */etc/vpnc/default.conf*. Files that contain the necessary configuration to connect to **VPN**. For the purpose of this tutorial we are going to modify the *default.conf* file.

- Open the file to edit it. We are going to use *nano* to edit it but you are free to use the editor of your preference.

  ```bash
  sudo nano /etc/vpnc/default.conf
  ```

  This file contains a series of parameters which you should set a value for every parameter.


-  The first parameter is *IPSec gateway* and you should add the IP or host where it should connects. For this case it is **168.176.241.70**.

  ```
  IPSec gateway 168.176.241.70
  ```


- The second and third ones are *IPSec ID* and *IPSec Secrect*. These values are given by the network you are trying to connect. For this case, the value for both is **vpnunal**.

  ```
  IPSec ID vpnunal
  IPSec Secret vpnunal
  ```


- The last values are the your username and password you use to authenticate in Universidad Nacional de Colombia. Set the value *Xauth username* with your username and *Xauth password* with your password.

  ```
  Xauth username your_username
  Xauth password your_password
  ```

And that's it! you are done with the configuration. Your *default.conf* file should look as follows:

```
IPSec gateway 168.176.241.70
IPSec ID vpnunal
IPSec Secret vpnunal
Xauth username your_username
Xauth password your_password
```

### 3. Run the VPN

Now that you are done with the configuration you can connect to the VPN. For that purpose run the next command:

```bash
sudo vpnc
```

If everything worked out you will see a message that welcomes you to the VPN of Universidad Nacional de Colombia.

**NOTE**: If you cannot connect or you have errors, try to check again the configuration and the given username and password are correct. Also, try to check your Internet Service Provider does not block the VPN connections. 