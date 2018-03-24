![particle photon](https://user-images.githubusercontent.com/16512379/36222369-59a33b60-11c1-11e8-8d6d-9baec92d0673.png)

#### Step 1. [Prerequisite for the project]()
**Particle Photon** is a WiFi capable micro-controller that has been used in this project.
Before proceeding with the steps, it's recommended to check an Internet access at your office, to assure that you will have no Internet connectivity problems.

Requirements:
- WiFi 2.4GHz
- Proxy free or with as little proxies as possible

If you are not sure or your Particle Photon has Internet connectivity problems, please check [Step 6. Obstacles that might occur](https://github.com/Dzefris/ValerioOneDocumentation/wiki/3.-Particle#step-6-obstacles-that-might-occur)

- [x] Prerequisite for the project
- [ ] Buy Photon and Photon Kit
- [ ] Create Account on particle.io
- [ ] Setup Particle photon
- [ ] Web IDE & Desktop IDE
- [ ] Obstacles that might occur

***

#### Step 2. [Buy Hardware](https://github.com/Dzefris/ValerioOneDocumentation/wiki/3.-Particle#step-2-buy-hardware)

- [Particle Photon](https://store.particle.io/collections/photon)
- [Particle Maker Kit](https://store.particle.io/collections/photon)
- [NeoRing Pixel](https://www.adafruit.com/product/1463)
- [9DOF Board](https://www.adafruit.com/product/3463)
- [MicroSD card](https://www.amazon.com/Micro-SD-Memory-Cards/b?ie=UTF8&node=3015433011)
- [Adapter for microSD card](https://www.amazon.com/SanDisk-microSD-Memory-Adapter-MICROSD-ADAPTER/dp/B0047WZOOO)
- [Battery](https://www.adafruit.com/product/1578)
- [Micro Lipo](https://www.adafruit.com/product/1904)

> These are components mostly needed for learning and reproducing Valerio One project. After these components are connected and whole system is set up from Android, Particle and Losant side, system should be fully functional. Valerio one hardware prototype has a few additional components that are not fully utilized through the version of the system prototype explained in this documented. However, all components of the hardware prototype will be listed in the respective documentation page.

- [x] Prerequisite for the project
- [X] Buy Photon and Photon Kit
- [ ] Create Account on particle.io
- [ ] Setup Particle photon
- [ ] Web IDE & Desktop IDE
- [ ] Obstacles that might occur

***

#### Step 3. Create Account on [particle.io](https://www.particle.io)

- [x] Prerequisite for the project
- [X] Buy Photon and Photon Kit
- [X] Create Account on particle.io
- [ ] Setup Particle photon
- [ ] Web IDE & Desktop IDE
- [ ] Obstacles that might occur

***

#### Step 4. [Setup](https://docs.particle.io/guide/getting-started/start/photon/#step-1-power-on-your-device) Particle photon

- [x] Prerequisite for the project
- [X] Buy Photon and Photon Kit
- [X] Create Account on particle.io
- [X] Setup Particle photon
- [ ] Web IDE & Desktop IDE
- [ ] Obstacles that might occur

***

#### Step 5. [Web IDE](https://login.particle.io/login?app=web-ide&redirect=https://build.particle.io/build) & [Desktop IDE](https://docs.particle.io/guide/tools-and-features/dev/)

- [x] Prerequisite for the project
- [X] Buy Photon and Photon Kit
- [X] Create Account on particle.io
- [X] Setup Particle photon
- [X] Web IDE & Desktop IDE
- [ ] Obstacles that might occur

***

#### Step 6. [Obstacles that might occur](https://github.com/Dzefris/ValerioOneDocumentation/wiki/3.-Particle#step-6-obstacles-that-might-occur)

1. **Internet Problem!** 
This device needs 2.4GHz WiFi connection with as little as possible proxies.
MSW & Bosch Wi-fi Full Access does not work for it.

**Solution no. 1** is MikroTik device. That can be ordered like [this](https://connect.bosch.com/wikis/home?lang=en-us#!/wiki/Wf217e52fae69_4a26_97b9_28a4058a98a2/page/Pilot%20-%20Certified%20BTIA%20Router%20Catalogue).

> **Notice** *that MikroTik at the time of this documentation being written supports just 5.0GHz Wi-Fi connection.
Since this is official Bosch pilot project for Internet connection for IoT devices, there is an announcement that in near future MikroTik will be 2.4GHz capable.
In this project this was solved by connecting [hotspot device](https://www.hootoo.com/hootoo-tripmate-ht-tm05-wireless-router.html)(capable of 2.4GHz and Ethernet connection) to MikroTik router over Ethernet cable.*

**Solution no. 2** Use your [smartphone as the hotspot](https://www.pcmag.com/article2/0,2817,2481374,00.asp).

2. **MikroTik Port Problem**

Probably after regular installation and setting up of your MikroTik router you will still go across Internet connectivity problem. It's recommended to **order SCLab port clearing** by sending Email to MSW. Unfortunately, port clearing might take up to 15 business days.

- [x] Prerequisite for the project
- [X] Buy Photon and Photon Kit
- [X] Create Account on particle.io
- [X] Setup Particle photon
- [X] Web IDE & Desktop IDE
- [X] Obstacles that might occur

For more information about **troubleshooting** visit [Particle Community](https://community.particle.io).

For more information about Particle visit [Particle Documentation](https://docs.particle.io/guide/getting-started/intro/photon/).