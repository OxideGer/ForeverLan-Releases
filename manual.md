# ForeverLan 1.0.0

Free • Tempritscher (OxideGer)

Play WoW Forever on your home network. Host and friends can use different systems.

| System | Start |
|---|---|
| Windows 10 or 11 (x64) | Extract the archive and run ForeverLan.exe. The app is not signed, so SmartScreen may ask before the first start. |
| Linux (x64, with a desktop) | `tar -xzf ForeverLan-1.0.0-linux-x64.tar.gz`, then run `ForeverLan` in the new folder. |
| macOS 14 or newer (Apple silicon) | Extract the archive and open ForeverLan.app. The app is not notarized by Apple. macOS blocks the first start, allow it under System Settings › Privacy & Security › Open Anyway. |

ForeverLan starts in the language of your system. You can change it at the top right.

## Host

You need a set-up WoW Forever repack with its MySQL, login server and world server running, realm 70 set to this PC and your home network. On Windows this network must be set to private.

1. Make a backup of your repack before the first time.
2. Open Host, choose the repack folder (the one with "server" and "repack") and your Wi-Fi or Ethernet network.
3. Give the server a name and press Start hosting. ForeverLan lists every change. Nothing happens before you confirm.
4. Confirm the administrator prompt for the firewall. Both servers restart, which disconnects players and can take several minutes.
5. Tell your friends the address and compare the fingerprint with them.
6. Keep ForeverLan open. Press Stop hosting when you are done. The old settings return and the servers restart once more.

What changes while you host:

- The bind addresses of both servers and the addresses of realm 70. The original lines are saved first.
- Windows: three firewall rules for login and web login, game world, and server discovery (UDP 5353). They only apply to your private network, the chosen adapter and the two server programs.
- Linux: an nftables table that limits the three game ports to your home network. If ufw or firewalld is active, ForeverLan also adds rules there for the same network.
- macOS: pf rules that limit the three game ports to your home network. If the macOS firewall is on, both server programs are allowed in it.

If the PC crashes or the network changes, open ForeverLan again with the same user account and press Restore under Host. MySQL must be running. Do not delete session.dat in the ForeverLan data folder before that (see Privacy). On Linux and macOS the game ports stay blocked for other computers until you restore or restart the computer.

## Join

Your friend needs the WoW Forever client, the launcher and an account on the host's server.

1. Open Join and choose your home network. Servers appear in the list. If none appears, enter the address shown on the host PC.
2. Press Check connection. ForeverLan then shows the fingerprint of the server.
3. Compare it with the one on the host PC. Only continue if both are the same.
4. Press Join with launcher and pick the launcher: WoWForeverLauncher.exe on Windows, WowForeverLauncher or forever-launcher-linux-x64 on Linux, WoW Forever Launcher.app on macOS. The join code is on the clipboard.
5. Choose "Join a friend" in the launcher, paste the code and confirm the same fingerprint.

To return to your own server, select "This PC (own server)" in the launcher.

## Diagnostics

Tests login, web login and game world one by one, on this PC or on one computer in your network. "Refused" means the service is not running or uses another port. "Timed out" points to a firewall or to Wi-Fi isolation in the router. The report contains service names, ports and results only.

## When hosting does not start

- **Host for friends is active** – switch it off in the launcher. Both modes cannot run together.
- **A firewall rule already exists** – another rule covers the ports or the server programs. ForeverLan does not change rules it did not create. Remove the rule in Windows Firewall and try again. (Windows)
- **This firewall is not supported** – Linux needs nftables, and another firewall than ufw or firewalld must not block the ports. On macOS, switch off "Block all incoming connections".
- **No administrator prompt on Linux** – ForeverLan asks through pkexec. Install the `pkexec` or `polkit` package of your distribution if it is missing. Your desktop also needs a polkit agent, which GNOME, KDE and most others bring along.
- **Servers** – start the servers the way the repack does. Only one login server and one world server may run on the PC. ForeverLan writes their console output to server/logs on Linux and macOS.
- **No private network** – on Windows, set the network to private in the settings, only at home. Linux and macOS do not know this setting, so ForeverLan asks you before it starts.
- **Friends on Linux find no server** – ufw and firewalld block the answers of the search. Enter the address by hand.

## Limits

- IPv4 only. Hosting works on real Wi-Fi and Ethernet adapters with a home address, not on VPNs or network bridges.
- No package for Intel Macs and for Linux on ARM.
- Joining through the launcher needs the default ports 1119, 8081 and 8085.
- Router ports or tunnels that already exist are not detected.
- A session between two real PCs has not been confirmed yet. On Linux and macOS, switching, firewall and recovery were tested on GitHub machines with stand-in servers, on Linux with separate test networks for friends and strangers. The complete repack was not part of that.
- German and English were written directly. The other 30 languages were created with AI assistance and have not been reviewed by native speakers.

## Privacy

ForeverLan has no telemetry and makes no internet connections. The Discord and coffee (PayPal) buttons only open your browser. It stores its language, confirmed servers and the recovery file in its data folder: %LOCALAPPDATA%\ForeverLan on Windows, ~/.local/share/ForeverLan on Linux and ~/Library/Application Support/ForeverLan on macOS.

License: free to use, see LICENSE.txt. Artwork: based on the Forever Launcher, MIT license, see LICENSE-ForeverLauncher.txt. Other components: see THIRD-PARTY-NOTICES.txt.
