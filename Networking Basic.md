## **What is Networking?**

Networking is the process of connecting two or more devices so that they can **communicate with each other and share resources** such as data, files, printers, and internet access.  
Communication in a network is done using different **communication devices** and **transmission media**.
Transmission media can be:
- **Guided media**: These use cables, such as
- Coaxial cable
- Optical fiber cable
- **Unguided media**: These use waves, such as
- Radio waves
- Microwave signals
- Wi-Fi signals
Networking also uses devices like **Hub, Switch, Router, and Bridge** to make communication possible between different devices.

---
## **Hub**
A **hub** is a communication device used to connect multiple devices in a network. It is commonly used in **star topology**.
A hub works in a very simple way and is considered a **dumb device**.
### **Working of Hub (Example)**
For example, if I want to communicate with **one friend** and I send a message, but **5 friends are connected to the same hub**, then:
- My message goes to the **hub**
- The hub sends that message to **all connected devices**
- Every device checks the **IP address**
- The device whose IP address matches will **accept the message**
- All other devices will **reject (deny) the message**
This means the hub does **not check the address by itself**; it just broadcasts the data to everyone.

---
## **Switch**
A **switch** is also a communication device, but it is **more intelligent than a hub**.  
It is a **Layer 2 device** (Data Link Layer).
A switch is used within the **same network**.
### **Working of Switch (Example)**

For example, if I am communicating with my friends and I send a **ping message** to one friend:
- The message goes to the **switch**
- The switch checks its **MAC address table**
- It matches the address
- If the address exists, the switch sends the message **only to that specific device**
Unlike a hub, a switch does **not send data to all devices**, so it is faster and more secure.

---

## **Router**

A **router** is also a communication device, but it works at **Layer 3 (Network Layer)**.  
A router is used to **connect different networks**.
### **Example of Router**
If we want to connect:
- One **LAN** to another **LAN**
- Or a **local network to the internet**
Then we use a **router**, not a switch.
A router uses **IP addresses** to decide the best path for data to travel.

---
## **Network Topologies**

Network topology refers to the **physical or logical arrangement of devices** in a network.
There are **five main types of topologies**.
---
### **1. Bus Topology**
In **bus topology**, a **single main cable** is used, and multiple devices are connected to it.
- The central cable is very important
- If the main cable gets damaged, the **whole network stops working**
---
### **2. Mesh Topology**
In **mesh topology**, every device is **directly connected** to every other device.
- Many cables are used
- If one cable fails, it **does not affect other connections**
- This topology is very reliable but expensive
---
### **3. Star Topology**
In **star topology**, a **hub or switch** is placed in the center.
- All devices are connected to the central hub
- If the hub gets defective, **the entire network fails**
---
### **4. Ring Topology**
In **ring topology**, each device is connected to **two other devices**, forming a circular structure.
- Data travels in one direction
- If one device fails, the network can be affected
---
### **5. Tree Topology**
Tree topology is a combination of **star and bus topology**.
- Devices are connected in a hierarchical structure
- Mostly used in large organizations
---
## **OSI Model**

The **OSI (Open System Interconnection) Model** consists of **seven layers**.  
Each layer has a specific function in network communication.
### **The Seven OSI Layers Are:**
1. Application Layer
2. Presentation Layer
3. Session Layer
4. Transport Layer
5. Network Layer
6. Data Link Layer
7. Physical Layer
---

## **Explanation of OSI Layers with Examples**

---
### **1. Application Layer**
This layer is closest to the user.  
It allows users to **interact with the network**.
**Example:**
- Sending an email
- Browsing a website
- Using WhatsApp
Protocols used:
- HTTP
- FTP
- SMTP
---
### **2. Presentation Layer**
This layer is responsible for:
- Data formatting
- Encryption and decryption
- Compression
**Example:**
- Converting data into readable format
- Encrypting a WhatsApp message before sending
---
### **3. Session Layer**
This layer manages **sessions** between devices.
Functions:
- Starting a session
- Maintaining a session
- Ending a session
**Example:**
- A video call session on Zoom
- Login session on a website
---
### **4. Transport Layer**
This layer ensures **reliable data transfer**.
Functions:
- Data segmentation
- Error control
- Flow control
Protocols:
- **TCP** (reliable)
- **UDP** (fast but unreliable)
**Example:**
- TCP is used for emails
- UDP is used for live streaming
---
### **5. Network Layer**
This layer is responsible for **routing and IP addressing**.
**Example:**
- A router decides the best path for data
- IP address like 192.168.1.1
---
### **6. Data Link Layer**
This layer handles:
- MAC addresses
- Error detection
**Example:**
- Switch works at this layer
- Data is converted into frames
---
### **7. Physical Layer**
This layer deals with **hardware and physical transmission**.
**Example:**
- Cables
- Connectors
- Electrical signals

---
