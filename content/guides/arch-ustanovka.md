---
title: "Установка Arch Linux: SSD + HDD, Btrfs, Swap-файл, GRUB, Zen и GNOME"
date: 2026-12-08
draft: false
tags: ["arch", "linux", "btrfs", "grub", "gnome"]
---

## Наша схема дисков

Исходные данные:

- SSD — 150 ГБ.
- HDD — 500 ГБ.
- Оперативная память — 12 ГБ.
- Процессор Intel Xeon.
- Видеокарта AMD Radeon RX 580.
- Загрузка UEFI.
- Windows полностью удаляем.

Разделы будут выглядеть так:

**SSD — 150 ГБ**

- EFI — 1 ГБ (FAT32 · /boot)
- Btrfs — остальное место (корневая система, подтомы и swap-файл)

**HDD — 500 ГБ**

- Btrfs — весь диск (подтом @home · /home)

Подтомы на SSD:

| Подтом | Точка монтирования |
|--------|--------------------|
| @ | / |
| @log | /var/log |
| @pkg | /var/cache/pacman/pkg |
| @swap | /swap (без сжатия) |
| /.snapshots | Создаст Snapper |

На HDD:

| Подтом | Точка монтирования |
|--------|--------------------|
| @home | /home |

Подтом /.snapshots вручную создавать не будем: его создаст Snapper при настройке — и это будет отдельный подтом, поэтому снимки не будут попадать внутрь других снимков. Отдельный подтом @swap нужен для того, чтобы активный swap-файл не мешал Snapper создавать снимки корневого подтома @.

Примечание про гибернацию: swap-файл на 8 ГБ рассчитан на обычный свопинг. Для ухода в спящий режим с сохранением состояния на диск swap должен быть не меньше объёма оперативной памяти (12 ГБ) — если гибернация нужна, увеличьте размер файла при создании.

## Загружаемся с установочной флешки

Загрузи компьютер с флешки Arch Linux.

Проверяем режим UEFI:

```bash
ls /sys/firmware/efi/efivars
```

Если каталог существует и команда показывает файлы — всё хорошо.

Проверяем интернет:

```bash
ping -c 4 archlinux.org
```

Если подключение напрямую через PPPoE, а не через роутер, понадобится отдельно настроить подключение в Live-среде. Не переходи к установке пакетов, пока интернет не заработает.

Включаем синхронизацию времени:

```bash
timedatectl set-ntp true
```

## Определяем наши диски

Выполняем:

```bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
```

Увидешь примерно такую картину:

```
NAME   SIZE   MODEL   TYPE FSTYPE MOUNTPOINTS
sda    232.9G SSD     disk
sdb    465.8G HDD     disk
```

Это только пример. У тебя диски могут называться иначе: например, nvme0n1 и sda.

Очень важно: далее используются условные обозначения:

- /dev/sda — SSD.
- /dev/sdb — HDD.

Перед каждой операцией сверяй реальные названия. Не копируй команды форматирования, пока не убедишься, что выбрал правильные диски.

## Размечаем SSD

Запускаем:

```bash
cfdisk /dev/sda
```

В меню:

- Выбираем gpt.
- Создаём первый раздел размером 1G, тип — EFI System.
- На оставшемся месте создаём второй раздел, тип — Linux filesystem.
- Выбираем Write → подтверждаем yes → выходим через Quit.

Получится примерно:

```
/dev/sda1  1G         EFI System
/dev/sda2  остальное  Linux filesystem
```

## Размечаем HDD

Запускаем:

```bash
cfdisk /dev/sdb
```

Создаём таблицу gpt, один раздел на весь диск, тип — Linux filesystem:

```
/dev/sdb1  весь диск  Linux filesystem
```

Выбираем Write → подтверждаем yes → Quit.

## Форматируем разделы

**Внимание:** следующие команды уничтожат содержимое выбранных разделов.

Форматируем EFI:

```bash
mkfs.fat -F32 -n EFI /dev/sda1
```

Форматируем Btrfs на SSD:

```bash
mkfs.btrfs -L ARCHROOT /dev/sda2
```

