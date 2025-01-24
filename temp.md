    "msg": {
        "changed": false,
        "msg": "All items completed",
        "results": [
            {
                "ansible_facts": {
                    "ansible_all_ipv4_addresses": [
                        "10.14.201.81"
                    ],
                    "ansible_bios_date": "2021-11-23T00:00:00+00:00",
                    "ansible_bios_version": "P89",
                    "ansible_datastore": [
                        {
                            "free": "1.27 TB",
                            "name": "datastore1",
                            "total": "2.60 TB"
                        },
                        {
                            "free": "120.78 GB",
                            "name": "DBS_VMBAK",
                            "total": "2.00 TB"
                        }
                    ],
                    "ansible_distribution": "VMware ESXi",
                    "ansible_distribution_build": "23794027",
                    "ansible_distribution_version": "7.0.3",
                    "ansible_hostname": "TPEDBSESX81",
                    "ansible_in_maintenance_mode": false,
                    "ansible_interfaces": [
                        "vmk0"
                    ],
                    "ansible_memfree_mb": 62041,
                    "ansible_memtotal_mb": 130942,
                    "ansible_os_type": "vmnix-x86",
                    "ansible_processor": "Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz",
                    "ansible_processor_cores": 16,
                    "ansible_processor_count": 2,
                    "ansible_processor_vcpus": 32,
                    "ansible_product_name": "ProLiant DL380 Gen9",
                    "ansible_product_serial": "SGH714WPD3",
                    "ansible_system_vendor": "HP",
                    "ansible_uptime": 4130663,
                    "ansible_vmk0": {
                        "device": "vmk0",
                        "ipv4": {
                            "address": "10.14.201.81",
                            "netmask": "255.255.252.0"
                        },
                        "macaddress": "30:e1:71:52:7c:54",
                        "mtu": 1500
                    },
                    "cluster": null,
                    "vsan_cluster_uuid": null,
                    "vsan_health": "unknown",
                    "vsan_node_uuid": null
                },
                "ansible_loop_var": "item",
                "changed": false,
                "failed": false,
                "invocation": {
                    "module_args": {
                        "esxi_hostname": null,
                        "hostname": "10.14.201.81",
                        "password": "VALUE_SPECIFIED_IN_NO_LOG_PARAMETER",
                        "port": 443,
                        "proxy_host": null,
                        "proxy_port": null,
                        "show_tag": false,
                        "username": "hanchenj@winfoundry.com",
                        "validate_certs": false
                    }
                },
                "item": "10.14.201.81"
            },
            {
                "ansible_facts": {
                    "ansible_all_ipv4_addresses": [
                        "10.10.201.10"
                    ],
                    "ansible_bios_date": "2019-05-24T00:00:00+00:00",
                    "ansible_bios_version": "P70",
                    "ansible_datastore": [
                        {
                            "free": "547.00 MB",
                            "name": "datastore1",
                            "total": "1.24 TB"
                        }
                    ],
                    "ansible_distribution": "VMware ESXi",
                    "ansible_distribution_build": "23794027",
                    "ansible_distribution_version": "7.0.3",
                    "ansible_hostname": "TPEDBSESX82",
                    "ansible_in_maintenance_mode": false,
                    "ansible_interfaces": [
                        "vmk0"
                    ],
                    "ansible_memfree_mb": 62919,
                    "ansible_memtotal_mb": 65501,
                    "ansible_os_type": "vmnix-x86",
                    "ansible_processor": "Intel(R) Xeon(R) CPU E5-2650 v2 @ 2.60GHz",
                    "ansible_processor_cores": 16,
                    "ansible_processor_count": 2,
                    "ansible_processor_vcpus": 32,
                    "ansible_product_name": "ProLiant DL380p Gen8",
                    "ansible_product_serial": "SGH514W08S",
                    "ansible_system_vendor": "HP",
                    "ansible_uptime": 4139189,
                    "ansible_vmk0": {
                        "device": "vmk0",
                        "ipv4": {
                            "address": "10.10.201.10",
                            "netmask": "255.255.248.0"
                        },
                        "macaddress": "28:80:23:a1:95:c8",
                        "mtu": 1500
                    },
                    "cluster": null,
                    "vsan_cluster_uuid": null,
                    "vsan_health": "unknown",
                    "vsan_node_uuid": null
                },
                "ansible_loop_var": "item",
                "changed": false,
                "failed": false,
                "invocation": {
                    "module_args": {
                        "esxi_hostname": null,
                        "hostname": "10.10.201.10",
                        "password": "VALUE_SPECIFIED_IN_NO_LOG_PARAMETER",
                        "port": 443,
                        "proxy_host": null,
                        "proxy_port": null,
                        "show_tag": false,
                        "username": "hanchenj@winfoundry.com",
                        "validate_certs": false
                    }
                },
                "item": "10.10.201.10"
            },
            {
                "ansible_facts": {
                    "ansible_all_ipv4_addresses": [
                        "10.10.201.12"
                    ],
                    "ansible_bios_date": "2019-07-21T00:00:00+00:00",
                    "ansible_bios_version": "P89",
                    "ansible_datastore": [
                        {
                            "free": "618.76 GB",
                            "name": "LocalDisk",
                            "total": "830.50 GB"
                        },
                        {
                            "free": "225.08 GB",
                            "name": "DS3400_LUN_0",
                            "total": "1.54 TB"
                        },
                        {
                            "free": "224.04 GB",
                            "name": "DS3400_LUN_1",
                            "total": "1.20 TB"
                        },
                        {
                            "free": "162.57 GB",
                            "name": "DS3400_LUN_2",
                            "total": "964.75 GB"
                        }
                    ],
                    "ansible_distribution": "VMware ESXi",
                    "ansible_distribution_build": "23794027",
                    "ansible_distribution_version": "7.0.3",
                    "ansible_hostname": "tpedbsesx20",
                    "ansible_in_maintenance_mode": false,
                    "ansible_interfaces": [
                        "vmk0"
                    ],
                    "ansible_memfree_mb": 98486,
                    "ansible_memtotal_mb": 130934,
                    "ansible_os_type": "vmnix-x86",
                    "ansible_processor": "Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz",
                    "ansible_processor_cores": 16,
                    "ansible_processor_count": 2,
                    "ansible_processor_vcpus": 32,
                    "ansible_product_name": "ProLiant DL380 Gen9",
                    "ansible_product_serial": "SGH736WT3S",
                    "ansible_system_vendor": "HP",
                    "ansible_uptime": 4139078,
                    "ansible_vmk0": {
                        "device": "vmk0",
                        "ipv4": {
                            "address": "10.10.201.12",
                            "netmask": "255.255.248.0"
                        },
                        "macaddress": "f4:03:43:4e:20:e4",
                        "mtu": 1500
                    },
                    "cluster": null,
                    "vsan_cluster_uuid": null,
                    "vsan_health": "unknown",
                    "vsan_node_uuid": null
                },
                "ansible_loop_var": "item",
                "changed": false,
                "failed": false,
                "invocation": {
                    "module_args": {
                        "esxi_hostname": null,
                        "hostname": "10.10.201.12",
                        "password": "VALUE_SPECIFIED_IN_NO_LOG_PARAMETER",
                        "port": 443,
                        "proxy_host": null,
                        "proxy_port": null,
                        "show_tag": false,
                        "username": "hanchenj@winfoundry.com",
                        "validate_certs": false
                    }
                },
                "item": "10.10.201.12"
            },
            {
                "ansible_facts": {
                    "ansible_all_ipv4_addresses": [
                        "10.14.201.80"
                    ],
                    "ansible_bios_date": "2019-07-21T00:00:00+00:00",
                    "ansible_bios_version": "P89",
                    "ansible_datastore": [
                        {
                            "free": "441.19 GB",
                            "name": "datastore1",
                            "total": "1.51 TB"
                        },
                        {
                            "free": "160.39 GB",
                            "name": "DBS_VMBAK",
                            "total": "2.00 TB"
                        }
                    ],
                    "ansible_distribution": "VMware ESXi",
                    "ansible_distribution_build": "23794027",
                    "ansible_distribution_version": "7.0.3",
                    "ansible_hostname": "TPEDBSESX80",
                    "ansible_in_maintenance_mode": false,
                    "ansible_interfaces": [
                        "vmk0"
                    ],
                    "ansible_memfree_mb": 119480,
                    "ansible_memtotal_mb": 130942,
                    "ansible_os_type": "vmnix-x86",
                    "ansible_processor": "Intel(R) Xeon(R) CPU E5-2667 v4 @ 3.20GHz",
                    "ansible_processor_cores": 16,
                    "ansible_processor_count": 2,
                    "ansible_processor_vcpus": 32,
                    "ansible_product_name": "ProLiant DL380 Gen9",
                    "ansible_product_serial": "SGH820TSR4",
                    "ansible_system_vendor": "HP",
                    "ansible_uptime": 13572505,
                    "ansible_vmk0": {
                        "device": "vmk0",
                        "ipv4": {
                            "address": "10.14.201.80",
                            "netmask": "255.255.248.0"
                        },
                        "macaddress": "ec:eb:b8:9a:10:ec",
                        "mtu": 1500
                    },
                    "cluster": null,
                    "vsan_cluster_uuid": null,
                    "vsan_health": "unknown",
                    "vsan_node_uuid": null
                },
                "ansible_loop_var": "item",
                "changed": false,
                "failed": false,
                "invocation": {
                    "module_args": {
                        "esxi_hostname": null,
                        "hostname": "10.14.201.80",
                        "password": "VALUE_SPECIFIED_IN_NO_LOG_PARAMETER",
                        "port": 443,
                        "proxy_host": null,
                        "proxy_port": null,
                        "show_tag": false,
                        "username": "hanchenj@winfoundry.com",
                        "validate_certs": false
                    }
                },
                "item": "10.14.201.80"
            },
            {
                "ansible_facts": {
                    "ansible_all_ipv4_addresses": [
                        "10.14.201.89"
                    ],
                    "ansible_bios_date": "2019-07-21T00:00:00+00:00",
                    "ansible_bios_version": "P89",
                    "ansible_datastore": [
                        {
                            "free": "295.23 GB",
                            "name": "LocalDisk",
                            "total": "430.50 GB"
                        },
                        {
                            "free": "222.29 GB",
                            "name": "HP_MSA_Array#2",
                            "total": "2.00 TB"
                        },
                        {
                            "free": "923.11 GB",
                            "name": "HP_MSA_Array#1",
                            "total": "2.00 TB"
                        }
                    ],
                    "ansible_distribution": "VMware ESXi",
                    "ansible_distribution_build": "23794027",
                    "ansible_distribution_version": "7.0.3",
                    "ansible_hostname": "tpedbsext01.winfoundry.com",
                    "ansible_in_maintenance_mode": false,
                    "ansible_interfaces": [
                        "vmk0"
                    ],
                    "ansible_memfree_mb": 113249,
                    "ansible_memtotal_mb": 130942,
                    "ansible_os_type": "vmnix-x86",
                    "ansible_processor": "Intel(R) Xeon(R) CPU E5-2630 v3 @ 2.40GHz",
                    "ansible_processor_cores": 16,
                    "ansible_processor_count": 2,
                    "ansible_processor_vcpus": 32,
                    "ansible_product_name": "ProLiant DL380 Gen9",
                    "ansible_product_serial": "SGH536XX98",
                    "ansible_system_vendor": "HP",
                    "ansible_uptime": 4135164,
                    "ansible_vmk0": {
                        "device": "vmk0",
                        "ipv4": {
                            "address": "10.14.201.89",
                            "netmask": "255.255.248.0"
                        },
                        "macaddress": "3c:a8:2a:0b:2b:80",
                        "mtu": 1500
                    },
                    "cluster": null,
                    "vsan_cluster_uuid": null,
                    "vsan_health": "unknown",
                    "vsan_node_uuid": null
                },
                "ansible_loop_var": "item",
                "changed": false,
                "failed": false,
                "invocation": {
                    "module_args": {
                        "esxi_hostname": null,
                        "hostname": "10.14.201.89",
                        "password": "VALUE_SPECIFIED_IN_NO_LOG_PARAMETER",
                        "port": 443,
                        "proxy_host": null,
                        "proxy_port": null,
                        "show_tag": false,
                        "username": "hanchenj@winfoundry.com",
                        "validate_certs": false
                    }
                },
                "item": "10.14.201.89"
            },
            {
                "ansible_facts": {
                    "ansible_all_ipv4_addresses": [
                        "10.22.203.81"
                    ],
                    "ansible_bios_date": "2021-11-23T00:00:00+00:00",
                    "ansible_bios_version": "P89",
                    "ansible_datastore": [
                        {
                            "free": "930.35 GB",
                            "name": "datastore1",
                            "total": "1.51 TB"
                        },
                        {
                            "free": "3.34 TB",
                            "name": "NAS_246106",
                            "total": "4.00 TB"
                        }
                    ],
                    "ansible_distribution": "VMware ESXi",
                    "ansible_distribution_build": "23794027",
                    "ansible_distribution_version": "7.0.3",
                    "ansible_hostname": "TYCDBSESX81",
                    "ansible_in_maintenance_mode": false,
                    "ansible_interfaces": [
                        "vmk0"
                    ],
                    "ansible_memfree_mb": 96100,
                    "ansible_memtotal_mb": 130934,
                    "ansible_os_type": "vmnix-x86",
                    "ansible_processor": "Intel(R) Xeon(R) CPU E5-2620 v4 @ 2.10GHz",
                    "ansible_processor_cores": 16,
                    "ansible_processor_count": 2,
                    "ansible_processor_vcpus": 32,
                    "ansible_product_name": "ProLiant DL380 Gen9",
                    "ansible_product_serial": "SGH736WT3E",
                    "ansible_system_vendor": "HP",
                    "ansible_uptime": 1716876,
                    "ansible_vmk0": {
                        "device": "vmk0",
                        "ipv4": {
                            "address": "10.22.203.81",
                            "netmask": "255.255.248.0"
                        },
                        "macaddress": "f4:03:43:4e:10:74",
                        "mtu": 1500
                    },
                    "cluster": null,
                    "vsan_cluster_uuid": null,
                    "vsan_health": "unknown",
                    "vsan_node_uuid": null
                },
                "ansible_loop_var": "item",
                "changed": false,
                "failed": false,
                "invocation": {
                    "module_args": {
                        "esxi_hostname": null,
                        "hostname": "10.22.203.81",
                        "password": "VALUE_SPECIFIED_IN_NO_LOG_PARAMETER",
                        "port": 443,
                        "proxy_host": null,
                        "proxy_port": null,
                        "show_tag": false,
                        "username": "hanchenj@winfoundry.com",
                        "validate_certs": false
                    }
                },
                "item": "10.22.203.81"
            }
        ]
    }
}
