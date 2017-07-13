## Installation

### Templates

Locally, create a common template for kubernetes master and node VMs.

The creation of the template requires [packer](https://packer.io) and [VMware Fusion](https://www.vmware.com/products/fusion.html) for macOS, [VMware Workstation for Windows](https://www.vmware.com/products/workstation.html) or [VMware Workstation for Linux](https://www.vmware.com/products/workstation-for-linux.html). It is also possible to build the template using [VMware vSphere Hypervisor](https://www.vmware.com/products/vsphere-hypervisor.html) as described [here](https://www.packer.io/docs/builders/vmware-iso.html#building-on-a-remote-vsphere-hypervisor).

``` shell
$ packer build kubernetes.json
```

On vCloud Director, create a public catalog, shared with all the organizations, and upload the template generated in the previous step. It requires [VMware OVF Tool](https://www.vmware.com/support/developer/ovf/).
The vCloud Director [documentation](http://pubs.vmware.com/vcd-820/topic/com.vmware.vcloud.admin.doc/GUID-E9DCA194-992A-437A-8A5D-3241352BBD16.html) provides information about sharing a catalog for all organizations.


``` shell
$ cd output-kubernetes

$ ovftool --allowExtraConfig --acceptAllEulas --diskMode=thin kubernetes.vmx \  
  'vcloud://user:password@vcd.vmware.com?org=org1&catalog=cse-catalog&vappTemplate=kubernetes.ova'
```


### Install and Configure

Login to vCloud Director web console as the system administrator:

- go to System -> Administration -> System Settings -> Extensibility
- in AMQP Broker Settings, set:
    - AMQP Host: rmq.vmware.com
    - AMQP Port: 5672
    - Exchange: vcdext
    - vHost: /
    - Prefix: vcd
    - SSL: Use SSL unchecked
    - User Name: guest
    - Password: guest
  - click on 'Test AMQP Connection', it should reply with 'AMQP Connection Succeeded'
  - click on 'Apply'

Install the package:

``` shell
$ pip install --user container-service-extension

$ cse init
```
Edit file `config.yml` and provide the values for your vCloud Director installation.

Validate the configuration:

``` shell
$ cse check config.yml

Connection to RabbitMQ (rmq.vmware.com:5672): ✔
Connection to vCloud Director (vcd.vmware.com:443): ✔
  login to 'System' org: ✔
  found master template (cse-catalog, kubernetes.ova): ✔
  found node template (cse-catalog, kubernetes.ova): ✔
```

Under the ``scripts`` folder, execute the ``register_extension.py`` scripts as follows:

``` bash
$ scripts/register_extension.py vcd.eng.vmware.com 'pa$$word' cse

connected: True
<Element '{http://www.vmware.com/vcloud/extension/v1.5}Service' at 0x10ba93cd0>
cse
```

Check that the extension has been registered:

``` bash
$ scripts/list_extensions.py vcd.vmware.com 'pa$$word'

connected: True
extension found:
ext=cse, namespace=cse, enabled=true, href=https://vcd.vmware.com/api/admin/extension/service/3cc5103b-459d-40f4-b163-0bf33c72f5c2
{'attrib': {'name': 'cse', 'exchange': 'vcdext', 'namespace': 'cse',
 'enabled': 'true', 'priority': '0',
 'href': 'https://vcd.vmware.com/api/admin/extension/service/3cc5103b-459d-40f4-b163-0bf33c72f5c2',
 'isAuthorizationEnabled': 'false', 'routingKey': 'cse'},
 'tag': '{http://www.vmware.com/vcloud/v1.5}AdminServiceRecord',
 'tail': '\n', '_children': []}
```

## Running the extension

Start the service with the command below. Output log is appended to file `cse.log`

``` shell
$ cse run config.yml
```
