# Kathara lab18

Copy each `.example` file under `shared/` to the same path without the `.example` suffix. Fill in the credentials for your lab. Set the same RADIUS shared secret in `radius.startup` and your local `shared/hostapd-nac.conf`. Keep local credentials out of Git commits.

The switch uses `10.28.50.1/24` and FreeRADIUS uses `10.28.50.2/24`. Run `kathara lstart` from this directory after preparing the local configurations.
