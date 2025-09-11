# ASA Upgrade

Note that you may need to modify for your env.

* Machine Credential
* Copy file method
* Adjust connection timers etc

# File Tree

~~~

├── asa_upgrade.yml
├── get_facts.yml
├── group_vars
│   └── asa
│       └── asa.yaml
├── host_vars
│   └── asa1
│       └── asa1.yaml
├── images
│   ├── asa9-16-4-smp-k8.bin
│   └── test.txt
├── README.md
└── roles
    ├── copy_image
    │   └── tasks
    │       └── main.yml
    ├── postchecks
    │   └── tasks
    │       └── main.yml
    ├── prechecks
    │   └── tasks
    │       └── main.yml
    ├── reload
    │   └── tasks
    │       └── main.yaml
    └── set_boot
        └── tasks
            └── main.yaml
~~~
