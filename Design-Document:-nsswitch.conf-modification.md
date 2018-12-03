# Design Document: nsswitch.conf modification

## Related Tickets
* https://github.com/pbrezina/authselect/issues/51
* https://github.com/pbrezina/authselect/issues/47

## Problem Statement
Authselect generates multiple system configuration files including nsswitch.conf and any user changes to these files are considered invalid configuration. Users and administrators are encouraged to create a custom profile with their changes and then apply this profile. It is also possible to perform a change to nsswitch profile template and have a symlink to original profile PAM configuration. This is flexible for company-wide changes as such profile can be easily tested, controlled and replicated across their environment, however it is an overkill for small local changes to nsswitch.conf and it does not scale well for nsswitch module packages that wants to enable installed module automatically. It seems that the most requested change is in hosts database.

## Use Cases
* As an administrator, I want to be able to perform a small change in nsswitch.conf without the need to create and maintain a whole new profile.
* As a package maintainer, I want to be able to modify nsswitch.conf in order to enable my module without creating and maintaining new profile, which is impossible since I can not predict which profile will be selected on destination machine.

## Solution Overview
Upon installation, authselect will copy an existing `/etc/nsswitch.conf` file to an internal location, say `/etc/authselect/user-nsswitch.conf`. This file can be later modified by administrator, packages or tools in the same way as they are used to. A new authselect command (say `authselect apply-changes`) must be used after the modifications are complete so they are applied to existing configuration. Administrators and packages may perform changes to this file.

1. When authselect is installed, it will create file `/etc/authselect/user-nsswitch.conf` and populate it with content of existing `/etc/nsswitch.conf`.
1. Administrators and packages may perform changes to this file.
1. When an authselect profile is selected, it will merge profile template with this file and generate `nsswitch.conf`.
Databases that are set within the profile will remain intact. Databases not present in the profile will be included from /etc/authselect/user-nsswitch.conf.
    1. User will be notified about databases that are overwritten by select profile through warning messages. He/she will be also advised that a new custom profile must be created in order to keep those changes. 
Why to use a new file and not detect changes in `/etc/nsswitch.conf`
    1. The file `/etc/authselect/user-nsswitch.conf` is used for user modification of `nsswitch.conf` in order to communicate to users that authselect is used and that changes made to this file may or may not be applied, which depends on which profile is select.

### Packaging guidelines
If a package wants to enable installed module in `nsswitch.conf` it should write the change to `/etc/authselect/user-nsswitch.conf` in the same way as it would write it to `/etc/nsswitch.conf`. In addition to this step, the package is supposed to call `authselect apply-changes` in order to propagate the change to configuration file. If the package is changing database that is set by currently selected profile, the change takes no effect.

### Why we do not implement a nicer tooling for packages
Unfortunately, it is not possible to resolve conflicts automatically in authselect. Even the simplest order conflict `files sss` or `sss files` can not be resolved without user decision as it is impossible to tell which ordering should be chosen. Therefore it is not possible to implement a merging mechanism that would try to combine nsswitch lines from two or more places. Package itself must know where the module should be placed and do so accordingly as is the current state.

### Why to use a new file and not detect changes in `/etc/nsswitch.conf`
The file `/etc/authselect/user-nsswitch.conf` is used for user modification of `nsswitch.conf` in order to communicate to users that authselect is used and that changes made to this file may or may not be applied, which depends on which profile is select.

The changes made to this file are always kept. If a profile that overwrites some nsswitch map is selected, the user value is still present in the file, it is just not applied and not present in the generated `/etc/nsswitch.conf`. Therefore user changes are never deleted and it is possible to come back to the either by selecting different profile that does not set those databases or by creating a new custom profile.

Downside is that packages must be changed in order to write to `/etc/authselect/user-nsswitch.conf` file. However, it is not a problem if they do not follow this guideline since anyone can always choose to make direct changes instead of using authselect at any time.

Two scenarios can happen in this case:
1. If authselect is never run after the change, nothing happens and the system works with the new configuration.
2. If authselect is run, it will tell user that `/etc/nsswitch.conf` was modified outside authselect and will refuse to do any change, telling the user to use `--force`. If `--force` parameter is added, it will create backup of current configuration and write the changes. 

If we do not use a new file and choose to detect changes in original `/etc/nsswitch.conf` and a profile that conflicts with these changes is chosen, we either do not apply the profile (current situation) or we destroy the change. Also, in such case, we can not differentiate between the case when authselect is used and the new changes can be overwritten by profile, or when the changes were done without knowing that authselect can overwrite them.

## Implementation Details
Authselect will gain a new command: `authselect apply-changes`. This command will find current configuration (currently selected profile together with enabled features), check if it is valid and regenerate the configuration files in order to apply changes.

In order to check if the current configuration is still valid, even though the template sources has changed, authselect must remember the original template. Therefore the original files will be stored at `/var/lib/authselect`.