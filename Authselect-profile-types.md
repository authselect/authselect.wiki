# Authselect profile types

Authselect is a profile based configuration generator. An authselect profile can be seen as set of files describing the resulting configuration. We call these files "templates" as they can contain a simple templating language.

## Profile types

Authselect distinguishes between three profile types: _default, vendor and custom_. Type of the profile depends on the location on the disk where the profile is stored. By default, the locations are as follows:

* **default** profiles are stored at `/usr/share/authselect/default`
* **vendor** profiles are stored at `/usr/share/authselect/vendor`
* **custom** profiles are stored at `/etc/authselect/custom`

Each profile type has different use case however default and vendor profiles can be usually considered the same from administrator point of view as they are not distinguishable in the authselect command line interface.

### Default profiles

Default profile is every profile distributed with authselect installation. From upstream point of view those are profiles located in [authselect source](https://github.com/pbrezina/authselect/tree/master/profiles) directory, however each distribution may include its own set of default profiles.

These profiles are managed by upstream and your Linux distribution, they can be automatically updated when installing a newer version of authselect.

### Vendor profiles

Vendor profile has the ability to overwrite existing default profile. They are mechanism for 3rd party vendors or some distribution spins to modify profiles installed by default without the need to meddle with authselect installation itself.

For example, if both default profile named `sssd` and vendor profile with the same name exist on the system, authselect always works only with the vendor profile. The default profile is then hidden from the administrator and can not be used.

### Custom profile

Custom profile can be created by administrator if there is none available profile that solves the required use case. Custom profiles can not overwrite neither default nor vendor profiles and they are distinguished by having string `custom/` prefixed to their name.

### Examples

Let us have the following set of profiles installed in the system:

* default profiles: `nis, sssd, winbind`
* vendor profiles `sssd`
* custom profiles `files-first`

```
$ sudo ls -l /usr/share/authselect/default
drwxr-xr-x. 2 root root 4096 Aug 23 09:27 nis
drwxr-xr-x. 2 root root 4096 Aug 23 13:03 sssd
drwxr-xr-x. 2 root root 4096 Aug 23 09:27 winbind

$ sudo ls -l /usr/share/authselect/vendor
drwxr-xr-x. 2 root root 4096 Aug 23 14:01 sssd

$ sudo ls -l /etc/authselect/custom/
drwxr-xr-x. 2 root root 4096 Aug  9 12:15 files-first
```

Now let us see what is the result of `authselect list` command that will list all available profiles. We can see that there are `nis`, `sssd` and `winbind` and as last there is a custom profile `files-first`.

```
$ sudo authselect list
- nis               	 Enable NIS for system authentication
- sssd              	 Enable SSSD for system authentication
- winbind           	 Enable winbind for system authentication
- custom/files-first	 Enable SSSD for system authentication
```

Then we can select these profiles.

```
# This will select default profile 'nis' from: /usr/share/authselect/default/nis
$ sudo authselect select nis

# This will select vendor profile 'sssd' from: /usr/share/authselect/vendor/sssd
$ sudo authselect select sssd

# This will select default profile 'winbind from: /usr/share/authselect/default/winbind
$ sudo authselect select winbind

# This will select custom profile 'files-first' from: /etc/authselect/custom/files-first
$ sudo authselect select custom/files-first

# This will yield error as there is no such profile, 'custom/' prefix is mandatory
$ sudo authselect select files-first
[error] Unable to get profile information [2]: No such file or directory
```

As we can see default `sssd` profile is no longer accessible.
