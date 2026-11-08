### Network Setup
setup host IP:
```bash
ifconfig
```
and find your interface (e.g., `eth0`, `enp0s3`, `wlan0`).
You need to setup valid IPv4 address to connect to G1 (configure the network card communicating with the robot to the `10.192.1.X` subnet, preferably using `10.192.1.99`.).

```bash
sudo ip addr add 10.192.1.99/24 dev enp14s0
```

Press `R1 + Down` to enter Developer Mode (purple system status indicator) from Zero-Torque mode after boot.
 
Psaa: `123456` and uname: `guest`