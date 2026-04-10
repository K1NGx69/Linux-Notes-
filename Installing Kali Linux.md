Before beginning the sessions, We should know about hypervisors (VMs) which are the over one in which we are installing the kali linux over.

#### Method of Installing Kali Linux over a system:
   - Direct Installation over a system:  1. Dual Boot 2. Single Boot 
   - Installation Over Virtual Machine or Hypervisors.

# Hypervisors:
A **Hypervisor**, or Virtual Machine Monitor (VMM), is the technology that enables virtualization. It acts as a management layer that allows one physical "host" machine to run multiple independent "guest" virtual machines (VMs).

- **Host Machine:** The actual physical hardware/server.
    
- **Guest Machine:** Each virtual instance running an OS (e.g., a Windows VM running on a Linux host).
    
- **Mechanism:** Unlike an emulator, a hypervisor allows the guest OS to execute most instructions directly on the native hardware, significantly increasing performance.


## Types of Hypervisors:
Hypervisors are generally categorized into two types based on where they sit in the software stack.

### Type-1: Bare-Metal Hypervisors

These run directly on the physical hardware of the host. They have direct access to the CPU, memory, and storage, making them highly efficient and secure.

- **Use Case:** Enterprise data centers and cloud computing (AWS, Azure).
    
- **Examples:** VMware ESXi, Microsoft Hyper-V, and Xen.
    

### Type-2: Hosted Hypervisors

These run as an application on top of an existing operating system (like Windows, macOS, or Linux). The host OS manages the hardware, and the hypervisor manages the VMs.

- **Use Case:** Personal use, software testing, and developers running different environments on a laptop.
    
- **Examples:** Oracle VM VirtualBox, VMware Workstation, and VMware Fusion.
    

---

# Installing Kali: 
Installing Kali Linux in 2026 is straightforward, whether you're using a Virtual Machine (VM) for safety or a direct "Bare Metal" installation for maximum performance.

### **Pre-Installation Checklist**

- **Hardware Requirements:** At least **2GB RAM** (4GB+ recommended), **20GB+ Disk Space**, and a **64-bit CPU**.
    
- **Download:** Always get your image from the official [Kali.org](https://www.kali.org/get-kali/) site.
    
- **Important Note:** The default credentials for fresh 2026 images are typically **Username:** `kali` | **Password:** `kali`.
    

---

## **Method 1: Installation on a Virtual Machine (Recommended)**

This is the safest method for learning. It runs Kali like an app inside your current Windows or macOS system.

### **Step-by-Step (VirtualBox Example):**

1. **Download the VM Image:** On the Kali website, select **"Virtual Machines"** instead of "Installer Image." This provides a pre-configured `.ova` file.
    
2. **Import to VirtualBox:** Open VirtualBox, go to **File > Import Appliance**, and select your downloaded Kali file.
    
3. **Adjust Settings:** Before starting, go to **Settings > System** and ensure you've allocated at least 2 processors and 4GB of RAM for a smooth experience.
    
4. **Launch:** Hit **Start**. Log in with `kali/kali`.
    
5. **Install Guest Additions:** To get full-screen mode and clipboard sharing, go to **Devices > Insert Guest Additions CD image** and run the installer script in the terminal.
    

---

## **Method 2: Direct "Bare Metal" Installation**

Use this if you want Kali to be your primary operating system or you're setting up a dedicated hacking lab.

### **Step-by-Step:**

1. **Create a Bootable USB:**
    
    - Download the **"Installer Image"** (ISO).
        
    - Use a tool like **Rufus** or **Etcher** to flash the ISO onto a USB drive (8GB+).
        
2. **Boot from USB:** Restart your computer and tap the **Boot Menu key** (usually F12, F10, or ESC) to select your USB drive.
    
3. **Graphical Install:** Select **"Graphical Install"** from the boot menu.
    
4. **Configure System:** Follow the prompts to set your language, keyboard, and hostname (default is `kali`).
    
5. **Disk Partitioning:**
    
    - _If dedicated:_ Choose **"Guided - use entire disk."**
        
    - _If Dual Booting:_ You must choose **"Manual"** to avoid deleting your Windows partition.
        
6. **Finish:** Install the **GRUB bootloader** to the primary drive when prompted. Once finished, remove the USB and reboot.
    

---

## **Essential Post-Installation Notes**

Once you are logged in, open the terminal (Ctrl+Alt+T) and run these commands immediately:

1. **Update the System:**
    
    Bash
    
    ```
    sudo apt update && sudo apt full-upgrade -y
    ```
    
2. **Change Your Password:**
    
    Bash
    
    ```
    passwd
    ```
    
3. **Snapshot (VM Only):** In VirtualBox, take a "Snapshot." If you break a configuration while practicing, you can revert to this "clean" state in seconds.
    

> 	**Security Tip:** Never use Kali as your "daily driver" for personal tasks (banking, social media). It is a specialized toolset designed for security auditing, and many of its tools run with high privileges that can be risky for general web browsing.