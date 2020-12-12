## Procedura

* sudo yum -y update 
* sudo yum -y groupinstall "GNOME Desktop" "Development Tools" 
* sudo yum -y install kernel-devel epel-release  dkms
* sudo nano /etc/default/grub
> Aggiungere a GRUB_CMDLINE_LINUX alla fine quanto segue: ``rd.driver.blacklist=nouveau nouveau.modeset=0``

* sudo grub2-mkconfig -o /boot/grub2/grub.cfg
* sudo nano /etc/modprobe.d/blacklist.conf
> aggiungere una riga con: ``blacklist nouveau``
* sudo mv /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r)-nouveau.img
* sudo dracut /boot/initramfs-$(uname -r).img $(uname -r)
* sudo reboot

* sudo systemctl disable gdm
* sudo reboot
* Downloadare gli utlimi driver da nvidia: https://www.nvidia.com/en-us/drivers/unix/
* chmod +x NVIDIA*
* sudo ./NVIDI*
* sudo systemctl enable gdm 
* sudo reboot




