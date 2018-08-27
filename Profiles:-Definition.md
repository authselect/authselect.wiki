# Authselect profile definition

Authselect is a profile based configuration generator. An authselect profile can be seen as set of files describing the resulting configuration. We call these files "templates" as they can contain a simple templating language. These files are located within a profile directory that may be stored on several placed depending on its type. See [Profile types](../wiki/Profiles:-Types) for more information.

## Files defined by profile

Each profile defines the resulting look of many files supported by authselect. Each files has a specific meaning, some affects the system configuration and some are used only to provide good user experience for authselect users.

### Meta files

These files contains information about the profile and contents of these files are presented to users through `authselect` command line interface.

* `README` - description of the profile in asciidoc format. This file is mandatory and the first line is used as a long name of the profile.
* `REQUIREMENTS` - provides additional information to the user after activating the profile. It may suggest which services should be enabled and which configuration options should be set based on selected profile.

### Name Service Switch configuration

* `nsswitch.conf` - Defines nsswitch databases and their sources. Profile do not have to set all databases but rather only those that are relevant for the profile use cases should be set. All other databases are picked up from user nsswitch.conf file, by default located at `/etc/authselect/user-nsswitch.conf`.

### PAM configuration

There are several files that touches PAM configuration. Those files are directly or indirectly included from PAM service stack. It is mandatory to define at least `system-auth` and `password-auth` otherwise login to the system will be prohibited.

* `system-auth` - PAM stack that is included from nearly all individual service configuration files.
* `password-auth` - PAM stack for application that supports only password authentication
* `smartcard-auth`, `fingerprint-auth` - These PAM stacks are for applications which handle authentication from different types of devices via simultaneously running individual conversations instead of one aggregate conversation so these application can try to authenticate through password, certificate and figerprint in parallel. This is used for example by GNOME Desktop Manager.
* `postlogin` - The purpose of this PAM stack is to provide a common place for all PAM modules which should be called after the stack configured in system-auth or the other common PAM configuration files. It is usually included from all individual service configuration files that provide login service with shell or file access.  _The modules in the postlogin configuration file are executed regardless of the success or failure of the modules in the system-auth configuration file._

### Dconf configuration

Dconf is a database that is used by many application to store various configuration options.

* `dconf-db` - This file can set multiple dconf database values. The main usage of this file is to set changes for gnome login screen in order to enable or disable smartcard and fingerprint authentication however any option can be set.

`dconf-locks` - This file defines locks on values set in dconf database. If a lock is set, the value set by authselect can not be overwritten from other places.

## Templating language

Files defined in profiles uses a simple templating language that provide several operators to include or exclude specific lines from the configuration on user demands.

### Operators
* `{continue if "feature"}` - Immediately stop processing of the file unless `feature` is defined (the rest of the file content will be removed). If `feature` is defined, the whole line with this operator will be removed and           the rest of the template will be processed.
* `{stop if "feature"}` - Opposite of `continue if`. Immediately stop processing of the file if `feature` is defined (the rest of the file content will be removed). If `feature` is not defined, the whole line with this           operator will be removed and the rest of the template will be processed.
* `{include if "feature"}` - Include the line where this operator is placed only if `feature` is defined.
* `{exclude if "feature"}` - Opposite to `include-if`. Include the line where this operator is placed only if `feature` is not defined.
* `{if "feature":true|false}` - If `feature` is defined, replace this operator with string `true`, otherwise with string `false`.
* `{if "feature":true}` - If `feature` is defined, replace this operator with string `true`, otherwise with an empty string.
* `{if not "feature":true|false}` - If `feature` is not defined, replace this operator with string `true`, otherwise with string `false`.
* `{if not "feature":true}` - If `feature` is not defined, replace this operator with string `true`, otherwise with an empty string.

### Examples

Real-life examples of these operators can be seen in our [upstream profiles](../tree/master/profiles).