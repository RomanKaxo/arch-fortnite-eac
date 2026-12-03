<p align="center"><img src="assets/banner.svg" alt="Fortnite na Arch Linuxu" width="100%"></p>

**Arch zůstává tvůj hlavní systém.** Pro Fortnite jen jednou restartuješ do druhého jádra
od CachyOS. Po dalším restartu jsi zpátky. Anti-cheat se nijak neobchází.

| ✅ Ověřeno | 3. 12. 2026, jeden počítač |
|---|---|
| Deska | ASUS PRIME B760M-A WIFI D4 |
| Grafika | NVIDIA RTX 4060 Ti, ovladač 620.73.04 |
| Jádro | linux-cachyos-eac 7.3.5-2 |

Na jiném hardwaru to zkoušené není.

> [!CAUTION]
> Mění se start počítače a klíče Secure Bootu. Špatný krok může znamenat, že systém nenaběhne.
> Máš šifrovaný disk vázaný na TPM nebo Windows s BitLockerem? Nejdřív si zajisti obnovovací klíč.
> Všechno děláš na vlastní riziko.

## 🗺️ Jak to funguje

```mermaid
flowchart LR
  A[Arch Linux<br>výchozí] -- fortnite-rezim --> B[CachyOS zavaděč<br>+ EAC jádro]
  B --> C[Fortnite]
  C -- obyčejný restart --> A
```

## 📋 Co potřebuješ

