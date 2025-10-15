# Quick Start Guide

> [!TIP]
> in order for rift to begin managing windows it must first be *activated* by pressing `Alt + Z` which is the default key combination for the `toggle_space_activated`

## installation 
### homebrew
```
brew install acsandmann/tap/rift
```

once rift is installed, you can install it as a service by:
```
rift-cli service install
rift-cli service start
```
> it will prompt you to give it accessibility permissions if you have not done so already and after it will stop itself. once you have given it permission start it again using
> ```sh
> rift-cli --release service restart
> ```

*or* 

to just run it:
```
rift
```

### build from source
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