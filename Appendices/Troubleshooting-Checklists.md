# General Troubleshooting Questions

1. Is the power plugged in?
2. Is the network cable plugged in?
3. Are the lights on the port where the network cable is plugged into on and/or flashing? No lit up lights indicate a fault in the physical network.
4. Is the service running?
5. Have you rebooted the system?

# Server Power On Procedure

1. Ensure the power cable is plugged into the server, and into either the UPS or the Power Splitter (which is itself, connected to the UPS).
2. Ensure that the Management ethernet port has a network cable plugged into it.
3. Ensure that the ethernet port closest to the power supply has a network cable plugged into it.
4. Ensure that the power supply switch is flipped to the `1` position.
5. From a computer connected to the local internet, connect to the IPMI IP address listed on the case of the server.
6. Log in to the IPMI web-gui interface. Sometimes, the IPMI will erroneously assume that you are already logged in. If you go to the IPMI IP address and appear to already be signed in, log out then log back in.
7. In the right side of the web window, click the "Power Control" button. 
8. In the following menu, select "Power On", then select "Perform Action". This may result in a pop-up, read the confirmation box, and select "Yes", "Continue", or similar.
9. (Optional; must be done from a desktop device) Select the "Remote Control" button, then the "Launch KVM" button to watch the boot process to ensure the server boots successfully. This may take some time.

# Server Power Off Procedure

## Primary Shutdown Procedure 

1. From a computer connected to the local internet, connect to the IPMI IP address listed on the case of the server.
2. Log in to the IPMI web-gui interface. Sometimes, the IPMI will erroneously assume that you are already logged in. If you go to the IPMI IP address and appear to already be signed in, log out then log back in.
3. In the right side of the web window, click the "Remote Control" button, then select the "Launch KVM" option.
4. Log into the terminal of the server using your credentials, then run the command `sudo shutdown`. This will create a 1-minute count-down before turning the shutting down the system, and inform all running processes of the impending shutdown.

## Secondary Shutdown Procedure

If the KVM session is unresponsive, the following is a backup procedure that should be used very sparingly.

1. From a computer connected to the local internet, connect to the IPMI IP address listed on the case of the server.
2. Log in to the IPMI web-gui interface. Sometimes, the IPMI will erroneously assume that you are already logged in. If you go to the IPMI IP address and appear to already be signed in, log out then log back in.
3. In the right side of the web window, click the "Power Control" button. 
4. In the following menu, select "ACPI Shutdown", then select "Perform Action". This may result in a pop-up, read the confirmation box, and select "Yes", "Continue", or similar.
4. In the unlikely event that the computer has still not shut down after several minutes, select "Power Off", then select "Perform Action". This may result in a pop-up, read the confirmation box, and select "Yes", "Continue", or similar. This should be considered a last resort.

# Container Spin-up Checklist

Containers should spin up properly on server boot.
To monitor this process:

1. Log into the server. This can be done using the IPMI (as described previously) and a web browser, or through an SSH session.
2. Once logged in, run the command `sudo lazydocker`. This will provide a terminal-GUI application that will show the current status of all running containers. In the list of containers (shown in the top-left of the window on desktop, or the top section on mobile), those failing in some fashion will be shown at the bottom of the list, and those that are actively rebooting are in the top of the list.
3. In the case where a container has failed, select the container using the arrow keys or mouse, then type the character `r`. This should reboot the container, and shift the large display to watch the logged events of the container.

# CUPS Maintenance Checklist

# Server Troubleshooting Checklist

# Single Container Troubleshooting Checklist

# Storage Issues Troubleshooting Checklist

# Physical Storage Replacement Procedure

