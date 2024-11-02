- hosts: all
  become: true
  gather_facts: no
  vars_prompt:
    - name: "target_user"
      prompt: "please input user name"
      private: no
    - name: "new_passwd"
      prompt: "please input the password"
      private: yes
    - name: "action_user"
      prompt: "please choose your action [ADD=1|CHANGE_PWD_ONLY=2]"
      private: no
    - name: "iso_policy"
      prompt: "please choose Password Policy [ISO=1|NONE=2]"
      private: no
  tasks:
    - name: check user is exists
      command: getent passwd "{{ target_user }}"
      register: result
      ignore_errors: yes

    - name: Add user "{{ target_user }}"
      ansible.builtin.user:
        name={{ target_user }}
      when: action_user == '1'

    - name: enable iso27001 policy for "{{ target_user }}"
      command: chage -M 90 -m 2 -I 14 "{{ target_user }}"
      when:  iso_policy == '1' and result.rc == 0

    - name: rollback iso27001 policy for "{{ target_user }}"
      command: chage -I -1 -m 0 -M 99999 -E -1 "{{ target_user }}"
      when:  iso_policy == '2' and result.rc == 0

    - name: change password for "{{ target_user }}"
      ansible.builtin.user:
        name: "{{ target_user }}"
        password: "{{ new_passwd | password_hash('sha512') }}"
      when: result.rc == 0
      ignore_errors: yes
