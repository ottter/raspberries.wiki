#### **Play:** Setup Known Hosts With Port
**Issue:** ssh-keyscan failing on localhost \
**Solution:** `sudo echo "ServerAliveInterval 60" >> ~/.ssh/config`

---

#### **Play:** Copy SSH key to clients
**Issue:** Man-in-middle or DNS Spoofing warnings when connecting to SSH \
**Solution:** `ssh-keygen -f ~/.ssh/known_hosts -R "{{ REPLACE_WITH_ALIAS }}"`

---

#### **Play:** Copy SSH key to clients
**Issue:** Hanging on specific server, specifically with a reinstall \
**Solution:** Clear the old key from ~/.ssh/known_hosts, or delete entire file \
&nbsp;&nbsp;&nbsp;&nbsp; `rm ~/.ssh/known_hosts`

---

