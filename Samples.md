Here is the demonstration of the tool I have used for performing an HTB Lab (Retired Machine with Writeup) with ESC1 vulnerability

1. Request and Export certificates via DCOM/SMB with current login user context
<img width="1679" height="694" alt="2025-11-02_21-20" src="https://github.com/user-attachments/assets/be7f0c93-d9c8-45ae-8760-98f048d4756c" />
 
2. Certificate stored successfully
<img width="1123" height="363" alt="2025-11-02_21-20_1" src="https://github.com/user-attachments/assets/2e5c3f4b-84fa-45fe-a445-ce818ee3fdb0" />

3. Used certipy to retrieve TGT and extract NTLM hash (There are other methods such as ldap-shell/Retrieving TGT and inject into current session also works)
<img width="1217" height="191" alt="2025-11-02_21-27" src="https://github.com/user-attachments/assets/5a743843-d86c-484f-a6fa-afe22f377363" />

4. Logged in as high privilege user
<img width="1400" height="250" alt="2025-11-02_21-28" src="https://github.com/user-attachments/assets/9c5001b1-28c5-42ff-92a5-9d056881bd3e" />
