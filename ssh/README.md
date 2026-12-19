To install the SSH service on the server open its terminal and execute the folowing comand:
    sudo apt-get install openssh-server

Then in the file "sshd_config" located in the folder "/etc/ssh" add the following comands:
    #### Manually added configuration ####
    ## Choosing the port the service will listen to
    Port [port_number]
    ## Choosing which users will have access to the server using ssh
    AllowUsers [user_name]
    ## Restricting the user type that has remote access and that the allowed user cannot become root
    PermitRootLogin no


Then in the device you want to use to access the server (cliente computer) do one of the two: 
    
    1. If the devices operating system is Linux, just open the terminal and type the folowing comand to install the ssh:
            sudo apt-get install openssh-client
       After the installation is complete you can access the server by typing the following comand:
            ssh [user_name]@[fixed_ipv4_address] -p [port_number]
       Then insert the user password when asked and you will have access to the server.

    2. If the device is windows you need a suport app for the ssh conection. I recomend the software Putty because is open source and very light.
       After the installation is complete execute the application and you can access the server by filling in the fields as follows:
            - Hostname = [fixed_ipv4_address]
            - Port = [port_number]
            - Connection Type = ssh
       Then press the Open button and a window will open asking for the user and password. After the login with the user and password you will access the server.