Step 1: System Requirements
Before you begin, make sure your system meets the minimum requirements:

OS: Ubuntu 20.04 or later (64-bit)

Disk Space: At least 500 GB of free disk space (preferably SSD)

RAM: Minimum 2 GB (4 GB or more recommended)

Internet: Broadband with high upload and download speeds, unlimited bandwidth

Step 2: Update Your System
Open a terminal and run:
sudo apt update && sudo apt upgrade -y

Install required dependencies:
sudo apt install -y software-properties-common curl gnupg lsb-release

Step 3: Add Bitcoin PPA and Install Bitcoin Core
Add the Bitcoin PPA maintained by Bitcoin developers:
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt update

Install Bitcoin Core:
sudo apt install -y bitcoind

Verify the installation:
bitcoind --version

Step 4: Create the Bitcoin Configuration Directory
Bitcoin Core looks for a configuration file in the ~/.bitcoin/ directory.
mkdir -p ~/.bitcoin

Step 5: Create and Edit Configuration File
Create the bitcoin.conf file:
nano ~/.bitcoin/bitcoin.conf

Paste the following basic configuration (edit as needed):
server=1
daemon=1
txindex=1
rpcuser=yourusername
rpcpassword=yourstrongpassword
rpcallowip=127.0.0.1
listen=1
listenonion=1
dbcache=600
maxconnections=40
txindex=1: Enables a full transaction index (required for some apps).

dbcache=600: Allocates 600MB RAM for the database cache (adjust to your RAM).

maxconnections=40: Limit the number of peers (adjust if needed).

Save and exit (Ctrl + O, Enter, Ctrl + X).

Step 6: Open Required Ports in Firewall
Enable UFW if not already:
sudo ufw enable
Allow port 8333 (Bitcoin P2P network):
sudo ufw allow 8333

Verify UFW status:
sudo ufw status

Step 7: Start Bitcoin Core Daemon
Run the Bitcoin daemon:
bitcoind

Check if it is running:
bitcoin-cli getblockchaininfo
This will show sync progress, block height, and status.

Step 8: Monitor Synchronization
Bitcoin Core will now begin downloading the full blockchain, which can take several days depending on your internet speed and disk performance.

Check sync progress periodically:
bitcoin-cli getblockchaininfo

You can also view the debug log:
tail -f ~/.bitcoin/debug.log

Step 9: Set Up Autostart (Optional)
To have Bitcoin Core start at boot, add it to crontab:
crontab -e

Add the following line at the end:
@reboot /usr/bin/bitcoind

Step 10: Keep Software Up-to-date
Periodically update Bitcoin Core:
sudo apt update
sudo apt upgrade bitcoind -y

Optional: Pruned Node (If Low on Disk Space)
If you don’t have enough space for the full blockchain, you can run a pruned node.

Edit bitcoin.conf and add:
prune=550
This will keep only the latest 550 MB of block data while still participating fully in the network.

Security Recommendations
Use strong RPC credentials.

Do not expose the RPC port (default 8332) to the internet.

Consider running behind Tor for anonymity.

Regularly backup wallet.dat if using the node as a wallet (found in ~/.bitcoin/).
