rename:
	@read -p "iso version: " iso_version && \
	echo "minilinux-$$iso_version.iso" > version
build:
	iso_version=$$(cat version) && \
	cd ../root && find . | cpio -o -H newc | gzip > ../iso/boot/initrd.gz && \
	xorriso -as mkisofs -o /home/ali/os/minilinux/$$iso_version -b boot/isolinux/isolinux.bin -c boot/isolinux/boot.cat -no-emul-boot -boot-load-size 4 -boot-info-table /home/ali/os/minilinux/iso
run:
	iso_version=$$(cat version) && \
	qemu-system-x86_64 -cdrom /home/ali/os/minilinux/$$iso_version -m 1G -nographic 