- [ ] UEFI, TPM 2.0, zapnuté VT-d / IOMMU
- [ ] Arch se systemd-boot (tady s UKI), ESP v `/boot`
- [ ] U NVIDIA stejná verze `linux-cachyos-eac-nvidia-open` a `nvidia-utils`
- [ ] Telefon s tímhle návodem, než budeš v BIOSu
- [ ] [Wiki CachyOS](https://wiki.cachyos.org/configuration/easy_anti_cheat/) po ruce: požadavky se můžou změnit

## 🔧 Instalace (jednou)

### Krok 1: Záloha
    sudo cp -a /boot /root/zaloha-boot
    efibootmgr -v | sudo tee /root/zaloha-efibootmgr.txt
    sudo cp /etc/pacman.conf /root/zaloha-pacman.conf

### Krok 2: Balíčky
    sudo pacman -S --needed sbctl sbsigntools tpm2-tools

Z mirroru CachyOS stáhni i s podpisy `.sig`: `cachyos-keyring`, `cachyos-mirrorlist`,
`cachyos-eac-signing-key`. Klíč CachyOS přidej a **zkontroluj otisk** proti wiki:

    sudo pacman-key --recv-keys F3B607488DB35A47 --keyserver keyserver.ubuntu.com
    sudo pacman-key --finger F3B607488DB35A47
    sudo pacman-key --lsign-key F3B607488DB35A47
    sudo pacman-key --verify BALICEK.pkg.tar.zst.sig BALICEK.pkg.tar.zst
    sudo pacman -U cachyos-keyring-*.zst cachyos-mirrorlist-*.zst cachyos-eac-signing-key-*.zst

Do `/etc/pacman.conf` přidej repozitář **pod** repozitáře Archu:

    [cachyos]
    Include = /etc/pacman.d/cachyos-mirrorlist

    sudo pacman -Sy
    sudo pacman -S linux-cachyos-eac linux-cachyos-eac-nvidia-open

(Zde byly balíčky instalované ze stažených souborů přes `pacman -U` po ověření podpisů.)
Systém pak aktualizuj běžným `pacman -Syu`, ať nezůstane v polovičním stavu.

### Krok 3: Vlastní klíče a podpis Archu
    sudo sbctl create-keys
    sudo sbctl sign -s /boot/EFI/Linux/arch-linux.efi
    sudo sbctl sign -s /boot/EFI/systemd/systemd-bootx64.efi
    sudo sbctl sign -s /boot/EFI/BOOT/BOOTX64.EFI
    sudo sbctl sign -s -o /usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed /usr/lib/systemd/boot/efi/systemd-bootx64.efi
    sudo sbctl verify

**Soubory od CachyOS nikdy nepodepisuj přes sbctl.** Anti-cheat chce jejich jediný podpis.

### Krok 4: Zavaděč CachyOS bokem
Z balíčku `systemd-boot-cachyos-signed` jen **rozbal** podepsaný zavaděč (neinstaluj ho)
do `/boot/EFI/cachyos-eac/systemd-bootx64.efi` a přidej UEFI položku:

    sudo efibootmgr --create --disk /dev/DISK --part CISLO_ESP \
      --label "Arch Fortnite (CachyOS EAC)" --loader '\EFI\cachyos-eac\systemd-bootx64.efi'

Nová položka se zařadí na první místo: vrať původní pořadí přes `efibootmgr -o`.

`/boot/loader/entries/cachyos-eac.conf`:

    title   Arch (Fortnite)
    sort-key zz-fortnite
    linux   /vmlinuz-linux-cachyos-eac
    initrd  /initramfs-linux-cachyos-eac.img
    options root=PARTUUID=TVOJE_PARTUUID rw rootfstype=ext4 zswap.enabled=0 lockdown=integrity lsm=landlock,lockdown,yama,integrity,bpf iommu.passthrough=0 intel_iommu=on module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1

(`intel_iommu=on` je pro Intel.) V `/boot/loader/loader.conf` nech `default arch-linux.efi`.

### Krok 5: Secure Boot v BIOSu (názvy platí pro ASUS)
1. `systemctl reboot --firmware-setup`
2. Boot → Secure Boot → Secure Boot Mode **Custom** → Key Management → **Clear Secure Boot Keys**
3. Naběhni do Archu, `sbctl status` musí hlásit Setup Mode:

       sudo sbctl enroll-keys --microsoft --firmware-builtin --custom

4. V BIOSu **OS Type → Windows UEFI mode**. Nedávej „Install Default Keys“.

Když počítač nenaběhne: **OS Type → Other OS**.

Mazání klíčů vyprázdní i seznam zneplatněných podpisů (dbx). Tento postup ho neobnovuje.

## 🎮 Hraní

Skript z tohoto repozitáře si nainstaluješ jednou:

```bash
git clone https://github.com/RomanKaxo/arch-fortnite-eac.git
cd arch-fortnite-eac
sudo install -m755 bin/fortnite-rezim /usr/local/bin/
install -Dm644 config/fortnite-rezim.desktop ~/.local/share/applications/fortnite-rezim.desktop
```

Pak stačí `fortnite-rezim` v terminálu nebo ikona **Fortnite režim** (ikona počítá s terminálem
a `sudo`). `fortnite-rezim --nanecisto` jen ukáže, co by udělal.

Po naběhnutí: `sudo eac-status` (skript z wiki CachyOS, má projít všechno) a spusť
Epic Games Launcher. **Zpátky do Archu:** obyčejný restart.

## 🆘 Když se něco pokazí

| Problém | Co s tím |
|---|---|
| Počítač nenaběhne | BIOS → Boot → Secure Boot → **OS Type: Other OS** |
| `eac-status`: Setup Mode | Klíče nejsou nahrané nebo chybí restart (krok 5) |
| `eac-status`: zavaděč není podepsaný CachyOS | Startovalo se přes zavaděč Archu, použij `fortnite-rezim` |
| `eac-status`: Boot also verified by Database Key | Totéž, jiná cesta startu |
| `pacman -Syu` odmítá nový `nvidia-utils` | Počkej na nové jádro CachyOS, nevynucuj |

## 📁 V repozitáři

| Soubor | K čemu |
|---|---|
| `bin/fortnite-rezim` | jednorázový restart do Fortnite |
| `config/cachyos-eac.conf` | vzor položky zavaděče |
| `config/fortnite-rezim.desktop` | ikona do nabídky |

## ℹ️ Poznámky

Kroky 3 a 4 jsou sestavené podle výsledného nastavení, nejsou doslovným záznamem. Skript
`fortnite-rezim` vznikl až po ověření a zkoušený je jen nanečisto. Projekt nesouvisí
s Epic Games ani CachyOS. Chyby a zkušenosti z jiného hardwaru piš do Issues.
