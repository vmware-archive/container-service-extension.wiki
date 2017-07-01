Welcome to the container-service-extension wiki!

## Installation

Login to vCloud Director web console as the system administrator:

- go to System -> Administration -> System Settings -> Extensibility
- in AMQP Broker Settings, set:
    - AMQP Host: amqp.eng.vmware.com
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

Connection to RabbitMQ (rbmq.eng.vmware.com:5672): True
Connection to vCloud Director (https://vcd.eng.vmware.com:443): True
  login to 'System' org: True
```

Under the ``scripts`` folder, execute the ``register_extension.py`` scripts as follows:

``` bash
$ ./register_extension.py vcd.eng.vmware.com 'pa$$word' cse

connected: True
<Element '{http://www.vmware.com/vcloud/extension/v1.5}Service' at 0x10ba93cd0>
cse
```

Check that the extension has been registered:

``` bash
$ ./list_extensions.py vcd.eng.vmware.com 'pa$$word' cse

connected: True
extension found:
ext=cse, namespace=cse, enabled=true, href=https://vcd.vmware.com/api/admin/extension/service/f89bfb36-cf4a-4c90-b6d3-ee35472d23ca
{'attrib': {'name': 'cse', 'exchange': 'vcdext', 'namespace': 'cse', 'enabled': 'true', 'priority': '0', 'href': 'https://vcd.vmware.com/api/admin/extension/service/f89bfb

```

## Running the extension

Start the service:

``` shell
$ cse run config.yml
```
