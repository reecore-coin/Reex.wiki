
# Debian/Ubuntu Linux Daemon Build Instructions


```
git clone https://github.com/reecore-coin/Reex.git
cd Reex
./autogen.sh
./configure --disable-tests
make -j2 (2 is must be changed for number os Cpus that have VPS)
cd src
strip reecored reecore-cli
./reecored -daemon
```