# Quick Start Guide

Rift is currently still in development and as such is not on any package managers.

> in order for rift to begin managing windows it must first be turned on by pressing `Alt + Z` which is the default key combination for the `toggle_space_activated`

## installation 
Thus, the only way to install rift is via git: 
```sh
git clone https://github.com/acsandmann/rift.git
```

once rift is installed you must build it (and the cli if you want to run it as a service)
```sh
cargo build --bins --release
```

now you can run it with `./target/release/rift` *or* you can install it as a service

---

To install it as a service you must do 
```sh
cargo run --bin rift-cli --release service install
cargo run --bin rift-cli --release service start
```
it will prompt you to give it accessibility permissions if you have not done so already and after it will stop itself. once you have given it permission start it again using
```sh
cargo run --bin rift-cli --release service restart
```

---

now to customize you must create your own config, this is thoroughly documented [here](https://github.com/acsandmann/rift/wiki/Config)