``Welcome to the Ansible-projects wiki!


## Create users and add user to sudoers file
![image](https://user-images.githubusercontent.com/92351464/232281699-eee4e53b-b20d-4da9-bbf4-23d7f8541a77.png)


`## Create users and add user to sudoers file`
`---`
 `- hosts: servers_test`
   `user: prashanthg`
   `become: yes`
   `gather_facts: False`
   `tasks:`
    `- name: Change users password`
      `user: name={{ item }} update_password=always password={{ '9246' | password_hash('sha512') }}     `
      `with_items:`
        `- [ 'prashanthg','pavan','sreedhar' ]`
    `- name: adding users to sudoers file`
      `lineinfile: `
        `path: /etc/sudoers`
        `line: '{{ item }} ALL=(ALL) NOPASSWD:ALL'`
      `with_items:`
        `- [ 'prashanthg','pavan','sreedhar' ]`
