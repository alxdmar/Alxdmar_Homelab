apt update && apt install linux-cpupower

vim /etc/systemd/system/cpu-powersave.service

systemctl enable --now cpu-power

apt install powertop

powertop --auto-tune

vim /etc/systemd/system/powertop.service

systemctl enable powertop.service

dparm -S 240 /dev/sdc
