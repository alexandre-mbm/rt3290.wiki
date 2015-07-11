Esta página faz referência a quase todas as dicas que foram ou seriam tentadas para o bluetooth da RT3290 funcionar no Ubuntu 15.04. Originalmente o dispositivo não é habilitado naquele sistema.

Solução: [Kernel 3.13 + PATCH](#kernel-313--patch)

Versão do sistema operacional e do kernel:
```console
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 15.04
Release:	15.04
Codename:	vivid
$ uname -r
3.19.0-22-generic
```

# Barracuda72

Não tem o [PPA][barracuda72] para Ubuntu 15.04 _vivid_. O [rtbth_core_bluez.c.patch] de giutrec e forks correlatos não aplicam-se corretamente. Existem [diffs][barracuda72-diffs] que podem nos dizer algo. Uma [tentativa inicial][barracuda72-initial] [\[2\]][barracuda72-initial-at-askbuntu] de se fazer edições manuais não foi bem sucedida. Atenção para [`HAS_WPA_SUPPLICANT=y`][HAS_WPA_SUPPLICANT] não surtiu efeito.

[barracuda72]: https://launchpad.net/~barracuda72/+archive/ubuntu/ralink
[rtbth_core_bluez.c.patch]: https://gist.github.com/giutrec/a93803da786384d1606e
[barracuda72-diffs]: https://launchpad.net/~barracuda72/+archive/ubuntu/ralink/+sourcepub/3340928/+listing-archive-extra
[barracuda72-initial]: http://w3facility.org/question/ralink-rt-3290-bluetooth-problem-on-ubuntu-14-04/#answer-512857
[barracuda72-initial-at-askbuntu]:http://askubuntu.com/a/454873
[HAS_WPA_SUPPLICANT]: http://rricketts.com/installing-ralink-rt3290-wireless-drivers-in-ubuntu-12-04/

# Debian

Talvez seja o caso de herdar da _jessie_, com testes, no Ubuntu 15.04, muito do pacote [firmware-ralink].

[firmware-ralink]: https://packages.debian.org/jessie/firmware-ralink

# Kernel 3.12.0

[Não vale a pena!][kernel-3.12] Mas a consideração de que as coisas funcionam nessa versão do Linux (núcleo) serve ao aprendizado. A pessoa que encontrou [como compilar para o 3.13 com patch][kernel-3.13] faz comentários a respeito de alguns commits no kernel.

[kernel-3.12]: http://askubuntu.com/a/377973
[kernel-3.13]: http://wirama.web.id/rt3290-bluetooth-rtbth-driver-with-kernel-3-13/

# Kernel 3.13 + PATCH

[**Finalmente!**][kernel-3.13] Especificamente [aqui][kernel-3.13_helvete], com o código fonte [`rtbth-3.9.3-patched.7z`][kernel-3.13_mediafire]. Compilou redondo no Ubuntu 15.04.

[kernel-3.13_helvete]: http://wirama.web.id/rt3290-bluetooth-rtbth-driver-with-kernel-3-13/#comment-15
[kernel-3.13_mediafire]: http://www.mediafire.com/download/2t59ayhx9fxxfoh/rtbth-3.9.3-patched.7z

Se `sudo ./tools/rtbt` estiver a executar, a listagem de interfaces será bem sucedida como segue:
```console
$ rfkill list all
0: phy0: Wireless LAN
	Soft blocked: no
	Hard blocked: no
3: hci0: Bluetooth
	Soft blocked: no
	Hard blocked: no
```

# Mediatek

Simplesmente [não compila][Mediatek]. Nem com as instruções EXTRA GUIDE daquela resposta. Mas não foi testada a versão que está no [Dropbox], somente a original que é nomeada [RT3290 PCIe][rt3290-pcie], a v2.5.0.0_Rev1 de 2012-09-11, sob GPLv2. Convém compará-la com versões em [GitHub].

[Mediatek]: http://askubuntu.com/a/253660
[rt3290-pcie]: http://www.mediatek.com/en/downloads1/downloads/rt3290-pcie/
[Dropbox]: http://dl.dropbox.com/u/11876059/DPO_RT3290_LinuxSTA_V2600_20120508.tar.gz
[GitHub]: ../GitHub

# NB087

O arquivo [`NB087_Ubuntu.zip`][NB087_Ubuntu.zip] foi referido para a consulta a seu [PDF](PDF), no final das instruções de edição que seriam aplicáveis ao [Barracuda72](#barracuda72). O código fonte contido naquele ZIP [não compila][NB087_does-not-work], mas pode ainda servir para comparações e estudos.

[NB087_Ubuntu.zip]: http://downloads.zotac.com/mediadrivers/mb/download/NB087_Ubuntu.zip
[NB087_does-not-work]: http://askubuntu.com/a/339692

# UniPKG

[Fork][unipkg-github] do makepkg, o [unipkg] é um gerenciador de pacotes universal e modular. Suporta os formatos de pacote RPM, deb, TGZ do Slackware e TGZ do ArchLinux. O comando `unipkg -P deb` [seria usado][unipkg-deb] para gerar DEB a partir do arquivo `PKGBUILD`.

Para estudo futuro (pacote no AUR):
- [rt3290sta-dkms] ‒ _Drivers for rt3290 chipset wireless cards_

[unipkg]: http://freecode.com/projects/unipkg/
[unipkg-github]: /matthewbauer/unipkg
[unipkg-deb]: https://bbs.archlinux.org/viewtopic.php?pid=719213#p719213
[rt3290sta-dkms]: https://aur.archlinux.org/packages/rt3290sta-dkms/