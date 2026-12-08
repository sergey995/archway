---
title: 'Установка Arch Linux с нуля: пошаговый гайд 2026'
weight: 1
tag: 'Установка'
summary: 'Полный сценарий: разметка GPT, UEFI, btrfs, снапшоты и загрузчик.'
lastChecked: '2026-11-28'
---

Установка Arch Linux: SSD + HDD, Btrfs, Swap-файл, GRUB, Zen и GNOME

1. Наша схема дисков

Исходные данные:
• SSD — 150 ГБ.
• HDD — 500 ГБ.
• Оперативная память — 12 ГБ.
• Процессор Intel Xeon.
• Видеокарта AMD Radeon RX 580.
• Загрузка UEFI.
• Windows полностью удаляем.

Разделы будут выглядеть так:

SSD — 150 ГБ
• EFI — 1 ГБ (FAT32 · /boot)
• Btrfs — остальное место (корневая система, подтомы и swap-файл)

HDD — 500 ГБ
• Btrfs — весь диск (подтом @home · /home)

Подтомы на SSD:
Подтом       | Точка монтирования
-------------|-------------------------
@            | /
@log         | /var/log
@pkg         | /var/cache/pacman/pkg
@swap        | /swap (без сжатия)
/.snapshots  | Создаст Snapper

На HDD:
Подтом       | Точка монтирования
-------------|-------------------------
@home        | /home

/.snapshots вручную создавать не будем: его создаст Snapper при настройке. Отдельный подтом @swap нужен для того, чтобы активный swap-файл не мешал Snapper создавать снимки корневого подтома @.

2. Загружаемся с установочной флешки

Загрузи компьютер с флешки Arch Linux.

Проверяем режим UEFI:
ls /sys/firmware/efi/efivars
(Если каталог существует и команда показывает файлы — всё хорошо).

Проверяем интернет:
ping -c 4 archlinux.org

Если подключение напрямую через PPPoE, а не через роутер, понадобится отдельно настроить подключение в Live-среде. Не переходи к установке пакетов, пока интернет не заработает.

Включаем синхронизацию времени:
timedatectl set-ntp true

3. Определяем наши диски

Выполняем:
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS

Увидишь примерно такую картину:
NAME       SIZE MODEL
sda      232.9G SSD
sdb      465.8G HDD

Это только пример. У тебя диски могут называться иначе: например, nvme0n1 и sda.
Очень важно: далее используются условные обозначения:
• /dev/sda — SSD.
• /dev/sdb — HDD.
Перед каждой операцией сверяй реальные названия. Не копируй команды форматирования, пока не убедишься, что выбрал правильные диски.

4. Размечаем SSD

Запускаем:
cfdisk /dev/sda

В меню:
• Выбираем gpt.
• Создаём первый раздел размером 1G, тип — EFI System.
• На оставшемся месте создаём второй раздел, тип — Linux filesystem.
• Выбираем Write -> подтверждаем yes -> выходим через Quit.

Получится примерно:
/dev/sda1   1G         EFI System
/dev/sda2   остальное  Linux filesystem

5. Размечаем HDD

Запускаем:
cfdisk /dev/sdb

Создаём таблицу gpt, один раздел на весь диск, тип — Linux filesystem:
/dev/sdb1   весь диск  Linux filesystem

Выбираем Write -> подтверждаем yes -> Quit.

6. Форматируем разделы

Внимание: следующие команды уничтожат содержимое выбранных разделов.

Форматируем EFI:
mkfs.fat -F32 -n EFI /dev/sda1

Форматируем Btrfs на SSD:
mkfs.btrfs -L ARCHROOT /dev/sda2

Форматируем Btrfs на HDD:
mkfs.btrfs -L ARCHHOME /dev/sdb1

7. Создаём подтомы Btrfs на SSD

Сначала монтируем верхний уровень Btrfs:
mount -o subvolid=5 /dev/sda2 /mnt

Теперь создаём подтомы (включая @swap для файла подкачки):
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@pkg
btrfs subvolume create /mnt/@swap

Проверяем:
btrfs subvolume list /mnt

Снимаем монтирование:
umount /mnt

8. Создаём подтом на HDD

Монтируем верхний уровень HDD:
mkdir -p /mnt/hdd-top
mount -o subvolid=5 /dev/sdb1 /mnt/hdd-top

Создаём подтом:
btrfs subvolume create /mnt/hdd-top/@home

Проверяем и снимаем монтирование:
btrfs subvolume list /mnt/hdd-top
umount /mnt/hdd-top
rmdir /mnt/hdd-top

9. Монтируем подтомы

Монтируем корневой подтом SSD:
mount -o noatime,compress=zstd:3,subvol=@ /dev/sda2 /mnt

Создаём необходимые каталоги:
mkdir -p /mnt/boot
mkdir -p /mnt/home
mkdir -p /mnt/var/log
mkdir -p /mnt/var/cache/pacman/pkg
mkdir -p /mnt/swap

Монтируем EFI:
mount /dev/sda1 /mnt/boot

Монтируем подтом журналов:
mount -o noatime,compress=zstd:3,subvol=@log /dev/sda2 /mnt/var/log

Монтируем кэш Pacman:
mount -o noatime,compress=zstd:3,subvol=@pkg /dev/sda2 /mnt/var/cache/pacman/pkg

