## Installation

### Install and Configure

Login to vCloud Director web console as the system administrator:

- go to System -> Administration -> System Settings -> Extensibility
- in AMQP Broker Settings, set:
    - AMQP Host: amqp.vmware.com
    - AMQP Port: 5672
    - Exchange: vcdext
    - vHost: /
    - Prefix: vcd
    - SSL: Use SSL unchecked
    - User Name: guest
    - Password: guest
  - click on 'Test AMQP Connection', it should reply with 'AMQP Connection Succeeded'
  - click on 'Apply'

Install and validate the package:

```shell
$ pip install --user container-service-extension

$ cse version
```

Update an existing installation:

``` shell
$ pip install --user container-service-extension --upgrade
```

To install the latest development version:

``` shell
$ pip install --user container-service-extension --upgrade --pre
```

Create sample configuration:

```shell
$ cse init
```

Edit file `config.yml` and provide the values for your vCloud Director installation.

Validate the configuration:

```shell
$ cse check config.yml

Connection to AMQP server (amqp.vmware.com:5672): success
Connection to vCloud Director (vcd.vmware.com:443): success
  login to 'System' org: success
Connection to Cove server (kov.vmware.com:5683): success
Connection to vCenter Server (vcs.vmware.com:443): success
```

Using `vcd-cli`, register the extension on vCloud Director.

Log in as the system administrator:

```shell
$ vcd login vcd.vmware.com System administrator --password 'p@$$w0rd'
```

Register the extension:

```shell
$ vcd system extension register cse cse cse vcdext '/api/cluster, /api/cluster/.*, /api/cluster/.*/.*'
```

Check that the extension has been registered:

```shell
$ vcd system extension list

enabled    exchange    isAuthorizationEnabled    name    namespace      priority  routingKey
---------  ----------  ------------------------  ------  -----------  ----------  ------------
true       vcdext      false                     cse     cse                   0  cse
```

## Running the extension

Start the service with the command below. Output log is appended to file `cse.log`

```shell
$ cse run config.yml
```
