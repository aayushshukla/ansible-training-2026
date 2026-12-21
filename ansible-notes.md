# Ansible inventory commands

    - if we dont want to write inventory file each time we can go to
    - path : /etc/ansible/hosts and modify hosts.ini file

    - ansible -i inventory.ini -m ping all
    - ansible -i inventory/hosts.ini -m ping all
    - ansible -i inventory/hosts.ini -m ping servename
        - example  ansible -i inventory/hosts.ini -m ping ubuntu@123.189.1.1

    - ansible  groupname -i inventory/hosts.ini -m ping
        - example : ansible localservers -i inventory/hosts.ini  -m ping
        - it will ping to all servers grouped as localservers

    - ansible-inventory -i inventory/hosts.ini  --graph
    - ansible-inventory -i inventory/hosts.ini  --list

## hosts.ini

    [localservers]
    #group name
    # localhost : target machine
    # ansible_connection :  tell ansible to execute task locally without SSH
    localhost ansible_connection=local
    #[webservers]
    #web1 ansible_hosts=192.169.1.10
    #web  ansible_host=192.169.1.11
    #[dbservers]
    #db ansible_host=192.168.1.20
    #[all:vars]
    #asible_user=admin`

# Ansible Cfg :

    - it is configuration file  used to customized Ansibles default behaviour

    -  vim ansible.cfg

            [defaults]
            # default inventory location
            inventory = ./inventory/hosts.ini
            # controls retry file generation
            retry_files_enabled=false

    -  ansible-config dump --only-changed

    - Ansible search configuration files in this order:
         - environment variable , ANSIBLE_CONFIG , current directory ansible.cfg  ,  home directory .ansible.cfg
         - system  /etc/ansible/ansible.cfg

    - test :  ansible localhost -m ping
         - we dont need -i inventory/hosts.ini  because we configured deafault inventory .

# Ad Hoc Command

    - ad hoc commands are great for tasks you repeat rarely.
    For example, if you want to power off all the machines in your lab when you go on vacation, you could execute a quick one-liner in Ansible without writing a playbook.

    An ad hoc command looks like this:

       $ ansible [pattern] -m [module] -a "[module options]"
       # ansible  ansible command
       # host-pattern  :  target host or group
       #-m   module name
       # -a   argument passed to module
       #  -b   root user  / become roor
       # -k  ask for sudo password    -i inventory
       # -v verbose output
       # -f   number of parallel forks
       # -u  specify remote user

       examples :  ansible localhost -m command -a "hostname"
                -   ansible localhost -m command -a "date"
                -  ansible localhost -m shell -a "ps aux | head"
                -  commands run directly and command doesnt suppot pipe  where as shell executes through a shell  shell support piper
                - ansible localhost -m ping all
                -  install git
                   - ansible localhost -m apt -a "name=git state=present"  -b -k
                      - apt : package management module
                      - name=git :  package to install
                      - state=present : ensure git is installed /  if state=absent it mean to package is uninstall
                      -b
                - ansible localhost -m file -a "path=./mytest.txt state=touch"

# Ansible playbooks

- Ansible Playbooks provide a repeatable, reusable, simple configuration management and multimachine deployment system that is well suited to deploying complex applications. If you need to execute a task with Ansible more than once, you can write a playbook and put the playbook under source control. You can then use the playbook to push new configurations or confirm the configuration of remote systems.

- Playbooks allow you to perform the following actions:
  - Declare configurations.

  - Orchestrate steps of any manual ordered process on multiple sets of machines in a defined order.

  - Launch tasks synchronously or asynchronously.

  ### Playbook have

      - Play   : it is single , complete execution  unit with in the playbook . It specifies host to target  and what task to execute .
          - plays are used to group together related task and execute them in specific order.

      -Tasks:   individual action within a play that uses module to perform operation on managed nodes.
                each task executes in orderes and can include conditions , loops and handlers.

  - Modules: are building blocks of Ansible Tasks. - these are small program that perfomr a specific action on managed node such as installing a package , copy a file or managing services etc.

           - name : Install Nginx
             apt :
                name : nginx
                state: present

  - Collections

  ### Example 1

        vim first-playbook.yml


        ---
            #Name of the playbook
            - name: My First Ansible Playbook

            #target inventory group
            hosts: localservers
            # executes taskes with elevate privilages
            become: false

            #list of tasks
            tasks:

                - name: Print Welcome Message
                debug:
                    msg: "Welcome in ansible playbook world"

                - name: Display HostName
                command : hostname

                - name: Display Current User
                command: whoami

                - name:  Current Working Directory
                command: pwd

                - name:  Current Date
                command : date


        - check syntax of playbook:

        aayush@Aayush:~/ansible-training/playbooks$   ansible-playbook -i ../inventory/hosts.ini  first-playbook.yml --syntax-check

        - List tasks
          -  ansible-playbook playbooks/first-playbook.yml  --list-tasks

        - Execute playbook
           -  ansible-playbook playbooks/first-playbook.yml

  ### Example 2:

        ---
        - name: Install and configure Nginx
        hosts: localservers
        become: true

        tasks:

            # Step 1: Update Ubuntu package repository
            - name: Update apt package index
            apt:
                update_cache: yes

            # Step 2: Install Nginx
            - name: Install Nginx package
            apt:
                name: nginx
                state: present

            # Step 3: Start Nginx service
            - name: Start Nginx service
            service:
                name: nginx
                state: started

            # Step 4: Enable Nginx service
            - name: Enable Nginx service
            service:
                name: nginx
                enabled: yes

            # Step 5: Check Nginx service status
            - name: Check Nginx service
            command: nginx -t
            register: nginx_status
            changed_when: false

            # Step 6: Display result
            - name: Display Nginx validation result
            debug:
                var: nginx_status.stdout_lines

  - ansible-playbook playbooks/nginx-playbook.yml --syntax-check
  - ansible-playbook -i inventory/hosts.ini playbooks/nginx-playbook.yml --ask-become-pass
  - enter password

  nginx -v
  sudo nginx -t
  sudo systemctl status nginx

## Assignment 1

    Write a playbook that installs git and curl.
    Write a playbook that creates the directory /opt/practice with mode 0755 and a file hello.txt inside it containing "Hello Ansible".
    Write a playbook that starts and enables the ssh service.
    Write a playbook that prints the hostname, OS name and IP address using debug and facts.

# Variable :

    - it is used to store values that can be reused throughtout the playbooks.
    - instead of hardcoding the values multiple time we define them once and reference then whereever required

    vim playbooks/variabledemo.yml


    ---
    - name: Variable demo1
    hosts: localservers
    connection: local

    vars:
        package_name: git
        message: Variable demo installing git

    tasks:
        - name: Display Message
        debug:
            msg: "{{ message }}"

        - name : Install Git Package
        apt:
            name: "{{ package_name }}"
            state: present
        become: yes

- ansible-playbook playbooks/variablesdemo-playbook.yml --syntax-check
- ansible-playbook playbooks/variablesdemo-playbook.yml --ask-become-pass
- git --version

~