Монтируем подтом для swap-файла (ОБЯЗАТЕЛЬНО без сжатия compress=zstd):
mount -o noatime,subvol=@swap /dev/sda2 /mnt/swap

Монтируем домашний каталог с HDD:
mount -o noatime,compress=zstd:3,subvol=@home /dev/sdb1 /mnt/home

Проверяем все точки монтирования:
findmnt -R /mnt

10. Устанавливаем базовую систему

Включаем параллельные загрузки в Live-среде для ускорения скачивания пакетов:
sed -i 's/^#ParallelDownloads/ParallelDownloads/' /etc/pacman.conf

Устанавливаем базовые пакеты (включая fish):
pacstrap -K /mnt \
base \
linux-zen \
linux-firmware \
intel-ucode \
btrfs-progs \
dosfstools \
grub \
efibootmgr \
networkmanager \
ppp \
sudo \
fish \
nano \
vim \
git \
base-devel \
man-db \
man-pages \
texinfo

Создаём файл конфигурации монтирования:
genfstab -U /mnt >> /mnt/etc/fstab

Проверяем:
cat /mnt/etc/fstab
(Убедись, что присутствуют все шесть точек монтирования: /, /boot, /home, /var/log, /var/cache/pacman/pkg и /swap).

11. Входим в установленную систему

arch-chroot /mnt

12. Настраиваем часовой пояс

Для Москвы:
ln -sf /usr/share/zoneinfo/Europe/Moscow /etc/localtime

Синхронизируем системные часы:
hwclock --systohc

13. Настраиваем русский язык

Включаем параллельные загрузки и в самой установленной системе:
sed -i 's/^#ParallelDownloads/ParallelDownloads/' /etc/pacman.conf

Открываем /etc/locale.gen:
nano /etc/locale.gen

Раскомментируем (убираем #) строки:
en_US.UTF-8 UTF-8
ru_RU.UTF-8 UTF-8

Сохраняем (Ctrl+O, Enter) и выходим (Ctrl+X).

Генерируем локали и прописываем конфигурацию:
locale-gen
echo "LANG=ru_RU.UTF-8" > /etc/locale.conf
echo "KEYMAP=ru" > /etc/vconsole.conf

14. Настраиваем имя компьютера

echo "archpc" > /etc/hostname

Открываем /etc/hosts:
nano /etc/hosts

Вставляем:
127.0.0.1   localhost
::1         localhost
127.0.1.1   archpc.localdomain archpc

15. Устанавливаем пароль и создаём пользователя

Пароль администратора (root):
passwd

Создаём пользователя с оболочкой fish (замени sergey при необходимости):
useradd -m -G wheel -s /usr/bin/fish sergey

Устанавливаем ему пароль:
passwd sergey

Настраиваем sudo:
EDITOR=nano visudo

Раскомментируем строку:
%wheel ALL=(ALL:ALL) ALL

16. Настраиваем GRUB

Открываем конфигурацию:
nano /etc/default/grub

Находим строку GRUB_CMDLINE_LINUX="" и меняем её на:
GRUB_CMDLINE_LINUX="rootflags=subvol=@"

Устанавливаем GRUB для UEFI и генерируем конфиг:
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg

Проверяем наличие загрузочной записи:
efibootmgr -v

17. Настраиваем видеокарту AMD RX 580

Устанавливаем графические драйверы и Vulkan (пакет libva-mesa-driver устарел и уже включён в mesa):
pacman -S mesa vulkan-radeon mesa-utils

18. Устанавливаем GNOME

pacman -S gnome gdm
systemctl enable gdm

19. Настраиваем звук

pacman -S pipewire pipewire-alsa pipewire-pulse wireplumber

20. Настраиваем Bluetooth

pacman -S bluez bluez-utils
systemctl enable bluetooth

21. Настраиваем сеть

systemctl enable NetworkManager

Для PPPoE после загрузки GNOME: «Параметры» -> «Сеть» -> «+» -> «DSL» -> ввести логин и пароль провайдера.

22. Настраиваем Snapper и загрузку снимков в GRUB

Устанавливаем Snapper, хук для Pacman и интеграцию с GRUB:
pacman -S snapper snap-pac grub-btrfs inotify-tools

Создаём конфигурацию для корневого подтома:
snapper -c root create-config /

Проверяем подтомы:
btrfs subvolume list /

Включаем таймеры снимков и службу отслеживания для GRUB:
systemctl enable --now snapper-timeline.timer
systemctl enable --now snapper-cleanup.timer
systemctl enable grub-btrfsd

23. Настраиваем Swap-файл (8 ГБ)

Создаём swap-файл внутри отдельного подтома /swap (команда сама отключит CoW и выставит права 600):
btrfs filesystem mkswapfile --size 8G --uuid clear /swap/swapfile

Активируем swap-файл:
swapon /swap/swapfile

Добавляем в /etc/fstab:
echo "/swap/swapfile none swap defaults 0 0" >> /etc/fstab

Проверяем, что swap подключился:
swapon --show

24. Завершаем установку

Выходим из chroot:
exit

Размонтируем всё:
umount -R /mnt

Перезагружаемся (и извлекаем флешку):
reboot

25. Проверяем систему после первого запуска

После входа в GNOME открой терминал и выполни:
uname -r
lspci -k | grep -A 3 -E "VGA|Display"
findmnt -t btrfs
swapon --show
sudo btrfs subvolume list /
sudo snapper -c root list
sudo efibootmgr -v

