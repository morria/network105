
# Setup Instructions for Yaesu FTX-1

Run rigctl in order to give direwolf access to PTT on your radio. You should check `dmesg` to confirm
which USB device to listen to.

```sh
rigctld -m 1036 -r /dev/ttyUSB0 -s 38400
```

Next, run Direwolf in order to listen to your radio and decode packets and write back to your radio.
```sh
direwolf -t 0 -d o -d h -d m -c network105-clean.conf
```

If you don't already have it, download paracon. 
```sh
wget https://github.com/mfncooper/paracon/releases/download/v1.0.0/paracon_1.0.0.pyz
```

Finally, run paracon. It should automatically connect to Direwolf's AGW listener.
```sh
python3 ./paracon_1.0.0.pyz
```

