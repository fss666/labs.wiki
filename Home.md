Welcome to the labs wiki!



[root@ansible portal]# cat playbook.yml
---
- hosts: portal
  become: true
  vars:
    doc_root: /var/www/html/example
  tasks:
    - name: Check if httpd (Apache) package is installed
      yum:
        list=httpd
      register: yumpkg2

    - debug:
        msg: "{{ yumpkg2}}"

    - name: Intall Apache
      yum:
        name: httpd
        state: latest
        update_cache: yes
 #     when: 1 == -1
      when: yumpkg2.results|selectattr("yumstate", "match", "installed")|list|length != 0


    - name: Create custom document root
      file: path={{ doc_root }} state=directory owner=apache group=apache

    - name: Set up HTML file
      copy:
        src: index.html
        dest: "{{ doc_root }}/index.html"
        owner: apache
        group: apache
        mode: 0644

    - name: Starting Apache Service
      systemd:
        state: reloaded
        name: httpd

#    - name: Configure firewall rules (allow ports)
#      iptables_raw:
#        name: allow_tcp_80
#        rules: '-A INPUT -p tcp -m tcp --dport 80 -j ACCEPT'

    - name: Apache | get iptables rules
      shell: iptables -L
      register: iptablesrules
      #become: true


    - name: Apache | add apache iptable rule
      command: /sbin/iptables -I INPUT 1 -p tcp --dport http -j ACCEPT -m comment --comment "Apache"
      #become: true
      when: iptablesrules.stdout.find("Apache") == -1
