#### **Play:** Setup Known Hosts With Port
**Issue:** ssh-keyscan failing and mentioning unhandled exception with 'pipe' \
**Solution:** 
```console
sudo echo "ServerAliveInterval 60" >> ~/.ssh/config
sudo /etc/init.d/ssh restart
```

---

#### **Play:** Copy SSH key to clients
**Issue:** Man-in-middle or DNS Spoofing warnings when connecting to SSH \
**Solution:** 
```console
ssh-keygen -f ~/.ssh/known_hosts -R "{{ REPLACE_WITH_SERVER_ALIAS }}"
```

---

#### **Play:** Copy SSH key to clients
**Issue:** Hanging on specific server, specifically with a reinstall \
**Solution:** Clear the old key from ~/.ssh/known_hosts, or delete entire file
```console
rm ~/.ssh/known_hosts
```

---

