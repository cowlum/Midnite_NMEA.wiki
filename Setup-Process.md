* headless raspbian to sd card
* sudo dcfldd if=./2019-09-26-raspbian-buster-lite.img of=/dev/sdb
* add files
* ssh
* wpa_supplicant.conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=GB

network={
        ssid="littlefish"
        psk="<snip>"
        key_mgmt=WPA-PSK
}
* login change pi passwd
* assh-copy-id pi@192.168.0.177
* ansible-playbook -i hosts os-midnite.yaml -l midnite
* ansible-playbook -i hosts py-midnite.yaml -l midnite