Форматируем Btrfs на HDD:

```bash
mkfs.btrfs -L ARCHHOME /dev/sdb1
```

## Создаём подтомы Btrfs на SSD

Сначала монтируем верхний уровень Btrfs:

```bash
mount -o subvolid=5 /dev/sda2 /mnt
```

Теперь создаём подтомы (включая @swap для файла подкачки):

```bash
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@pkg
btrfs subvolume create /mnt/@swap
```

Проверяем:

```bash
btrfs subvolume list /mnt
```

Снимаем монтирование:

```bash
umount /mnt
```

## Создаём подтом на HDD

Монтируем верхний уровень HDD:

```bash
mkdir -p /mnt/hdd-top
mount -o subvolid=5 /dev/sdb1 /mnt/hdd-top
```

Создаём подтом:

```bash
btrfs subvolume create /mnt/hdd-top/@home
```

Проверяем и снимаем монтирование:

```bash
btrfs subvolume list /mnt/hdd-top
umount /mnt/hdd-top
rmdir /mnt/hdd-top
```

## Монтируем подтомы

Монтируем корневой подтом SSD:

```bash
mount -o noatime,compress=zstd:3,subvol=@ /dev/sda2 /mnt
```

Создаём необходимые каталоги:

```bash
mkdir -p /mnt/boot
mkdir -p /mnt/home
mkdir -p /mnt/var/log
mkdir -p /mnt/var/cache/pacman/pkg
mkdir -p /mnt/swap
```

Монтируем EFI:

```bash
mount /dev/sda1 /mnt/boot
```

Монтируем подтом журналов:

```bash
mount -o noatime,compress=zstd:3,subvol=@log /dev/sda2 /mnt/var/log
```

Монтируем кэш Pacman:

```bash
mount -o noatime,compress=zstd:3,subvol=@pkg /dev/sda2 /mnt/var/cache/pacman/pkg
```

Монтируем подтом для swap-файла (обязательно без сжатия compress=zstd):

```bash
mount -o noatime,subvol=@swap /dev/sda2 /mnt/swap
```

Монтируем домашний каталог с HDD:

```bash
mount -o noatime,compress=zstd:3,subvol=@home /dev/sdb1 /mnt/home
```

Проверяем все точки монтирования:

```bash
findmnt -R /mnt
```

## Устанавливаем базовую систему

Включаем параллельные загрузки в Live-среде для ускорения скачивания пакетов:

```bash
sed -i 's/^#ParallelDownloads/ParallelDownloads/' /etc/pacman.conf
```

Устанавливаем базовые пакеты (включая fish):

```bash
pacstrap -K /mnt base linux-zen linux-firmware intel-ucode \
  btrfs-progs dosfstools grub efibootmgr networkmanager ppp \
  sudo fish nano vim git base-devel man-db man-pages texinfo
```

Создаём файл конфигурации монтирования:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Проверяем:

```bash
cat /mnt/etc/fstab
```

Убедись, что присутствуют все шесть точек монтирования: /, /boot, /home, /var/log, /var/cache/pacman/pkg и /swap.

## Входим в установленную систему

```bash
arch-chroot /mnt
```

## Настраиваем часовой пояс

Для Москвы:

```bash
ln -sf /usr/share/zoneinfo/Europe/Moscow /etc/localtime
```

Синхронизируем системные часы:

```bash
hwclock --systohc
```

## Настраиваем русский язык

Включаем параллельные загрузки и в самой установленной системе:

```bash
sed -i 's/^#ParallelDownloads/ParallelDownloads/' /etc/pacman.conf
```

Открываем /etc/locale.gen:

```bash
nano /etc/locale.gen
```

