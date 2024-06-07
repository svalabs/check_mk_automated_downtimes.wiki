This is the simplest use case:

![grafik](https://github.com/svalabs/check_mk_automated_downtimes/assets/112542376/9a44764b-a3f5-4369-9fa6-1358807975ca)

In condition you can bind the plugin to all hosts. (Be carefull, now all at once, see "Known limitations")

If a user the sets a downtime on a host, other hosts or services like switch-interfaces having the hosts name in it,
will also be set in downtime.