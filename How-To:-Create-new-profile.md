# How To: Create new profile

Authselect comes with a set of built-in profiles that supports the most common `PAM` and `nsswitch` configurations. However we are aware of the fact that the number of use cases solved by these profiles is limited and therefore authselect provides a way to extend and modify configuration for new use case by creating a new profile.

## Profile types

There are three profile types distinguished within authselect: _default, vendor and custom_.

1. **default** profile is every profile distributed with authselect installation. From upstream point of view those are profiles located at [authselect source](../tree/master/profiles), however each distribution may include its own set of default profiles.
2. **vendor** profile is a profile type for 3rd party vendors that needs to extend some default profile. This profile type overwrites default profile with the same name making the default profile hidden from the administrator.
3. **custom** profile is a profile created by administrator. Custom profile are accessible through a special token as `custom/$profile_name`.

More information on each profile type and profiles in general can be found at [Authselect profile types](../wiki/Profiles:-Types) and [Authselect profile definition](../wiki/Profiles:-Definition).

## Creating new profile
