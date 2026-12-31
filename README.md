# Dev Setup · Ubuntu 24.04 x86-64

Český výběr terminálových nástrojů. **Verze 0.1.0 sestaví plán, nic neinstaluje.** Není potřeba účet GitHub, Go ani Python. Spouštěj jako běžný uživatel na schváleném stroji.

## Stažení a spuštění

V Bashi spusť tento blok. Použije nový adresář v domovské složce, ověří SHA-256 a zobrazí nabídku.

```bash
(
  set -e
  test "$(uname -m)" = x86_64
  dir=$(mktemp -d "$HOME/dev-setup.XXXXXXXX")
  cd "$dir"
  pwd
  curl -qfsSL --proto '=https' --proto-redir '=https' https://raw.githubusercontent.com/tadeasdataobjects/dev-setup/v0.1.0/dev-setup-linux-amd64 -o dev-setup
  echo '75e1e44a10010b379856555389fabc2561e0c68d25ae54a8c9338a7e0ef12174  dev-setup' | sha256sum -c -
  chmod 700 dev-setup
  ./dev-setup menu
)
```

**← / →** rozsah · **↑ / ↓** pohyb · **mezerník** vybrat · **D** nalezené · **Enter** plán · **Esc** zpět · **Q** konec.

Pro další spuštění použij `./dev-setup menu` ve vypsaném adresáři. `./dev-setup check` vypíše inventuru. Nález souboru není zárukou funkčnosti. Přepínač `--versions` spouští programy; pouze v důvěryhodném prostředí.

## Ruční instalace přes APT

Pro systémové balíčky použij běžný postup Ubuntu. Příklad pouze pro **htop**, pokud ho chceš, chybí a máš souhlas správce:

```bash
apt-get -s install --no-install-recommends htop
```

Pokud náhled odpovídá očekávání, můžeš jej nainstalovat a ověřit:

```bash
sudo apt install --no-install-recommends htop && htop --version
```

Nekopíruj do APT celý seznam nástrojů: názvy balíčků se mohou lišit. Například `fd` je `fd-find` a `apt install yq` není požadovaný Mike Farah yq. Osobní režim nezakládá souhlas s použitím sudo.
