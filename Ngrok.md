## Overview

Ngrok will generate a secure URL to your localhost server through any NAT or firewall. This is useful if you want someone to test your local build on their machine, a different OS, even mobile device browsers.

## Getting Started

Got to the [Ngrok website](https://ngrok.com/) and sign up for a free account. You will need to do this to get a authentication token.

### Download and Install

You will need to go to Ngrok's [download page](https://ngrok.com/download) and download binary for your OS and follow the corresponding instructions.  Once complete the `ngrok` command should work from your terminal.

### Connect your account
Running this command will add your account's authtoken to your ngrok.yml file. This will give you more features and all open tunnels will be listed in your dashboard.  You will find the command with your authentication token [here](https://dashboard.ngrok.com/get-started).

```
./ngrok authtoken [your own token]
```

### Open a Tunnel

Once you have your local server or other program running, you can open a tunnel pointing to the port where it's currently running. If you are running Fabric React locally with the `npm start` command then the port will be **4322**.

```
./ngrok http 4322
```
There will be a link in your terminal like http://2c566507.ngrok.io which you can now give to someone else to pull up your local build.

#### Invalid Host header

If you open the link in the browser and you see a white screen that says **Invalid Host header** you simply need to explicitly declare the Host header in your `ngrok` command.

```
ngrok http 4322 -host-header="localhost:4322"
```

