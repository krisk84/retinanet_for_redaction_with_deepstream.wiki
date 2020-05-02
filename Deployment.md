Install the Deepstream 4.0 SDK (available with free Nvidia dev account) from DEB.

On your Jetson device, clone this repository with submodules:

`git clone --recursive https://github.com/krisk84/retinanet_for_redaction_with_deepstream.git`

Run the deployment script:

`cd retinanet_for_redaction_with_deepstream`

`./deploy.sh`

By default your home directory should now have a "redaction" directory.
`cd ~/redaction`

This can be changed by modifying the DESTDIR variable in deploy.sh

For the AGX (or Nano with USB camera) run the app with the agx configuration file:

`./deepstream-redaction-app -c agx.txt`

For the Jetson Nano with a CSI connected camera use the nano configuration file:

`./deepstream-redaction-app -c nano.txt`