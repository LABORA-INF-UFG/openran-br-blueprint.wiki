All test xApps below were made by modifying OSC's [Hello-World Python Framework xApp](https://github.com/o-ran-sc/ric-app-hw-python).

# Deploying xApps

To perform the xApp deployment experiments, clone this repository:
```bash
git clone "https://github.com/LABORA-INF-UFG/openran-br-blueprint"
cd openran-br-blueprint
```

## Check-gNB xApp test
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

## Bouncer-xApp test
We build and install a Bouncer xApp that subscribes to all available gNBs and responds Insert messages (from the E2 Nodes) with Control messages. Do this by executing:

```bash
cd blueprint_v1/bouncer-xapp/
bash update_xapp.sh
cd ../..
```

To watch the xApp logs, execute this script:
```bash
bash blueprint_v1/bouncer-xapp/watch_xapp.sh
```

### Bouncer xApp explanation
This xApp replicates the [Bouncer-RC C++ xApp](https://github.com/LABORA-INF-UFG/bouncer-rc) by using the OSC Python xApp framework. The figure below illustrates the RIC communication interfaces used when executing the xApp:

![Bouncer xApp architecture](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/xapp_bouncer_architecture.png)

Installing the xApp (by the dms_cli install command) initiates its startup routine:
- Registrating the xApp on the Application Manager (AppMgr)
- Registering a signal handler for SIGTERM, SIGQUIT, and SIGINT signals, which stop the xApp execution
- Starting a REST server on 8080 port for logging received GET and POST messages
- Consulting the Shared Data Layer (SDL) for which E2 nodes are available
- Sending a subscription request for each E2 node via a REST POST message to the Subscription Manager (SubMgr)

The startup routine is depicted below:

![Bouncer xApp startup](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/xapp_bouncer_startup.png)

The xApp loop consists of:
- Receiving an INSERT message from the E2 nodes via RIC Message Router (RMR)
- Decoding the ASN.1 received message
- Encoding a ASN.1 message with a CONTROL response
- Replying the CONTROL message to the sender

The xApp loop is depicted below:

![Bouncer xApp loop](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/xapp_bouncer_loop.png)


When the xApp is uninstalled (by the dms_cli uninstall command), the xApp receives a SIGTERM signal, which triggers:
- Sending a subscription deletion request to the SubMgr for each active subscription
- Deregistering the xApp from AppMgr
- Shutting down the REST server

The termination routine is depicted below:

![Bouncer xApp termination](https://github.com/LABORA-INF-UFG/openran-br-blueprint/blob/main/docs/figs/xapp_bouncer_termination.png)

The figures representing the Bouncer xApp behaviour were constructed by consulting these references:
- [OSC's Routing Manager Documentation](https://docs.o-ran-sc.org/projects/o-ran-sc-ric-plt-rtmgr/en/latest/api-docs.html)
- [OSC's Subscription Manager Documentation](https://docs.o-ran-sc.org/projects/o-ran-sc-ric-plt-submgr/en/latest/user-guide.html#recommendations-for-xapps)
- [Bouncer-RC original paper (RIC-O)](https://www.inf.ufpr.br/elias/papers/2024/RIC-O-JSAC2024.pdf)

### ASN.1

The ASN.1 messages used in the bouncer loop are encoded/decoded using the [Pycrate](https://github.com/P1sec/pycrate) library. The ASN.1 message structure definitions are in `src/asn1_defs/`. They are compiled using the `pycrate/tools/pycrate_asn1compile.py` script. The only change from bouncer-rc original `.asn.1` files is replacing `2^32` by `4294967296`, since the compiler doesn't understand the `^` syntax. If you want to recompile the ASN.1 definitions, clone the Pycrate repository and execute this command to generate the `ASN1_DEFS.py` file:
```bash
python pycrate/tools/pycrate_asn1compile.py -i openran-br-blueprint/blueprint_v1/bouncer-xapp/src/asn1_defs/e2ap-v02.02.03.asn1 openran-br-blueprint/blueprint_v1/bouncer-xapp/src/asn1_defs/e2sm-v02.01.asn1 openran-br-blueprint/blueprint_v1/bouncer-xapp/src/asn1_defs/e2sm-rc-v01.02.03.asn1 -o ASN1_DEFS
```

## Troubleshoot
Sometimes the E2SIMs may start before the E2 Term is ready, which may cause the E2 nodes to not be registered in the SDL. If the xApp logs `"Number of gNBs: 0"`, then restart the E2SIMs by deleting their pods, which triggers Kubernetes to deploy them again. The commands below automatize this procedure:
```bash
kubectl -n ricplt delete pod $(kubectl get pods -n ricplt -o wide | grep e2simid1 | awk '{print $1}')
kubectl -n ricplt delete pod $(kubectl get pods -n ricplt -o wide | grep e2simid2 | awk '{print $1}')
```