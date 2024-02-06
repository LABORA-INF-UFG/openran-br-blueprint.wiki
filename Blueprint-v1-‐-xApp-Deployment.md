All test xApps below were made by modifying OSC's [Hello-World Python Framework xApp](https://github.com/o-ran-sc/ric-app-hw-python).

## Deploying xApps

To perform the xApp deployment experiments, clone this repository:
```bash
git clone "https://github.com/LABORA-INF-UFG/openran-br-blueprint"
cd openran-br-blueprint
```

### Check-gNB xApp test
We build and install a Check-gNB xApp that loops logging the IDs of the connected gNBs for each second. Do this by executing:

```bash
cd blueprint_v1/check-gnb-xapp/
bash update_xapp.sh
cd ../..
```

To watch the xApp logs, execute this script:
```bash
bash blueprint_v1/check-gnb-xapp/watch_xapp.sh
```