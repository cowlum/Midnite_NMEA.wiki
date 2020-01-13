1) headless raspbian to sd card
udo dcfldd if=./2019-09-26-raspbian-buster-lite.img of=/dev/sdb
2) add files
ssh
wpa_supplicant.conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=GB

network={
        ssid="littlefish"
        psk="<snip>"
        key_mgmt=WPA-PSK
}
3)login change pi passwd
4)ssh-copy-id pi@192.168.0.177
5)
