# Installation

Simply get the MKP from out github or exchange.checkmk.com and insall it either wie the "Extension Mananger" or the mkp-tool on the CLI as usual.
Not other dependencies are required.

# Configuration

- After the installation you can configure the plugin like a normal active check. 
- Go to setup an search for "Automated downtimes"

The create rule which looks like this:

![grafik](https://github.com/svalabs/check_mk_automated_downtimes/assets/112542376/edaf0662-231e-4442-a0e5-02642713d8c3)

## 1 Like with any activecheck give the service to be created a name
## 2 Automated downtime monitor

This section defines what host/services should be monitored and on what we should
react on (donwtimes, service-output, host/services) state:
### Monitor a host
Here you can enter the name of a host-object to watch. You can use macros like `$HOSTNAME$` here.

### Monitor a service
Here you can specify the name of a host-object and a service and a regex for matching the service-output. 
So if the service-output of (at least one) of the specified service matches, Downtimes will be set on the dependencies. 

## 3 Dependency detection

Here we define how dependencies (hosts and/or services) are detected. The found dependencies
will set into downtime, when the "Maintenance monitor" determines so.
(Note: When referring to THISHOST: THISHOST is the host the active check is bound to)

Those strategies are available:

### Fully automated

In this strategy 
- child-hosts (via parent-child definition), 
- hosts having THISHOST in their name and 
- services with THISHOST in their description 
will be included.

Usually used with *Monitor Hostname* == `$HOSTNAME$`

This also works recursivly if you let the plugin run on all hosts:
So a you manually set a downtime on Gateway "MUC" will triggle down like this
```
MUC
+--- CoreSW/Interface MUC
+--- MUC-SRV01
     +
     +--- CoreSW/Interface MUC-SRV01
     +--- MUC-SRV01-IDRAC
          +
          +--- CoreSW/Interface MUC-SRV01-IDRAC
```

### Manual selection

A manual selection of hosts and/or service can be specified via RegExes.
If you want a host to be put into downtime leave the service-regex empty. 




