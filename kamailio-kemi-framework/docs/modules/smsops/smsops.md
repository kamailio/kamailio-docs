# smsops #

* 📖[kamailio.cfg::module::smsops.html](https://kamailio.org/docs/modules/devel/modules/smsops.html)

Exported functions:

* [KSR.smsops.cpim_build\(\)](#ksrsmsopscpim_build)
* [KSR.smsops.cpim_parse\(\)](#ksrsmsopscpim_parse)
* [KSR.smsops.imdn_build\(\)](#ksrsmsopsimdn_build)

## KSR.smsops.cpim_build ##

```cpp
int KSR.smsops.cpim_build(str "name", str "from", str "to", str "imdn", str "ctype", str "body");
```

* 📖[kamailio.cfg::function::cpim_build\(\)](https://kamailio.org/docs/modules/devel/modules/smsops.html#smsops.f.cpim_build)

## KSR.smsops.cpim_parse ##

```cpp
int KSR.smsops.cpim_parse(str "text");
```

* 📖[kamailio.cfg::function::cpim_parse\(\)](https://kamailio.org/docs/modules/devel/modules/smsops.html#smsops.f.cpim_parse)

## KSR.smsops.imdn_build ##

```cpp
int KSR.smsops.imdn_build(str "name", str "id", str "datetime", str "status");
```

* 📖[kamailio.cfg::function::imdn_build\(\)](https://kamailio.org/docs/modules/devel/modules/smsops.html#smsops.f.imdn_build)