Раскомментируем (убираем #) строки:

```
en_US.UTF-8 UTF-8
ru_RU.UTF-8 UTF-8
```

Сохраняем (Ctrl+O, Enter) и выходим (Ctrl+X).

Генерируем локали и прописываем конфигурацию:

```bash
locale-gen
echo "LANG=ru_RU.UTF-8" > /etc/locale.conf
echo "KEYMAP=ru" > /etc/vconsole.conf
```

## Настраиваем имя компьютера

```bash
echo "archpc" > /etc/hostname
```

Открываем /etc/hosts:

```bash
nano /etc/hosts
```

Вставляем:

```
127.0.0.1   localhost
::1         localhost
127.0.1.1   archpc.localdomain archpc
```

## Устанавливаем пароль и создаём пользователя

Пароль администратора (root):

```bash
passwd
```

Создаём пользователя с оболочкой fish (замени sergey при необходимости):

```bash
useradd -m -G wheel -s /usr/bin/fish sergey
```

Устанавливаем ему пароль:

```bash
passwd sergey
```

Настраиваем sudo:

```bash
EDITOR=nano visudo
```

Раскомментируем строку:

```
%wheel ALL=(ALL:ALL) ALL
```

## Настраиваем GRUB

Открываем конфигурацию:

```bash
nano /etc/default/grub
```

Находим строку `GRUB_CMDLINE_LINUX=""` и меняем её на:

```
GRUB_CMDLINE_LINUX="rootflags=subvol=@"
```

Устанавливаем GRUB для UEFI и генерируем конфиг:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

Проверяем наличие загрузочной записи:

```bash
efibootmgr -v
```

## Настраиваем видеокарту AMD RX 580

Устанавливаем графические драйверы, Vulkan и инструменты для проверки (пакет libva-mesa-driver устарел и уже включён в mesa):

```bash
pacman -S mesa vulkan-radeon mesa-utils vulkan-tools
```

Проверить графику после установки можно командами `vulkaninfo --summary` и `vkcube`.

## Устанавливаем GNOME

```bash
pacman -S gnome gdm
systemctl enable gdm
```

## Настраиваем звук

```bash
pacman -S pipewire pipewire-alsa pipewire-pulse wireplumber
```

## Настраиваем Bluetooth

```bash
pacman -S bluez bluez-utils
systemctl enable bluetooth
```

## Настраиваем сеть

```bash
systemctl enable NetworkManager
```

Для PPPoE после загрузки GNOME: «Параметры» → «Сеть» → «+» → «DSL» → ввести логин и пароль провайдера.

## Настраиваем Snapper и загрузку снимков в GRUB

Устанавливаем Snapper, хук для Pacman и интеграцию с GRUB:

```bash
pacman -S snapper snap-pac grub-btrfs inotify-tools
```

Создаём конфигурацию для корневого подтома:

```bash
snapper -c root create-config /
```

Проверяем подтомы:

```bash
btrfs subvolume list /
```

В списке появится /.snapshots — это нормально: Snapper создал его как отдельный подтом, поэтому снимки корня не будут включать сами снимки.

Включаем таймеры снимков и службу отслеживания для GRUB:

```bash
systemctl enable --now snapper-timeline.timer
systemctl enable --now snapper-cleanup.timer
systemctl enable grub-btrfsd
```

Загляни в файл /etc/conf.d/grub-btrfsd и убедись, что служба следит за конфигурацией root (по умолчанию — так и есть). После первого же снимка пункт Snapshots появится в меню GRUB.

## Настраиваем Swap-файл (8 ГБ)

Создаём swap-файл внутри отдельного подтома /swap (команда сама отключит CoW и выставит права 600):

```bash
btrfs filesystem mkswapfile --size 8G --uuid clear /swap/swapfile
```

Активируем swap-файл:

```bash
swapon /swap/swapfile
```

Добавляем в /etc/fstab:

```bash
echo "/swap/swapfile none swap defaults 0 0" >> /etc/fstab
```

Проверяем, что swap подключился:

```bash
swapon --show
```

## Завершаем установку

Выходим из chroot:

```bash
exit
```

Размонтируем всё:

```bash
umount -R /mnt
```

Перезагружаемся (и извлекаем флешку):

```bash
reboot
```

## Проверяем систему после первого запуска

После входа в GNOME открой терминал и выполни:

```bash
uname -r
lspci -k | grep -A 3 -E "VGA|Display"
findmnt -t btrfs
swapon --show
sudo btrfs subvolume list /
sudo snapper -c root list
sudo efibootmgr -v
```
