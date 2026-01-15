# internet-connectivity-check

A quick guide to basic Windows CMD ping commands for testing internet connectivity.

Here you go — the **English version** of all the commands and explanations 👇

---

# ✅ **1. Check Internet (simple ping)**

```bash
ping google.com
```

➡️ Sends 4 ping requests

➡️ Shows:

* Reply time (ms)
  
* Packet loss

* Average latency

---

# ✅ **2. Continuous Ping (keeps running)**

```bash
ping google.com -t
```

➡️ This will keep pinging continuously

➡️ Shows time=XXms for every response

---

# ❌ **How to Stop Continuous Ping**

Press:

### **CTRL + C**

➡️ Immediately stops the continuous ping

➡️ Shows a final summary:

* Minimum time
  
* Maximum time
  
* Average time
  
* Packet loss

---

# ⏱ **3. Ping for a specific number of times (example: 10 times)**

```bash
ping google.com -n 10
```

---

# 🔄 **4. Ping your router (check local network)**

```bash
ping 192.168.0.1
```

(Use your correct gateway address)

---

# 🌐 **5. Test with Public DNS**

```bash
ping 8.8.8.8 -t
```

---


